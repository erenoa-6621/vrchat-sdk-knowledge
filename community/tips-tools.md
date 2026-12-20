# 便利ツール・アセット情報

最終更新: 2026-12-20

VRChatアバター制作を効率化するコミュニティツールとその用途。

---

## 必須級ツール

### Modular Avatar
- **作者**: bd_
- **入手**: https://modular-avatar.nadena.dev/
- **用途**: アバターへのコンポーネント追加を非破壊的に行う
- **主要機能**:
  - MA Merge Armature: 衣装のボーンをアバターにマージ
  - MA Bone Proxy: ボーンの参照先を変更（v1.17.0 以降: **Match scale** オプション追加 — 参照先ボーンのスケールに自動的に合わせる）
  - MA Menu Installer: メニューを自動でRoot Menuに追加
  - MA Parameters: パラメータの自動登録
  - MA Blendshape Sync: ブレンドシェイプの同期
- **Write Defaults**: 自動的に整合性を取ってくれる
- **便利ショートカット**: Hierarchy上でアバターを右クリック → `Modular Avatar > Create Toggle` でオブジェクト切り替えトグルを素早く作成可能（出典: https://vrnavi.jp/modular-avatar-komono/）
- **MA Mesh Cutter で帽子着用時の髪貫通対策**（v1.12.0+）:
  1. **MeshDeleter with Texture**（Booth有料）を使って帽子から貫通している髪メッシュ部分をペイント → 「削除用テクスチャを書き出す」でマスク画像を保存
  2. 帽子オブジェクトに「**MA Mesh Cutter**」コンポーネントを追加
  3. 対象のレンダラーに髪メッシュを指定 → Vertex Filter「**By Mask**」でマスクテクスチャを割り当て
  - **メリット**: 帽子オブジェクトに付与するため、帽子のトグルOFF時は自動的に元の髪型が復元される
  - **注意**: MeshDeleter内で「塗りをひとつ戻す」を使用（Ctrl+Zは無効）。複数メッシュの場合は各マスクをペイントソフトで合成可能
  - 出典: https://zenn.dev/exxxna/articles/e3ce757509850f

### lilycalInventory
- **作者**: lilxyzw
- **入手**: https://github.com/lilxyzw/lilycalInventory
- **用途**: コンポーネントをGameObjectに追加するだけで衣装の着替え・トグルメニューを構築できるツール
- **主要コンポーネント一覧**:

| コンポーネント | 直接付与型 | 指定型 |
|-------------|----------|------|
| ON/OFF切り替え | `LI Prop` | `LI ItemToggler` |
| 択一選択（衣装切り替え） | `LI AutoDresser` | `LI CostumeChanger` |
| 数値スライダー操作 | `LI SmoothChanger` | — |
| メニューフォルダ階層化 | `LI MenuFolder` | `LI MenuFolder` |

- **Tips**: シェイプキーも同時操作可能。複数の衣装が入ったメニューは `LI MenuFolder` でフォルダ分類できる
- **LI AutoFixMeshSettings**（最適化コンポーネント）:
  - アバタールートに追加するだけでメッシュ設定を自動調整
  - 上級設定で「**update when offscreen**」をオフ（オフスクリーン時の描画負荷を削減）
  - **Anchor Override** を Hips（`Armature/Hips`）に一括設定
  - 「**Prefab [General] Optimize**」オプション: マテリアル最適化も実行
  - 「**Prefab [lilToon] Fix Lighting**」オプション: lilToon使用アバターのライティング修正
- **出典**: https://note.com/khlizard/n/n3882666ea5c9, https://note.com/_aono_/n/n5c879d9f43ea

### LAC: Avatar Compressor
- **入手**: VPM/VCC経由（"LAC Avatar Compressor"で検索）
- **用途**: アバターのテクスチャを非破壊的に圧縮するツール
- **使い方**:
  - プリセット「**Balanced**」でビルドするのが基本
  - ジャギが目立つ場合は「**Quality**」プリセットに変更するか、問題のあるテクスチャを「**Freeze**」（圧縮対象外）に設定
  - 推奨解像度: 細かい模様のあるテクスチャは 2K/1K、それ以外は 512 以下
- **lilycalInventory との併用**: LI AutoFixMeshSettings → Prefab [General] Optimize と組み合わせることでライティングも同時最適化
- **注意**: 顔テクスチャなど品質重視の部位は Freeze 設定で個別管理
- **出典**: https://note.com/_aono_/n/n5c879d9f43ea

### VRCFury
- **入手**: https://vrcfury.com/
- **用途**: 非破壊的なアバター設定追加
- **主要機能**:
  - 衣装統合
  - Toggle自動生成
  - SkinnedMeshのArmature Link
- **Modular Avatarとの使い分け**: VRCFuryは衣装販売者向け機能が充実

