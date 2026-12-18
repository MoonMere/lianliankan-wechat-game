<details name="lang">
<summary><kbd>English</kbd></summary>

# Granny Loves Games (外婆爱游戏)

A WeChat mini game in a retro print style that recreates the classic animal tile matching game, with nothing to pay for.

<table>
  <tr>
    <td align="center"><img src="images/01_board.png" width="175" alt="Active game board of Granny Loves Games"></td>
    <td align="center"><img src="images/03_auto_reshuffle.png" width="175" alt="Prompt shown when no valid pairs remain"></td>
    <td align="center"><img src="images/04_time_up.png" width="175" alt="Time up screen with play again button"></td>
    <td align="center"><img src="images/05_loading_screen.png" width="175" alt="WeChat mini game loading screen with 8+ age rating"></td>
  </tr>
  <tr>
    <td align="center">An active board of animal tiles with one tile selected at the top left, a pause button and timer bar at the top, and 提示 (Hint) and 重新排一下 (Reshuffle) at the bottom.</td>
    <td align="center">When no matching pairs remain, the banner above the board reads 没有能连的了，帮你重新排一下 (No moves left, reshuffling for you).</td>
    <td align="center">When time runs out, the board dims and shows 不要紧，重新来 (No worries, try again) above a 重来 (Play Again) button.</td>
    <td align="center">The loading screen in WeChat, showing 外婆爱游戏 in the middle with the WeChat mini game label and 8+ age rating below.</td>
  </tr>
</table>

- **A tile matching game with no ads, made for my grandmother**, live since August 2026. Search 外婆爱游戏 in WeChat to play
- **Claude Code wrote all the code and automated tests**, 663 tests in total, all passing
- **I handled testing on real phones and submission for release**, and also set the requirements and chose the visual style

## Classic rules my grandmother knows, with no ads and no level numbers

My grandmother has played tile matching games for over ten years, and the old game on her phone was full of ads that were easy to tap by mistake and that she could not close. I built this WeChat mini game on the classic rules she knows: tap two matching animals to clear them, the line joining them can turn at most twice, and the board must be cleared before the timer bar runs out, or the round is lost. The game has no ads and nothing to buy. 提示 (Hint) and 重新排一下 (Reshuffle) are free and unlimited, with no ads to watch for more time, and when no pairs can be matched, the board reshuffles itself. There are no level numbers either, because my grandmother does not care about having over a thousand levels.

## I set the requirements, tested every build on my iPhone and handled the release, and Claude Code wrote the code

- **Setting the requirements and choosing the style:** The requirements were mine: a tile matching game with no ads for my grandmother, the rules of her old game, and no level numbers. Putting 重新排一下 (Reshuffle) right next to 提示 (Hint), one tap away, was my idea. AI made mockups of the full screen in three styles, and I chose the current retro print style.
- **Every build tested on my own iPhone before it passed:** I set the button sizes and positions, the pause button size and the thickness of the timer bar one by one, looking at screenshots from my phone.
- **Bringing my grandmother's feedback back into the game:** After I sent her version 0.1.2 to try, she said the tiles were hard to see. I compared screenshots from her phone with screenshots of her old game one by one and found two causes: the colours were not bright enough, with too little contrast between light and dark, and the old game had clearer gaps between tiles and smaller rounded corners. AI made four options based on those two points, and I picked one from the images and adjusted it over two more rounds. After I sent her 0.1.3, she said the tiles were clear and the game felt good to play.
- **Handling registration, filing and submission for release myself:** I registered in the WeChat console, completed the individual developer filing and submitted the game for release myself, while AI only looked things up and told me what to fill in. With the age rating set to 8+, the game passed review. After launch I opened the game myself, saw that 转发 (Forward) in WeChat's top right menu was greyed out, and asked AI to fix it, and version 0.1.6 turned forwarding on. I wrote the share card title 没有广告，不费流量，完全免费的连连看 (No ads, barely uses data, a completely free tile matching game) and chose the card image.

