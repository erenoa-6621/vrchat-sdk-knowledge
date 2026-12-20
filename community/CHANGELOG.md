# ナレッジベース更新履歴

VRChat SDK & Modular Avatar ナレッジベースの週次更新記録。

---

## 2026-12-20

### VRChat SDK（公式ドキュメント確認）

- SDK最新は 3.10.7（2026-12-04）のまま。新バージョンなし
- Animator Parameters / Contacts / PhysBones ページ: 既存記載と差異なし

### Modular Avatar

- **v1.20.0（2026-12-17）**: `MA Native Facial Tracking` 追加 / VRCSDK 3.11.0-beta.1+ で MA Menu Item が最小ビット数を使用 / VRCSDK 3.11.0+ で Sync Parameter Sequence 機能を削除（#2260）/ 各種修正
- **v1.20.1（2026-12-17）**: Blendshape Sync / Scale Adjuster のシーンビュープレビュー失敗を修正（#2273）
- 出典: https://github.com/bdunderscore/modular-avatar/releases
- `community/tips-tools.md` のバージョン表に追記

---

## 2026-12-13

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.7（安定版）リリース**: 2026-12-04（前回確認の 3.10.6 からアップデート）

  #### 新機能: AI利用の開示（AI Usage Disclosure）
  - ワールドアップロード時にAI使用状況の選択が必須に
  - SDK Control Panel のワールド説明欄下に「AI Usage」セクションが追加
  - **選択肢**: AI Assets（テクスチャ・モデル・音声等にAI使用）/ AI Code（スクリプト・シェーダーにAI使用）/ Other AI（翻訳・テキスト・テスト等）/ No AI（生成AI不使用）
  - **AI Usage Details**（任意・最大512文字）: AI使用方法の詳細説明欄
  - 既存ワールドは選択後「Save Changes」が必要。新ビルドアップロードではタグは変わらない
  - スクリプトアップロード（`IVRCSdkWorldBuilderApi`）: 未選択でも動作するが警告ログが出力される（将来はエラーになる予定）
  - **注意**: 引き続き Unity 2022.3 を使用。Unity 6 へのアップグレード禁止
  - 出典: https://creators.vrchat.com/releases/release-3-10-7

- PhysBoneページ: 新規変更なし
- Contacts（最終更新 2026-10-24）: 新規変更なし
- Constraints（最終更新 2026-09-28）: 変更なし
- Playable Layers（最終更新 2026-10-07）: 変更なし
- Animator Parameters（最終更新 2026-11-05）: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメントの確認）

- **v1.19.4（安定版）リリース**: 2026-12-08（前回確認の v1.19.3 からパッチアップデート）

  #### 修正
  - **Auto Valueを使用しているコントロールが一つもない場合に、手動値を設定するMA Menu ItemがMA Parametersのデフォルト値を変更してしまうバグを修正**（#2257）

- **v1.19.5（安定版）リリース**: 2026-12-10

  #### 変更
  - **MA Menu Itemの挙動を一部1.19.x以前に戻す**: ブール型パラメータ（MA Parameters または Expression Parameters で定義済み）にバインドされたメニュー項目は、Is Defaultを無視して値1を設定し、MA Parametersのデフォルト値を使用（1.18.x相当の挙動に戻す）。フロート型パラメータにバインドされたMenu Itemは、1.19.x以降の挙動（Is Default考慮）を維持

  - 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `community/tips-tools.md`: バージョンテーブルをSDK 3.10.7・MA 1.19.5に更新、SDK 3.10.7 AI利用開示行・MA v1.19.4・MA v1.19.5リリース行を追加、最終更新日を2026-12-13に更新
- `community/CHANGELOG.md`: 2026-12-13 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.7（安定版）: アバター向け仕様変更なし（ワールドアップロード向けAI開示機能のみ）
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（Advanced Parameters・Material Contacts含む）: 変更なし
- Constraints仕様（Smoothing Factor含む）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（UserEyeTracking・UserFaceTracking含む）: 変更なし

---

## 2026-12-06

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.6（安定版）**: 前回から変更なし（2026-10-30リリース済み）
- PhysBoneページ: 新規変更なし
- Contacts（最終更新 2026-10-24）: 新規変更なし
- Constraints（最終更新 2026-09-28）: 変更なし
- Playable Layers（最終更新 2026-10-07）: 変更なし
- Animator Parameters（最終更新 2026-11-05）: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.19.2（安定版）リリース**: 2026-11-29（前回確認の v1.19.1 からパッチアップデート）

  #### 変更
  - **Reactive Componentsを独立レイヤー方式に戻す**（#2236）: v1.19.0 で導入されたblend tree方式を撤回。独立レイヤー方式に再度変更
  - **MA Reactive Move** が SDK 3.10.6+ でVRChatネイティブのconstraint smoothingを使用するよう変更（#2240）: よりネイティブな動作に

  #### 修正
  - 全Reactive Componentアクションが静的状態の場合に発生するパラメータエラーを修正（#2238）

- **v1.19.3（安定版）リリース**: 2026-12-02

  #### 修正
  - **ReactiveComponentのエフェクトが制御するObject Toggle全てがOFFになった後も適用され続けるバグを修正**（#2242）

  - 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `community/tips-tools.md`: バージョンテーブルをMA 1.19.3に更新、MA v1.19.2・v1.19.3リリース行を追加、最終更新日を2026-12-06に更新
- `modular-avatar/overview.md`: 最終更新日を2026-12-06に更新
- `community/CHANGELOG.md`: 2026-12-06 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.6（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（Advanced Parameters・Material Contacts含む）: 変更なし
- Constraints仕様（Smoothing Factor含む）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（UserEyeTracking・UserFaceTracking含む）: 変更なし

---

## 2026-11-29

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.6（安定版）**: 前回から変更なし（2026-10-30リリース済み）
- PhysBoneページ: 新規変更なし
- Contacts: 新規変更なし
- Constraints: 変更なし
- Playable Layers: 変更なし
- Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.19.1（安定版）リリース**: 2026-11-25（前回確認の v1.19.0 からパッチアップデート）

  #### 追加
  - **Reactive Componentデバッグダンプ機能追加**: RC の構造をダンプするデバッグ機能（#2227）

  #### 修正
  - **Reactive Componentアニメーターの深刻なパフォーマンス低下を修正**（#2229）: v1.19.0 の blend tree 方式再設計に起因する重大なパフォーマンス問題を解決
  - **MA Move Independently・MA Scale Adjuster プレビューの ArgumentException 修正**（#2131）: 「負の長さ」エラーによりプレビューが更新されなくなる問題を修正

  - 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `community/tips-tools.md`: バージョンテーブルをMA 1.19.1に更新、MA v1.19.1修正行を追加、最終更新日を2026-11-29に更新
- `modular-avatar/overview.md`: 最終更新日を2026-11-29に更新
- `community/CHANGELOG.md`: 2026-11-29 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.6（安定版）: 変更なし
- PhysBone仕様: 変更なし
- Contacts仕様: 変更なし
- Constraints仕様（Smoothing Factor含む）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（UserEyeTracking・UserFaceTracking含む）: 変更なし

---

