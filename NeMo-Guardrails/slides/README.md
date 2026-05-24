# スライド一覧(NeMo Guardrails 簡報・日本語版)

各ファイルが1スライドに対応。自由に編集してください。
編集後に `presentation.ja.html` に反映したい場合は、別途お知らせください。

## 目次

| # | ファイル | テーマ |
| --- | --- | --- |
| 1  | [01-title.md](01-title.md)                       | タイトル |
| 2  | [02-agenda.md](02-agenda.md)                     | アジェンダ |
| 3  | [03-background.md](03-background.md)             | 背景 — LLMの課題 |
| 4  | [04-prev-alignment.md](04-prev-alignment.md)     | 既存手法① モデル整合性 + 欠点 |
| 5  | [05-prev-prompting.md](05-prev-prompting.md)     | 既存手法② プロンプティング & CoT + 欠点 |
| 6  | [06-prev-dialogue.md](06-prev-dialogue.md)       | 既存手法③ タスク指向対話エージェント + 欠点 |
| 7  | [07-nemo-overview.md](07-nemo-overview.md)       | NeMo Guardrails の提案(ギャップを埋める) |
| 8  | [08-architecture.md](08-architecture.md)         | 全体アーキテクチャ |
| 9  | [09-arch-clients.md](09-arch-clients.md)               | アーキ詳細① クライアント層 (Server / Custom app / App config) |
| 10 | [10-arch-step1-input.md](10-arch-step1-input.md)       | アーキ詳細② Step 1: Input → Canonical form |
| 11 | [11-arch-step2-flow.md](11-arch-step2-flow.md)         | アーキ詳細③ Step 2: Match / Generate Guardrail Flow |
| 12 | [12-arch-step3-execute.md](12-arch-step3-execute.md)   | アーキ詳細④ Step 3: Execute Flow (Colang) |
| 13 | [13-arch-step4-output.md](13-arch-step4-output.md)     | アーキ詳細⑤ Step 4: Canonical form → Output |
| 14 | [14-arch-vector-search.md](14-arch-vector-search.md)   | アーキ詳細⑥ K-NN ベクトル検索 (AnnoyIndex) |
| 15 | [15-arch-action-server.md](15-arch-action-server.md)   | アーキ詳細⑦ Action Server (LangChain Tools & Chains) |
| 16 | [16-arch-integrations.md](16-arch-integrations.md)     | アーキ詳細⑧ 外部連携 (LLM / Local / External actions) |
| 17 | [17-eval-topical.md](17-eval-topical.md)         | 評価: トピカルレール |
| 18 | [18-eval-fact-hallu.md](18-eval-fact-hallu.md)   | 評価: ファクト/ハルシネーション |
| 19 | [19-conclusion.md](19-conclusion.md)             | 結論 |
| 20 | [20-limit-prog-vs-embed.md](20-limit-prog-vs-embed.md) | 制約: 程序可能 vs 組み込み |
| 21 | [21-limit-cost.md](21-limit-cost.md)             | 制約: コスト・遅延 |
| 22 | [22-broader-impact.md](22-broader-impact.md)     | 広い影響 |
| 23 | [23-summary.md](23-summary.md)                   | 一言まとめ |
