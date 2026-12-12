# ro-npcs

> 随缘仙境 · NPC 脚本清单（省流版）

NPC List 以分类表格展示脚本编号、名称、版本、功能和商品详情入口，适合快速检索。

- [NPC List](https://npc.casualro.top/)
- [RO 商城](https://store.casualro.top/)

## 仓库分工

| 仓库 | 用途 |
| --- | --- |
| [Casual-Ragnarok/ro-store-hexo](https://github.com/Casual-Ragnarok/ro-store-hexo) | 商品说明、图片、NPC List 生成脚本和发布流水线 |
| [EHakker/ro-store](https://github.com/EHakker/ro-store) | 完整商城静态站点 |
| [EHakker/ro-npcs](https://github.com/EHakker/ro-npcs) | 本仓库，保存 NPC List 页面和配套资源 |

源码仓库原名 `hexo-store`，现为 `ro-store-hexo`；商城静态仓库和本仓库名称保持不变。

## 更新方式

1. 在源码仓库的 `volumes/hexo/source/_posts/game/ro/npc/<模块>/README.md` 修改或新增商品说明与资源。
2. 推送源码仓库 `master` 后，正式发布流水线运行 `python py/gen_npc_list.py`。
3. 生成的 `docs/index.html`、`docs/casualro/` 配套资源及本仓库的根 README 自动同步到本仓库。

商品资料应在源码仓库维护，直接编辑本仓库的生成页面会被后续同步覆盖。本仓库根 README 的维护源为源码仓库的 `docs/ro-npcs-README.md`，由同一发布流水线同步。

正式发布由源码仓库的 [github_deploy_other.yml](https://github.com/Casual-Ragnarok/ro-store-hexo/blob/master/.github/workflows/github_deploy_other.yml) 完成；源码路径使用 `GITHUB_WORKSPACE`，源码回推地址使用 `GITHUB_REPOSITORY`，不依赖旧仓库名。完整维护说明见 [源码 README](https://github.com/Casual-Ragnarok/ro-store-hexo#readme)。
