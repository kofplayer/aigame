# aigame

我用 AI 做的一些游戏。每个游戏独立成目录，下载即可玩。

| 游戏 | 简介 | 运行方式 | 源码 |
|---|---|---|---|
| [**残照**](games/canzhao/)<br><a href="games/canzhao/"><img src="games/canzhao/media/title.jpg" width="320" alt="残照"></a> | 单机 3D 武侠动作游戏，以格挡弹反、闪避与处决对战残影和三位首领 | 浏览器，单个 HTML 文件，不需要联网 | 不开源 |

## 目录约定

```
games/<游戏名>/
├── README.md         介绍与操作说明
├── LICENSE           该游戏的许可证
├── THIRD-PARTY.md    用到的第三方组件及其许可证
├── media/            封面与截图
├── dist/             分发文件，下载后直接运行
└── src/ 等           源码与构建文件，仅开源的游戏有
```

体积较大的安装包不放进仓库，在 [Releases](https://github.com/kofplayer/aigame/releases) 下载，标签格式为 `<游戏名>-v<版本号>`。

## 许可证

各游戏的许可证不同，以各自目录内的 `LICENSE` 为准。`games/` 以外的文件使用 MIT 许可证，详见 [LICENSE](LICENSE)。