### AvatarOptimizer (AAO)
- **作者**: anatawa12
- **最新バージョン**: 1.9.14
- **入手**: https://vpm.anatawa12.com/avatar-optimizer/
- **用途**: 非破壊的なアバター最適化
- **主要機能**:
  - Trace and Optimize: 未使用コンポーネント・ボーンを自動削除
  - Merge Skinned Mesh: SkinnedMeshを自動統合（Matcap/Emissionアトラスも可能）
  - Freeze Blendshape: 使わないBlendShapeを焼き込んでポリゴン削減
  - Merge PhysBone: 同設定のPhysBoneコンポーネントを統合してコンポーネント数を削減
  - **AAO Max Texture Size**: アバターのテクスチャ最大解像度を一括設定。例: 4K→1024pxに設定するとテクスチャメモリが59.81MB→11.25MBに削減（出典: https://vr-lifemagazine.com/avatar-optimizer-how-to/）
- **パフォーマンス改善効果**: 適切に設定すればEXCELLENT以上も狙える
- **出典**: https://vpm.anatawa12.com/avatar-optimizer/en/

---

## 作業効率化ツール

### FaceEmo
- **用途**: アバターの表情設定を専用UIで直感的に管理できるツール
- **特徴**: 各ジェスチャーに対応した表情クリップをGUI操作で割り当て可能
- **Tips**:
  - デフォルト表情は Archive 内に保存しておくことを推奨
  - `Open` 設定が Neutral 扱いされる（VRChat仕様）
  - Make It MMD と併用する場合は Write Defaults を全て ON に設定が必要
- **出典**: https://note.com/khlizard/n/n3882666ea5c9

### Light Limit Changer For MA v2
- **用途**: VRChat内でアバターのライト感度上限・下限を変更できるメニューを追加するツール
- **特徴**: v2が現在推奨版（v1より機能充実）。Modular Avatar対応で非破壊追加可能
- **出典**: https://note.com/khlizard/n/n3882666ea5c9

### Continuous Avatar Uploader
- **用途**: 複数のアバターバリアントを一括でビルド・アップロードするツール
- **活用場面**: Prefab Variant で複数の衣装バリアントを管理している場合に、全バリアントを一括アップロードできる
- **出典**: https://note.com/khlizard/n/n3882666ea5c9

### EasyAvatarOptimizer
- **価格**: ¥500（BOOTH）
- **入手**: https://booth.pm/ja/items/8382092
- **用途**: VRChat アバターのパフォーマンスランク基準に合わせて自動分析・最適化ルートを提案・実行するツール
- **主な特徴**:
  - アバターのポリゴン数・PhysBone数・テクスチャメモリなどを自動スキャン
  - ターゲットパフォーマンスランク（Excellent / Good / Medium）を設定すると達成に必要な最適化手順を提案
  - 最適化処理を自動適用（AAOなどとの連携）
- **活用場面**: 購入アバターを改変後に希望ランクに到達させたいが、何から手を付けていいか分からない場合の出発点として有用
- **出典**: https://booth.pm/ja/items/8382092

### NDMF ExMenu Organizer
- **作者**: ゆいちゃまーと
- **入手**: https://booth.pm/ja/items/7841621
- **価格**: ¥500（機能差なし）
- **用途**: アバターのエクスプレッションメニューをドラッグ＆ドロップで直感的に整理する非破壊ツール
- **主要機能**:
  - ドラッグで項目を並べ替え・フォルダ化できる専用UI
  - 既存メニュー設定をワンボタンでインポート
  - 削除したアイテムに対応する**未使用パラメーターを自動削除**してアバターメモリを節約
  - 日本語・英語バイリンガル対応
- **必要環境**: VRChat SDK 3.0（Avatars）+ Modular Avatar（NDMFベース）
- **出典**: https://booth.pm/ja/items/7841621

### NDMF RemoveFX
- **作者**: ゆいちゃまーと
- **入手**: https://booth.pm/ja/items/7861390
- **価格**: ¥300
- **用途**: 不要な FX レイヤーをチェックボックスで選択して非破壊的に削除するツール
- **主要機能**:
  - インスペクターのチェックボックスで削除したいレイヤーを選択してアップロード
  - 削除したレイヤーでしか使われていない**パラメーターを自動削除**
  - NDMF ベースのため元アバターデータを改変しない
- **活用場面**: 購入アバターの不要なデフォルトギミック FX（例: 配布元衣装の揺れ制御レイヤー）を衣装改変後に安全に除去する
- **必要環境**: NDMF（Non-Destructive Modular Framework）
- **出典**: https://booth.pm/ja/items/7861390

### PhysBone Override
- **作者**: Alameda
- **入手**: https://booth.pm/ja/items/8330366
- **価格**: ¥300
- **用途**: 親オブジェクト配下のPhysBoneを一括検出し、設定を非破壊で変更するツール
- **主要機能**:
  - 変更項目: Gravity・Gravity Falloff・Radius・Collision・Add Colliders・Grabbing・Posing（チェックした項目のみ変更）
  - `Add Colliders` モード: 既存のColliderを消さず、指定Colliderだけを追加（重複防止）
  - **Depth 指定**: -1=全階層 / 0=ターゲットのみ / 1=直下の子まで / 2以上=指定階層まで
  - **フィルタ**: C#正規表現でボーン名・パスを絞り込み可能
  - 適用前に対象PhysBone一覧を確認できる