Claude Code wrote all the code and 663 automated tests in TypeScript with the Cocos Creator 3.8 game engine, and all of them passed when run again on 5 December 2026. After every code change, the full test suite runs and then 500 games are simulated in a row, and the results must match the previous run exactly before the change counts as leaving the difficulty untouched.

## AI could not see the buttons were off centre, so I ran an experiment

On 22 July 2026, three builds made from the chosen mockup all failed my check on my iPhone, although AI had reported that those positions already matched the mockup. On the third build, after I pointed to the two bottom buttons and the pause button at the top left, AI measured them and within minutes found that the two bottom buttons, as a group, sat 34 points too far to the right (81.7 of space to the left of 提示 (Hint), and only 13.3 to the right of 重新排一下 (Reshuffle)).

To test whether AI can see a shift in position by eye, I designed an experiment: open a fresh conversation with no project files, give it only the mockup and the screenshot, and ask it to find the differences. I ran it once myself. The fresh conversation spotted differences in size and line thickness, and missed the shift of the button group. A conversation rechecking this for me then had three fresh agents run the same test with no hints at all, and none of the four runs caught the shift. After this, positions and sizes on screen were trusted only when a program had measured them. On 28 July I ran a second test: I sent a fresh conversation an image showing the new build and the mockup side by side and said only 'spot the differences'. It reported five differences, and once each one was measured, two held up: the gaps between tiles were too faint, and the two bottom buttons were too big. From then on, visual checks became two fixed steps: first a fresh conversation with no project background only lists the differences it sees, then a program measures each item it reports as numbers.

## The name leaves out 连连看 (tile matching) so an individual developer could pass review

The name Granny Loves Games (外婆爱游戏) was chosen to pass WeChat review. If a game's name contains a generic game word such as 连连看 (tile matching), WeChat asks for a publishing licence, a trademark or screenshots of a version already released. An individual developer has none of the three, so the game got a name without a category word, and it passed review.

## Acknowledgements

