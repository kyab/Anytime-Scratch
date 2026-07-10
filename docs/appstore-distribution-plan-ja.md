# Anytime Scratch — Mac App Store 配布調査レポート

調査日: 2026年7月10日  
対象リポジトリ: [kyab/Anytime-Scratch](https://github.com/kyab/Anytime-Scratch)

---

## 1. アプリ概要

| 項目 | 内容 |
|------|------|
| アプリ名 | Anytime Scratch |
| Bundle ID | `com.kyab.Anytime-Scratch` |
| カテゴリ | Music |
| 最小 macOS | 10.12（現状） |
| 目的 | システム音声をリアルタイムでキャプチャし、DJ スクラッチ・ピッチシフト・ループ・リバース・エフェクトをかけてスピーカーに再生するプレイスルー型アプリ |

### 主な機能

- ターンテーブル UI（マウス / MIDI スクラッチ）
- 30 秒リングバッファ（`vm_remap` によるミラーメモリでリバース再生対応）
- スクラッチ DSP（グレインタイムストレッチ、ピッチシフト、クロスフェード、スリップモード）
- ループ（TAP テンポ、Loop S/E、x1/2、x1/4）
- リバース、テーブルストップ（ブレーキ）
- フェーダー、ピッチスライダー、DJ フィルター（LPF/HPF）、ディレイ
- MIDI コントロール（スクラッチ CC 33/34、フェーダー CC 31 など）
- 入出力デバイス選択 UI（出力は Built-in Output にハードコード）

---

## 2. 現状の音声アーキテクチャ

リポジトリ内に**仮想オーディオドライバーのコードは存在しない**。外部アプリ **Background Music (BGM)** が提供する仮想デバイスに依存している。

```
[各アプリの音声]
    ↓（デフォルト出力 = "Background Music"）
[Background Music 仮想デバイス]  ← 外部インストール必須
    ↓ HAL Input Unit
[リングバッファ + スクラッチ DSP]
    ↓ AUGraph HAL Output
[Built-in Output（スピーカー）]
```

### 起動時の処理（`AppController.mm`）

1. `changeSystemOutputDeviceToBGM` — システムのデフォルト出力を BGM に強制変更
2. `startInput` — BGM 仮想デバイスから HAL Input Unit で取り込み
3. `startOutput` — 加工後の音声を Built-in Output へ出力

### 終了時の処理

- 保存しておいた元のデフォルト出力デバイスを復元

### 関連ファイル

| ファイル | 役割 |
|----------|------|
| `Anytime Scratch/AudioEngine.m` | 入出力・デバイス切替・音量同期 |
| `Anytime Scratch/RingBuffer.m` | Mach VM ミラーリングによるリングバッファ |
| `Anytime Scratch/AppController.mm` | 起動・終了フロー |

### 使用 API（すべて公開 API）

- Core Audio HAL: `AUGraph`, `AudioUnit`, `AudioObjectGetPropertyData`, `AudioObjectSetPropertyData`
- Core MIDI: `MIDIClientCreate`, `MIDIInputPortCreate`
- Mach VM: `vm_allocate`, `vm_remap`（リングバッファ用）

### 使用していないもの

- Core Audio Taps（`CATap` / `AudioHardwareCreateProcessTap`）
- ScreenCaptureKit
- カーネル拡張 / DriverKit / AudioServerPlugIn
- SMJobBless / 特権ヘルパー / LaunchDaemon
- 管理者権限

---

## 3. 現状のまま App Store に出せない理由

| 審査ガイドライン | 問題点 |
|------------------|--------|
| **2.4.5(i) サンドボックス必須** | entitlements ファイル自体が存在せず、サンドボックス未対応 |
| **2.4.5(iv) 追加コードのインストール禁止** | 仮想オーディオドライバー（AudioServerPlugIn）の同梱・インストールは明確に禁止。`/Library/Audio/Plug-Ins/HAL/` への書き込みは管理者権限が必要でサンドボックスから不可能 |
| **2.1 完全性** | 「Background Music を別途インストールしてください」という外部依存は、審査員の環境で動作せずリジェクトされる |
| （補足） | Background Music は GPL-2.0 ライセンスで、仮に同梱できたとしても App Store 配布とライセンス面で相性が悪い |

**結論: 仮想ドライバー同梱ルートはどう工夫しても審査を通らない。**

---

## 4. 解決策: Core Audio プロセスタップ（CATap）への移行

### 4.1 概要

macOS 14.2（実用上 14.4 推奨）で Apple が導入した公式 API:

- `AudioHardwareCreateProcessTap`
- `CATapDescription`
- プライベート Aggregate Device 経由でタップを読み取る

**仮想ドライバーなしでシステム音声をキャプチャするための Apple 公認ルート。**

### 4.2 App Store 互換性

| 項目 | 状態 |
|------|------|
| サンドボックス内動作 | 可能（特別な entitlement 不要） |
| 権限 | `Info.plist` に `NSAudioCaptureUsageDescription` を追加 → 初回起動時に TCC ダイアログ |
| ドライバーインストール | 不要 |
| 管理者権限 | 不要 |
| カーネル拡張 | 不要 |

### 4.3 `muteBehavior` がこのアプリに最適な理由

Anytime Scratch は「元の音を止めて、スクラッチ加工後の音だけを聴かせる」プレイスルー型。

現在は「デフォルト出力を BGM に奪う」ことでこれを実現しているが、CATap では:

```swift
let desc = CATapDescription(stereoGlobalTapButExcludeProcesses: [ownPID])
desc.muteBehavior = .mutedWhenTapped  // タップ読み取り中は元の出力をミュート
desc.isPrivate = true                 // 他プロセスからタップを不可視に
```

| muteBehavior | 動作 |
|--------------|------|
| `.mutedWhenTapped` | タップを読んでいる間だけ元のシステム音声出力が自動ミュート。読み取り停止で元音が復帰 |
| `.muted` | タップが存在する間、常にミュート |

- **自プロセスを除外**（`excludeProcesses`）できるため、加工後の出力がループしてタップに戻る問題を防げる
- デフォルト出力デバイスを書き換える必要がなくなる
- 終了時のデバイス復元処理が不要になる
- 音量キーが自然に効く（現状より UX 改善の可能性）

### 4.4 新アーキテクチャ

```
[各アプリの音声]
    ↓（デフォルト出力はそのまま）
[Core Audio Process Tap]  ← アプリ内で作成・破棄
    ↓ プライベート Aggregate Device
[リングバッファ + スクラッチ DSP]  ← 既存コードそのまま
    ↓ AUGraph HAL Output
[Built-in Output（スピーカー）]
```

---

## 5. 移行プラン

### フェーズ 1: キャプチャ経路の置き換え（コア作業）

`AudioEngine.m` の入力側のみ差し替え。出力側（AUGraph → スピーカー）、リングバッファ、DSP、MIDI はそのまま使える。

1. `getDeviceForName:@"Background Music"` + HAL Input Unit を、CATap + プライベート Aggregate Device + `AudioDeviceCreateIOProcID` に置き換え
2. 以下のコードを削除:
   - `changeSystemOutputDeviceToBGM`
   - 終了時のデバイス復元
   - BGM 音量同期（volume sync）
3. `Info.plist` に `NSAudioCaptureUsageDescription`（日本語・英語の説明文）を追加
4. 空文字の `NSMicrophoneUsageDescription` は、マイクを使わないなら削除
5. デプロイメントターゲットを 10.12 → **14.4** に引き上げ

### フェーズ 2: App Store 要件対応

1. **App Sandbox 有効化** — entitlements ファイルを新規作成。基本的に sandbox 本体のみ。CoreMIDI はサンドボックス内で動作
2. **Hardened Runtime 有効化** — 署名を Developer ID / App Store 用に整備（現状 `CODE_SIGN_IDENTITY = "-"`）
3. `RingBuffer.m` の `vm_remap` はユーザー空間の公開 Mach API なのでサンドボックス下でも問題なし（変更不要）
4. プロジェクトが Xcode 8 時代のままなので、ビルド設定の近代化（最新 Xcode recommended settings、Universal Binary 化）

### フェーズ 3: 審査・ストア準備

1. **審査ノート（Review Notes）** — 「システム音声のキャプチャには Apple 公式の Core Audio Process Tap API（macOS 14.2+）のみを使用し、ドライバーや特権ヘルパーは一切インストールしない」ことを明記
2. **TCC 許可拒否時の誘導 UI** — システム設定 > プライバシーとセキュリティ > 画面収録とシステムオーディオ録音 へのリンク。許可がない状態でも起動して説明画面を出せることが審査上重要（無許可時にクラッシュ/無音のままだと 2.1 でリジェクトされ得る）
3. **プライバシーポリシー** — 音声を録音・保存・送信しないことの明記
4. App Store Connect のプライバシー質問票（「オーディオデータ: 収集しない」）

---

## 6. 判断ポイント: 古い macOS のサポート

CATap は macOS 14.2+ 限定。

| 案 | 内容 | 推奨度 |
|----|------|--------|
| **A: App Store 版は 14.4+ 専用** | コードが単一パスで最もシンプル。DJ/音楽系ツールのユーザーは比較的新しい環境が多い | ★ 推奨 |
| **B: 二本立て配布** | App Store 版（CATap、14.4+）+ Developer ID 直配布版（BGM 依存、旧 OS 向け）を並行維持。Apple は併売を認めているがメンテコストが倍 | 条件付き |
| **C: ScreenCaptureKit** | macOS 13+ でサンドボックス可だが、「画面収録」権限が必要、メニューバーに収録インジケータが常時表示、元音のミュートができない。プレイスルー用途には CATap より明確に劣る | 非推奨 |

---

## 7. 改修範囲の見積もり

| コンポーネント | 変更の要否 |
|----------------|------------|
| `AudioEngine.m` 入力経路 | **要変更**（CATap 移行） |
| `AudioEngine.m` 出力経路 | 変更なし |
| `RingBuffer.m` | 変更なし |
| スクラッチ DSP / エフェクト | 変更なし |
| MIDI 制御 | 変更なし |
| UI（`MainMenu.xib`, `TurnTableView` 等） | 変更なし（TCC 誘導 UI 追加のみ） |
| プロジェクト署名・entitlements | **要変更** |
| デプロイメントターゲット | **要変更**（14.4+） |

---

## 8. 参考リソース

- [Capturing system audio with Core Audio taps — Apple Developer Docs](https://developer.apple.com/documentation/coreaudio/capturing-system-audio-with-core-audio-taps)
- [insidegui/AudioCap](https://github.com/insidegui/AudioCap) — Swift での実践的なタップ実装
- [sbetko/catap](https://github.com/sbetko/catap) — Python バインディング + mute behavior の詳細ドキュメント
- [AudioRoute Architecture](https://audio-route.com/architecture) — CATap によるドライバーレスキャプチャの解説

---

## 9. 結論

| 懸念 | 回答 |
|------|------|
| 仮想オーディオドライバーは App Store で配布できるか？ | **できない**（2.4.5(iv) で明確に禁止） |
| システム音声フックは App Store で実現できるか？ | **できる** — CATap（macOS 14.2+）が Apple 公認ルート |
| プレイスルー（元音ミュート + 加工音出力）は可能か？ | **可能** — `muteBehavior = .mutedWhenTapped` で API レベルで実現 |
| 改修は大規模か？ | **中規模** — 入力経路の差し替え + 署名/サンドボックス設定。DSP・UI・MIDI はそのまま活きる |

**仮想ドライバーへの懸念は正しかったが、CATap の登場により App Store 公開は現実的に可能になった。**