- **適用方法**:
  - **非破壊（NDMF）**: アバター右クリック → `PhysBone Override` から追加 → ビルド時に自動反映
  - **直接適用**: `Tools/PhysBone Override` ウィンドウから「適用」
- **付属プリセット（Prefab）**:
  - `Disable Posing`: すべての固定（Posing）を無効化
  - `Set Gravity of Hair`: 髪に重力を追加
  - `Set Ground Collider`: 地面のColliderを追加
  - `Set Breasts Raycast`: 胸にVRC Raycastを使った当たり判定を追加
- **活用場面**: 購入アバターの全PhysBoneに地面コライダーを一括追加したい場合、配布衣装のPhysBone掴み設定を一括変更したい場合などに特に有効
- **出典**: https://booth.pm/ja/items/8330366

### Gesture Manager
- Unity Editor上でジェスチャーをテスト再生できる
- PhysBoneの動作確認、表情の確認に便利

### VRChat SDK の Built-in Avatar Preview
- SDKビルドなしでPlayModeでアバターを確認
- PhysBone, Constraint の動作をEditor上で確認可能

### lilToon（シェーダー）
- VRChat最適化済みの高機能シェーダー
- マテリアルアトラス化機能内蔵
- MatCap, Emission, Dissolveなど多機能

### Poiyomi Toon（シェーダー）
- アニメーション連動機能が充実
- Locked / Unlocked モードに注意（Locked = 最適化済み）
- Animate With Properties でマテリアルのプロパティをアニメーション可能

---

## PhysBone設定補助ツール

### VRC Texture Optimizer
- **作者**: OXI Design
- **入手**: https://booth.pm/ja/items/6915386
- **用途**: VRChatアバターのテクスチャをバッチ一括最適化
- **主要機能**:
  - GPU ネイティブ圧縮（PC/Quest 両対応）
  - テクスチャ解像度・圧縮形式を一括最適化
- **効果**: テクスチャ容量・VRAM 使用量を大幅削減
- **価格**: 無料

出典: https://booth.pm/ja/items/6915386, https://vrnavi.jp/avatar-weight-saving1/

### PhysBone Tuner (コミュニティ製)
- PhysBoneの設定値をVisuallyプレビューしながら調整
- 具体的な数値の目安を提示してくれる

### Meshia Mesh Simplification
- **用途**: アバター全体のメッシュに対して一括ポリゴン削減
- **特徴**:
  - 目標パフォーマンスランクを指定すれば自動でポリゴン数を調整
  - AAOによる「削除」と違い「削減（間引き）」方式
  - lilNDMFMeshSimplifier の後継として現在主流
- **推奨箇所**: 単色パーツ・暗色パーツ・シンプルなメッシュ
- **避けるべき箇所**: 顔のまつ毛・髪の細部・指の関節など

出典: https://vrnavi.jp/avatar-weight-saving3/

### ActualPerformanceWindow（パフォーマンス確認ツール）
- **作者**: anatawa12
- **入手**: anatawa12のgistパック（VPM経由）
- **用途**: Unity Playモード内でアップロード後のパフォーマンス結果をリアルタイムプレビュー
- **効果**: AAOや各種最適化を適用した後の実際のランクをビルド前に確認できる

出典: https://vrnavi.jp/avatar-weight-saving3/

### KRT Material Tools
- **用途**: Unityのマテリアルを非破壊的に管理するツール
- **主要機能**:
  - **Quick Variant**: 選択したマテリアルを一括で Material Variant 化し、Prefab Variant にも自動で適用。元マテリアルを変更せず改変マテリアルを管理できる
- **活用シーン**: アバター衣装改変時に元アセットのマテリアルを汚さないよう、改変専用の Variant として分離する際に便利
- **出典**: https://zenn.dev/nekobox/articles/d0e92cb8a6f8ba

### ALCOM（VCC代替ランチャー）
- **用途**: VRChat Creator Companion (VCC) の代替アセット管理ツール
- **特徴**: 「かゆいところに手が届く」機能が充実しているとコミュニティで評価
- **主な利点**: パッケージ管理・バージョン管理をVCCより細かく制御可能
- 2026年時点でコミュニティの一部がVCCからALCOMへ移行中

出典: https://zenn.dev/exxxna/articles/a5cfff93823d8f

---

## Quest対応・アトラス化ツール

