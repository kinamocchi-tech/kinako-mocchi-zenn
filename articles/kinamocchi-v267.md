---
title: 同じGPUで20倍差！ローカルLLMは「無料」より「選び方」だった【解説記事】
emoji: 🤖
type: tech
topics:
- voicevox
- ai
- ollama
- vllm
- lmstudio
published: false
---

# 同じGPUで20倍差！ローカルLLMは「無料」より「選び方」だった

:::message
この記事は2026年10月24日時点の情報をもとに書いています。
:::

> 🐹🦜 **この記事に登場する2匹**
>
> - 🐹 **もっちー** （ハムスター）… AI はまだ勉強中。「それどういうこと？」と素朴に質問する生徒役
> - 🦜 **きなこ** （セキセイインコ）… AI で調べものをこなす解説役。やさしく深掘りして教える先生役
>
> この記事は2匹の掛け合い形式で書いています。発言の先頭にいる絵文字＋名前が話者です。

## この記事で分かること

- 🐹 もっちー：ねえきなこ、最近よく聞く「ローカルAI」ってさ、要するに無料でChatGPTみたいなの動くってことでしょ？
- 🦜 きなこ：その前にひとつ、数字だけ見てほしいの。同じモデル、同じGPU、なのに片方は毎秒793トークン
- 🐹 もっちー：え、待って。793と41って……ほぼ20倍だよね。同じモデルで？
- 🐹 もっちー：じゃあ何が違うの。裏で誰かがひまわりの種でも運んでるの？

## ランタイム4種の棲み分け——入口はOllama、本番はvLLM

