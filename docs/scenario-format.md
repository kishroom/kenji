# 『でも、あなたは覚えてる』既存シナリオ形式メモ（ケンジ版）

Cinematic ADV Engine の設計検討用に、ケンジ版（フォルダビルド）の現行形式を共有します。
対象：`anata-game-kenji/`（index.html＝エンジン、scenario/chapter1.js＝第1〜3話、scenario/chapter2.js＝第4〜13話）。
既存シナリオの改稿・形式変更は仕様確定まで行いません（2026-11-27 取り決め）。

## 1. 現在のデータ形式

- JavaScript ファイル。ステップオブジェクトの配列をグローバル変数に代入する。
  - chapter1.js → `window.SCENARIO`
  - chapter2.js → `window.SCENARIO2`（エンジン側で連結して1本の流れにする）
- 1ステップ＝1オブジェクト。全ステップは文字列・数値・配列のみで構成され、関数や式は含まない。
  そのため JSON への機械変換は容易（キー名の読み替え程度で済む想定）。
- 全13話で合計772ステップ。種別内訳：n（地の文）420、s（台詞）220、char 50、pause 28、fade 20、label 12、bg 8、choice 4、msg 4、jump 3、end 3。

## 2. ステップ種別

| t | 意味 | 主なフィールド |
|---|---|---|
| `n` | 地の文 | `v`: 本文 |
| `s` | 台詞 | `w`: 話者（`her`=女 / `him`=男 / `staff`=店員）、`v`: 台詞 |
| `msg` | スマホのメッセージ（吹き出し表示） | `v`: 本文（第1話で使用。送信者は文脈依存で女） |
| `bg` | 背景切替 | `v`: 背景キー（§4） |
| `char` | 立ち絵（表情）切替 | `v`: 表情キー（§4）。`off` で非表示 |
| `fade` | 暗転・明転 | `v`: `out` / `in` |
| `pause` | 間（入力を受け付けない静止） | `v`: ミリ秒 |
| `choice` | 選択肢 | `v`: `{label, jump}` の配列 |
| `label` | 合流・分岐先の目印 | `v`: ラベル名 |
| `jump` | 無条件ジャンプ | `v`: ラベル名 |
| `end` | エンディング到達 | `v`: エンディングID、`title`: 表示名 |

## 3. 選択肢・分岐の記述方式

- 分岐は「choice でラベルへ jump → 各ルートを label ブロックで記述 → 共通の label で合流」が基本形。
- 実例1（第3話・名前の問い／三択で結末が分岐する唯一の箇所）:

```js
{t:'choice', v:[
  {label:'覚えてない', jump:'ep3_truth'},
  {label:'優しい嘘の名前', jump:'ep3_lie'},
  {label:'黙る', jump:'ep3_silence'},
]},
{t:'label', v:'ep3_lie'},
// …嘘ルートの本文…
{t:'end', v:'lie', title:'別の夜 ― 優しい嘘'},
```

- 実例2（第4話・態度の選択／どちらも原作ルートへ合流）:

```js
{t:'choice', v:[
  {label:'笑ってごまかす', jump:'ep4_laugh'},
  {label:'正直に答える', jump:'ep4_honest'},
]},
{t:'label', v:'ep4_laugh'},
{t:'n', v:'男は少し考えた。'},
{t:'n', v:'そして笑う。'},
{t:'s', w:'him', v:'難しいこと聞くな'},
{t:'jump', v:'ep4_merge'},
{t:'label', v:'ep4_honest'},
// …新規IF本文…
{t:'label', v:'ep4_merge'},
{t:'n', v:'信号が青になる。'},
```

- 好感度などの数値ステータスは存在しない。分岐は「態度の選択」としてのみ機能する（原作者の条件）。

## 4. 画像とシナリオの紐付け方式

- シナリオ側はファイル名を直接書かず、キーを書く。エンジン側の対応表でパスに解決する。

```js
// エンジン（index.html）内の対応表
const BG = { parking:'assets/bg/parking.jpg', car:'assets/bg/car.jpg',
  konbini:'assets/bg/konbini.jpg', famires:'assets/bg/famires.jpg', park:'assets/bg/park.jpg',
  parkingdry:'assets/bg/parking.jpg', cardry:'assets/bg/car.jpg' };  // 雨が止んだ場面用エイリアス（同一ファイル、雨演出のみ切替）
const CHAR = { neutral:'assets/char/her-neutral.webp', downcast:'assets/char/her-downcast.webp',
  lookup:'assets/char/her-lookup.webp', profile:'assets/char/her-profile.webp', back:'assets/char/her-back.webp' };
```

- パスはすべて相対パス。背景＝JPG、立ち絵＝アルファ付きWebP（女のみ。他人物の顔・姿は出さない＝原作者の条件）。
- 雨の演出は画像ではなくエンジン側のオーバーレイで、背景キーごとに強さを持つ（室内は0）。

## 5. 既存のゲーム進行処理（エンジン index.html の実装）

- ステップを先頭から順に解釈・実行するインタプリタ方式。現在の位置（ステップ番号）を保持。
- テキストはタイプライタ表示。話者ごとに異なる文字送り音（WebAudio生成、女は高め・男は低め）。
- `pause` 中は入力をロックして静止を保持する。
- 機能：バックログ（既読ログ）、オート再生、既読スキップ（localStorage の既読集合。未読・選択肢・pause で停止）、セーブ／ロード3枠（localStorage）、到達エンディングの記録（タイトル画面表示）。
- 音響は全て WebAudio 生成（雨音・ピアノ・文字送り音）。音声ファイルは持たない。
  ※共通音響ライブラリ（KishAudio）への移行は未実施。今後の検討事項。
- 画面は16:9レターボックス。セーブ等の保存が使えない環境向けに、メモリ内フォールバックを持つ。

## 6. サンプル

- `scenario-sample-ep01.js`：第1話の全ステップ（58行）。形式の実例としてそのまま使えます。
- 素材一覧は `remember-assets.json` を参照。