### TexTransTool（テクスチャアトラス化）
- **用途**: マテリアルのテクスチャを非破壊的にアトラス化（1枚のテクスチャに統合）するツール
- **主要機能**:
  - 複数マテリアルのテクスチャを自動で1枚にまとめ、Material Slots数を削減
  - NDMFパイプライン対応でModular Avatarと連携
  - Modular Avatar（v1.17.1+）ではTexTransToolの後に実行順が制御されている
- **v1.0.1以降の挙動変更（重要）**:
  - アトラス化とマテリアル統合が**分離**された仕様に変更
  - マテリアル統合時、「基準マテリアル」として指定したマテリアルの描画モード（Opaque/Cutout/Transparent）が統合後の全体に適用される
  - 透過設定のある部位（まつ毛・アイライン等）は基準マテリアルを Cutout または Transparent で設定する必要がある
- **活用場面**: Material Slotsを4個以下に削減してPC Excellentを目指す場合や、Quest対応時の素材統合
- 出典: https://vrc-db.com/optimize/, https://zenn.dev/augma/articles/5957851ecb4318

### XWear Packager（VRoid→VRChat変換）
- **用途**: VRoid Studio の XAvatar 形式アバターを VRChat 向け Unity プロジェクトにインポートするツール
- **特徴**:
  - VRM 形式経由ではなく XAvatar 形式を使う**公式推奨の変換フロー**
  - UniVRM（MToon10シェーダー必須）を導入した上で使用
  - VRoid Studio → 着せ替え機能 → XAvatarエクスポート → Unity で XWear Packager Window からインポート
- **注意**: インポート後、lilToon に切り替える際は描画モード（Opaque/Cutout/Transparent）を部位ごとに手動設定する必要がある
- **出典**: https://zenn.dev/augma/articles/5957851ecb4318

### かろやかテクスチャ
- **入手**: https://luminance1116.booth.pm/items/8480183
- **価格**: 無料
- **用途**: VRChatアバターのテクスチャを1クリックで約40%削減する軽量化ツール（2026年6月配布開始）
- **主要機能**:
  - ワンクリックで最適なテクスチャサイズに自動圧縮（容量を約40%カット）
  - 顔・瞳テクスチャは自動的に保護対象になり劣化しない
  - Quest/Android 対応
  - 原本復元機能付き（後から元に戻せる）
- **NDMF対応**: NDMFパイプラインに組み込まれており、Modular Avatar と連携可能
- **LAC との使い分け**: LAC: Avatar Compressor は複雑度解析による精細なプリセット制御が可能。「かろやかテクスチャ」は手軽さ重視のワンクリック型
- **出典**: https://luminance1116.booth.pm/items/8480183

### VRCQuestTools（Quest対応変換）
- **用途**: VRChatアバターをAndroid/Quest対応に非破壊的に変換するツール
- **主要機能**:
  - PCシェーダー（lilToon・Poiyomi等）をQuest互換のToon Litシェーダーに自動変換
  - 非破壊的に変換されるため、元のPCアバター設定に影響なし
  - Avatar Descriptorの設定をそのまま引き継ぎ
- **活用場面**: PC用に作ったアバターをQuestユーザーにも表示させたい場合
- 出典: https://vrc-db.com/optimize/

### QuestAssist 2.0（PC→Quest/Android自動変換）
- **作者**: NoLogic Lab
- **入手**: BOOTH（無料版0円 / 応援版¥500 / 製品版¥1,500）
- **リリース**: 2026年11月10日（2.0メジャーアップデート。購入済みユーザーは追加料金なしで2.0取得可能）
- **用途**: PC向けVRChatアバターをQuest/Android向けに自動変換するUnityエディタ拡張。**元のアバターは書き換えない**
- **主な特徴**:
  - 仕上がりのプリセットが**見た目優先・バランス・軽さ優先**の3段階
  - ポリゴン削減ロジックを2.0で刷新: 顔・手など視認性の高い部位を優先的に保持
  - テスト用アバター17体での計測で、元の見た目とのズレが平均約**半分**に改善
  - **揺れ物の同期**: PC版のPhysBone番号をQuest版でも保持するため、PC再アップロード不要でPC/Questユーザー間の動きが一致
  - 手・指・顔の陰影、前髪、服の重ね着の突き抜けを改善
- **前提**: Unity 2022.3、VRChat SDK Avatars 3.10以降、Windows。VRCQuestTools / Avatar Optimizer などとの併用が前提
- 出典: https://www.moguravr.com/?p=381011

---

## トラブルシューティング

### SDK「Missing Credentials」エラー

VRChat SDKのコントロールパネルで「Missing Credentials」が表示されアップロードできない場合の対処法。

**原因**: 2段階認証を設定している環境で、内部的に2段階認証が未実行の状態になっていることが多い。

**解決手順:**
1. Unity上の VRChat Control Panel → `Authentication` タブを開く
2. 「Logout」を選択して一度ログアウト
3. 再度アカウントにログイン（2段階認証コードを入力）

**上記で解決しない場合:**
- 各プロジェクトの `Logs` / `Library` フォルダを削除してUnityを再起動
- `User Settings` も削除する（環境に応じて）