## 2026-11-22

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.6（安定版）**: 前回から変更なし（2026-10-30リリース済み）
- PhysBoneページ（最終更新 2026-10-30）: 新規変更なし
- Contacts（最終更新 2026-10-24）: 新規変更なし
- Constraints（最終更新 2026-09-28）: 変更なし
- Playable Layers: 変更なし
- Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.19.0（安定版）リリース**: 2026-11-18（前回 v1.18.7 からメジャーアップデート）

  #### 新コンポーネント
  - **MA Reactive Move**: 条件に応じて、あるオブジェクトのワールド位置・回転・スケールを別のオブジェクトに合わせるコンポーネント

  #### 新機能・強化
  - **MA Parameters** が ExpressionsParameter の「Advanced option」に対応
  - **MA Parameters** プレフィックス機構が Contact Receiver の高度なパラメータに対応
  - **MA Rename Collision Tags** が collision tag 用のAnimatorパラメータを自動リネームに対応
  - **MA Menu Item** がExpression パラメータのデフォルト値を上書きする場合に警告を表示

  #### 修正
  - 無効化された MA Menu Installer がメニューをインストールしてしまう問題
  - 同じパラメータの暗黙的な宣言が先に検出されると明示的なデフォルト値が失われる問題
  - Reactive Component のプレビューがデフォルト値や階層固有のパラメータ名を無視する問題
  - `MA Global Collider` が指のボーンを流用する前に VRChat PhysBone のグローバル衝突コライダーを優先利用するように
  - 条件で駆動される `Mesh Cutter` と `Shape Changer`（削除モード）が VRChat 上で効果を持たない問題
  - `MA Scale Adjuster` Inspector で値を貼り付けた際に子オブジェクトの位置が更新されない問題
  - `Vertex Filter - By Mask` が3次元以上のUVチャンネルで動作しない問題

  #### 重要な変更点（互換性）
  - **Reactive Components を blend tree 方式に再設計**: Animatorの性能が向上。同じトリガーに対して異なるRCが異なるタイミングで反応する問題も修正。ただし反応タイミングが若干変わる可能性あり
  - **VRCFury互換性注意**: VRCFury 1.1373 より古いバージョンとは共存できない。**MAを更新する前にVRCFuryを更新すること**

  - 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `community/tips-tools.md`: バージョンテーブルをSDK 3.10.6・MA 1.19.0に更新、SDK 3.10.6新機能行・MA v1.19.0行を追加、最終更新日を2026-11-22に更新
- `modular-avatar/overview.md`: MA Reactive Moveをリアクティブ系コンポーネント一覧に追加、最終更新日を2026-11-22に更新
- `community/CHANGELOG.md`: 2026-11-22 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.6（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（Advanced Parameters・Material Contacts含む）: 変更なし
- Constraints仕様（Smoothing Factor含む）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（UserEyeTracking・UserFaceTracking含む）: 変更なし

---

## 2026-11-15

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.6（安定版）**: 前回から変更なし（2026-10-30リリース済み）
- PhysBoneページ（最終更新 2026-10-30）: 新規変更なし
- Contacts（最終更新 2026-10-24）: 新規変更なし
- Constraints（最終更新 2026-09-28）: 変更なし
- Playable Layers（最終更新 2026-10-07）: 変更なし
- Animator Parameters（最終更新 2026-10-28）: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **QuestAssist 2.0**（`community/tips-tools.md` Quest対応ツールセクションに新エントリ追加）
  - NoLogic Lab 製。PC向けアバターをQuest/Android向けに自動変換するUnityエディタ拡張（2026-11-10 リリース）
  - 2.0でポリゴン削減ロジックを刷新。顔・手など視認性優先で保持、テスト17体で見た目のズレが平均約半分に改善
  - 仕上がりプリセット3段階（見た目優先・バランス・軽さ優先）、揺れ物のPC/Quest同期保持
  - 無料版0円 / 応援版¥500 / 製品版¥1,500
  - 出典: https://www.moguravr.com/?p=381011

### 更新ファイル一覧

- `community/tips-tools.md`: QuestAssist 2.0エントリをQuest対応ツールセクションに追加、最終更新日を2026-11-15に更新
- `community/CHANGELOG.md`: 2026-11-15 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.6（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状・Material Contacts含む）: 変更なし
- Constraints仕様（Smoothing Factor含む）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（UserEyeTracking・UserFaceTracking含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-11-08

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.6（安定版）**: 前回から変更なし（2026-10-30リリース済み）
- 出典: https://creators.vrchat.com/releases/

#### Animator Parameters（ドキュメント更新: Oct 28, 2026）

公式 Animator Parameters ページ（最終更新 2026-10-28）に以下のパラメータが掲載されていたが当ナレッジベース未記載だったため追加:

- **UserEyeTracking**（Bool）: 視線トラッキングデータが利用可能ならtrue。Expression Parameters不要、同期ビット予算を消費しない
- **UserFaceTracking**（Bool）: 顔トラッキングが許可されソースが有効ならtrue。SDK 3.10.6で導入されたネイティブフェイストラッキング機能と連動
- **AvatarVersion**（Int）: SDK3以降で作られたアバターなら3、それ以外は0
- **InStation**（Bool）: ステーション（Station）内にいるか（既存の `Seated` とは異なる）

#### PhysBone Collider（ドキュメント更新）

- **Global Collision** の型がBoolからEnumに変更: True（全体でグローバル衝突）/ False（グローバル衝突なし）/ **Other**（アバター・ワールド・アイテムを個別指定）
- **Allow Collision: Other** の説明を更新: 「Self/Others個別ON/OFF」→「アバター・ワールド・アイテムの組み合わせを個別指定」
- 出典: https://creators.vrchat.com/avatars/avatar-dynamics/physbones/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `animations/animator-parameters.md`: UserEyeTracking・UserFaceTracking・AvatarVersion・InStatioを追記、最終更新日を2026-11-08に更新
- `components/physbones.md`: Global CollisionのEnum化と Allow Collision Other の詳細説明を更新、最終更新日を2026-11-08に更新
- `community/CHANGELOG.md`: 2026-11-08 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.6（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1）: コライダーEnum型記載を更新
- Contacts仕様（ボックス形状・Advanced Parameters含む）: 変更なし
- Constraints仕様（Smoothing Factor含む）: 変更なし
- Playable Layers仕様: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-11-01

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.6（安定版）リリース**: 2026-10-30（前回 3.10.5 から大型アップデート）

  #### ネイティブフェイストラッキング（新機能）
  - Avatar Descriptorに新しい「Face Tracking」セクションが追加
  - Unified Expressions標準（VRCFT互換）のトラッキングキーに対応
  - 複数メッシュにまたがるBlendshapeとVisemeをドライブ可能
  - **Viseme Dampen**: トラッキングによる口の動きと音声駆動の動きをバランス調整
  - **Parameter Behaviors**: トラッキング入力の組み合わせ、Blendshapeのドライブ・制限、Animatorへの値転送
  - ネットワーク同期フェイストラッキングは同期パラメータバジェットを消費しない
  - デスクトップPC・AndroidでのSelfie Expression対応、OSC `/tracking/face/v1` 経由トラッキング対応
  - 新パフォーマンスランク指標: Face Tracking Operations・Forwarded Parameters

  #### Contacts（SDK 3.10.6）
  - **Advanced Parameters**（旧称: Advanced Proximity Parameters）に改名。**全Receiver Type**で使用可能に
  - 新Advanced Parameter: `Sender Lossy Scale`（Senderのワールドスケール）・`Point Separation`（最近接内部点間距離）
  - **Material Contacts（新機能）**: 最近接8つのSenderのワールド空間トランスフォームを最大4つのMesh Rendererのマテリアルプロパティに書き込み。`VRCContacts.cginc` ヘルパー提供
  - AdvancedParamsはマルチセレクト方式で必要なパラメータのみ生成可能
  - Receiverでマテリアル書き込みとAnimatorアクセスに別パラメータ名を使用可能

  #### Constraints（SDK 3.10.6）
  - **Smoothing Factor（新オプション）**: 0以上の値を設定すると制約が徐々にターゲットへ近づく（スムーズ追従）

  #### アニメーター・エクスプレッションパラメータ（SDK 3.10.6）
  - **Lerp Duration**: 値が線形補間でターゲット値に近づく
  - **Bit Width**: 8bit未満のビット幅指定が可能（同期パラメータ節約）
  - **Representation**: Float = Unsigned（0〜1）または通常（-1〜1）、Int = Signed（-128〜127）または通常（0〜255）
  - **Bool Value設定復活**（3.10.2で削除されていたが復活、SDK警告あり）
  - カスタム表現上限引き上げ: アバター全体命令数 512→2048、Per-behaviour 64→256命令・512→1024文字

  #### PhysBones（SDK 3.10.6）
  - 非均一スケール（X/Y/Zが異なる）のTransformでの安定性を改善（完全サポートではない）

  #### VRCRaycast Version 1.1
  - Rayが`Player`レイヤー上の他ユーザーにヒット可能に
  - Result Transformが不要に（Avatarパラメータへ直接書き込み可能）

  - 出典: https://creators.vrchat.com/releases/release-3-10-6

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `components/contacts.md`: Advanced Parameters改名・Material Contacts新機能を追記、最終更新日を2026-11-01に更新
- `components/constraints.md`: Smoothing Factorオプションを追記、最終更新日を2026-11-01に追加
- `animations/animator-parameters.md`: Lerp Duration・Bit Width・Representation・Bool Value復活を追記、最終更新日を2026-11-01に更新
- `components/physbones.md`: 非均一スケール改善メモを追記、最終更新日を2026-11-01に更新
- `community/CHANGELOG.md`: 2026-11-01 エントリを追加