![Four sticky notes attached one by one around the quadrant map: "1. just run it", "2. click, no terminal", "3. serve many users", "4. answer from my docs" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/021.png)
- 🦜 きなこ：名前は後回しにするね。やりたいことは、とりあえず動かす、画面で気軽に触る、大人数に同時に配る、手持ちの資料に答えさせる。この4つ
![An Ollama card is added to the bottom-left quadrant (CLI x single user), card body reading "one-line pull and run" and "OpenAI-compatible API on port 11434" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/023.png)
- 🦜 きなこ：一つ目がOllama。モデルを動かす土台、いわゆるランタイムだね。コマンド一行で動かせて、OpenAI互換のAPIがポート11434で立つの
![An LM Studio card is added to the bottom-right quadrant (GUI x single user), card body reading "desktop GUI" and "one-click GGUF download from Hugging Face" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/025.png)
- 🦜 きなこ：そう、その理解で合ってるよ。だからOllamaは開発者の入口なの。二つ目がLM Studio、こっちは画面で完結するの
![Red annotations overlay the LM Studio card: "core app is closed source" and "single-user design, no team rollout" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/027.png)
- 🦜 きなこ：入口としてはね。ただ本体は中身が非公開で、一人で使う前提の作りなの。チームに配る設計にはなってないんだよ
![A vLLM card is added to the top-left quadrant (CLI x production multi-user), card body reading "production serving", "high throughput", "complex setup" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/029.png)
- 🦜 きなこ：三つ目のvLLM。本番のサービスで大人数にまとめて配るための高性能エンジンで、設定の手間は一番重いの
![An AnythingLLM card is added to the top-right quadrant (GUI x production multi-user), card body reading "RAG: search your docs first" and "runs on top of Ollama / LM Studio", completing all four quadrants (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/031.png)
- 🦜 きなこ：四つ目がAnythingLLM。資料を先に探してから答えるRAGの層で、下にOllamaやLM Studioを敷いて使うの

## 20倍差の正体——PagedAttentionと「同時実行」という前提

![A horizontal strip of gray memory blocks being filled with colored blocks of mismatched sizes, leaving scattered white gaps. No text labels](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/033.png)
- 🦜 きなこ：もっちー、巣箱にひまわりの種をしまうときね。大きい粒と小さい粒が混ざったまま詰めると、あちこちに隙間できない？
![The same fragmented block strip labeled "GPU memory" with the gaps highlighted in red (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/035.png)
- 🦜 きなこ：実はGPUのメモリでも、まったく同じことが起きてるの。会話の途中経過を置いておく場所が、その虫食い状態になる
![Each block turns into a stack of note sheets that grows thicker as the conversation continues, labeled "KV cache" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/036.png)
- 🦜 きなこ：その途中経過はKVキャッシュって呼ばれてて、会話が長くなるほど太っていくの。読んだ内容を書き足すメモの束だと思って
![The wasted regions of the fragmented strip fill with red and a large caption reads "60-80% wasted" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/038.png)
- 🦜 きなこ：そう。しかも昔のやり方だと、そのメモ用に先に押さえた場所の60から80パーセントが、使われないまま無駄になってたの
![A large term card in the center of the screen reading "PagedAttention" with a small subtitle "vLLM" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/040.png)
- 🦜 きなこ：でしょ。この名前のなかった無駄を潰すために生まれた仕組みに、ちゃんと名前がついてるの。PagedAttentionっていうんだよ
![The fragmented strip splits into uniform page-sized units that slot into the scattered gaps until almost no gaps remain. Only page numbers shown, no words](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/041.png)
- 🦜 きなこ：やることは単純で、種を全部おなじ大きさの小袋に分けて、空いてる棚へばらばらに置くの。連続した空きを探さなくていい

## VRAM別・実際に何が載るのか——Q4_K_Mという現実解

![A GPU board illustration with the memory chips highlighted, labeled "VRAM (video memory)" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/055.png)
- 🦜 きなこ：むしろそこが本題なの。載るか載らないかを決めてるのは、グラボの中のVRAMっていうメモリなんだよ
![An oversized open book overflowing a small desk, desk labeled "VRAM = your desk" and book labeled "the model" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/057.png)
- 🦜 きなこ：グラボ専用の作業机だと思って。モデル全体をその机に広げられないと、そもそも動かせないの
![A before/after photo compression diagram where the image looks identical but the file size drops sharply, caption "Quantization = JPEG for model weights" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/058.png)
- 🦜 きなこ：でも今のモデルは机に乗りきらないの。そこで使うのが量子化。写真をジェイペグで軽くするみたいに、数字を粗くする技なんだよ
![A two-bar file size comparison: long bar "FP16: 15,317 MiB" and short bar "Q4_K_M: 4,685 MiB", with a large "-69.4%" callout and subtitle "Llama-3.1-8B" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/060.png)
- 🦜 きなこ：そこが面白いの。Q4_K_Mっていう定番設定だと、モデルのファイルは約69.4%も小さくなるんだよ
![An accuracy comparison table with only the first row shown: header "GSM8K (grade-school math)", cells "FP16: 77.63%" and "Q4_K_M: 77.41%", delta column "-0.22 pt" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/062.png)
- 🦜 きなこ：小学生レベルの算数テストGSM8Kだと、圧縮前が77.63%で圧縮後が77.41%。差は0.22ポイントなの
![The same accuracy table with a second row added: header "MMLU (broad knowledge)", cells "FP16: 63.50%" and "Q4_K_M: 62.43%", delta column "-1.07 pt" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/064.png)
- 🦜 きなこ：そういうこと。幅広い知識を測るMMLUでも、63.50%が62.43%。1ポイントちょっとの差で収まってるの

## 何を動かす？——Qwen3系とライセンスの落とし穴

![A Qwen3 lineup table fades in, left column dense models and right column MoE models, header reading "Qwen3 lineup - 6 dense + 2 MoE" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/071.png)
- 🦜 きなこ：白状すると、私、最初はQwen3って名前が付いてるものを全部いっしょくたにして覚えてたんだよ
- 🦜 きなこ：数字が違うだけでしょ、って雑にまとめて、あとでもっちーの前で思いっきり恥をかいたことがあるの
![The dense rows of the lineup table light up one by one, labeled "Dense: 0.6B / 1.7B / 4B / 8B / 14B / 32B" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/074.png)
- 🦜 きなこ：まず数から整理するね。Qwen3の密なモデルは0.6B・1.7B・4B・8B・14B・32Bの6種類なんだよ
![The MoE rows light up, labeled "MoE: 30B-A3B / 235B-A22B (flagship, Apr 29 2025)" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/075.png)
- 🦜 きなこ：そこにMoEっていう別型が2種類。30B-A3Bと、2025年4月29日公開の旗艦235B-A22Bだよ
![A horizontal bar chart appears with the first bar growing, labeled "Qwen3-Coder - 69.6%" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/077.png)
- 🦜 きなこ：覚えなくて大丈夫。大事なのは性能のほう。Qwen3-CoderはSWE-Bench Verifiedで69.6%なの
![A second bar is placed alongside, labeled "Claude Sonnet 4 - 70.4% (gap: 0.8pt)" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/078.png)
- 🦜 きなこ：比較対象のClaude Sonnet 4が70.4%だから、差は0.8ポイント。オープンモデルでは首位なんだよ

## 無料の代償——コンシューマーGPUは半年から1年遅れる

- 🦜 きなこ：いい引っかかり方だね。まさにそこなの。その答えが、ローカルLLMがこっそり払ってる代償なんだよ
![A two-line chart where the local-model line trails the frontier line by a shifted time gap, labeled "frontier" and "local (single consumer GPU)" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/092.png)
- 🦜 きなこ：単一のコンシューマーGPU一枚で動くオープンモデルはね、いちばん先を走ってるAIに、平均で6〜12か月遅れてるの
![A horizontal bar chart of lag months reading "GPQA-Diamond: 7.4 months" and "MMLU-Pro: 7.3 months" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/094.png)
- 🦜 きなこ：測り方で幅が出てね。博士級の難問を解かせるGPQA-Diamondで7.4か月、大学レベルの総合学力テストMMLU-Proで7.3か月
![Two more bars are added reading "AA Intelligence Index: 6.3 months" and "LM Arena Elo: 12.4 months", with the 6-12 month band highlighted (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/095.png)
- 🦜 きなこ：総合指数のIntelligence Indexだと6.3か月。人間の投票で強さを決めるLM Arenaのスコアは、いちばん長くて12.4か月なの
![Two capacity meters that stop at their limits, labeled "RTX 4090: about 27B" and "RTX 5090: about 40B" (render text verbatim, English only)](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/097.png)
- 🦜 きなこ：しかもね、載せられるサイズのほうにも天井があるの。理論上はRTX 4090で約27B、RTX 5090で約40Bまで
- 🦜 きなこ：まあまあ。そこで切り捨てないでほしいな。その差ね、遅れっぱなしじゃなくて今まさに詰まってきてるの

## まとめ

![画面中央に縦並びの空フローチャート枠が3つ出現（①②③の番号だけ・中身は灰色ブランク）。枠が上から順に0.5秒差でフェードイン](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/107.png)
- 🦜 きなこ：よし、最後に3ステップでまとめるね。今日話したこと、全部この順番に畳めるんだよ
![3つの空枠から文字がパラパラ落ちて消える簡易アニメ（3秒）→ 枠だけが残り、①の枠に白い光の縁取りが点灯して次を待つ](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/108.png)
- 🐹 もっちー：3ステップ？待って、並べるだけはやめて。ぼく、リストにされると全部こぼれるんだよ
![①の枠に「VRAMを確認」の文字が打ち込まれて点灯（3秒）→ その右横に冒頭で使った793 vs 41の棒グラフがスライドインし、41側が赤くフラッシュ](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/109.png)
- 🦜 きなこ：ステップ1は、自分のGPUのVRAMを見ること。冒頭の793対41って数字、あれ同時実行したときの差なの
![グラフ群が左へ縮小退避（3秒）→ ②の枠に「Q4_K_Mでサイズ逆算」が点灯し、右に「7B → 約4.2GB」の矢印図が1本だけ描かれる](https://pub-2687e67855c941a0a1a9e1ad51ffc967.r2.dev/images/V267/111.png)
- 🦜 きなこ：そう。単独なら両方130〜180 tok/s で横並び。じゃあステップ2、Q4_K_Mでサイズを逆算する。7Bなら約4.2GBなんだよ
