# aigame

我用 AI 做的一些游戏。网页游戏点封面就能直接玩，也可以下载后离线玩。

| 游戏 | 简介 | 生成模型 | 思考强度 | 运行方式 | 源码 |
|---|---|---|---|---|---|
| [**残照**](games/canzhao/)<br><a href="https://kofplayer.github.io/aigame/games/canzhao/dist/"><img src="games/canzhao/media/title.jpg" width="320" alt="残照"></a> | 单机 3D 武侠动作游戏，以格挡弹反、闪避与处决对战残影和三位首领 | Claude Opus 5.6 | xhigh | [**▶ 在线玩**](https://kofplayer.github.io/aigame/games/canzhao/dist/)<br>或[下载](games/canzhao/#怎么玩)单个 HTML 文件离线玩 | 不开源 |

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
