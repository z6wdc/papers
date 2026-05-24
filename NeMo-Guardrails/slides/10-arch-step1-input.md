# 6. ランタイム Step 1 — Input → Canonical form

パイプライン**最初のステップ**。ユーザーの自然言語入力を、システム内部で扱いやすい**canonical form** に変換する。

## なぜcanonical formに変換するのか

- 「天気教えて」「今日の天気どう?」「weather please」… 同じ意図でも表現は無数
- 生の自然言語のままでは、フローと**マッチさせるのが困難**
- **canonical form** = 開発者が定義した「意図の代表表現」（例: `user ask about weather`）
- 以降のステップは全て**canonical formベース**で処理 → 表現揺れを一箇所で吸収

## 処理の流れ

1. ユーザー入力をベクトル化
2. **K-NN ベクトル検索** で `Inputs` インデックス（user → c.form）から類似するcanonical form候補を取得
3. 候補を **few-shot 例** として LLM に渡し、入力に対するcanonical formを生成

## LLM 呼び出し (●)

このステップで **1回目の LLM 呼び出し** が発生。
入力解釈を LLM に委ねることで、意図分類の**閉じたクラス**を超えて柔軟に対応できる。

## 「閉じたクラス」を超える、とは

### 従来の意図分類（閉じたクラス = closed set）

- BERT 等の**分類器**で意図を識別する古典的アプローチ
- 事前に意図を**列挙**: `ask_weather`、`book_flight`、`cancel_order` …
- 訓練時に集合が**固定**される
- 未知の入力 → 強引に既存クラスへ、もしくは `unknown` に落ちる

### LLM によるcanonical form生成（開いている）

- 開発者は**few-shot 例**を数個与えるだけ
- LLM が文脈に合ったcanonical formを**自由生成**
- 未定義の意図でも、LLM の世界知識で**新しいcanonical form**を作れる
  - 例: `user ask about flight delay reasons`
- 意図を追加 = Colang に例文を数行足すだけ。**再学習不要**

### 対比

| 従来の分類器 | LLM 解釈 |
| --- | --- |
| 意図追加 = データ収集 + 再訓練 | 意図追加 = Colang に例文追加 |
| 稀な表現で誤分類 | LLM が常識で推論補完 |
| 境界の曖昧な意図に弱い | 折衷的なcanonical formを生成できる |

→ **意図集合を事前に決め切る必要がなく、未知の表現にも柔軟に対応できる** ことが「閉じたクラスを超える」の意味。
