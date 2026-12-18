# 量潮 Gitea 适配（quanttide-gitea）

量潮第二大脑适配轴（adapters/）的 Gitea 适配仓库。

## 定位

把 `domains/` 的领域知识接通到 Gitea：负责仓库同步、内容映射与接口对接，不生产领域事实，只做接通。

- 上游：`domains/` 领域知识
- 下游：Gitea

## 结构

| 路径 | 仓库 | 说明 |
|:--|:--|:--|
| `apps/qtcloud-gitea` | [qtcloud-gitea](https://github.com/quanttide/qtcloud-gitea) | Gitea 适配的可部署应用 |

其余随实现演进补充。

## 许可

[CC BY 4.0](LICENSE)