### 確認済み・変更なし

- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし
- Playable Layers仕様: 変更なし

---

## 2026-10-25

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）**: 前回から変更なし（2026-09-04リリース済み）
- **PhysBoneページが2026-10-20に更新**（前回記録の2026-08-27から更新）
  - VRCPhysBoneRoot（ワールド専用コンポーネント）の説明が追記された模様
  - VRCPhysBoneRoot: ワールド内のPhysBoneを動作する「ルート」と「タイミングモード（Automatic・Fixed Time・Real Time）」を設定するコンポーネント（アバターには非適用）
  - グローバルコライダーのフィルタ詳細（同アバター内・他アバター・ワールドなど対象を絞り込むオプション）が明文化された
  - アバター向けの主要仕様変更は確認できず
  - 出典: https://creators.vrchat.com/avatars/avatar-dynamics/physbones/
- Contacts（ボックス形状含む）: 変更なし（最終更新 2026-06-17）
- Constraints（6種類）: 変更なし
- Playable Layers: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし（最終更新 2025-12-12）
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規の有用なTipsは確認できず（検索結果は既存エントリと重複のみ）

### 更新ファイル一覧

- `community/CHANGELOG.md`: 2026-10-25 エントリを追加

### 確認済み・変更なし

- VRChat SDK 3.10.5（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: アバター向け仕様変更なし（ページ更新日のみ変化: 2026-10-20）
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-10-18

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）**: 前回から変更なし（2026-09-04リリース済み）
- PhysBone仕様（グローバルコライダー含む）: 変更なし
- Contacts（ボックス形状含む）: 変更なし
- Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **PhysBone Override**（`community/tips-tools.md` 作業効率化ツールセクションに新エントリ追加）
  - ¥300。親オブジェクト配下のPhysBoneを一括検出してGravity・Radius・Collider追加・Grabbing等の設定を非破壊で変更するツール
  - NDMFパイプライン対応（アバター右クリックメニューから非破壊追加可能）
  - Depth指定とC#正規表現フィルタで対象ボーンを絞り込み可能
  - 地面コライダー一括追加・全PhysBone掴み設定一括変更などに特に有効
  - 出典: https://booth.pm/ja/items/8330366

- **PhysBoneパラメータでアニメーションを連動させる**（`community/tips-physbone.md` に新セクション追加）
  - PhysBoneの `Parameter` フィールドに名前を入力すると `_Stretch`・`_Angle`・`_IsGrabbed` 等のパラメータが自動生成される
  - AnimatorのMotionTimeに `_Stretch` を設定することで「揺れ幅に連動したアニメーション」が実現可能
  - 活用例: 揺れに合わせてエフェクト発火・引っ張り量でBlendShape変化・IsGrabbedでパーティクル
  - 出典: https://scrapbox.io/defaultcf/PhysBone%E3%81%AE%E5%8B%95%E3%81%8D%E3%81%A7%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99

### 更新ファイル一覧

- `community/tips-tools.md`: PhysBone Overrideエントリを作業効率化ツールセクションに新規追加、最終更新日を2026-10-18に更新
- `community/tips-physbone.md`: PhysBoneパラメータでアニメーションを連動させるセクションを新規追加、最終更新日を2026-10-18に更新

### 確認済み・変更なし

- VRChat SDK 3.10.5（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-10-11

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）**: 前回から変更なし（2026-09-04リリース済み）
- PhysBone仕様（グローバルコライダー含む）: 変更なし
- Contacts（ボックス形状含む）: 変更なし
- Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **VRChatクライアント新機能: Avatar Accessories (2026.2.1)**（`community/tips-tools.md` に新セクション追加）
  - VRChatクライアントから直接アバターに帽子・サングラス・ハローなどを取り付けられる機能
  - Unityプロジェクト不要。ワールド移動後もアクセサリーが保持される
  - 現時点はVRChatショップ販売アイテムのみ対応
  - 出典: https://www.moguravr.com/?p=312282

- **Unity 6 Open Beta 発表（2026年6月25日）**（`community/tips-tools.md` に新セクション追加）
  - VRChatがUnity 6対応のオープンベータを開始。テスト用ブランチ `unity-6`（Unity `6000.0.60f1`）
  - **重要**: 本番アップロードは引き続き 2022.3.22f1 のみ対応。より新しいバージョンはサーバーに拒否される
  - 近日対応予定: PhysBones/Contacts の Play Mode リロード後の動作継続 / SDKコンポーネントの「VRChat」カテゴリ化
  - 出典: https://ask.vrchat.com/t/developer-update-25-june-2026/48618

- **EasyAvatarOptimizer**（`community/tips-tools.md` 作業効率化ツールセクションに新エントリ追加）
  - ¥500。アバターの各パラメータを自動スキャンし、目標ランク達成のための最適化ルートを提案・実行するツール
  - 改変後アバターのランク調整作業の出発点として有用
  - 出典: https://booth.pm/ja/items/8382092

### 更新ファイル一覧

- `community/tips-tools.md`: Avatar Accessoriesセクション・Unity 6 Open Betaセクションを新規追加、EasyAvatarOptimizerエントリを追加、バージョンテーブル日付を2026-10-11に更新、最終更新日を2026-10-11に更新

### 確認済み・変更なし

- VRChat SDK 3.10.5（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-10-04

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）**: 前回から変更なし（2026-09-04リリース済み）
- PhysBone仕様（グローバルコライダー含む）: 変更なし
- Contacts（ボックス形状含む）: 変更なし
- Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **Immobile Type = World の活用**（`community/tips-physbone.md` に新セクション追加）
  - World設定にすると移動時のみ揺れを抑制し、ダンスアニメーション中は自然に揺れる
  - スカート・スパッツ向け: Immobile 0.6〜0.8 + Immobile Type World で歩行時の過剰な揺れを防止
  - 出典: https://tiny-sparklies.com/20260923-2/

- **スカートボーン設計（本数と配置）**（`community/tips-physbone.md` に新セクション追加）
  - 1スカートあたりボーン数の目安: 8〜12本がベスト
  - Radius: 0.01〜0.03 を目安（大きすぎると隣接ボーンと干渉して浮く）
  - 出典: https://tiny-sparklies.com/20260923-2/

- **ロードマップ詳細（近日公開予定機能）**（`community/tips-animator-fx.md` に新セクション追加）
  - **Material Contacts**: シェーダープロパティへの直接書き込み、最大4 Mesh Rendererにワールド空間変換行列情報を送信、60FPS制限解除
  - **Action Drivers**: パラメータをGameObject ON/OFF・BlendShape直接バインド（アニメーター不要）
  - **Variable Width Parameters**: 2〜16ビット範囲でパラメータのビット幅を指定可能（2bit整数で75%削減）
  - 出典: https://ask.vrchat.com/t/developer-update-27-august-2026/48877

### 更新ファイル一覧

- `community/tips-physbone.md`: Immobile Type World活用セクション・スカートボーン設計セクションを新規追加、最終更新日を2026-10-04に更新
- `community/tips-animator-fx.md`: 近日公開予定機能（Material Contacts・Action Drivers・Variable Width）の技術詳細セクションを新規追加、最終更新日を2026-10-04に更新

### 確認済み・変更なし

- VRChat SDK 3.10.5（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-09-27

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）**: 前回から変更なし（2026-09-04リリース済み）
- PhysBone仕様（グローバルコライダー含む）: 変更なし（ドキュメント最終更新 2026-08-27）
- Contacts（ボックス形状含む）: 変更なし（ドキュメント最終更新 2026-06-17）
- Constraints（6種類）、Playable Layers、Animator Parameters（IsAnimatorEnabled・IsOnFriendsList含む）: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **Blenderでのポリゴン削減**（`community/tips-tools.md` に新セクション追加）
  - Unity側ツールで削減しきれない場合の直接Blender編集手法
  - 目標数値: 4万前後（7万→4万の58%削減事例）
  - シームを削らない（UVアンラップ境界が穴になる）
  - BlendShapeのある箇所は変形ONで確認が必須
  - 関節部分（肘・膝・指）は保護が必要
  - 出典: https://zenn.dev/hatolife/articles/2a2661f9f4a716