出典: https://zenn.dev/yrd_gs/articles/b123e9fee91ff9

### Build & Test が通らない：Layers/Collision Matrix エラー

新規 Unity プロジェクトに VRChat SDK を追加した直後に発生するエラー。

**エラーメッセージ:**
> "You must address Layers and Collision Matrix issues before you can build."

**原因:** Project の Layer 設定と Collision Matrix が VRChat 向けに設定されていない状態。

**解決手順:**
1. VRChat SDK コントロールパネルで `Setup Layers for VRChat` ボタンをクリック
2. 確認ダイアログで「Do it!」を選択
3. 続いて `Collision Matrix` のセットアップボタンをクリック → 「Do it!」
4. 両方完了後、Build & Test を再実行

出典: https://zenn.dev/yazirushi/articles/f8f8c59c840826

### アバター改変後に素体が変形する

**症状:** 衣装を改変したアバターをアップロードすると、素体のシェイプキー（体型・胸など）が意図せず変形している。

**原因:** 元アバターの FX Layer に含まれていた「デフォルト衣装との干渉を防ぐためのシェイプキーアニメーション」が、衣装改変後も動き続けて素体を変形させている。

**解決策:**

1. **AAO Freeze BlendShape（推奨）**
   - Avatar Optimizer コンポーネントの「Freeze BlendShape」機能を素体のSkinnedMeshRendererに追加
   - 問題の原因となっているシェイプキーを選択して固定する
   - 着替えギミックがない場合は全シェイプキーを固定しても可

2. **AAO Trace And Optimize（自動対処）**
   - アバタールートに「Trace And Optimize」を追加するだけでOK
   - アニメーションが設定されていないシェイプキーを自動検出して固定するため、多くのケースで自動解決する

**注意:** 顔パーツのシェイプキーには適用しないこと（表情アニメーションが壊れる）。

出典: https://zenn.dev/narutoo/scraps/3beac50057c7ae

### AAO Merge Skinned Mesh：Root Bone 未指定による消失バグ

**症状:** `Merge Skinned Mesh` でビルド後（または Play Mode 後）にメッシュが消失する。

**原因:** `Root Bone` が未指定（None）のままだと AAO がメッシュを正しく処理できない。

**解決策:** Merge Skinned Mesh コンポーネントの `Root Bone` に `J_Bip_C_Hips`（または対応するヒップボーン）を手動で指定する。自動検出されないため設定漏れに注意。

出典: https://zenn.dev/augma/articles/5957851ecb4318

---

## アバター管理ワークフロー

### Prefab Variant を使った複数衣装管理

複数の衣装・バリアントを効率よく管理するための推奨ワークフロー（2026年コミュニティ知見）。

**階層構造例:**
```
大元のPrefab / FBX
└─ ①基本設定済み Prefab Variant
   └─ ②共通アクセサリ付き Prefab Variant
      ├─ 衣装1 Prefab Variant
      ├─ 衣装2 Prefab Variant
      └─ ③シリーズ差分 Prefab Variant
```

**実作業ステップ:**
1. アバター基本設定（PB・Contacts・FX等）を完了 → Prefab Variant 化
2. 全衣装共通のアクセサリ・ギミックを追加 → 再び Variant 化
3. 差分ごとに Variant を分岐させ着せ替えを管理
4. `Continuous Avatar Uploader` で全 Variant を一括ビルド・アップロード

**メリット:**
- 基本設定の変更が全 Variant に自動反映される
- 衣装ごとの差分のみを編集すればよく、更新コストが低い

出典: https://note.com/khlizard/n/n3882666ea5c9

---

## パフォーマンスランク Excellent 達成の数値基準

VRChatアバターでExcellentランクを達成するための目安値（2026年時点）:

| 項目 | Excellent上限 |
|------|-------------|
| Triangles（ポリゴン数） | 32,000以下 |
| Texture Memory | 40MB以下 |
| Skinned Meshes | 1個以下 |
| Material Slots | 4個以下 |

**実践的な最適化フロー:**
1. `AAO Trace And Optimize` をアバタールートに追加（自動最適化）
2. lilAvatarUtils で4Kテクスチャを2Kに一括変換
3. Skinned Mesh を `AAO Merge Skinned Mesh` で統合（1〜2個に）
4. Material Slots を マテリアルアトラス化（lilToon/Poiyomiの機能）で4個以下に
5. `ActualPerformanceWindow` でビルド前にランクをプレビュー確認

出典: https://qiita.com/Hellcat_152/items/ad1b1ceb2504bc39c0a4

### Editor Log でアップロードファイルの容量割合を確認する

最適化の優先順位を決める前に、まず何が容量を占めているかを確認する手法。

