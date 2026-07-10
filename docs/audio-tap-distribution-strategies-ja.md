# オーディオタップ／仮想ドライバ系アプリの配布・インストール戦略調査

調査日: 2026-07-10  
対象: Background Music および同系統（システム／アプリ音声のキャプチャ・ルーティング）アプリ  
参照予定だった `docs/appstore-distribution-plan-ja.md` は本リポジトリには未存在のため、公開情報・公式ドキュメント・ソースから独自に整理した。

---

## 1. 結論サマリ

| 戦略 | App Store | 技術基盤 | インストール | 主な権限 |
|------|-----------|----------|--------------|----------|
| **A. 仮想ドライバ（HAL / AudioServerPlugIn）** | ほぼ不可（直配布） | `/Library/Audio/Plug-Ins/HAL/*.driver` | `.pkg` / 管理者権限 / `coreaudiod` 再起動 | マイク（仮想入力扱い）＋管理者 |
| **B. 特権キャプチャエンジン（ACE → ARK）** | 不可（方針として拒否） | 独自プラグイン＋バックグラウンドハンドラ | アプリ内ウィザード、管理者／TCC | System Audio Access + Microphone |
| **C. Core Audio Process Tap（macOS 14.2+）** | 可能（実績あり） | `CATapDescription` + プライベート Aggregate | 追加ドライバ不要 | `NSAudioCaptureUsageDescription`（System Audio）± マイク |
| **D. AudioDriverKit（dext）** | 物理デバイス向け。仮想のみは entitlement 非付与が公式方針 | System Extension | アプリ同梱＋System Extensions 承認 | DriverKit 系 entitlement |

**実務上の分岐:**

- **App Store を取る** → Process Tap（戦略 C）。仮想ドライバはサンドボックス／システム領域書き込みと相性が悪い。
- **低レイテンシ・全システムルーティング・古い macOS** → HAL 仮想ドライバ直配布（戦略 A）か Rogue Amoeba 型（戦略 B）。
- **仮想デバイスを App Store で配る** → Apple は AudioDriverKit ではなく Audio Server Plug-in を推奨するが、Plug-in 自体も App Store サンドボックス外インストールが前提で、現実には直配布が主流。

---

## 2. Background Music（kyleneideck/BackgroundMusic）

### 2.1 App Store 公開

- **App Store 非公開。** GitHub Releases の `.pkg` と Homebrew Cask（`brew install --cask background-music`）のみ。
- GPL-2.0。仮想デバイスを `/Library/Audio/Plug-Ins/HAL` に置くため、サンドボックス付き App Store 配布と両立しにくい。
- 署名・公証はリリース資産として提供（PGP 署名付き `.pkg`）。

### 2.2 タップ／ドライバ構造

二層構成（`DEVELOPING.md`）:

1. **BGMDriver** — userspace の **AudioServerPlugIn**（Apple SimpleAudio 系）。仮想デバイス「Background Music」を公開。
2. **BGMApp** — メニューバー UI。起動時に BGMDevice をデフォルト出力にし、入力ストリームを実デバイスへ play-through。
3. **BGMXPCHelper** — ドライバとアプリ間の XPC（主に IO 開始同期）。

フロー:

```
各アプリ出力 → (default = BGMDevice) → BGMDriver（per-app volume 等）
                                      ↓ loopback input
                              BGMApp play-through → 実スピーカー
                              （録音時は BGMDevice を入力として選択）
```

- Kernel extension ではない。userspace + HAL ホストのサンドボックス内。
- 再起動不要（インストール後に `coreaudiod` 再起動）。

### 2.3 インストール手順

1. `.pkg` または `build_and_install.sh` で以下を配置:
   - `Background Music Device.driver` → `/Library/Audio/Plug-Ins/HAL/`
   - `BGMXPCHelper` → PrivilegedHelper 相当のパス
   - `Background Music.app` → `/Applications`
2. `sudo killall coreaudiod`（または launchctl kickstart）で HAL を再読込。
3. アプリ起動 → デフォルト出力を BGMDevice に切替。

### 2.4 パーミッション

- **Microphone** 許可が必要（仮想入力デバイス経由のシステム音声を macOS がマイク扱いするため）。実マイクは使わないが TCC 上はマイク。
- 管理者パスワード（HAL プラグイン／ヘルパーのシステム領域インストール）。
- System Extension / Reduced Security は不要（kext ではない）。

### 2.5 示唆

「デフォルト出力を仮想デバイスに差し替え + play-through」は Background Music / eqMac と同型。App Store を捨て、pkg + Homebrew で到達性を確保する典型パターン。

---

## 3. BlackHole（ExistentialAudio）

### 3.1 App Store

- **非公開。** 公式サイトのインストーラ（寄付導線）と Homebrew（`blackhole-2ch` 等）。
- アプリ本体なし。**ドライバのみ**の製品。

### 3.2 構造・インストール