- **女の子座り時のスカートPhysBone破綻防止**（`community/tips-physbone.md` に新サブセクション追加）
  - Immobile 0.8 + Cカーブ 根元0.8→末端0.2
  - 太ももコライダーを中央寄せ（左右で重なるほど内側に配置）
  - スカートコライダーRadiusのCカーブ: 時間0=0.4 / 時間0.53=0.2 / 時間1=0.72
  - 前面ボーン密度（目安5本以上）
  - 出典: https://laugh-gadget.com/2026/01/26/vrchat-physbones-setting/

### 更新ファイル一覧

- `community/tips-tools.md`: Blenderポリゴン削減セクションを新規追加、バージョンテーブル日付を2026-09-27に更新、最終更新日を2026-09-27に更新
- `community/tips-physbone.md`: 女の子座り時のスカート破綻防止サブセクションを追加、最終更新日を2026-09-27に更新

### 確認済み・変更なし

- VRChat SDK 3.10.5（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-09-13

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）**: 前回から変更なし（2026-09-04リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.7（安定版）**: 前回から変更なし（2026-09-01リリース済み）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### VRChatロードマップ（確認）

開発進行中の機能（未リリース）:
- **Action Drivers**: VRC Action Driverコンポーネント（ビルドインアクション系）
- **Material Contacts**: マテリアルコンタクト機能
- **Variable width avatar parameters**: アバターパラメータのビット幅可変化
- **Advanced contact proximity parameters**: Contactsパラメータの拡張情報
- 出典: https://creators.vrchat.com/roadmap/

### コミュニティTips

- **PhysBoneで掴めるアイテムを作る**（`community/tips-physbone.md` に新セクション追加）
  - 親子2層構造の必要性（親子間に Y=0.1 程度の距離が必須）
  - 設定値: Pull 0.35〜1.0 / Spring 0 / Immobile 1 / Allow Grabbing True / Snap To Hand True
  - Max Stretch の重要性: 距離が短いと値を大きくしないと掴んでいる様子が見えない
  - 出典: https://note.com/kalkal_vrc/n/n05b2bc141f74（2026-01-10）

### 更新ファイル一覧

- `community/tips-physbone.md`: PhysBone掴めるアイテム作成セクションを新規追加、最終更新日を2026-09-13に更新

### 確認済み・変更なし

- VRChat SDK 3.10.5（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.7（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-09-06

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.5（安定版）リリース**: 2026-09-04（前回 3.10.4 からバージョンアップ）
  - 修正とワークフロー改善の大規模コレクション
  - **AudioLink対応**（Toon Standardシェーダー向け）
  - Udonからのリアルタイム反射プローブおよびシャドウマスクモードアクセス
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.5（安定版）リリース**: 2026-08-30
  - Floor Adjusterが破損した人型ボーン参照を含むアバターで機能しなくなる問題を修正
- **v1.18.6（安定版）リリース**: 2026-08-30
  - リアクティブコンポーネントプレビューがオブジェクトのアクティブ状態に対応していない問題を修正
- **v1.18.7（安定版）リリース**: 2026-09-01（前回v1.18.4から3バージョンアップ）
  - **Mesh Cutterプレビューの表示不正を修正**
  - NaNimationの頂点重複処理を最適化
  - リアクティブコンポーネントの非アニメーション状態の問題を解決
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規追加なし（今週の検索では既存エントリと重複のみ）

### 更新ファイル一覧

- `community/tips-tools.md`: SDKバージョンを3.10.5に更新、MA v1.18.5・v1.18.6・v1.18.7のリリース情報をバージョンテーブルに追加、最終更新日を2026-09-06に更新
- `modular-avatar/overview.md`: 最終更新日を2026-09-06に更新

### 確認済み・変更なし

- VRChat SDK PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-08-30

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.4（安定版）リリース**: 2026-08-29（前回v1.18.3から1バージョンアップ）
  - **Unity 6.1〜6.7への実験的サポート追加**（v1.18.4最大のアップデート）
  - Unity 6.2+ での MeshLOD 処理を修正
  - MA Blendshape Sync: メッシュ関連エラーを修正
  - MA Mesh Cutter: 空メッシュ処理の問題を修正
  - MA Material Setter: 負のマテリアルスロット問題を修正
  - Shape Changer / Mesh Cutter: プレビュー更新の不具合を修正
  - Sync Parameter Sequence: 設定参照問題を修正
  - エディタ操作の取り消し機能とプレハブインスタンス変更の保存問題を修正
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- 新規追加なし（今週の検索では既存エントリと重複のみ）

### 更新ファイル一覧

- `community/tips-tools.md`: MA v1.18.4リリース情報をバージョンテーブルに追加、最終更新日を2026-08-30に更新
- `modular-avatar/overview.md`: Unity 6.1〜6.7実験的サポートを必須要件セクションに追記、最終更新日を2026-08-30に更新

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-08-23

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.2（安定版）リリース**: 2026-08-18
  - VRCSDK 3.7.0でのコンパイルエラーを修正

- **v1.18.3（安定版）リリース**: 2026-08-21（前回v1.18.1から2バージョンアップ）
  - バグ修正: メッシュカッター・シェイプチェンジャーを異なるスケールの本体と衣装に適用した際のメッシュ歪みを修正（スケール差のある衣装改変時の重要修正）
  - BlendShape Syncアニメーション互換性の改善
  - プレイモード時のメッシュ適用バグを修正
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **MA Mesh Cutterで帽子着用時の髪貫通を防ぐワークフロー**（`community/tips-tools.md` Modular Avatarセクションに追加）
  - MeshDeleter with Texture（Booth有料）で貫通箇所をマスクテクスチャとして書き出し → 帽子オブジェクトのMA Mesh CutterにBy Maskで適用
  - 帽子をトグルOFFした際に元の髪型が自動復元されるのが最大のメリット
  - 出典: https://zenn.dev/exxxna/articles/e3ce757509850f

### 更新ファイル一覧

- `community/tips-tools.md`: MAバージョンをv1.18.3に更新、v1.18.2・v1.18.3バグ修正情報をバージョンテーブルに追加、MA Mesh Cutter帽子/髪貫通対策TipsをModular Avatarセクションに追加（最終更新日更新）
- `modular-avatar/overview.md`: 最終更新日を2026-08-23に更新

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-08-16

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.18.1（2026-08-03）**: 前回から変更なし
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **Editor Logでアップロードファイルの容量割合を確認する手法**（`community/tips-tools.md` パフォーマンスランクセクションに追加）
  - Console→三点メニュー→Open Editor Log を開き、`prefab.unity3d` を検索することでアセット別の容量割合を一覧確認できる
  - 最適化前の優先順位決定に活用。「テクスチャが80%を占める」等が分かれば、テクスチャ圧縮ツールを先に実施することで効率的に削減できる
  - 出典: https://posfie.com/@ron2kt/p/xaGWbuO

### 更新ファイル一覧

- `community/tips-tools.md`: Editor Logによる容量割合可視化Tipsを追加、バージョンテーブル日付を2026-08-16に更新（最終更新日更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.18.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-08-09

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **v1.18.0（安定版）リリース**: 2026-08-02（前回 alpha.0 段階から正式安定版に昇格）
  - 新コンポーネント **MA Outfit Root**: 衣装プリファブのルートオブジェクトをマーク。Setup Outfit 実行時に MA Scale Adjuster の値をベースアバターから衣装へ自動コピー
  - 新機能 **MA Move To**: ビルド時にオブジェクトを指定の階層位置へ移動させる機能
  - **MA Blendshape Sync** カーブリマッピングが正式対応（アルファ段階から昇格）
  - 頂点フィルター強化: UV タイル選択・マスク内の代替 UV チャンネル選択が可能に

- **v1.18.1（安定版）リリース**: 2026-08-03
  - バグ修正: Reaction Debugger を開く際の NullReferenceException を解決
  - パフォーマンス改善: Scale Adjuster プレビューの動作速度を向上

- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- WebSearch 実施: 新規の有用な Tips は確認できず（既存エントリと重複のみ）

### 更新ファイル一覧