**手順:**
1. Unity で `Console` タブを開く
2. 右上の三点メニュー（「⋮」または「≡」）をクリック
3. 「**Open Editor Log**」を選択してログファイルを開く
4. ログ内で `prefab.unity3d` を検索する（Ctrl+F）
5. ヒットした箇所に各アセット（テクスチャ・メッシュ・アニメーション等）の容量割合が一覧表示される

**活用法:** 容量トップのアセットから優先的に最適化することで効率的に容量削減できる。例えば「テクスチャが80%」なら lilAvatarUtils やかろやかテクスチャによるテクスチャ圧縮を先に実施する。

出典: https://posfie.com/@ron2kt/p/xaGWbuO

---

### PC/Quest デュアル最適化戦略

PC用アバターをQuestユーザーにも表示させる「PC/Questデュアル対応」には2種類のアプローチがある。

**Plan A（日常使い・見た目重視）**
- lilAvatarUtils で4Kテクスチャを2K以下に変換
- AAO Trace And Optimize で未使用ボーン・コンポーネントを削除
- VRCQuestTools でシェーダーをQuest互換に変換
- 目標: PC Good〜Excellent + Android Medium〜Poor

**Plan B（イベント特化・極限軽量化）**
- ポリゴン数: **20,000以下**（Android Poor上限。PC Excellentの32,000より厳しい）
- TexTransTool でテクスチャアトラス化し Material Slots を4個以下に
- ボーン数: **75個以下**（PC Excellent + Android Excellent 共通要件。`performance/ranking-system.md` 参照）
- PhysBone Components: **4個以下**（PC Excellent要件）
- VRCQuestTools でシェーダーをQuest互換に変換
- 目標: PC Excellent + Android Poor 同時達成

> **Android/Questのポリゴン制約はPCより大幅に厳しい**: Android Excellent=7,500 / Good=10,000 / Medium=15,000 / **Poor=20,000** トライアングルの制限がある。PC Excellent(32,000)に対してAndroid Poorが20,000と制約が強い。

出典: https://vrc-db.com/optimize/

---

## グループインスタンスのアバターパフォーマンス制限（2026.1.3）

VRChat バージョン **2026.1.3**（2026年4月9日リリース）で、グループインスタンス作成時にアバターの描画負荷の上限を設定できる「**アバター・パフォーマンス制限付きグループインスタンス**」機能が追加された。

### 機能概要

| 設定値 | 説明 |
|--------|------|
| **None（デフォルト）** | 制限なし。既存の動作と同じ |
| **Good** | Goodランク以上のアバターのみ通常表示 |
| **Medium** | Mediumランク以上のアバターのみ通常表示 |
| **Poor** | Poorランク以上のアバターのみ通常表示 |

- 上限を超えるアバターは **Impostor またはフォールバックアバター** として表示される
- グループロールで「制限バイパス権限」を付与できる（パフォーマー等の特例向け）
- デフォルトが None のため、設定を変更しない既存インスタンスには影響なし

**アバタークリエイターへの影響**: イベント主催者がGoodランク制限を設定するケースが増える可能性があり、配布アバターのパフォーマンス最適化の重要性が高まっている。PC Goodランク（Triangles 70,000以下 / PhysBone 8個以下 / Texture Memory 75MB以下）を意識した設計が推奨される。

出典: https://www.moguravr.com/vrchat-update-2026-1-3/

---

## VRChatクライアント新機能 (2026.2.1): アバターアクセサリー

VRChat バージョン **2026.2.1** で「**Avatar Accessories（アバターアクセサリー）**」機能が追加された。

### 機能概要

- **Unityを使わずに**、VRChatのクライアント上から直接アバターに装飾品を取り付けられる
- 対応アイテム: 帽子・サングラス・ハロー・しっぽなど
- Itemsとは異なり、ワールドを移動してもアクセサリーは消えずアバターに反映され続ける
- 現時点の制限: VRChatショップで販売されているアイテムのみ対応

### アバタークリエイターへの影響

- ショップ向けのアイテム制作に新しい市場が生まれる可能性がある
- Unityプロジェクトを持たないユーザーでもカスタマイズが可能になる点で、アバター入門者層の拡大が期待される

出典: https://www.moguravr.com/?p=312282

---

## Unity 6 Open Beta（2026年6月25日発表）

VRChatは2026年6月25日に、**Unity 6 対応のオープンベータ**を開始したことを発表した。

### クリエイター向け重要警告

> **⚠ 注意: Unity 2022.3.22f1 より新しいバージョンでは絶対にコンテンツをアップロードしないこと**
> サーバー側でも 2022.3.22f1 より新しいバージョンからのアップロードは拒否される。

### ベータの詳細

| 項目 | 内容 |
|-----|-----|
| テスト用ブランチ | `unity-6` |
| 使用Unityバージョン | `6000.0.60f1` |
| 本番アップロード用 | **2022.3.22f1（変更なし）** |
| レンダリングパイプライン | 変更なし（URP移行はまだ未定） |
| 既存コンテンツ互換性 | 保たれる |

### SDK予定改善点（近日対応予定）