- AudioServerPlugIn（HAL）: `BlackHoleXch.driver` → `/Library/Audio/Plug-Ins/HAL/`
- `.pkg` インストール後、プロンプトで再起動推奨。手動時は `coreaudiod` 再起動。
- kext / SIP 変更不要。
- ルーティングはユーザーが Audio MIDI Setup で Aggregate / Multi-Output を組む運用。

### 3.3 権限

- ドライバ自体に特別な TCC は少ない。
- **録音側アプリ**が BlackHole を入力にすると **Microphone** 許可が必要。

### 3.4 示唆

「仮想ケーブルだけ配る」モデル。アプリ側の App Store 化とは分離しやすいが、Anytime Scratch のような一体型 UX には向かない。

---

## 4. eqMac（bitgapp）

### 4.1 App Store

- **非公開。** eqmac.app / GitHub Releases の DMG 直配布。

### 4.2 構造・インストール

- Swift 実装の Audio Server Plug-in（Null Audio 系）。システム音声をメモリトンネル経由でアプリへ渡し、EQ 後に実デバイスへ。
- 初回起動で管理者パスワード → `eqMac.driver` を HAL へ、ヘルパーを `/Library/PrivilegedHelperTools/` へ。
- 自動失敗時はバンドル内 Embedded から手動コピー＋再起動の手順を公開。

### 4.3 示唆

Background Music と同系統の「アプリ同梱ドライバ + 昇格インストール」。App Store は取らず、UX でインストールをガイドする。

---

## 5. Rogue Amoeba（SoundSource / Loopback / Audio Hijack 等）

### 5.1 App Store

- **意図的に非公開。** 公式 KB: Apple の制限でほぼ全製品が Store 非適合。直販＋公証済みバイナリ。
- 過去に Piezo / Fission を Store に出したが、ポリシー変更・運用コストで撤退。

### 5.2 構造の変遷

| 世代 | 対象 OS | 技術 | インストール負荷 |
|------|---------|------|------------------|
| **ACE**（非推奨） | 〜 macOS 14.x 旧版、15 で完全 deprecated | 特権オーディオプラグイン（kext ではないが Apple Silicon では kext consent 相当の承認） | Recovery で Reduced Security、System Settings で許可、再起動 |
| **ARK**（現行） | macOS 14.5+（製品により） | Audio Routing Kit プラグイン + バックグラウンドハンドラ | アプリ内ウィザード、管理者＋TCC。SIP/Reduced Security 不要 |

ARK セットアップ（SoundSource / Loopback）:

1. ARK プラグインのインストール（管理者）。
2. **System Audio Access** と **Microphone** を ARK に許可。
3. バックグラウンドハンドラ（仮想デバイスをアプリ未起動時も維持）。
4. キャプチャ中はメニューバーに紫ドット（システム音声キャプチャインジケータ）。表示名はアプリ本体ではなく **ARK**。

### 5.3 示唆

商用の「本気のルーティング／per-app 制御」は Store 外が前提。macOS 14.5+ では Process Tap 系 API を取り込み、インストール摩擦を ACE 時代より大幅に下げている。機能要件が ARK 級なら直配布が現実解。

---

## 6. Core Audio Process Tap 系（戦略 C）

### 6.1 API 概要（macOS 14.2+）

1. `CATapDescription` でプロセス／グローバルタップを定義。
2. `AudioHardwareCreateProcessTap`。
3. 実出力を main sub-device にした **private Aggregate** に tap を載せる（`TapAutoStart` 推奨）。
4. Aggregate に `AudioDeviceCreateIOProcID` / `WithBlock` → `AudioDeviceStart`。

