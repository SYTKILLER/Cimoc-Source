# Cimoc-Source

Cimoc（HarmonyOS 版）个人维护图源目录。**在精不在多**：主目录 `source_catalog.json` 只收录经过完整阅读验证的图源。

## 更新原则

1. 一个图源只有经过**真实漫画阅读验证**（搜索 → 详情 → 章节列表 → 图片浏览全链路正确且完整）才能进入 `source_catalog.json`。
2. 验证未通过的源一律不收录；历史遗留源整体归档在 `archive/`，不再维护，仅供手动导入救回。
3. 站点改版导致源失效时，修复并重新验证后更新主目录；无法修复的源从主目录移除并归档。
4. `version` 字段使用日期（如 `20260917`），每次发布主目录必须递增，客户端据此执行一次停用清扫。
5. `pinned` 数组是内置修复保护名单，这些源的关键字段以 APP 内置目录为准，远程导入永不覆盖。

## APP 接入地址

- 主用：`https://raw.githubusercontent.com/SYTKILLER/Cimoc-Source/refs/heads/main/source_catalog.json`
- 镜像：`https://cdn.jsdelivr.net/gh/SYTKILLER/Cimoc-Source@main/source_catalog.json`

## 验证记录

| 图源 | 键 | 收录日期 | 验证内容 | 状态 |
|---|---|---|---|---|
| 包子漫画 | `BAOZIMH` | 2026-09-17 | 简中站（cn.bzmanga.com）搜索、详情、章节目录合并、章节多分页（`%s_%d.html`）长篇阅读验证 | ✅ 可用 |
| 漫本（原好漫6） | `HAOMAN6` | 2026-10-03 | manben.com 搜索、详情、261 章目录（新话在前 `chapterReverse`）、`dm5-fun` 分页图片模式全链路阅读验证（2026-09-28 首验，2026-10-03 模拟器复测通过） | ✅ 可用 |

### 2026-10-03 变更说明

- 新增 `HAOMAN6`（漫本，`parser: dm5-fun`），全链路验证通过后收录。
- 同步 `BAOZIMH` 内置修复：`searchInfoTitle` 改 `h3`、新增 `searchRanked`。
- **明确不收录**：92漫画网（`MH92`，Cloudflare 按 IP 拦截、搜索/图片不可达）、极速漫画（`JISUMH`，图片 CDN 整站 404，站点侧故障）、瓜子漫画（`GUAZIMH`，配置已验证但未做完整阅读链路验证）。三者验证通过前不发主目录。
