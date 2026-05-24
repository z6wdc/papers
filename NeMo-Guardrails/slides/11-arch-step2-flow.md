# 7. ランタイム Step 2 — Match / Generate Guardrail Flow

canonical formが決まったら、それに対応する **Guardrail フロー** を決定する。

## 2つのモード

### ① Match（既存フロー一致）
- **K-NN ベクトル検索** で `Guardrail flows` インデックス（c.form → Colang）を検索
- 開発者が定義した Colang フローとcanonical formが**マッチ** → そのフローを採用
- 例: `user ask about weather` → 既定義の `flow weather` を実行

### ② Generate（未定義のとき）
- マッチするフローが無い場合、LLM が**新しいフロー**を生成
- 類似フローを few-shot 例として与え、汎化能力で**類推**させる
- 例: バス予約フローを学習済みなら、航空券予約に応用

## LLM 呼び出し (●)

このステップで **2回目の LLM 呼び出し** が発生（Generate モード時）。

## 設計上の意義

- **完全な事前定義は不要** — カバーしきれないロングテールの入力にも対応可能
- ただし生成されたフローは**未検証**なので、安全クリティカルな用途では Match のみに制限する設計も可