- `modular-avatar/overview.md`: MA Outfit Root・MA Move To を「衣装管理系（v1.18.0+）」セクションとして新規追加、最終更新日更新
- `community/tips-tools.md`: バージョンテーブルを v1.18.1（安定版）に更新。アルファ行を削除し v1.18.0/v1.18.1 の新機能行を追加、最終更新日更新

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-08-02

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし（2026-05-14リリースのまま）
- **v1.18.0-alpha.0**: アルファ版のまま変更なし（安定版リリース待ち）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **かろやかテクスチャ**（`community/tips-tools.md` Quest対応・アトラス化ツールセクションに新エントリ追加）
  - 2026年6月配布開始の無料テクスチャ軽量化ツール
  - ワンクリックで容量を約40%カット。顔・瞳を自動保護、Quest対応、原本復元機能付き
  - NDMFパイプライン対応
  - 出典: https://luminance1116.booth.pm/items/8480183

- **NDMF ExMenu Organizer**（`community/tips-tools.md` 作業効率化ツールセクションに新エントリ追加）
  - ドラッグ＆ドロップでエクスプレッションメニューを非破壊的に並べ替え・フォルダ化
  - 削除アイテムの未使用パラメーターを自動削除してアバターメモリを節約
  - ¥500、MA+NDMF必須
  - 出典: https://booth.pm/ja/items/7841621

- **NDMF RemoveFX**（`community/tips-tools.md` 作業効率化ツールセクションに新エントリ追加）
  - 不要なFXレイヤーをチェックボックス選択で非破壊削除
  - 削除レイヤーでしか使われていないパラメーターも自動削除
  - 購入アバターの不要ギミックFXを衣装改変後に安全除去する用途に最適
  - ¥300、NDMF必須
  - 出典: https://booth.pm/ja/items/7861390

### 更新ファイル一覧

- `community/tips-tools.md`: かろやかテクスチャ・NDMF ExMenu Organizer・NDMF RemoveFX の新エントリ追加、バージョン情報テーブルの日付を更新（最終更新日・バージョンテーブル更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.17.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-07-26

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし（2026-05-14リリースのまま）
- **v1.18.0-alpha.0**: アルファ版のまま変更なし（安定版リリース待ち）
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **LAC: Avatar Compressor**（`community/tips-tools.md` 新セクション追加）
  - テクスチャを非破壊で圧縮するツール。プリセット「Balanced」が基本設定
  - ジャギが目立つ場合は「Quality」プリセットへ変更、または問題テクスチャを「Freeze」（圧縮対象外）に設定
  - 推奨解像度: 細かい模様は 2K/1K、その他は 512 以下
  - lilycalInventory の LI AutoFixMeshSettings と組み合わせることでライティング最適化も同時実行可能
  - 出典: https://note.com/_aono_/n/n5c879d9f43ea

- **lilycalInventory「LI AutoFixMeshSettings」の詳細**（`community/tips-tools.md` 既存セクションに補完）
  - アバタールートに追加するだけでメッシュ設定を自動調整するコンポーネント
  - 上級設定で「update when offscreen」をオフに設定（オフスクリーン時の描画負荷削減）
  - Anchor Override を Hips（Armature/Hips）に一括設定
  - 「Prefab [General] Optimize」: マテリアル最適化 / 「Prefab [lilToon] Fix Lighting」: lilToon専用ライティング修正
  - 出典: https://note.com/_aono_/n/n5c879d9f43ea

- **アバター改変後の素体変形問題**（`community/tips-tools.md` トラブルシューティングに追加）
  - 原因: 元アバターのFX Layerに含まれる衣装干渉対策シェイプキーアニメーションが改変後も動作し続ける
  - 解決法1: AAO「Freeze BlendShape」で問題のシェイプキーを選択固定
  - 解決法2: AAO「Trace And Optimize」がアニメーションのないシェイプキーを自動検出して固定
  - 注意: 顔パーツのシェイプキーには適用しないこと（表情が壊れる）
  - 出典: https://zenn.dev/narutoo/scraps/3beac50057c7ae

### 更新ファイル一覧

- `community/tips-tools.md`: LAC: Avatar Compressor 新エントリ追加、lilycalInventory に LI AutoFixMeshSettings 詳細を補完、アバター素体変形問題のトラブルシューティングを追加（最終更新日・バージョンテーブル更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.17.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-07-19

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（最終更新 2026-06-17）: 変更なし
- Contacts仕様（最終更新 2026-06-17）: 変更なし
- Constraints仕様（最終更新 2025-10-08）: 変更なし
- Playable Layers（最終更新 2025-12-05）: 変更なし
- Animator Parameters（最終更新 2025-12-12）: IsAnimatorEnabled・IsOnFriendsListを含め変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし（2026-05-14リリースのまま）
- **v1.18.0-alpha.0**（2026-05-31）: アルファ版のまま変更なし
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **グループインスタンスのアバターパフォーマンスランク制限**（`community/tips-tools.md` 新セクション）
  - VRChat 2026.1.3（2026年4月9日）で追加された機能
  - グループインスタンス作成時にGood/Medium/Poorの3段階でアバターパフォーマンスの下限を設定可能
  - 上限超えのアバターはImpostorまたはフォールバック表示。デフォルトはNone（制限なし）
  - PC Goodランク要件（Triangles 70k以下 / PhysBone 8個以下 / Texture Memory 75MB以下）を意識した設計の重要性が高まっている
  - 出典: https://www.moguravr.com/vrchat-update-2026-1-3/

- **VRC Constraints 実装Tips**（`community/tips-animator-fx.md` 新セクション）
  - VRC Parent Constraintの基本設計原則: Bone Proxy（静的配置）と混同しないこと
  - 推奨オブジェクト構造: D_Transform → D_Constraint → D_Pivot（見た目回転）→ Model の4層
  - 左右持ち替えパターン: SourceのWeight切り替えで実装し、複数切り替えは段階的に処理
  - Freeze To World は「停止」ではなく「ワールド基準での固定」
  - 出典: https://zenn.dev/yrd_gs/articles/80a2a8d965ebbb

- **表情制御でのAny State最適化**（`community/tips-animator-fx.md` 既存セクションに補完）
  - Any Stateは単純ON/OFFトグルには適切だが、多段階の表情制御（8ジェスチャー等）では毎フレーム全Conditionが評価されるためCPU負荷が高い
  - 多状態の表情制御には Entry → Idle → 表情ステート → Exit のパターンを推奨
  - FX Layer全体でマスクを使わないこと（Gesture Controllerの指アニメーションと競合する）
  - 出典: https://vrclibrary.com/wiki/books/blus-avatar-creation-standards/page/section-3-animator-controllers-and-you

### 更新ファイル一覧

- `community/tips-tools.md`: グループインスタンスのパフォーマンスランク制限セクションを追加、バージョン情報テーブルの日付を更新（最終更新日更新）
- `community/tips-animator-fx.md`: VRC Constraints 実装Tipsセクションを追加（左右持ち替えパターン・設計原則・Any State最適化を含む）（最終更新日更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.17.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-07-12

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters（IsAnimatorEnabled・IsOnFriendsList含む）: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし（2026-05-14リリースのまま）
- **v1.18.0-alpha.0**（2026-05-31）: アルファ版のまま変更なし。安定版リリース待ち
- Merge Armature・Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **lilycalInventory** 新エントリ（`community/tips-tools.md`）
  - コンポーネント追加で衣装のON/OFF・択一切り替え・数値スライダーメニューを構築できるツール（lilxyzw作）
  - LI Prop / LI ItemToggler / LI AutoDresser / LI CostumeChanger / LI SmoothChanger / LI MenuFolder の使い分けを表で整理
  - 出典: https://note.com/khlizard/n/n3882666ea5c9

- **FaceEmo** 新エントリ（`community/tips-tools.md`）
  - 表情設定を専用GUIで直感的に管理できるツール。Make It MMD 併用時は Write Defaults 全て ON が必須
  - 出典: https://note.com/khlizard/n/n3882666ea5c9

- **Light Limit Changer For MA v2** 新エントリ（`community/tips-tools.md`）
  - VRChat内でライト感度上限・下限を変更できるメニューを非破壊追加するツール（v2推奨）
  - 出典: https://note.com/khlizard/n/n3882666ea5c9