Apple サンプル: [Capturing system audio with Core Audio taps](https://developer.apple.com/documentation/coreaudio/capturing-system-audio-with-core-audio-taps)。

### 6.2 パーミッション

- Info.plist: **`NSAudioCaptureUsageDescription`**（マイク用 `NSMicrophoneUsageDescription` とは別カテゴリ）。
- TCC: System Audio Recording（`kTCCServiceAudioCapture` 系）。プロンプトは多くの場合 **`AudioDeviceStart` 時**に発火（タップ作成だけでは出ない、という報告あり）。
- 署名付きバイナリが必要。未署名だとプロンプトが出ず無音バッファになり得る。
- サンドボックス下の挙動は脆い、という実装報告あり（App Store 向けは要検証）。Sandbox を切った直配布＋公証も多い。

### 6.3 App Store 実績・事例

| 製品 | 配布 | ドライバ | 備考 |
|------|------|----------|------|
| **AudioPiper** | Mac App Store（無料） | なし（Process Tap） | per-app / system / mic。Apple Silicon + 14.2+。マイク許可を案内 |
| **catap** 等 OSS | 開発者向け | なし | ターミナル実行時は Terminal 側に TCC が付く |
| **Bounce** 等 | 当面 Store 外 | なし | sandbox off + Hardened Runtime。Store は未着手 |

AudioPiper の売り文句は「No virtual drivers / no kext / nothing to break on updates」＝ Store 戦略と Process Tap の相性の良さそのもの。

### 6.4 制約

- macOS 14.2+（製品によっては 14.4+ 推奨）。
- DRM 音声（Apple Music / Netflix 等）はキャプチャ不可。
- 仮想「デバイス」として他アプリの入出力に見せる用途には不向き（自分のプロセス内キャプチャ向き）。
- 低レイテンシのシステム全体 EQ／ルーティングでは、依然 HAL 仮想デバイスや ARK が有利な場合がある。

---

## 7. AudioDriverKit（参考）

- WWDC21: dext をアプリ同梱し Mac App Store 配布可能、と説明。
- ただし公式・サンプル注記: **仮想デバイス用途には Audio Server Plug-in を使え。AudioDriverKit は物理デバイス向け。仮想のみでは entitlement が付与されない。**
- したがって「仮想ループバックを dext で Store 配布」は公式ルートとして期待しにくい。

---

## 8. 戦略比較マトリクス（詳細）

| 観点 | Background Music | BlackHole | eqMac | Rogue Amoeba (ARK) | AudioPiper / Process Tap |
|------|------------------|-----------|-------|--------------------|---------------------------|
| App Store | × | × | × | ×（方針） | ○ |
| 仮想デバイスが他アプリに見える | ○ | ○ | ○（処理用） | ○ | ×（自プロセス内） |
| 追加インストール | pkg + coreaudiod | pkg + 再起動 | 管理者で HAL | ARK ウィザード | なし |
| SIP / Reduced Security | 不要 | 不要 | 不要 | ACE 時代は必要、ARK は不要 | 不要 |
| 主要 TCC | Microphone | （利用アプリ側 Mic） | 管理者＋音声系 | System Audio + Mic | System Audio（± Mic） |
| 最低 OS | 10.13+ | 10.10+ | 10.13+ | 14.5+（ARK） | 14.2+ |
| ライセンス／モデル | OSS GPL | OSS GPL / 商用ライセンス | Freemium 直販 | 商用直販 | Store 無料 |

---

## 9. Anytime Scratch への含意（調査メモ）

本リポジトリはスクラッチ／エフェクト系の macOS オーディオアプリ。システム音声を「タップして加工する」方向に進む場合の選択肢:

1. **App Store 優先**  
   - Process Tap（戦略 C）。`NSAudioCaptureUsageDescription`、署名、14.2+。  
   - 他アプリ向け仮想デバイスは出さない前提の設計にする。

2. **低レイテンシ・デフォルト出力差し替え・広い OS**  
   - Background Music / eqMac 型の HAL プラグイン＋直配布（戦略 A）。  
   - Store は諦め、公証 `.pkg` / DMG + Homebrew を検討。

3. **商用級ルーティング**  
   - Rogue Amoeba が示した通り Store 外が現実的。自前 ARK 相当はコスト大。Process Tap で足りるか先に検証。

4. **やってはいけない期待**  
   - 「仮想ループバック dext を作れば App Store でワンクリック」は、現行の Apple 方針（仮想は HAL、DriverKit entitlement は物理向け）と衝突しやすい。

---

## 10. 主な一次情報

- Background Music: [README](https://github.com/kyleneideck/BackgroundMusic), [DEVELOPING.md](https://github.com/kyleneideck/BackgroundMusic/blob/master/DEVELOPING.md), [MANUAL-INSTALL.md](https://github.com/kyleneideck/BackgroundMusic/blob/master/MANUAL-INSTALL.md)
- BlackHole: [README](https://github.com/ExistentialAudio/BlackHole)
- eqMac: [GitHub](https://github.com/bitgapp/eqMac), [Driver install help](https://eqmac.app/help/driver/how-to-install-eqmac-driver-automatically-or-manually)
- Rogue Amoeba: [Mac App Store 方針](https://rogueamoeba.com/support/knowledgebase/?showArticle=MiscMacAppStore), [ACE Legacy](https://rogueamoeba.com/support/knowledgebase/?showArticle=ACE-Legacy), [SoundSource ARK](https://www.rogueamoeba.com/support/knowledgebase/?product=SoundSource&showArticle=Misc-ARK-Plugin-Audio-Capture-Details)
- Process Tap: Apple sample / CATapDescription、[AudioPiper](https://modelpiper.com/audiopiper)、実装知見（DGR Labs 2026 等）
- AudioDriverKit: WWDC21 “Create audio drivers with DriverKit”、Apple “Creating an audio device driver” の仮想デバイス注記

---

## 11. 改訂履歴

| 日付 | 内容 |
|------|------|
| 2026-07-10 | 初版。Background Music / BlackHole / eqMac / Rogue Amoeba / Process Tap / AudioDriverKit を整理 |
