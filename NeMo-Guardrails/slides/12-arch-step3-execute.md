# 8. ランタイム Step 3 — Execute Flow (Colang)

採用された Guardrail フローを **Colang インタプリタ** が逐次実行する。

## Colang フローの構成要素

- **bot メッセージ生成** — `bot respond ...`
- **変数代入** — `$location = ...`
- **アクション呼び出し** — `execute fetch_weather`
- **条件分岐 / 待機** — `when`, `if`

```
define flow weather
  user ask about weather
  $location = ...
  execute fetch_weather    # ← Action Server を呼び出す
  bot respond weather
```

## Action Server への委譲

- `execute X` に遭遇すると、ランタイムは **Action Server** に処理を委譲
- Action Server は **LangChain の Tools & Chains** を実体として持つ
- 結果がフロー側の変数に格納され、続きの処理に使われる

## このステップの特徴

- **LLM 呼び出しは原則なし**（フロー実行自体は決定的）
- 必要なら `execute` 内で LLM を呼ぶこともできる（RAG など）
- 「**Colang が指揮、Action Server が実行**」という分業構造