- **Continuous Avatar Uploader** 新エントリ（`community/tips-tools.md`）
  - Prefab Variant で管理する複数アバターを一括ビルド・アップロードできるツール
  - 出典: https://note.com/khlizard/n/n3882666ea5c9

- **TexTransTool v1.0.1+ 挙動変更**（`community/tips-tools.md` TexTransTool欄を更新）
  - アトラス化とマテリアル統合が分離された仕様に変更
  - 基準マテリアルの描画モード（Opaque/Cutout/Transparent）が統合後全体に適用される点に注意
  - 出典: https://zenn.dev/augma/articles/5957851ecb4318

- **XWear Packager**（VRoid→VRChat変換）新エントリ（`community/tips-tools.md`）
  - VRoid Studio の XAvatar 形式を Unity にインポートする公式推奨フロー（VRM経由より推奨）
  - 出典: https://zenn.dev/augma/articles/5957851ecb4318

- **Build & Test Layers/Collision Matrix エラー** 対処法追記（`community/tips-tools.md` トラブルシューティング）
  - 新規プロジェクトで "You must address Layers and Collision Matrix issues before you can build." が出る場合の解決手順
  - 出典: https://zenn.dev/yazirushi/articles/f8f8c59c840826

- **AAO Merge Skinned Mesh Root Bone 未指定バグ** 追記（`community/tips-tools.md` トラブルシューティング）
  - Root Bone を手動指定しないとビルド後にメッシュが消失する問題と解決策（J_Bip_C_Hips を指定）
  - 出典: https://zenn.dev/augma/articles/5957851ecb4318

- **Prefab Variant を使った複数衣装管理** ワークフロー追記（`community/tips-tools.md`）
  - 基本設定→共通アクセサリ→衣装差分という3層 Variant 構造と Continuous Avatar Uploader 連携フロー
  - 出典: https://note.com/khlizard/n/n3882666ea5c9

- **MA Mesh Settings Anchor Override 一括設定** 追記（`community/tips-animator-fx.md`）
  - MA Mesh Settings コンポーネントを使って Anchor Override を Set モード + J_Bip_C_Hips で全メッシュに一括適用するワークフロー
  - 出典: https://zenn.dev/augma/articles/5957851ecb4318

### 更新ファイル一覧

- `community/tips-tools.md`: lilycalInventory・FaceEmo・Light Limit Changer For MA v2・Continuous Avatar Uploader・XWear Packager 新エントリ追加、TexTransTool v1.0.1+ 挙動変更追記、Build & Test/AAO Merge Skinned Mesh トラブルシューティング追加、Prefab Variant ワークフロー追加（最終更新日更新）
- `community/tips-animator-fx.md`: MA Mesh Settings Anchor Override 一括設定を追記（最終更新日更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.17.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-07-05

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし（2026-05-14リリースのまま）
- **v1.18.0-alpha.0**（2026-05-31）: アルファ版のまま変更なし。安定版リリース待ち
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- **Playable Layers Template v1.11.3 更新**（2026-06-29）
  - ベースレイヤー遷移条件のアップライトしきい値を調整
  - `community/tips-animator-fx.md` の該当箇所を v1.11.3 に更新
  - 出典: https://booth.pm/ja/items/4301775

- **MA Mesh Cutter** ドキュメント化
  - MA v1.12.0+ で追加済みだが当ナレッジベースに未記載だったコンポーネントを追記
  - 衣装貫通防止のためにメッシュ頂点をビルド時に削除する機能。BlendShapeがない場合のMA Shape Changerの代替
  - By Maskモード: マスクテクスチャ（白=削除対象）で削除範囲を指定
  - 更新ファイル: `modular-avatar/components/reactive.md`（新セクション追加）、`modular-avatar/overview.md`（コンポーネント一覧に追記）
  - MA Reactiveコンポーネントの組み合わせパターン（Object Toggle + Shape Changer + Mesh Cutter）を `community/tips-animator-fx.md` に追記
  - 出典: https://kxn4t.hatenablog.com/entry/2026/01/26/163232

### 更新ファイル一覧

- `community/tips-animator-fx.md`: Playable Layers Template v1.11.3 更新記録、MA Reactiveコンポーネント組み合わせパターンを追記（最終更新日更新）
- `modular-avatar/components/reactive.md`: MA Mesh Cutter セクションを新規追加
- `modular-avatar/overview.md`: MA Mesh Cutter をコンポーネント一覧に追記（最終更新日更新）
- `community/tips-tools.md`: バージョン表の日付を更新（最終更新日更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.17.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-06-28

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4**: 前回から変更なし（2026-06-17リリース済み）
- PhysBone仕様（グローバルコライダー含む）、Contacts（ボックス形状含む）、Constraints（6種類）、Playable Layers、Animator Parameters: 変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし（2026-05-14リリースのまま）
- **v1.18.0-alpha.0**（2026-05-31）: アルファ版のまま変更なし。安定版リリース待ち
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- `community/tips-tools.md` に以下を追記（最終更新日も更新）:

  - **TexTransTool**（新ツールエントリ）
    - マテリアルのテクスチャを非破壊的にアトラス化（1枚のテクスチャに統合）するツール
    - NDMFパイプライン対応でModular Avatarと連携
    - 出典: https://vrc-db.com/optimize/

  - **VRCQuestTools**（新ツールエントリ）
    - PCアバターをAndroid/Quest対応に非破壊変換
    - lilToon・Poiyomi等のシェーダーをQuest互換Toon Litに自動変換。元のPC設定に影響なし
    - 出典: https://vrc-db.com/optimize/

  - **PC/Questデュアル最適化戦略**（新セクション）
    - Plan A（日常使い）: lilAvatarUtils + AAO + VRCQuestTools。目標 PC Good〜Excellent + Android Medium〜Poor
    - Plan B（イベント特化）: TrianglesをAndroid Poor上限20,000以下に、Bones 75個以下（PC Excellent要件）、Material Slots 4個以下（TexTransToolでアトラス化）、PhysBone 4個以下
    - Androidのポリゴン制約（Poor=20k）がPC Excellent（32k）より厳しいことを解説
    - 出典: https://vrc-db.com/optimize/

### 更新ファイル一覧

- `community/tips-tools.md`: Quest対応ツール（TexTransTool・VRCQuestTools）新エントリと、PC/Questデュアル最適化戦略を追記（最終更新日更新）

### 確認済み・変更なし

- VRChat SDK 3.10.4（安定版）: 変更なし
- PhysBone仕様（Version 1.0/1.1、グローバルコライダー含む）: 変更なし
- Contacts仕様（ボックス形状含む）: 変更なし
- Constraints仕様（6種類）: 変更なし
- Playable Layers仕様: 変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 変更なし
- Modular Avatar v1.17.1（安定版）: 変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-06-21

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.4（安定版）** リリース確認（2026-06-17）: 前回 3.10.3 からメジャーアップデート
  - 出典: https://creators.vrchat.com/releases/release-3-10-4

- **VRCTween 追加**（ワールド/Udon向け）
  - DOTweenライブラリをUdonに公開。位置・回転・スケールのアニメーション補間が可能
  - キャンセル可能な遅延呼び出し機能も含む
  - ※アバターではなくワールド開発向け機能

- **ボックス形状Contacts対応**（新機能）
  - VRCContactSender / VRCContactReceiverに `Box` 形状が追加
  - 幅（Width）・高さ（Height）・奥行き（Depth）を個別設定可能（各最大6m）
  - `Use Face Proximity` オプション（Receiver専用）: ボックスの+Z面までの距離でProximity計算。ボックス中心ではなく面への最接近距離を返すため精密な接触判定が可能
  - 更新ファイル: `components/contacts.md`

- **グローバルPhysBoneコライダー**（新機能）
  - VRCPhysBoneColliderに `Global Collision` オプション追加
  - ONにすると他アバターやワールドのPhysBoneとも衝突するグローバルコライダーになる
  - **制限**: アバター1体あたり最大4個、SphereとCapsuleのみ対応（Plane不可）
  - 6個超過時は指コライダーを「奪う」（Ring指→小指→中指の順）
  - 更新ファイル: `components/physbones.md`