- PhysBones・Contacts が Play Mode 中のプロジェクトリロード後も動作継続
- SDKコンポーネントが「**VRChat**」カテゴリ下にまとめられる（Add Componentでの発見性向上）
- ルートにないアバターのマルチプラットフォームビルドが完了しない問題の修正

出典: https://ask.vrchat.com/t/developer-update-25-june-2026/48618

---

## Blenderを使ったポリゴン削減（直接編集）

Unity側ツール（Meshia等）で削減しきれない場合、Blenderで直接FBXを編集する方法。VRoid製アバターなど7万超のポリゴンを4万前後に削減する事例が多い。

### 目標数値の目安

- **4万前後**が一つの指標（PC Goodランク上限は7万だが、衣装追加後の余裕を見て）
- 7万ポリゴンのアバターを58%削減（→4.19万）した実例あり
- 素体が全体の50〜60%を占めるケースが多いため、まず素体を狙う

### Blender削減の基本手順

1. FBXをBlenderに読み込む
2. 編集前にメッシュを複製してバックアップを保存
3. Edit ModeでCtrl+Shift+Mのミラー選択を活用して左右対称に削減
4. 「融解」（辺・頂点の統合）で間引き

### 重要な注意点（失敗防止）

| 注意事項 | 理由 |
|---------|------|
| **シーム（UV境界）を削らない** | シームが消えるとUVアンラップの境界が穴になる |
| **BlendShape周辺は変形ONで確認** | 表情・体型シェイプキーON状態で確認しないとビルド後に崩壊 |
| **関節部分（肘・膝・指）は保護** | アニメーション時に破綻するため間引き禁止 |
| 口・体の内部など隠れた箇所を優先削減 | 見た目への影響が最小 |

### 内部作業を見やすくするテクニック

顔内部（口の中など）の編集時は、テクスチャの該当部分を一時的に透明化すると視認性が上がる。

### 削減後の確認

- 首回りの隙間: 頭と体の接合部に隙間が生じた場合、拡大・位置調整で修正
- 全BlendShapeを順番にONにして崩壊がないか確認

出典: https://zenn.dev/hatolife/articles/2a2661f9f4a716

---

## VRChatのSDK更新チェック先

| リソース | URL | 内容 |
|---------|-----|------|
| 公式Changelog | https://creators.vrchat.com/releases/ | SDK更新履歴 |
| VRChat Blog | https://hello.vrchat.com/blog | 主要機能発表 |
| @VRChat_Dev (X) | https://x.com/vrchat_dev | 開発者公式アカウント |
| VRChat Discord | https://discord.gg/vrchat | Creator Channelが有用 |
| VRChat Canny | https://feedback.vrchat.com/ | バグ報告・機能要望 |

---

## バージョン・互換性情報

