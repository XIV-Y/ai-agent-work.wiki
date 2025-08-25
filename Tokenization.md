# Tokenization（トークン化）

入力されたテキストを機械学習モデルが処理できる小さな単位（トークン）に分割し、各トークンに固有の番号を付与する基本的な前処理プロセス。

日本語は英語よりもトークン効率が悪い傾向がある。（一般的な英語のテキストでは、1トークンは約4文字に相当する。）多くのAIモデルのトークナイザーは英語を中心に設計されており、英語のテキストで最適化されている。また、英語と比べた日本語自体の語彙の多様性も影響している。

## モデル別トークナイザー

各モデルは異なるトークナイザーを使用しているため、結果も異なる。

```
**トークン化サンプル**

// 日本語

こんにちは。今日は美しい秋の日で、街路樹の葉が鮮やかな赤や黄色に染まっています。公園を散歩していると、子どもたちが楽しそうに落ち葉を集めて遊んでいる姿が見えました。涼しい風が頬を撫でて、とても心地よく感じます。このような穏やかな午後は、日常の忙しさを忘れて自然の美しさを味わう絶好の機会です。季節の変化を肌で感じながら、ゆっくりと時間が流れていくのを楽しんでいます。家に帰ったら温かいお茶を飲みながら、今日の素敵な思い出を振り返りたいと思います。

// 英語

Hello. Today is a beautiful autumn day, with the street trees painted in vibrant reds and yellows. While walking through the park, I saw children happily gathering and playing with fallen leaves. The cool breeze caresses my cheeks, feeling very pleasant. Such peaceful afternoons are perfect opportunities to forget daily busyness and appreciate nature's beauty. I'm enjoying the slow passage of time while feeling the seasonal changes with my skin. When I return home, I plan to drink warm tea while reflecting on today's wonderful memories.
```

### OpenAI（GPT-4o）

```
// 日本語

Tokens: 181
Characters: 223


// 英語

Tokens: 101
Characters: 542
```

### Claude（Sonnet 4）

```
// 日本語

Tokens: 231
Characters: 223


// 英語

Tokens: 110
Characters: 542
```
