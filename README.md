# aigame

我用 AI 做的一些游戏，每个都由一句话生成。网页游戏点封面就能直接玩，也可以下载后离线玩。

| 游戏 | 简介 | 制作 |
|---|---|---|
| [**残照**](games/canzhao/)<br><a href="https://kofplayer.github.io/aigame/games/canzhao/dist/"><img src="games/canzhao/media/title.jpg" width="200" alt="残照"></a><br>[**▶ 在线玩**](https://kofplayer.github.io/aigame/games/canzhao/dist/) · [离线下载](games/canzhao/#怎么玩) | 单机 3D 武侠动作游戏。<br>以格挡弹反、闪避与处决，<br>对战残影和三位首领。 | Agent:&nbsp;Claude&nbsp;Code<br>模型:&nbsp;Claude&nbsp;Opus&nbsp;5.6<br>思考强度:&nbsp;xhigh<br>制作时间:&nbsp;约&nbsp;1.5&nbsp;小时<br>完成日期:&nbsp;2026-12-23<br>源码:&nbsp;不开源 |
| [**北冥**](games/beiming/)<br><a href="https://kofplayer.github.io/aigame/games/beiming/dist/"><img src="games/beiming/media/title.jpg" width="200" alt="北冥"></a><br>[**▶ 在线玩**](https://kofplayer.github.io/aigame/games/beiming/dist/) · [离线下载](games/beiming/#怎么玩) | 单机 3D 海战游戏。<br>驾福船北上，用舷炮、火箭与撞角，<br>对战敌船、海蛟和海上要塞。 | Agent:&nbsp;Claude&nbsp;Code<br>模型:&nbsp;Claude&nbsp;Opus&nbsp;5.6<br>思考强度:&nbsp;max<br>制作时间:&nbsp;约&nbsp;7&nbsp;小时<br>完成日期:&nbsp;2026-12-25<br>源码:&nbsp;不开源 |
| [**潮汐线**](games/tideline/)<br><a href="https://kofplayer.github.io/aigame/games/tideline/dist/"><img src="games/tideline/media/title.jpg" width="200" alt="潮汐线"></a><br>[**▶ 在线玩**](https://kofplayer.github.io/aigame/games/tideline/dist/) · [离线下载](games/tideline/#怎么玩) | 单机 3D 科幻竞速游戏。<br>驾艇贴海疾飞，穿过 30 道环门，<br>赶在风暴之前冲过终点。 | Agent:&nbsp;WorkBuddy&nbsp;国&#8288;际&#8288;版<br>模型:&nbsp;GPT&#8209;6.3&#8209;Astra<br>思考强度:&nbsp;high<br>制作时间:&nbsp;约&nbsp;20&nbsp;分钟<br>完成日期:&nbsp;2026-12-23<br>源码:&nbsp;不开源 |

制作时间从给出那句话算到游戏完成，不含中途等待用量额度恢复的时间，也不含之后的小修改和压缩。

## 目录约定

```
games/<游戏名>/
├── README.md         介绍与操作说明
├── LICENSE           该游戏的许可证
├── THIRD-PARTY.md    用到的第三方组件及其许可证
├── media/            封面与截图
├── dist/             分发文件，下载后直接运行，网页游戏也从这里在线玩
└── src/ 等           源码与构建文件，仅开源的游戏有
```

体积较大的安装包不放进仓库，在 [Releases](https://github.com/kofplayer/aigame/releases) 下载，标签格式为 `<游戏名>-v<版本号>`。

## 许可证

各游戏的许可证不同，以各自目录内的 `LICENSE` 为准。`games/` 以外的文件使用 MIT 许可证，详见 [LICENSE](LICENSE)。
