<p align="center">
  <img src="icon.png" width="92" height="92" alt="孤搞战神">
</p>

<h1 align="center">孤搞战神 · One Nut Wonder</h1>

<p align="center">
  把 Dario 从湾区天台一路打上太空。第 500 拳，敲钟上市。<br>
  Keep Dario airborne for 500 hits and ring the opening bell.
</p>

<p align="center">
  <strong><a href="https://ggzs-sky-punch.yuvibecoding.chatgpt.site/">立即开玩 · Play now</a></strong><br><br>
  <a href="https://ggzs-sky-punch.yuvibecoding.chatgpt.site/"><img src="docs/play.png" width="188" height="188" alt="扫码开玩 · Scan to play"></a><br>
  手机扫码或电脑点击，无需登录。
</p>

## 怎么打

| 想做什么 | 操作 |
| --- | --- |
| 保持浮空 | 点中 Dario 才有升力。打空会断连，落地后普通局可免费复活一次。 |
| 调整方向 | 打身体左侧往右飞，打右侧往左飞。撞墙后，趁红条还在，打靠墙的那一侧。 |
| 蓄力暴击 | 按住 Dario，跟着他移动，蓄满后在他身上松手。 |
| 召唤巨蚁 | 等他下落时金环亮起再打，连续 3 次 PERFECT 触发巨蚁重拳。 |

天使轮适合练手，地狱路演有更短的撞墙救场时间。两档分别记录成绩，共享贴纸和隐藏成就。集齐 6 张贴纸可解锁限额冲刺。

## 本地运行

把仓库下载到本地，在仓库根目录运行以下命令。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

打开 [本地游戏](http://127.0.0.1:8000/)。游戏使用原生 JavaScript、Canvas 2D 和 Web Audio，无需安装前端依赖或执行构建。

- `index.html` 包含界面、游戏逻辑、首屏素材和音频。
- `extras.js`、`world.js`、`end.js` 在启动后加载额外角色、场景与结算素材。
- `icon.png` 是游戏图标。以上 5 个文件放在同一目录即可静态部署。

语言默认跟随系统，可在贴纸册底部切换中英文。成绩、贴纸和设置保存在当前浏览器。仓库中的二维码和游戏分享海报上的二维码都指向上方的在线版本。

## Quick start

Tap or click Dario to keep him in the air. Hit his left side to push him right, and vice versa. Hold, follow and release on him for a charged punch. Land three consecutive PERFECT hits as the gold ring lights up to summon the giant ant glove.

Use the play link above or run the Python command from the repository root and open [the local game](http://127.0.0.1:8000/). No build step or account is required. Switch languages at the bottom of the sticker book.