- その他の変更（ワールド/Udon向け）:
  - PhysBoneコライダーのUdon動的制御対応
  - データコンテナにEnsureCapacityメソッド追加
  - VRCPickup追加時に自動でPickupレイヤーに移動
  - シェーダーチャンキング（4MB単位）を全プロジェクトで実装

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし
- **v1.18.0-alpha.0**（2026-05-31）: アルファ版のまま変更なし
  - 安定版リリース待ち
  - 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- WebSearch が今回結果を返さなかったため、新規Tipsの追加なし

### 更新ファイル一覧

- `components/contacts.md`: ボックス形状対応を追記（最終更新日更新）
- `components/physbones.md`: グローバルコライダー仕様を追記（最終更新日更新）
- `community/tips-tools.md`: SDKバージョンを 3.10.4 に更新（最終更新日更新）

### 確認済み・変更なし

- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし（グローバルコライダーは新機能として追記）
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 前回から変更なし
- Modular Avatar v1.17.1（安定版）: 前回から変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-06-14

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 安定版は前回から変更なし
- **SDK 3.10.4-beta.3**（2026-06-11）: ベータ版がリリース中。安定版への昇格待ち
  - 詳細な変更内容は安定リリース時に改めて記録予定
  - 出典: https://creators.vrchat.com/releases/
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: 変更なし

### Modular Avatar（公式ドキュメント確認）

- **最新安定版 v1.17.1**: 前回から変更なし
- **v1.18.0-alpha.0**（2026-05-31）: アルファ版がリリース中
  - **BlendShapeカーブリマッピング対応**（Added support for remapping blendshapes using a curve）
  - Mesh Cutterプレビューのパフォーマンス改善
  - Scale Adjusterプレビュー更新の修正
  - **注意**: アルファ版のため本番アバターへの使用非推奨
  - 出典: https://github.com/bdunderscore/modular-avatar/releases

### コミュニティTips

- `community/tips-physbone.md` に以下を追記（最終更新日も更新）:

  - **VRChat内でのPhysBone診断方法**（新セクション）
    - ExMenu → オプション → アバター → アバターのオーバーレイ → PhysBones で視覚的に確認可能
    - 白い線（ボーンチェーン）と半透明球体（掴み・衝突判定）の見方を解説
    - 出典: https://note.com/kalkal_vrc/n/nc5145318f864

  - **PhysBoneが揺れない・掴めない場合の診断フロー**（新セクション）
    - 揺れない: リーフボーンがない場合はEndpoint Position（非ゼロ値）またはBlenderでリーフボーン追加
    - 全員が掴めない: Radius=0 / Allow Grabbing=False の見落としが多い
    - 特定の人だけ掴めない: 相手のインタラクト許可範囲設定を確認
    - 出典: https://note.com/kalkal_vrc/n/nc5145318f864, https://note.com/oyajik/n/n584365cc6b93

- `community/tips-tools.md` に以下を更新（最終更新日も更新）:

  - **バージョン・互換性情報テーブル** を更新
    - SDK 3.10.4-beta.3（2026-06-11）をベータ版として記録
    - MA 1.18.0-alpha.0（2026-05-31）をアルファ版として記録
    - MA 1.18 alpha の新機能「BlendShapeカーブリマッピング」を追記

### 確認済み・変更なし

- VRChat SDK 3.10.3（安定版）: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters: 前回から変更なし
- Modular Avatar v1.17.1（安定版）: 前回から変更なし
- Merge Armature、Menu Installer: 変更なし

---

## 2026-06-07

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 前回から変更なし
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: いずれも変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新バージョン v1.17.1**: 前回から変更なし（2026-05-14 リリース済み）
- Merge Armature、Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- `community/tips-animator-fx.md` に以下を追記（最終更新日も更新）:

  - **FX表情制御の高度な実装パターン**（新セクション）
    - 右手優先表情システム: `Input(R) > 0` 条件でサブステートマシンを即座に抜け右手入力を優先する設計
    - リップシンク中の表情変更を防ぐ `Voice < 0.01` 条件の活用法
    - Contact連動 Override変数（例: `FaceNo(Override)`）でタッチ連動表情制御を実現するパターン
    - 出典: https://note.com/x9n_note/n/nb77cf6b53e74

- `community/tips-tools.md` に以下を追記（最終更新日も更新）:

  - **AAO Max Texture Size** 機能を AvatarOptimizer の説明に追記
    - テクスチャ最大解像度一括設定機能。4K→1024pxで59.81MB→11.25MBに削減する効果
    - 出典: https://vr-lifemagazine.com/avatar-optimizer-how-to/

  - **KRT Material Tools**（新ツールエントリ）
    - Quick Variant機能: マテリアルを一括でMaterial Variant化し元アセットを汚さず改変を管理
    - 出典: https://zenn.dev/nekobox/articles/d0e92cb8a6f8ba

### 確認済み・変更なし

- VRChat SDK 3.10.3: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 前回から変更なし
- Modular Avatar Merge Armature、Menu Installer: 前回から変更なし

---

## 2026-05-31

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 前回から変更なし
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: いずれも変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新バージョン v1.17.1**: 前回から変更なし（2026-05-14 リリース済み）
- Merge Armature、Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/docs/changelog

### コミュニティTips

- `community/tips-physbone.md` に以下を追記（最終更新日も更新）:

  - **Simplified モード 黄金比クイックリファレンス**（新セクション）
    - ふわふわ系（髪・ケモ耳）: Pull 0.1 / Spring 0.6 / Immobility 0.3
    - ぷるぷる系（胸・柔らかい肉）: Pull 0.1 / Spring 0.8 / Immobility 0.5
    - ひらひら系（スカート・布）: Pull 0.2 / Spring 0.4 / Immobility 0.6
    - 出典: https://vrc-step.com/vrc-avatar-physbones/

  - **掴み・固定の制御（新セクション）**
    - Allow Posing = false で他ユーザーのポーズ固定を禁止
    - **複数PhysBoneで構成される部位は全コンポーネントに同一設定が必要**（よくある抜け漏れ）
    - 出典: https://vrnavi.jp/physbone-fix/

  - **パフォーマンス節約テクニック**に `AAO Merge PhysBone` を追記

- `community/tips-tools.md` に以下を更新（最終更新日も更新）:

  - **AvatarOptimizer (AAO) にバージョン情報 1.9.14 を追記**
    - 主要機能に `Merge PhysBone` を追加
    - 出典: https://vpm.anatawa12.com/avatar-optimizer/en/

  - **バージョン・互換性情報テーブル** に `AvatarOptimizer (AAO) 1.9.14` 行を追加

### 確認済み・変更なし

- VRChat SDK 3.10.3: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 前回から変更なし
- Modular Avatar Merge Armature、Menu Installer: 前回から変更なし

---

## 2026-05-24

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 前回から変更なし
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: いずれも変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新バージョン v1.17.1**: 前回から変更なし（2026-05-14 リリース済み）
- 出典: https://modular-avatar.nadena.dev/docs/changelog

- **v1.17.0 追記漏れを補完: MA Bone Proxy に Match Scale オプション追加**
  - Bone Proxy コンポーネントに「Match scale」オプションが追加（v1.17.0）
  - 参照先ボーンのスケールに自動的に合わせる機能
  - `community/tips-tools.md` の MA Bone Proxy 説明行に追記

### コミュニティTips

- `community/tips-animator-fx.md` に以下を追記（最終更新日も更新）:

  - **FX Controller の Layer Weight 設定（よくある落とし穴）**
    - FX Controller に新しいレイヤーを追加した際、デフォルトの Weight が 0 のままだとアニメーションが一切再生されない
    - Animator ウィンドウで歯車アイコン → Weight を 1.0 に設定すること
    - 出典: https://signyamo.blog/vrchat_playable-layers/

  - **パラメーター名の命名規則**
    - 半角英数字とアンダースコアのみ推奨（日本語などのマルチバイト文字は不可）
    - 大文字・小文字は区別される
    - 出典: https://note.com/ninado/n/nc1c5806ab024

### 確認済み・変更なし

- VRChat SDK 3.10.3: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 前回から変更なし
- Modular Avatar Merge Armature、Menu Installer: 前回から変更なし

---

## 2026-05-17

### Modular Avatar（公式ドキュメント確認）

- **バージョン更新: v1.16.2 → v1.17.1**
  - 出典: https://modular-avatar.nadena.dev/docs/changelog

