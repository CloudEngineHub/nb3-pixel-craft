<p align="center"><img src="./docs/home/hero.webp" width="100%" alt="海底水族馆里，一条大鲸鱼从大圆窗后面游过"></p>

<h1 align="center">不会画画，也能做像素风游戏。</h1>

<p align="center">把你想要的告诉 AI，它帮你做出人物、宠物、场景和衣服，直接放进你的游戏。</p>

<p align="center"><a href="#三步开始"><b>三步开始</b></a> &nbsp;·&nbsp; <a href="#它能做什么">它能做什么</a> &nbsp;·&nbsp; <a href="./docs/TECHNICAL.md">技术说明</a> &nbsp;·&nbsp; <a href="./README.md">English</a></p>

---

<p align="center"><img src="./docs/home/street.webp" width="100%" alt="人们在开满小店的街上散步，街角立着一座金色铜像"></p>

<p align="center"><b>做出一整条街，让人住进去。</b><br>他们会散步、坐下、挥手。这条街来自作者自己的游戏。</p>

## 你说一句，它就做出来

<table>
<tr><td width="50%"><img src="./docs/home/say_tea.webp" width="100%" alt="围红围巾的女孩在喝茶"></td><td><b>「让这个女孩坐下来喝杯茶。」</b><br><br>生一张图，约 US$0.03。</td></tr>
<tr><td width="50%"><img src="./docs/home/say_restyle.webp" width="100%" alt="女学生变成会走路的霓虹黑客"></td><td><b>「把她变成霓虹黑客，还要会走路。」</b><br><br>换衣服、换发型，像素一样干净。</td></tr>
<tr><td width="50%"><img src="./docs/home/say_bookbox.webp" width="100%" alt="早晨、傍晚和夜里的小书箱"></td><td><b>「给我的街道做一个小书箱，要早、晚、夜三种光。」</b><br><br>由代码做成，免费。</td></tr>
</table>

## 它能做什么

<table>
<tr>
<td width="50%"><img src="./docs/home/characters.webp" width="100%" alt="三个走路的人物"><br><b>人物</b><br>走、跑、等待、挥手，最多 8 个方向。</td>
<td width="50%"><img src="./docs/home/pets.webp" width="100%" alt="走路的狗、猫和小猪"><br><b>宠物</b><br>狗、猫、小猪、狐狸，也能做你自己的。</td>
</tr>
<tr>
<td width="50%"><img src="./docs/home/places.webp" width="100%" alt="从早到晚的水磨坊"><br><b>场景</b><br>早晨、日落、夜晚，水会流动。</td>
<td width="50%"><img src="./docs/home/things.webp" width="100%" alt="有摊位、路灯和鸭子的市集一角"><br><b>道具</b><br>家具、摊位、植物、小鸟和鱼。</td>
</tr>
<tr>
<td width="50%"><img src="./docs/home/outfits.webp" width="100%" alt="三个人边走边换衣服"><br><b>换装</b><br>一个身体，衣服随时换。</td>
<td width="50%"><img src="./docs/home/furniture.webp" width="100%" alt="坐在沙发和椅子上的人"><br><b>人和家具</b><br>稳稳坐在椅子上，不会浮空。</td>
</tr>
</table>

## 三步开始

**1. 装进你用的 AI 助手**（Claude Code、Cursor、Codex、Antigravity 等）：

```bash
npx skills add cayden970207/nb3-pixel-craft
```

**2. 说出你想要的。** 可以直接复制一句：

> 用 nb3-pixel-character-craft，做一个穿绿围裙的咖啡师，会朝 8 个方向走路。先告诉我要花多少钱。

> 用 nb3-pixel-scene-craft，先把水磨坊跑给我看，再改成有桥的渔村。

> 用 nb3-pixel-paperdoll-craft，用样品衣服打扮一个人，让 TA 喝杯茶。

**3. 放进你的游戏。** 拿到的图可以用在 [Godot、Unity、Phaser 和 RPG Maker](./references/engine-import-guide.md)。

**要花多少钱？** 工具免费。需要生图时，用的是你自己的 Nano Banana 3 账号：

| | 大约 |
|---|---|
| 一个会朝 8 个方向走路的人物 | US$0.15 |
| 一个动作，例如喝茶 | US$0.03 |
| 一件新衣服 | US$0.05 |
| 由代码做成的示范场景、家具和人物 | 免费 |

AI 助手必须先告诉你价钱，才能下单。[其他安装方式](./docs/TECHNICAL.md#-installation--安装为-agent-skill)

## 用在真正的游戏里

<p align="center"><img src="./skills/nb3-pixel-paperdoll-craft/samples/in_a_game.gif" width="600" alt="游戏里的衣橱：点一件，换一件"></p>

<p align="center">作者自己的游戏里的纸娃娃：点一件，她就穿上。页面最上面的水族馆和街道也来自同一个游戏。<br><i>这三张只供观看，里面的素材不在这个仓库里。</i></p>

## 四个技能，一个家

| 技能 | 用来做 |
|---|---|
| [`nb3-pixel-character-craft`](./SKILL.md) | 人物、宠物、日常动作 |
| [`nb3-pixel-scene-craft`](./skills/nb3-pixel-scene-craft/SKILL.md) | 有光线、有水、能走动的整个场景 |
| [`nb3-pixel-prop-craft`](./skills/nb3-pixel-prop-craft/SKILL.md) | 家具、植物、小动物 |
| [`nb3-pixel-paperdoll-craft`](./skills/nb3-pixel-paperdoll-craft/SKILL.md) | 换衣服、[人和家具](./skills/nb3-pixel-paperdoll-craft/references/figures-and-objects.md) |

AI 助手会自己找到对的那一个。尺寸、命令和所有细节都在[技术说明](./docs/TECHNICAL.md)里。

*这个仓库以前叫 `nb3-pixel-character-craft`。旧链接照样能用，已经装好的不用重装。*

## 授权

图片是 [CC0](./LICENSE)：可以免费用在你的游戏里，不用署名。代码和文字是 MIT。只有三张图仅供观看、保留所有权利：`docs/home/hero.webp`、`docs/home/street.webp` 和 `skills/nb3-pixel-paperdoll-craft/samples/in_a_game.gif`。
