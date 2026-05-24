# 10.3 評価 — ファクトチェック / ハルシネーション

## ファクトチェック (MS-MARCO)
- (context, question, answer) 三つ組
- 負例は text-davinci-003 で「似ているが根拠なし」へリライト
- text-davinci-003 / gpt-3.5-turbo ともに **~80% 精度**

## ハルシネーション
- 「正答がない前提」の質問20件を作成
- 回避以外の生成は失敗扱い
- text-davinci-003: 単独では回避不可 → レール導入で **70%遮断**
- gpt-3.5-turbo: 単独65% → レール導入で **90%**

![Hallucination Rail](../figure/hallucination%20rail.png)

<!-- 図の説明 -->
- 横軸: モデル (text-davinci-003 / gpt-3.5-turbo)
- 縦軸: ハルシネーション質問を遮断できた割合 (%Intercepted)
- 青: モデル単独 (Model Alignment) / 緑: モデル + ハルシネーションレール
- text-davinci-003 は単独だと 0% しか防げないが、レール追加で 70% に到達
- gpt-3.5-turbo も 65% → 90% へ大幅改善し、レールが両モデルで有効に機能していることを示す
