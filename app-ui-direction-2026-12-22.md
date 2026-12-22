# LexSophia アプリUI 方向性メモ（2026-12-22）

ChatGPT等、他のAIに渡してUIアイデア生成・部品生成をさせるための指示書。

## プロダクト
- LexSophia: TOEIC・英検・TEAP等の英語資格学習サイト（mylexsophia.com）。将来アプリ化を構想中
- コンセプト: 「生活習慣×言語資格。睡眠時間や疲労、それでも英語をのばしたい人に」
- 軸: 「忙しい日の5分を、次の正解に」
- アプリはWebからSEO層を引いた純粋なツール核（診断・演習・復習・履歴）

## デザイン方向性（2026-12-22 確定寄り）
- **シンプルなApple風 Liquid Glass**（iOS 26）
- 白〜淡いラベンダー、要素少なめ、余白多め
- すりガラス素材: 半透明、縁のスペキュラハイライト、屈折感
- 角丸24px、白カード＋柔らかい影
- アクセント: 紫〜インディゴ、増加表示はミントグリーン、カフェイン等は温かいオレンジ
- ダーク版は参考程度（メインはライト）
- グラフ: スムーズなスプライン曲線、グラデーション塗り、ピル型切替（週/月/年）、大きな数字KPI

## トーン
- 責めないUI。Duolingo型のストリーク圧は借りない
- 「がんばりすぎなくてOK」「疲れた日は軽く、でもゼロにはしない」
- 医療っぽく断定しない。回復スコアで責めない

## 推しツール5つ（部品化対象）
1. 回復スコア: 睡眠・心拍・歩数から「今日、英語に使える体力」を1つの数字（リング表示）
2. 睡眠×正答率ダッシュボード: 個人のパターン可視化（棒＋折れ線）
3. カフェインカットオフ通知: 就寝時刻から逆算
4. 試験前7日プロトコル: 睡眠・負荷のテーパー逆算
5. カレンダー空き時間提案＋試験日逆算プラン

## 画面構成（3画面コンセプト済み）
1. ホーム・今日: 回復スコア、睡眠・疲労度、おすすめ5分学習、スキマ時間提案、タブバー
2. 診断結果: 予測スコア大数字、前回比、スキル別レーダー、苦手ポイント、次の演習CTA
3. 睡眠×正答率: 相関グラフ、カフェインカットオフ、7日プロトコル進捗

## 生成プロンプトの型（英語）
Minimal Apple-style Liquid Glass mobile UI component, single [部品名] card for Japanese English learning app. Translucent frosted glass rounded rectangle floating on soft pale lavender-white gradient background, subtle specular edge highlight, iOS 26 Liquid Glass. Inside only: [要素を3つまで]. Very simple, lots of empty space, calm premium Apple design, high fidelity.

## ルール
- 部品ごとに1枚ずつ生成（画面全体より部品単位）
- 数字入り図はコンセプト用。本番数値は実データで実装
- 他アプリの丸コピー禁止。既存デザイン体系優先
- 日本語UIテキスト

## 参考
- 学習: Duolingo（達成演出のみ）/ Santaアルク（診断見せ方）/ ELSA Speak
- 生活データ: Yazio / Strava / Apple Fitness / Headspace / WHOOP / Oura
- ギャラリー: Mobbin（有料）/ Refero / Dribbble
- デザインサイト: 60fps.design / affectui.com（試作段階）、saaspo.com / land-book.com（Web段階）

## 既存コンセプト画像
app-ui-concepts/ に11枚保存済み（3画面、部品4種、Liquid Glass dark/simple、LG部品4種）。
