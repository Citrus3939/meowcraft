# CAT TV

独立开发目录 · 分支 `cat-tv` · 当前阶段为项目初始化。

第一版 Remote Play 让主人在电脑上移动一条小鱼，家庭端平板同步显示，屏幕被触碰后向主人反馈。触碰不等于已识别到猫。

## 开发入口

已有仓库可执行以下命令，切换前请先保存本地改动。

```sh
git fetch origin
git switch cat-tv
cd cat-tv
```

- [首版范围与验收](docs/remote-play.md)
- [开发约定](AGENTS.md)

后续将浏览器双端放在 `apps/web/`，实时通信服务放在 `services/relay/`，共用消息定义放在 `packages/protocol/`。当前尚未实现运行程序。

项目使用自己的依赖、配置和构建输出。原项目仍在 main，本分支不自动合并回 main。
