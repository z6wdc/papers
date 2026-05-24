# 2. 既存手法① — モデル整合性(Model Alignment)

## どんな手法か
- 指示チューニング (Wei et al., 2021) や RLHF (Ouyang et al., 2022; OpenAI, 2023) で、LLMの学習段階に直接guardrailを「焼き込む」
- 有用性の向上 と 有害性の低減 が主目的

### RLHF(Reinforcement Learning from Human Feedback)
1. 1つのプロンプトに対しLLMに複数の応答を生成させる
2. **人間ラベラー**が「どちらがより好ましいか」順位付け
3. その嗜好データから報酬モデルを学習 → **PPO** 等でLLMを微調整
   - **PPO**(Proximal Policy Optimization, Schulman et al., 2017):強化学習アルゴリズム。方策の更新幅をクリップし、1ステップで大きく変わりすぎないようにする = 学習が安定

### RLAIF(Reinforcement Learning from AI Feedback) (Bai et al., 2022b)
- 人間の代わりに**別のLLM**が「憲法(constitution)」に基づいて嗜好を判定
- 人手不要で**低コスト・大規模化**が可能(Constitutional AI)

## ⚠ 欠点
- **ランタイムで変更できない** — rail変更には再学習が必要
- railごとに**大規模な人手アノテーション**が必要
  - 例:「政治回避」「医療助言禁止」を追加するごとに、それぞれ数千件規模の好み(preference)データを別途収集 → 再学習が必要
- アプリ固有のルール(例:この銀行は土日も対応)は埋め込みづらい
- LLMプロバイダー(OpenAI等)依存で、開発者が制御できない