| 項目 | 現在の状況（2026-12-13時点） |
|------|---------------------------|
| 推奨Unity | 2022.3.x LTS |
| SDKバージョン（安定） | **3.10.7（2026-12-04リリース）** |
| Modular Avatarバージョン（安定） | **1.19.5（2026-12-10リリース）** |
| AvatarOptimizer (AAO) | 1.9.14 |
| SDK | VRChat Avatars 3.0 (VRCSDK3) |
| 旧SDK (VRCSDK2) | 廃止済み・アップロード不可 |
| Dynamic Bone | 非推奨。PhysBoneに移行推奨 |
| 新コンポーネント(SDK 3.10.3) | VRCRaycast（ワールド向け） |
| 新機能(SDK 3.10.4) | VRCTween（Udon向けトゥイーン）/ ボックス形状Contacts / グローバルPhysBoneコライダー（最大4個） |
| 新機能(SDK 3.10.5) | **AudioLink対応**（Toon Standardシェーダー向け）/ Udonからのリアルタイム反射プローブ・シャドウマスクモードアクセス / 大規模バグ修正・ワークフロー改善 |
| MA新コンポーネント(v1.13〜v1.15) | MA Rename VRChat Collision Tags / MA Move Independently / MA Global Collider / MA Platform Filter |
| MA新コンポーネント(v1.17.0) | MA Floor Adjuster（靴の床高さ自動調整） / VRCRaycastサポート / BlendShapeピッカーにマルチセレクト追加 |
| MA新コンポーネント(v1.18.0) | **MA Outfit Root**（衣装ルートマーク）/ **MA Move To**（ビルド時オブジェクト移動） |
| MA新機能(v1.18.0) | BlendShape Syncカーブリマッピング正式対応 / 頂点フィルター強化（UVタイル選択・代替UVチャンネル） |
| MA v1.18.1修正 | Reaction Debugger NullReferenceException解決 / Scale Adjusterプレビューのパフォーマンス向上 |
| MA v1.18.2修正（2026-08-18） | VRCSDK 3.7.0でのコンパイルエラーを修正 |
| MA v1.18.3修正（2026-08-21） | **異なるスケールの本体と衣装にMesh Cutter/Shape Changerを適用した際のメッシュ歪みを修正** / BlendShape Syncアニメーション互換性改善 / プレイモード時のメッシュ適用バグ修正 |
| MA v1.18.4（2026-08-29） | **Unity 6.1〜6.7への実験的サポート追加** / Unity 6.2+のMeshLOD処理修正 / MA Blendshape Sync・Mesh Cutter・Material Setter・Shape Changerのバグ修正 / Sync Parameter Sequence設定参照問題修正 |
| MA v1.18.5修正（2026-08-30） | Floor Adjusterが破損した人型ボーン参照を含むアバターで機能しなくなる問題を修正 |
| MA v1.18.6修正（2026-08-30） | リアクティブコンポーネントプレビューがオブジェクトのアクティブ状態に対応していない問題を修正 |
| MA v1.18.7修正（2026-09-01） | **Mesh Cutterプレビューの表示不正を修正** / NaNimationの頂点重複処理を最適化 / リアクティブコンポーネントの非アニメーション状態の問題を解決 |
| 新機能(SDK 3.10.6) | **ネイティブフェイストラッキング**（Unified Expressions/VRCFT互換）/ **Material Contacts**（Contactsからマテリアルプロパティへ直接書き込み）/ Advanced Parameters全ReceiverType対応 / 式パラメータのLerp Duration・Bit Width・Representation対応 / Constraints Smoothing Factor追加 / VRCRaycast v1.1（Playerレイヤーヒット対応） |
| MA v1.19.0（2026-11-18） | **MA Reactive Move**（条件連動でオブジェクトのワールド位置・回転・スケールを別オブジェクトに合わせる）/ MA Parameters が ExpressionsParameter Advanced optionに対応 / MA Parameters プレフィックス機構が Contact Receiver 高度パラメータに対応 / Reactive Components を blend tree 方式に再設計（Animator性能向上）/ 無効化されたMA Menu Installerがメニューをインストールしてしまうバグ修正 / **互換性注意**: VRCFury 1.1373 より古いバージョンと共存不可（先にVRCFuryを更新すること） |
| MA v1.19.1修正（2026-11-25） | **Reactive Componentアニメーターの深刻なパフォーマンス低下を修正**（#2229）/ MA Move Independently・MA Scale Adjusterプレビューの ArgumentException（負の長さ）による更新停止を修正（#2131）/ Reactive Componentの構造をダンプするデバッグ機能を追加（#2227） |
| MA v1.19.2（2026-11-29） | **Reactive Componentsを独立レイヤー方式に戻す**（#2236、v1.19.0のblend tree方式を撤回）/ **MA Reactive Move** が SDK 3.10.6+ でVRChat ネイティブ constraint smoothing を使用するよう変更（#2240）/ 全Reactive Componentアクションが静的状態の場合のパラメータエラーを修正（#2238） |
| MA v1.19.3（2026-12-02） | ReactiveComponentのエフェクトが、制御するObject Toggle全てがOFFになった後も適用され続けるバグを修正（#2242） |
| 新機能(SDK 3.10.7) | **AI利用の開示**（AI Usage Disclosure）機能追加: ワールドアップロード時にAI使用状況の選択が必須（AI Assets / AI Code / Other AI / No AI）。AI Usage Details欄（任意、最大512文字）も追加 |
| MA v1.19.4（2026-12-08） | Auto Valueを使用しているコントロールがない場合、手動値を設定するMA Menu ItemがMA Parametersのデフォルト値を変更してしまうバグを修正（#2257） |
| MA v1.19.5（2026-12-10） | **MA Menu Itemの挙動を一部1.19.x以前に戻す**: ブール型パラメータにバインドされたMenu ItemはIs Defaultを無視して値1を設定しMA Parametersのデフォルト値を使用（1.18.x相当）。フロート型は1.19.x以降の挙動（Is Default考慮）を維持 |
| MA v1.20.0（2026-12-17） | **MA Native Facial Tracking** 追加（VRChatネイティブフェイストラッキング設定）/ VRCSDK 3.11.0-beta.1以降では MA Menu Item が必要最小ビット数を使用 / VRCSDK 3.11.0以降では Sync Parameter Sequence 機能を削除（VRChat側が名前でパラメータ同期するため、#2260）/ VRC Raycast ルート欠落・Mesh Cutter・Blendshape Syncプレビュー等の修正 |
| MA v1.20.1（2026-12-17） | MA Blendshape Sync / MA Scale Adjuster の有効なバインディング・SkinnedMeshが無いアバターでシーンビュープレビューが失敗する問題を修正（#2273） |

出典（SDK 3.10.6〜3.10.7情報）: https://creators.vrchat.com/releases/  
出典（MA 1.19.1〜1.20.1情報）: https://modular-avatar.nadena.dev/docs/changelog
出典（MA 1.20.x）: https://github.com/bdunderscore/modular-avatar/releases
