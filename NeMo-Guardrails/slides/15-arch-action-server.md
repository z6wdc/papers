# 11. Action Server — LangChain Tools & Chains

ランタイムから**副作用を伴う処理**を切り出すための実行サブシステム。図中央右の「Action Server」ボックスが該当。

## 役割

- Colang フローの `execute <action>` を受け取って実行
- 結果を Colang 側の変数として返す
- ランタイム本体は**対話制御**に集中、外部呼び出しは Action Server が引き受ける**分離設計**

## 実装基盤: LangChain

- **Tools**: 関数として登録した1回限りの呼び出し（API、計算、検索 など）
- **Chains**: 複数 LLM 呼び出しや前処理/後処理を**組み合わせた処理**
- 既存の LangChain エコシステム（数百のツール統合）をそのまま流用可能

## 接続先（図の右側）

Action Server が叩く先は **3種類**:

1. **LLM services** — LangChain 経由で OpenAI、Anthropic、HuggingFace 等
2. **Local actions & tools** — ローカル関数、DB クエリ、ファイル操作
3. **External actions & tools** — Zapier 等の外部 SaaS

## 設計上のメリット

- カスタムアクションは **Python で自由に定義** → エンタープライズ統合がしやすい
- Action Server をリモート分離すれば、**権限管理・監査**もしやすい
- ランタイムのコア（Colang インタプリタ）が肥大化しない
