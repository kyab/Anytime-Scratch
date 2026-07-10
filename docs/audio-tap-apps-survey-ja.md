# macOS オーディオタップ系ユーティリティ調査

調査日: 2026年7月10日  
前提ドキュメント: [docs/appstore-distribution-plan-ja.md](https://github.com/kyab/Anytime-Scratch/blob/cursor/appstore-distribution-plan-ja-017b/docs/appstore-distribution-plan-ja.md)（Anytime Scratch の App Store 配布計画。現状は Background Music 仮想デバイス依存、移行先として Core Audio Process Tap を推奨）

本調査の目的: Background Music / SoundflowerBed 等と同系統の「システム／アプリ音声をタップ・ルーティング・加工する」ユーティリティについて、**(1) ソフトウェア構成**、**(2) 配布経路**、**(3) 有料／無料**、**(4) 人気度**を整理する。

---

## 0. 結論サマリ

### 0.1 オーディオタップを実現するソフトウェア構成（全列挙）

| # | 構成パターン | 技術実体 | 他アプリから仮想デバイスとして見えるか | App Store 適合 |
|---|--------------|----------|----------------------------------------|----------------|
| **1** | **Kernel Extension (kext) 仮想デバイス** | IOAudioFamily 系 kext | はい | 不可（現代 macOS では事実上廃止） |
| **2** | **AudioServerPlugIn（userspace HAL ドライバ）** | `/Library/Audio/Plug-Ins/HAL/*.driver` | はい | 不可（システム領域へのインストール＋サンドボックス制約） |
| **3** | **特権キャプチャエンジン（ACE → ARK）** | 独自プラグイン＋バックグラウンドハンドラ（Rogue Amoeba） | はい（仮想デバイスを公開） | 不可（直販方針） |
| **4** | **Core Audio Process Tap（CATap）** | `AudioHardwareCreateProcessTap` + プライベート Aggregate Device | いいえ（自プロセス内キャプチャ） | 可能 |
| **5** | **ScreenCaptureKit 音声キャプチャ** | `SCStream` の `capturesAudio` | いいえ | 可能（画面収録権限が必要） |
| **6** | **AudioDriverKit（dext）** | System Extension | 物理デバイス向け。仮想のみは公式に非推奨／entitlement 非付与 | 物理デバイスなら Store 可。仮想ループバック用途には不適 |

**Anytime Scratch 文脈での位置づけ:** 現状は構成 **2**（外部 BGM の AudioServerPlugIn）に依存。App Store 化の推奨経路は構成 **4**（CATap）。

### 0.2 配布・価格の大まかな傾向

| 構成 | 典型的な配布 | 価格帯 |
|------|--------------|--------|
| 1–2（仮想ドライバ） | 自サイト / GitHub / Homebrew。**App Store なし** | 無料〜寄付、または商用直販 |
| 3（ARK） | 自サイト直販のみ | $49–$99 |
| 4（CATap） | **App Store 可**、または GitHub / 自サイト | 無料〜€15 前後の買い切り |
| 5（ScreenCaptureKit） | App Store / 直販（画面収録系） | 用途により多様 |

---

## 1. 構成パターンの詳細

### 1.1 Kernel Extension（歴史的）

- **代表:** Soundflower（初期〜長期間）、旧世代の一部仮想ケーブル
- **仕組み:** カーネル空間の IOAudio ドライバが仮想入出力デバイスを公開。アプリ A の出力 → 仮想デバイス → アプリ B の入力
- **現状:** Apple Silicon / 近年の SIP・kext 制限で事実上終焉。Soundflower 公式も Silicon 非対応・DEPRECATED
- **SoundflowerBed:** Soundflower のチャンネルをメニューバーから実デバイスへルーティングする **GUI フロントエンド**。ドライバ本体ではなく、構成 1 の上に乗るアプリ層

### 1.2 AudioServerPlugIn（現行の仮想ドライバ主流）

- **代表:** Background Music、BlackHole、eqMac、VB-Cable（macOS）、GroundControl、AudioRouterNow 等
- **仕組み:**
  1. userspace の Core Audio HAL プラグインを `/Library/Audio/Plug-Ins/HAL/` にインストール
  2. `coreaudiod` 再起動（または再ログイン）で仮想デバイスがシステムに出現
  3. デフォルト出力を仮想デバイスに切替えるか、Aggregate / Multi-Output でルーティング
  4. アプリ側が仮想入力を読み、必要なら実スピーカーへ play-through
- **特徴:** kext 不要・再起動不要（多くの場合）。管理者権限でのシステム領域書き込みは必須
- **App Store:** ガイドライン 2.4.5(iv)（追加コードのインストール禁止）およびサンドボックスと両立しない

### 1.3 Rogue Amoeba ACE / ARK

- **代表:** Loopback、SoundSource、Audio Hijack、Piezo 等
- **ACE（旧）:** 特権オーディオキャプチャエンジン。Apple Silicon では Reduced Security 等の重いセットアップ。macOS 15 で完全 deprecated
- **ARK（現行, macOS 14.5+）:**
  1. Audio Routing Kit プラグインをインストール（管理者）
  2. System Audio Access + Microphone を ARK に許可
  3. バックグラウンドハンドラが仮想デバイスをアプリ未起動時も維持
  4. キャプチャ中はメニューバーに紫ドット（表示名は多くの場合「ARK」）
- **推測:** ARK は macOS 14 系の公式キャプチャ API（Process Tap 等）を内部利用しつつ、仮想デバイス公開・低レイテンシ・複雑なルーティングを自社スタックで包んでいる可能性が高い。公式は実装詳細を公開していない

### 1.4 Core Audio Process Tap（CATap）

- **代表:** SoundDial、FineTune、SoundFlow、SonicFlow、AudioCap（サンプル）、Anytime Scratch 移行先候補
- **仕組み（Apple 公式）:**
  1. `CATapDescription` でプロセス単位／グローバルタップを定義（`muteBehavior` で元音ミュート可）
  2. `AudioHardwareCreateProcessTap`
  3. プライベート Aggregate Device にタップを載せる
  4. `AudioDeviceCreateIOProcID` で読み取り → 加工 → 実出力へ
- **権限:** `NSAudioCaptureUsageDescription` → 「画面収録とシステムオーディオ録音」系 TCC
- **制約:** macOS 14.2+（実用上 14.4+ 推奨）。仮想デバイスとして他アプリに見せられない。DRM 音声は不可

### 1.5 ScreenCaptureKit

- **用途:** 画面収録と同時のシステム音声キャプチャ、配信・録画系
- **仕組み:** `SCStreamConfiguration.capturesAudio = true` 等
- **権限:** 画面収録（メニューバーに収録インジケータ）
- **Anytime Scratch 向け:** プレイスルー（元音ミュート＋加工再生）には不向き。配布計画ドキュメントでも非推奨

### 1.6 AudioDriverKit

- 物理オーディオデバイス用。Apple は仮想デバイスには Audio Server Plug-in を使えと明記
- 「仮想ループバックを dext で App Store 配布」は公式ルートとして期待しにくい

---

## 2. 製品別調査

### 2.1 Background Music

| 項目 | 内容 |
|------|------|
| **構成** | **AudioServerPlugIn（BGMDriver）** + **BGMApp**（play-through / UI）+ **BGMXPCHelper** |
| **フロー** | デフォルト出力を BGMDevice に強制 → ドライバが per-app volume 等を適用し loopback 入力へ → BGMApp が実スピーカーへ再生 |
| **配布** | **自サイト相当（GitHub Releases の .pkg）+ Homebrew Cask**。**App Store なし** |
| **価格** | **無料**（OSS, GPL-2.0） |
| **人気度** | GitHub **約 19,120 stars**（2026-07-10）。Homebrew Cask インストール: 30日 1,501 / 90日 4,677 / **365日 21,433** |
| **備考** | Anytime Scratch が現状依存する外部コンポーネント。新 macOS での不安定報告あり（第三者ブログ） |

### 2.2 Soundflower / SoundflowerBed

| 項目 | 内容 |
|------|------|
| **構成（Soundflower）** | 歴史的には **kext**。仮想ループバックデバイス |
| **構成（SoundflowerBed）** | Soundflower チャンネルをメニューバーから実デバイスへルーティングする **GUI**（ドライバではない） |
| **配布** | GitHub（mattingalls/Soundflower、mLupine/SoundflowerBed）。Rogue Amoeba は自社サイトで「Loopback を使え」と誘導 |
| **価格** | **無料**（MIT） |
| **人気度** | Soundflower **約 9,050 stars**。SoundflowerBed **約 453 stars**。実利用は BlackHole / Loopback へ移行済みとみられる |
| **現状** | Silicon 非対応・DEPRECATED。新規採用は非推奨 |

### 2.3 BlackHole（Existential Audio）

| 項目 | 内容 |
|------|------|
| **構成** | **AudioServerPlugIn のみ**（GUI アプリなし）。2ch / 16ch / 64ch |
| **フロー** | 出力先を BlackHole に設定 → 別アプリが BlackHole を入力として録音／取り込み。モニタリングは Multi-Output Device 等でユーザーが組む |
| **配布** | **公式サイト（existential.audio）のインストーラ + Homebrew Cask + Discord**。**App Store なし** |
| **価格** | **無料**（OSS）。サイトに寄付導線。商用再配布ライセンスも別途存在（公式サイト記載） |
| **人気度** | GitHub **約 19,332 stars**。Homebrew: 2ch 365日 **79,239**、16ch **11,661**、64ch **3,983**（合計約 **9.5万** / 年）。仮想ケーブル系で最も普及している部類 |

### 2.4 Loopback（Rogue Amoeba）

| 項目 | 内容 |
|------|------|
| **構成** | **ARK**（macOS 14.5+）: ARK プラグイン + バックグラウンドハンドラ + 仮想デバイス UI。旧版は ACE |
| **用途** | アプリ／デバイス音声を組み合わせた仮想デバイスをシステム全体に公開（Zoom 入力等） |
| **配布** | **自サイト直販のみ**。**App Store なし**（Rogue Amoeba は方針として Store 非対応） |
| **価格** | **$99**（買い切り）。Audio Hijack バンドル $134。アップグレード $49。無料トライアルあり（制限付き） |
| **人気度** | 公式ダウンロード数非公開。Macworld 高評価、ポッドキャスト／配信界隈のデファクト級。**推測:** 有料仮想ルーティングでは最大手クラス |

### 2.5 SoundSource（Rogue Amoeba）

| 項目 | 内容 |
|------|------|
| **構成** | **ARK**（14.5+）。per-app volume / ルーティング / EQ / AU |
| **配布** | **自サイト直販のみ**。**App Store なし** |
| **価格** | **$49**（v6 新規）。既存ユーザーアップグレード $25。無料トライアルあり |
| **人気度** | ダウンロード数非公開。Daring Fireball 等で「標準であるべきメニューバー音量制御」と評される定番。**推測:** per-app 制御の商用では最も認知度が高い |

### 2.6 Audio Hijack（Rogue Amoeba）

| 項目 | 内容 |
|------|------|
| **構成** | ARK / 旧 ACE。アプリ単位・システム音声の録音・エフェクト・配信 |
| **配布** | **自サイト直販**。**App Store なし** |
| **価格** | **$69** |
| **人気度** | ダウンロード数非公開。録音系の老舗。**推測:** Loopback / SoundSource と並ぶ同社主力 |

### 2.7 SoundDial

| 項目 | 内容 |
|------|------|
| **構成** | **Core Audio Process Tap（CATap）**。仮想ドライバなし |
| **配布** | **Mac App Store のみ**（確認: [SoundDial](https://apps.apple.com/us/app/sounddial/id6772792641)） |
| **価格** | **$12.99**（US Store）。開発者ブログでは €14.99 買い切りと記載（地域差） |
| **人気度** | iTunes Lookup 時点で **userRatingCount = 0**（新規または評価未蓄積）。**推測:** CATap + App Store の先行事例として重要だが、ユーザー数はまだ小さい |

### 2.8 FineTune

| 項目 | 内容 |
|------|------|
| **構成** | **CATap**（README: audio tap を tear down する記述、Screen & System Audio Recording 権限）。仮想ドライバなし |
| **配布** | **GitHub Releases + Homebrew Cask**（`brew install --cask finetune`）。**App Store なし**（OSS 直配布） |
| **価格** | **無料**（GPL-3.0）。寄付任意 |
| **人気度** | GitHub **約 8,005 stars**（2026 年開始の新プロジェクトとしては非常に高い）。Homebrew: 30日 1,408 / 90日 5,549 / **365日 12,904** |

### 2.9 SoundFlow / SonicFlow 等（CATap 系 OSS・小規模）

| 製品 | 構成 | 配布 | 価格 | 人気度 |
|------|------|------|------|--------|
| **SoundFlow** | CATap、ドライバなし（README 明記） | GitHub Releases（クローズドソース、コミュニティ hub） | 無料 | stars 約 4（極小） |
| **SonicFlow** | CATap + muteWhenTapped + IOProc | 自サイト / OSS 案内 | 無料 | 小規模（**推測**） |
| **AudioCap** | CATap サンプル実装 | GitHub | 無料 | stars 約 503 |

### 2.10 eqMac

| 項目 | 内容 |
|------|------|
| **構成** | **AudioServerPlugIn**（Swift、Null Audio 系）+ ネイティブアプリ + リモート UI。システム音声をメモリトンネル経由で EQ 処理し実デバイスへ |
| **配布** | **自サイト（eqmac.app）+ GitHub Releases + Homebrew**。**App Store なし** |
| **価格** | **無料枠 + Pro サブスクリプション**（Freemium） |
| **人気度** | GitHub **約 6,698 stars**。Homebrew: 365日 **4,645**。EQ 用途では知名度が高い |

### 2.11 VB-Cable（VB-Audio, macOS）

| 項目 | 内容 |
|------|------|
| **構成** | **仮想オーディオケーブル（ドライバ）**。macOS 版は AudioServerPlugIn 系とみられる（**推測:** 公式は「Audio Driver」と表記、kext ではない現代パッケージ） |
| **配布** | **自サイト（vb-audio.com / shop）直配布**。**App Store なし** |
| **価格** | **Donationware**（基本ケーブルは試用可、追加ケーブル A+B / C+D は寄付額を選んで購入。ショップ表示例 $5〜$15） |
| **人気度** | Windows 版が特に有名。macOS 版の定量データは公開なし。**推測:** BlackHole より認知は低いが、クロスプラットフォーム利用者に根強い |

### 2.12 GroundControl / CASTER（Ginger Audio）

| 項目 | 内容 |
|------|------|
| **構成** | **仮想オーディオドライバ群（2/16/64ch）+ 制御アプリ**。CASTER / SPHERE 等の上位製品がドライバ上にミキサー／モニタを載せる。**推測:** AudioServerPlugIn |
| **配布** | **自サイト（gingeraudio.com）**。メール登録で無料ドライバ配布。**App Store なし** |
| **価格** | GroundControl ドライバ **無料**。CASTER / SPHERE は有料（Basic 無料〜上位ライセンス） |
| **人気度** | 定量データ非公開。配信・スタジオモニタ用途で一定の認知。**推測:** BlackHole よりニッチ |

### 2.13 AudioRouterNow

| 項目 | 内容 |
|------|------|
| **構成** | **カスタム HAL AudioServerPlugIn** + Helper デーモン + メニューバー（Python/rumps）。共有メモリリングバッファで複数実デバイスへファンアウト |
| **配布** | **GitHub Releases** |
| **価格** | **無料** |
| **人気度** | stars 約 14。極小 |

### 2.14 Boom 3D 等（参考・隣接）

| 項目 | 内容 |
|------|------|
| **構成** | システム全体の音量ブースト／EQ。多くは仮想デバイスまたは独自エンジン（製品により異なる） |
| **配布** | **App Store 掲載あり**（Boom 3D 等）と直販の両方を取る製品もある |
| **価格** | 無料トライアル + 有料／サブスクが多い |
| **備考** | 「オーディオタップ」より「システム EQ／ブースター」寄り。構成の一次情報が少なく、本調査の中核からは外す |

---

## 3. 横断比較表

| 製品 | 構成パターン | 配布 | 価格 | 人気度の指標（2026-07-10 時点） |
|------|--------------|------|------|--------------------------------|
| Background Music | AudioServerPlugIn + App | GitHub / Homebrew | 無料 | ★19.1k / brew 年 2.1万 |
| Soundflower | kext（廃止） | GitHub | 無料 | ★9.1k（レガシー） |
| SoundflowerBed | GUI on Soundflower | GitHub | 無料 | ★0.45k |
| BlackHole | AudioServerPlugIn | 公式サイト / Homebrew | 無料（寄付） | ★19.3k / brew 年 ~9.5万 |
| Loopback | ARK | 自サイト | $99 | 非公開（商用デファクト級） |
| SoundSource | ARK | 自サイト | $49 | 非公開（定番） |
| Audio Hijack | ARK | 自サイト | $69 | 非公開 |
| SoundDial | CATap | **App Store** | $12.99 | 評価 0 件（新規） |
| FineTune | CATap | GitHub / Homebrew | 無料 | ★8.0k / brew 年 1.3万 |
| eqMac | AudioServerPlugIn + App | 自サイト / Homebrew | 無料+Pro | ★6.7k / brew 年 0.46万 |
| VB-Cable Mac | 仮想ドライバ | 自サイト | Donationware | 非公開 |
| GroundControl | 仮想ドライバ + App | 自サイト | 無料（上位有料） | 非公開 |
| SoundFlow | CATap | GitHub | 無料 | ★4 |

---

## 4. Anytime Scratch への示唆

配布計画ドキュメントの結論と整合する形で整理する。

1. **現状依存の Background Music は構成 2（AudioServerPlugIn）**であり、App Store では同梱・必須依存ともに不可。
2. **同系統で App Store に乗っている実例は CATap 系（SoundDial）**。価格は買い切り低価格帯。
3. **人気の中心は依然として構成 2 の無料ドライバ（BlackHole）と構成 3 の商用（Rogue Amoeba）**。ただし前者は Store 不可、後者は意図的に Store 外。
4. **CATap 系の急成長例は FineTune**（短期間で ★8k・Homebrew 年 1 万超）。「ドライバなし・権限ダイアログのみ」の UX が受け入れられている証拠。
5. **プレイスルー（元音ミュート）**は CATap の `muteBehavior = .mutedWhenTapped` が公式に対応。仮想デバイス奪取（BGM 方式）より Store 適合性が高い。

---

## 5. データ出典・調査上の注意

### 確定情報

- Background Music 構成: 公式 `DEVELOPING.md`
- BlackHole / Soundflower / FineTune / eqMac: 各 GitHub README・公式サイト
- Rogue Amoeba 価格・ARK セットアップ: 公式購入ページ・サポート KB
- SoundDial App Store 掲載・US 価格: iTunes Lookup API（id 6772792641）
- Homebrew analytics: formulae.brew.sh API（cask install 数）
- GitHub stars: GitHub API（調査日時点）

### 推測である旨を明示した箇所

- ARK の内部が Process Tap を利用しているか → **推測**（公式未公開）
- VB-Cable macOS が AudioServerPlugIn である詳細 → **推測**（「Audio Driver」表記からの推定）
- GroundControl のドライバ実装詳細 → **推測**
- Loopback / SoundSource / Audio Hijack の実ユーザー数・売上 → **非公開のため推測のみ**
- SoundDial の実ダウンロード数 → **評価件数 0 のため不明**。新規製品と**推測**
- Boom 3D 等の内部構成 → **本調査では深掘りせず参考扱い**

### ダウンロード数について

App Store の実ダウンロード数は公開されない。本調査では **GitHub stars**、**Homebrew Cask install analytics**、**App Store 評価件数**、**業界での言及頻度**を代理指標として用いた。Homebrew 数は「Homebrew 経由のインストール」のみで、公式サイト直ダウンロードは含まない。

---

## 6. 参考リンク

- [Capturing system audio with Core Audio taps — Apple](https://developer.apple.com/documentation/coreaudio/capturing-system-audio-with-core-audio-taps)
- [Background Music DEVELOPING.md](https://github.com/kyleneideck/BackgroundMusic/blob/master/DEVELOPING.md)
- [BlackHole](https://existential.audio/blackhole/)
- [Loopback ARK 詳細](https://rogueamoeba.com/support/knowledgebase/?product=Loopback&showArticle=Misc-ARK-Plugin-Audio-Capture-Details)
- [SoundDial（App Store）](https://apps.apple.com/us/app/sounddial/id6772792641)
- [FineTune](https://github.com/ronitsingh10/FineTune)
- [eqMac README](https://github.com/bitgapp/eqMac)
- 関連: 本リポジトリの App Store 配布計画（ブランチ `cursor/appstore-distribution-plan-ja-017b`）
