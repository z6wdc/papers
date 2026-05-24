# 4. システム全体アーキテクチャ

![NeMo Guardrails Architecture](../figure/architecture.png)

## 全体構成（左から右へ）

**1. クライアント層（左端）**
- **User** が Server 経由で接続（Chatbot test UI をブラウザでホスト）
- もう一つの経路として、**Custom app** から App config を通じてランタイムに接続

**2. NeMo Guardrails ランタイム（中央の灰色のボックス）**

処理パイプラインは縦に4ステップで構成:

1. **Input → Canonical form**: ユーザー入力をcanonical formに変換
2. **Match/generate guardrail flow**: 該当する Guardrail フローをマッチング、または LLM で自動生成
3. **Execute flow (Colang)**: Colang スクリプトに従ってフローを実行 → **Action Server**（LangChain Tools & Chains）を呼び出す
4. **Canonical form → Output**: canonical formを最終的なボット応答に変換して返却

各ステップ横の **緑のドット（●）** は、その箇所で LLM 呼び出しが発生することを示す

**3. K-NN ベクトル検索（中央左）**

AnnoyIndex（インメモリ）で3種類のインデックスを保持:
- **Inputs** (user → c.form): 入力のcanonical formマッチング用
- **Guardrail flows** (c.form → Colang): フロー選択用
- **Outputs** (c.form → bot): 出力生成用

**4. 外部連携（右端）**
- **LLM services**: LangChain 経由で LLM API を呼び出し
- **Local actions & tools**: ローカル実行のツール
- **External actions & tools**: Zapier などの外部サービス

## 重要なポイント

- LLM との間に**プロキシ**として挟まる構造で、入出力の両方で検閲・誘導が可能
- 「canonical form」を中継ハブとし、自然言語の揺らぎをベクトル検索で吸収
- LLM 呼び出しが**3箇所**（入力解釈・フロー生成・出力生成）に分散しているのが特徴
