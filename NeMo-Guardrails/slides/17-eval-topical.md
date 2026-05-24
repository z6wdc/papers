# 10.1 評価 — トピカルレール (Banking dataset)

- NLUデータセット (Casanueva et al., 2022) を Colang アプリに変換
- テスト: **77意図 × 231サンプル**

![Performance of topical rails on Banking](../figure/Performance%20of%20topical%20rails%20on%20Banking.png)

- **Next step / flow** 段階を加えると全モデルで精度が向上 (青→赤)
  - text-davinci-003: 77% → **83%** (+6pt)
  - gpt-3.5-turbo: 38% → **45%** (+7pt)
  - falcon-7b-instruct: 70% → **76%** (+6pt)
  - llama2-13b-chat: 76% → **77%** (+1pt)
- text-davinci-003 が最高精度 (83%)、小型OSSモデルも70%台に到達

> ⚠️ 本図は **canonical form 段階** と **next step 段階** の比較のみで、
> **rail なし (素のLLM応答) のベースライン値は論文に記載されていない**。
> したがって canonical form 自体の効果は本図からは厳密には判定不可。

## 得られた知見
- 3ステップ(canonical form→次ステップ→応答)の**各段が性能向上に寄与**
- 各canonical formにつき**k ≥ 3 サンプル**をベクトルDBに置くと良い