- **v1.17.0**（2026-05-11）主な変更点:
  - 新コンポーネント `MA Floor Adjuster` 追加: 靴底がワールドの床に合うようアバターの垂直位置を自動調整
  - VRCRaycastコンポーネントとパラメータのサポート追加（SDK 3.10.3の新コンポーネントに対応）
  - BlendShapeピッカーにマルチセレクト機能追加

- **v1.17.1**（2026-05-14）:
  - MA Floor Adjuster の実行順序を修正: TexTransToolなど既存のNDMFプラグインの後に実行されるように変更

- 更新ファイル:
  - `modular-avatar/overview.md`: MA Floor Adjusterをコンポーネント一覧に追記
  - `modular-avatar/components/floor-adjuster.md`: 新規作成
  - `community/tips-tools.md`: バージョン情報を v1.17.1 に更新、新コンポーネント情報追記

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 前回から変更なし
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: いずれも変更なし
- 出典: https://creators.vrchat.com/releases/

### コミュニティTips

- `community/tips-tools.md` に以下を追記:

  - **SDKトラブルシューティング: Missing Credentials エラー対処法**
    - VRChat Control Panel → Authentication → Logout → 再ログインで解決するケースが多い
    - Logs/Library フォルダ削除で解決する場合もある
    - 出典: https://zenn.dev/yrd_gs/articles/b123e9fee91ff9

  - **パフォーマンスランク Excellent の数値基準**
    - Triangles 32,000以下 / Texture Memory 40MB以下 / Skinned Meshes 1個以下 / Material Slots 4個以下
    - AAO + lilAvatarUtils + ActualPerformanceWindowを組み合わせた最適化フロー
    - 出典: https://qiita.com/Hellcat_152/items/ad1b1ceb2504bc39c0a4

### 確認済み・変更なし

- VRChat SDK 3.10.3: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 前回から変更なし
- Modular Avatar Merge Armature、Menu Installer: 前回から変更なし

---

## 2026-05-10

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 前回から変更なし
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: いずれも変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新バージョン v1.16.2**: 前回から変更なし（2026年2月11日リリースのまま）
- Merge Armature、Menu Installer: 変更なし
- 出典: https://modular-avatar.nadena.dev/

### コミュニティTips

- `community/tips-tools.md` に以下3ツールを追記:

  - **Meshia Mesh Simplification**: アバター全体のメッシュを一括ポリゴン削減するツール。目標パフォーマンスランクを指定して自動調整。lilNDMFMeshSimplifierの後継として現在主流。
    - 出典: https://vrnavi.jp/avatar-weight-saving3/

  - **ActualPerformanceWindow**: Unity Playモード内でアップロード後のパフォーマンス結果をリアルタイムプレビューできるツール（anatawa12作）。
    - 出典: https://vrnavi.jp/avatar-weight-saving3/

  - **ALCOM**: VCC（VRChat Creator Companion）の代替アセット管理ランチャー。2026年時点でコミュニティの一部がVCCからの移行を進めている。
    - 出典: https://zenn.dev/exxxna/articles/a5cfff93823d8f

### 確認済み・変更なし

- VRChat SDK 3.10.3: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters（IsAnimatorEnabled、IsOnFriendsList含む）: 前回から変更なし
- Modular Avatar Merge Armature、Menu Installer: 前回から変更なし

---

## 2026-05-03

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**: 前回から変更なし
- PhysBone仕様、Contacts、Constraints、Playable Layers、Animator Parameters: いずれも変更なし
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **最新バージョン v1.16.2**（2026年2月11日リリース）を確認
  - 出典: https://modular-avatar.nadena.dev/docs/changelog

- 未記載だった新コンポーネントを `modular-avatar/components/vrchat-specific.md` に追記:
  - **MA Rename VRChat Collision Tags**（v1.13.0+）
    - ContactsのCollision Tagを自動的にユニーク名にリネーム
    - 複数の配布Prefabが同じタグ名を使っても誤検出されなくなる
    - 出典: https://modular-avatar.nadena.dev/docs/reference/rename-collision-tags
  - **MA Move Independently**（エディタ専用ユーティリティ）
    - 子オブジェクトを動かさずに親オブジェクトのみを移動できる
    - 衣装のHipボーン位置微調整に有用
    - 出典: https://modular-avatar.nadena.dev/docs/reference/move-independently

- `modular-avatar/overview.md` のコンポーネント一覧に上記2コンポーネントを追記
- `community/tips-tools.md` のバージョン情報を更新（MA v1.16.2 を追記）

### 確認済み・変更なし

- VRChat SDK 3.10.3: 前回から変更なし
- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters: 前回から変更なし
- Modular Avatar Merge Armature、Menu Installer: 前回から変更なし

---

## 2026-04-26

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3** が最新バージョンであることを確認（前回から変更なし）
- 出典: https://creators.vrchat.com/releases/

### Modular Avatar（公式ドキュメント確認）

- **Merge Armature** の Lock Mode 名称を公式ドキュメントに合わせて修正
  - `Base Path` → `単方向`、`Both Paths` → `双方向` に更新
  - 新パラメータを `modular-avatar/components/merge-armature.md` に追記:
    - Reset Position オプション（Also set rotation / Also set local scale / Adjust outfit overall scale）
    - Avoid name collisions（デフォルト ON）
    - Adjust bone names to match target
  - 出典: https://modular-avatar.nadena.dev/docs/reference/merge-armature

### コミュニティTips

- `community/tips-physbone.md`: ふんわりスカート（Hinge型）設定と足コライダー配置を追記
  - Hinge 制限でのスカート設定値（Pull/Momentum/Immobileのカーブ活用）
  - スカート貫通防止のための足コライダー推奨配置（UpperLeg/LowerLeg）
  - 出典: https://note.com/x9n_note/n/nb45abf2f9e5a, https://cgbox.jp/2023/09/01/vrchat-physbone-howto/

- `community/tips-animator-fx.md`: アニメーションクリップの "None" 使用禁止Tipを追記
  - None → `proxy_empty` または空クリップへの置き換え推奨
  - 出典: https://x.com/mimyquality/status/1822551094285021428

- `community/tips-tools.md`: VRC Texture Optimizer を追記
  - GPU ネイティブ圧縮、PC/Quest 両対応の無料テクスチャ最適化ツール
  - 出典: https://booth.pm/ja/items/6915386, https://vrnavi.jp/avatar-weight-saving1/

### 確認済み・変更なし

- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Animator Parameters: 前回から変更なし（ドキュメント最終更新 2025-12-12）
- Modular Avatar Menu Installer: 前回から変更なし

---

## 2026-04-19

### VRChat SDK（公式ドキュメント確認）

- **SDK 3.10.3**（2026-04-16リリース）を確認
  - 新コンポーネント `VRCRaycast` の導入（ワールド向け）
  - Toon Standardの改善
  - UdonへのVRC+サブスクリプション状態の公開
  - 出典: https://creators.vrchat.com/releases/

- **新ビルトインパラメータ**を `animations/animator-parameters.md` に追記
  - `IsAnimatorEnabled`（Bool）: アニメーター有効/無効状態の検出
  - `IsOnFriendsList`（Bool）: 着用者がフレンドリストにいるか判定
  - 出典: https://creators.vrchat.com/avatars/animator-parameters/

- **Expression Parameters**の仕様補足を追記
  - 最大登録数 8192個（256bit制限内）
  - マルチプラットフォーム時はリスト順・型の一致が必須（名前では同期しない）

### コミュニティTips

- `community/tips-animator-fx.md`: FX Layerテンプレートのベストプラクティスを追記
  - `proxy_empty`（VRCSDK 3.9.0+）の使用推奨
  - `Is Animated` フラグの適切な活用
  - 出典: https://booth.pm/ja/items/4301775

- `community/tips-tools.md`: Modular Avatarの便利ショートカットを追記
  - Hierarchy右クリック → `Modular Avatar > Create Toggle` で素早くトグル作成
  - 出典: https://vrnavi.jp/modular-avatar-komono/
  - SDKバージョン情報を 3.10.3 に更新

### 確認済み・変更なし

- PhysBone仕様（Version 1.0/1.1）: 前回から変更なし
- Contacts仕様: 前回から変更なし
- Constraints仕様（6種類）: 前回から変更なし
- Playable Layers仕様: 前回から変更なし
- Modular Avatar（Merge Armature、Menu Installer）: 前回から変更なし
