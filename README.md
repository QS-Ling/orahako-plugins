# QS-Ling Orahako Plugins

由 `QS-Ling` 独立维护的 Orahako 社区插件仓库（API v1）。

## 插件列表

| 目录 | Plugin ID | 类型 | 说明 |
| --- | --- | --- | --- |
| `plugins/theme-yuna` | `community.theme.yuna` | theme | YUNA 四皮肤主题（102 / 明日方舟 / 红魔馆 / 红魔馆 2.0） |
| `plugins/campus-charge` | `community.campus-charge` | feature | 校园充电（仅限东区 A01–A20 充电桩空闲端口查询与收藏） |
| [皮肤管理](plugins/appearance-library) | `community.appearance-library` | feature | 按插件集中切换皮肤和外壳 |

## 本地开发与验证

需要 Node.js 24+ 与 pnpm 12：

```sh
pnpm install
pnpm run typecheck
pnpm test
pnpm build                                        # 构建全部插件
pnpm build:plugin -- community.theme.yuna         # 构建单个插件
pnpm build:plugin -- community.campus-charge
pnpm build:plugin -- community.appearance-library
```

构建产物输出到 `artifacts/<plugin-id>-<version>.zip`（已 gitignore）。

## 发布到 Orahako 插件市场

本仓库与 [`orahako-community/plugin-registry`](https://github.com/orahako-community/plugin-registry) 的声明式源码构建流程对接，无需向 registry 提交 `.zip` 二进制文件：

1. 修改插件代码并在对应 `manifest.json` 中递增 `version`，提交并推送到 `QS-Ling/orahako-plugins`（建议打 tag，例如 `community.theme.yuna@1.2.3` 或 `community.campus-charge@1.0.3`）。
2. 在 `plugin-registry` 仓库切出新分支并运行 `ingest:source`：

```sh
# 发布主题插件
pnpm run ingest:source \
  --repository QS-Ling/orahako-plugins \
  --ref <commit-sha-or-tag> \
  --source-path plugins/theme-yuna \
  --changelog "更新说明"

# 发布校园充电插件
pnpm run ingest:source \
  --repository QS-Ling/orahako-plugins \
  --ref <commit-sha-or-tag> \
  --source-path plugins/campus-charge \
  --changelog "更新说明"
```

3. 向 `orahako-community/plugin-registry` 提交 Pull Request。CI 会自动拉取对应 `sourceRef` 源码构建、校验 SHA-256 与权限变更；PR 合并后会自动发布到 GitHub Immutable Releases 与 Cloudflare R2 镜像，并同步市场索引。
