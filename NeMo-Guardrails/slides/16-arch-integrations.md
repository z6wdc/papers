# 12. 外部連携 — Tools & Service Integrations

アーキテクチャ図の**右端**、ランタイムから外側に伸びる3本の矢印。NeMo Guardrails を**実環境に接続**する出口。

## ① LLM services

- ランタイムから **LangChain 経由** で呼び出す（図の Step 1/2/4 の緑のドット ●）
- 抽象化により、OpenAI / Anthropic / Cohere / HuggingFace / ローカル LLM を**差し替え可能**
- ベンダーロックインを避けられる設計

## ② Local actions & tools

- **ローカル実行**の Python 関数や社内ライブラリ
- 例: DB クエリ、ファクトチェック用の検索、社内 RAG、計算
- Action Server の同一プロセス（あるいは隣接プロセス）で実行
- **低遅延・低コスト**で、機密データを外に出さずに済む

## ③ External actions & tools（例: Zapier）

- 外部 SaaS の連携。Zapier、Make、Slack 通知、メール送信、CRM 更新 など
- 「LLM 応答が条件を満たしたら**実世界アクションを起こす**」用途
- **副作用が大きい**ため、Guardrail で前段チェックする価値が特に高い

## 設計の意味

- Guardrail は単なる**入出力フィルタではない**
- LLM の判断結果を**安全に実世界に橋渡し**する制御層として機能
- → ここまでが図全体（4. システム全体アーキテクチャ）の俯瞰
