---
title: Copilot・Claude Code・Cursor、月いくらかかる？用途別の選び方【解説記事】
emoji: 💻
type: tech
topics:
- voicevox
- ai
- githubcopilot
- claudecode
- cursor
published: true
---

<!-- グラレコ:graphreco -->
![Copilot・Claude Code・Cursor、月いくらかかる？用途別の選び方【解説記事】｜グラレコ要約](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/V316_graphreco.png)

# Copilot・Claude Code・Cursorは使い放題？追加料金がかかる本当の境界線

> 🐹🦜 **この記事に登場する2匹**
>
> - 🐹 **もっちー** （ハムスター）… AI はまだ勉強中。「それどういうこと？」と素朴に質問する生徒役
> - 🦜 **きなこ** （セキセイインコ）… AI で調べものをこなす解説役。やさしく深掘りして教える先生役
>
> この記事は2匹の掛け合いを書き起こした形式です。発言の先頭にいる絵文字＋名前が話者です。

:::message
📺 この記事は YouTube「きなこもっちーのテック深掘り」の動画解説記事です。
動画はこちら: [Copilot・Claude Code・Cursorは使い放題？追加料金がかかる本当の境界線](https://www.youtube.com/watch?v=7MZ331t7c3Q)
:::

:::message alert
**公開前の補足（2026年12月28日に公式ページで確認）**

- Cursor は2026年11月30日に「Grok Build」へ名称変更されました。この記事の「Cursor」は現在の Grok Build を指します。週ごとのリセットは新プランの説明で、旧プランは請求サイクルに合わせて月ごとに戻ります
- GitHub Copilot の Business と Enterprise は、追加利用が初期設定で有効です。付与分で止めたい場合は、管理者側の設定が必要です
- ChatGPT Business の最低席数は、OpenAI のヘルプと料金ページで表記が分かれています
- 本文の会話にある料金や条件は、2026年11月2日に確認した内容です
- 料金は国や通貨で異なる場合があります。申し込みの前に公式ページで確認してください
:::
@[youtube](7MZ331t7c3Q)

## この記事で分かること

- 🐹 もっちー：ねえきなこ、AIコーディングツールって、月額を払えば使い放題でしょ？
- 🐹 もっちー：えっ、ほな使えば使うほど、お金が増えていくん！？
- 🐹 もっちー：じゃあ、どこから払う額が増えるの？
- 🦜 きなこ：上限がどこで来て、超えたら止まるのか払い続けるのか。今日はそこを、ツールごとに並べて見ていくね

## Copilotは何で数えるようになったのか

![従量課金＝質問1回ごとにいくら？](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/011.png)
- 🐹 もっちー：でもさ、従量課金って結局、質問1回ごとにいくら、ってことでしょ？
- 🦜 きなこ：そう思うよね。もともとCopilotは、1回のやり取りを1単位として数えてたから
![図：premium request units（回数で数える）→ GitHub AI Credits（トークンの量で数える）](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/013.png)
- 🦜 きなこ：でも6月1日からは、その回数の単位をやめて、GitHub AIクレジットに置き換えたの
- 🐹 もっちー：クレジットって、ポイントみたいなもの？ 1つでいくらなの？
![1 AI credit = $0.01（100クレジット＝1ドル）](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/015.png)
- 🦜 きなこ：1クレジットが0.01ドル。つまり、100クレジットで1ドルなの
![図：消費クレジット＝（入力＋出力＋キャッシュのトークン数）×モデルごとの単価](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/018.png)
- 🦜 きなこ：入力と出力、それにキャッシュしたトークンの数に、モデルごとの単価をかけるの

## 補完だけの人とエージェントを回す人

![補完とエージェント、なぜ片方だけ無制限？](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/028.png)
- 🐹 もっちー：補完は無制限って言ってたけど、エージェントと何が違うの？ なんで片方だけタダなの？
![2列比較：コード補完・Next Edit suggestions＝クレジット対象外／チャット・エージェント＝クレジットを消費](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/029.png)
- 🦜 きなこ：補完は、打ってる途中で続きを出してくれるもの。次に直す場所を出すNext Edit suggestionsも同じ扱いなの
- 🦜 きなこ：この2つは、有料プランなら無制限。無料のFreeプランは、補完が月2,000回までなんだよ
- 🐹 もっちー：で、なんで補完だけ外してあるの？
- 🦜 きなこ：公式の説明を読んでも、理由までは見つからなかったの。決まりとしてそうなってる、ってところまでだね
![計算（仮定）：月3,000クレジット消費 − 付与1,500 ＝ 超過1,500](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/037.png)
- 🦜 きなこ：たとえば1か月に3,000クレジット使ったとする。Proの付与は1,500だから、はみ出すのは1,500クレジット

## Codex・Claude Code・Cursorの上限の単位

![月額を払っているのに、使えなくなるのはなぜ？](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/046.png)
- 🐹 もっちー：飼い主が夜中に、月額を払ってるのに『今日はもう使えない』ってぼやいてたよ。あれ、なんで？
![カード：Codex ＝ ChatGPT のプランに含まれる／5時間ごとの目安の上限（週ごとの上限がかかる場合も）](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/047.png)
- 🦜 きなこ：それは時間の窓の上限かもね。CodexはChatGPTのプランに入っていて、5時間ごとの目安の上限に、週ごとの上限がかかることもあるの
![表：Codex（ChatGPT）Go $8／Plus $20／Pro $100〜（Pro は5時間上限なし）](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/048.png)
- 🦜 きなこ：個人向けは、Goが月8ドル、Plusが20ドル。Proは100ドルからで、Proには5時間の上限が無いんだよ
- 🦜 きなこ：上限を超えて使う分は、Codexもトークン単価のクレジットで数えるの。違うのは、上限が時間の窓で区切られてるところ
![カード：上限の単位 Copilot＝月ごと／Codex＝5時間ごとの目安（週ごとの上限がかかる場合も）／Claude Pro・Max＝5時間ごと＋週ごと](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/051.png)
- 🦜 きなこ：そう。私はこれを、上限の単位って呼んでる。ClaudeもProとMaxは、5時間と週の2段構えなの
![図：Claude のチャットと Claude Code が同じ利用枠を共有](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/052.png)
- 🦜 きなこ：しかもClaudeは、チャットとClaude Codeで、同じ枠を使うんだよ

## チームで払うと何が変わるか

![チームで使うと、どこが一番違う？](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/063.png)
- 🐹 もっちー：ねえ、ここまでは1人で使う話でしょ？ 会社のチームで使ったら、どこが一番変わるの？
![図：Copilot 組織向け ライセンスごとのクレジットを請求単位でまとめて共有](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/064.png)
- 🦜 きなこ：一番は、クレジットを分け合うところ。Copilotはライセンス1つごとにクレジットが付いて、まとめて使えるの
![計算：Business 1人1,900クレジット × 100人 ＝ 190,000 を共有](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/065.png)
- 🦜 きなこ：Businessなら標準で1人あたり月1,900。100人なら190,000を、全員で共有する計算なんだよ
- 🦜 きなこ：ClaudeのTeamも、Standardの席は、年払いで20ドル、月払いで25ドルだよ
![図：ChatGPT Business プランの上限 → 超えた分はワークスペースの共有クレジットから](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/070.png)
- 🦜 きなこ：ところが、違うのは超えたあとなの。ChatGPTのBusinessは、まずプランの上限を使って、超えた分を共有のクレジットから引くの
![付与を超えたあと　Copilot＝自分で決めた予算の範囲で上乗せ／ChatGPT Business＝共有クレジットから引き、空なら停止／Codex専用席＝1回目からクレジットを消費](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/071.png)
- 🦜 きなこ：そのクレジットは買うかどうかが任意で、空っぽなら機能が止まる。Codex専用の席は、1回目からクレジットを使うんだよ

## まとめ

![保存版の早見表：①補完が中心＝月額で選ぶ ②エージェントを毎日＝上限の単位と超えた後で選ぶ ③チーム＝共有クレジットの扱いで選ぶ](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/076.png)
- 🦜 きなこ：まとめるね。補完が中心なら、月額の安さで選んでいいの。Copilotの補完はクレジットを使わないから
- 🦜 きなこ：エージェントを毎日回すなら、上限が月か週か5時間か、超えたら止まるのか足されるのかで選ぶといいんだよ
- 🦜 きなこ：チームなら、クレジットの分け合い方と、空になったときの扱いを見てね。値段は11月2日に公式で確かめたドル建てだよ
![イラスト：使用量（usage）ページを開いて、今月の消費量と追加課金の上限を確認](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V316/080.png)
- 🦜 きなこ：チャンネルのお金を見てる私からの提案。今日から1個だけ試すなら、使ってるツールの使用量のページを開いてみて

## 参考（公式ページ）

- [GitHub Copilot の課金（個人向け）](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing)
- [GitHub Copilot の課金（組織向け）](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)
- [ChatGPT・Codex の料金](https://learn.chatgpt.com/docs/pricing)
- [ChatGPT Business の概要](https://help.openai.com/en/articles/8792828-chatgpt-business-overview)
- [Claude の料金](https://claude.com/pricing)
- [Claude Code を有料プランで使う](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)
- [Grok Build への名称変更](https://grok.com/news/cursor-is-now-grok-build)
- [Grok Build の利用上限](https://grok.com/help/models-and-usage/usage-limits)

---

**迷ったら、きなこもっちー**。AI の新しい発表を「使う・任せる・乗り換える・様子見」で整理して、X と Bluesky にも流しています → [X](https://x.com/kinamocchi_tech) / [Bluesky](https://bsky.app/profile/kinamocchi-tech.bsky.social)

*ハムスターのもっちーとセキセイインコのきなこの掛け合い形式でテックを深掘りする YouTube チャンネル。*
*チャンネル登録はこちら: https://www.youtube.com/@kinamocchi_tech*