- Animal icons: Google [Noto Color Emoji](https://github.com/googlefonts/noto-emoji), Apache License 2.0
- Font: Noto Serif SC, SIL Open Font License
- Sound effects: [Kenney](https://kenney.nl), CC0

</details>

<details name="lang" open>
<summary><kbd>中文</kbd></summary>

# 外婆爱游戏

一款复古印刷风格的微信小游戏，复刻经典的动物连连看玩法，没有任何付费内容。

<table>
  <tr>
    <td align="center"><img src="images/01_board.png" width="175" alt="外婆爱游戏对局棋盘"></td>
    <td align="center"><img src="images/03_auto_reshuffle.png" width="175" alt="没有可连方块时的提示画面"></td>
    <td align="center"><img src="images/04_time_up.png" width="175" alt="时间到后的重来提示"></td>
    <td align="center"><img src="images/05_loading_screen.png" width="175" alt="微信小游戏加载画面"></td>
  </tr>
  <tr>
    <td align="center">对局中的动物方块棋盘，左上角已选中一格，上方是暂停键和时间条，底部是「提示」和「重新排一下」。</td>
    <td align="center">没有能连的方块时，棋盘上方提示「没有能连的了，帮你重新排一下」。</td>
    <td align="center">时间到后棋盘变暗，上方显示「不要紧，重新来」，下方是「重来」按钮。</td>
    <td align="center">微信里打开时的加载画面，中间是「外婆爱游戏」，底部是微信小游戏字样和 8+ 适龄提示。</td>
  </tr>
</table>

- **为外婆做的无广告连连看**，2026 年 8 月已上线，微信搜游戏名即可玩
- **Claude Code 写了全部代码和自动测试**，自动测试共 663 条，全部通过
- **我负责真机验收和提审上线**，也提需求、挑定画面风格

## 去掉广告和关卡号，照外婆熟悉的老规则做一款连连看

外婆玩连连看十几年，手机里原来那款广告太多，很容易误点，她又不会关。我照她熟悉的老规则做了这款微信小游戏：点两个一样的动物就能消掉，连线最多拐两个弯，要在时间条走完前清空棋盘，时间到算输。游戏里没有广告，也没有要花钱买的东西。「提示」和「重新排一下」免费、不限次数，不用看广告续命，棋盘上没有能连的方块时还会自动重排。游戏也不设关卡号，外婆根本不在乎那一千多个关卡。

## 我定需求、做真机验收、办完上线，Claude Code 写代码和测试

- **提需求，挑定画面风格**：做一款没有广告的连连看、玩法照外婆原来那款复刻、不设关卡号，这几样要求是我提的。把「重新排一下」放到「提示」旁边、点一下就能用，是我的主意。AI 先做了三种风格的整屏样稿，我选定了现在这种复古印刷风。
- **每一版都在我自己的 iPhone 上验过才算过**：按钮大小和位置、暂停键尺寸、时间条粗细，都是我看着真机截图一项项定的。
- **把外婆试玩的反馈带回来改**：0.1.2 发给外婆试玩后，她说格子看不清。我把她手机上的截图和她原来那款游戏的截图一张张对比，找出两个原因：颜色不够鲜、深浅对比不够，老游戏格子之间的缝更明显、圆角更小。AI 照这两点改出四种方案，我看图挑出一种，又调了两轮。0.1.3 发给她以后，外婆说格子清楚了，玩着挺好。
- **自己办完注册、备案和提审上线**：微信后台的注册、个人主体备案和提审上线是我自己办的，AI 只查资料、告诉我怎么填。适龄提示设成 8+，通过了审核。上线后我自己点开游戏，发现微信右上角菜单里的「转发」是灰的，叫 AI 修好，0.1.6 打开了转发。转发卡片的标题「没有广告，不费流量，完全免费的连连看」是我写的，卡片上的图是我挑的。

Claude Code 用 TypeScript 和 Cocos Creator 3.8 游戏引擎写了全部代码和 663 条自动测试，2026 年 12 月 5 日重跑，全部通过。每次改完代码，都要跑完全部测试，再连着模拟 500 盘，结果和改之前一字不差，才算没把难度碰坏。

## AI 看不出按钮整组偏右，我做了个实验来测

2026 年 7 月 22 日，照选定样稿做的三版画面，在我的 iPhone 上都没过，而 AI 之前汇报这些位置已经照样稿改对了。第三版我点名底部两个按钮和左上角的暂停键以后，AI 才去量，几分钟就量出底部两个按钮整组往右偏了 34 个点（「提示」左边留白 81.7，「重新排一下」右边只剩 13.3）。

为了测 AI 用眼睛能不能看出位置偏移，我设计了一个实验：开一个全新的、不给任何项目文件的对话，只给样稿和截图，让它自己找不同。我亲手做了一次，新对话看出了大小、粗细这类差别，没看出按钮整组偏右。后来替我复查的一场对话又开了三个全新的 Agent，一句提示都不给，各做了一遍，四次里没有一次看出偏右。这件事之后，画面上的位置和大小只认程序量出来的数。7 月 28 日我又做了一个实验：把新一版画面和样稿左右并排的一张对照图发给一个全新的对话，只说「找不同」。它报出五处差别，逐条量过以后，格子之间的缝不明显、底部两个按钮偏大这两处成立。从那以后，画面检查固定分成两步：先请一个没有项目背景的新对话只做找不同，再把它报出来的每一条用程序量成数字。

## 名字里不带「连连看」，是为了过个人开发者的审核

「外婆爱游戏」这个名字是为了过审起的。名字里带「连连看」这种通用游戏词，微信会要求出示版号、商标或者已经上线的截图。个人开发者这三样都拿不出，所以起了一个不带品类词的名字，审核顺利通过。

## 致谢

- 动物图标：Google [Noto Color Emoji](https://github.com/googlefonts/noto-emoji)，Apache License 2.0
- 字体：Noto Serif SC，SIL Open Font License
- 音效：[Kenney](https://kenney.nl)，CC0

</details>
