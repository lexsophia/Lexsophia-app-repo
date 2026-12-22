# LexSophia アプリUI 部品図鑑（CATALOG）

方向性: シンプルApple風 Liquid Glass（iOS 26）、白〜淡紫、要素少なめ、余白多め、責めないUI。  
仕様: 1部品=1HTML（`components/`）、アニメーション実働、外部CDN禁止、スマホ幅390px、reduced-motion対応。

## 既存コンセプト（画像）

| ID | 名称 | 種別 | ファイル / 備考 |
|---|---|---|---|
| ALL-01 | 3画面コンセプト（ホーム・診断結果・睡眠×正答率） | 画像 | `app-ui-concepts/` 保存済み |
| P-01〜04 | 通常版部品 4種 | 画像 | `app-ui-concepts/` 保存済み |
| LG-01 | Liquid Glass ダーク参考 | 画像 | `06-liquid-glass-dark.webp` |
| LG-02 | スコア推移グラフ（シンプルLG） | 画像 | `07-liquid-glass-simple.webp` |
| LG-03 | リカバリー（回復スコア） | 画像 | `08-lg-recovery.webp` |
| LG-04 | 診断結果（予測スコア＋レーダー） | 画像 | `09-lg-diagnosis.webp` |
| LG-05 | 睡眠×正答率 | 画像 | `10-lg-sleep-accuracy.webp` |
| LG-06 | 今日のスキマ時間 | 画像 | `11-lg-free-time.webp` |

## 実装済みHTML部品（LG-07〜LG-26）

| ID | 優先度 | 部品名 | ファイル | 主なインタラクション・アニメーション |
|---|---|---|---|---|
| LG-07 | A | ホーム「今日の1画面」全体レイアウト | `components/lg-07-home-today.html` | 回復リング描画＋カウントアップ、状態切替、5分開始ボタン、タブ移動 |
| LG-08 | A | おすすめ5分学習カード | `components/lg-08-recommend-5min.html` | 軽め/ふつうピル切替、光沢シマー開始ボタン、セッション準備遷移 |
| LG-09 | A | 演習画面 | `components/lg-09-practice-quiz.html` | 進捗バー連動、空所リアルタイム反映、選択肢スプリング押下、5問遷移 |
| LG-10 | A | 解答フィードバック | `components/lg-10-answer-feedback.html` | 正解/穏やか不正解切替、チェック描画、アコーディオン解説展開、復習保存 |
| LG-11 | A | 診断結果シェアカード（SNS正方形） | `components/lg-11-share-card.html` | 1:1正方形カード、スコア上昇・レーダー出現、光沢スイープ、背景トーン切替 |
| LG-12 | A | タブバー（Liquid Glass） | `components/lg-12-tab-bar.html` | ガラス質選択インジケータ滑らか移動、アイコン浮上、プレビュー連動 |
| LG-13 | B | カフェインカットオフ | `components/lg-13-caffeine-cutoff.html` | リアルタイム残り時間カウント、通知トグル、就寝目安ピル連動 |
| LG-14 | B | 試験前7日プロトコル | `components/lg-14-exam-7day-protocol.html` | 7日分チェック切替、SVG進捗リング連動、テーパー負荷表示 |
| LG-15 | B | 試験日カウントダウン＋逆算プラン | `components/lg-15-exam-countdown-plan.html` | 残り日数カウントアップ、今日の逆算タスク完了切替、進捗バー連動 |
| LG-16 | B | 睡眠入力（1タップ＋疲労度） | `components/lg-16-sleep-checkin.html` | 1タップ睡眠時間選択、疲労度スライダー連動アドバイス、記録確定 |
| LG-17 | B | 軽量モード提案 | `components/lg-17-light-mode-suggestion.html` | 5問軽量セット開始／罪悪感ゼロの「今日は休む」遷移と復帰導線 |
| LG-18 | C | 週間カレンダー | `components/lg-18-weekly-calendar.html` | 触れた日ドット発光、曜日詳細切替、責めない表現の記録トグル |
| LG-19 | C | 目標スコア到達予測 | `components/lg-19-score-forecast.html` | スプライン予測曲線モーフィング、5/10/15分ペース切替ピル |
| LG-20 | C | 苦手ポイントカード | `components/lg-20-weak-points.html` | Part別正答率バー描画、選択中Part連動の特訓CTA |
| LG-21 | C | 復習キュー（間隔反復） | `components/lg-21-review-queue.html` | 1/3/7日後バケット連動、語彙カード送りと残数カウントダウン |
| LG-22 | D | オンボーディング3枚 | `components/lg-22-onboarding.html` | 3枚横スライド遷移、伸縮ページドット、目標選択＆ヘルスケア連携トグル |
| LG-23 | D | 通知プレビュー（3種） | `components/lg-23-notification-preview.html` | カフェイン/スキマ時間/試験前切替、ガラス通知バナー落下アニメーション |
| LG-24 | D | 空状態（優しい表示） | `components/lg-24-empty-state.html` | 呼吸するガラス輪アニメーション、学習/睡眠の空状態バリエーション切替 |
| LG-25 | D | ローディング（ガラス質スケルトン） | `components/lg-25-loading-skeleton.html` | ガラス光沢シマー、診断中メッセージ遷移、完了後カード切替プレビュー |
| LG-26 | D | 設定リスト | `components/lg-26-settings-list.html` | 目標スコア＆就寝時刻ステッパー（カットオフ自動逆算）、通知トグル群 |
