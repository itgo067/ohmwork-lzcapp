# ohmwork-lzcapp

Ohmwork 电路学堂的**懒猫微服打包仓**。这里只放打包相关文件，源码与移植补丁在 fork 里：

- 源码 fork（含移植补丁）：https://github.com/itgo067/ohmwork （分支 `lazycat`）
- 镜像来源：`ghcr.io/itgo067/ohmwork`，由 fork 的 CI 在推 `v*` tag 时构建

## 这个仓里有什么

| 文件 | 作用 |
|---|---|
| `package.yml` | 包名、版本、多语言、权限 |
| `lzc-manifest.yml` | 服务、路由、数据卷、健康检查 |
| `lzc-build.yml` | 打包配置（manifest、icon、输出目录） |
| `icon.png` | 应用图标 |
| `.github/lazycat-action.yml` | 版本源、镜像来源、商店提交元数据 |
| `.github/workflows/lazycat.yml` | 调用 `ca-x/lazycat-github-action@v1` |

## 工作流

```
上游 linjiejim/ohmwork 发新 tag（如 v0.3.0）
        ↓  fork 的 auto-update.yml 每周六自动 merge 并跑构建校验
itgo067/ohmwork 分支 lazycat
        ↓  自动在本地最新 tag 上打 patch 版本（v0.2.1 → v0.2.2）并 push
fork CI 构建镜像 → ghcr.io/itgo067/ohmwork:0.2.2
        ↓  本仓 Action 按 image 版本源跟版
自动 bump package.yml.version → 打包 → 镜像复制到懒猫仓 → 提交审核
```

版本号规则：**只跟上游 release tag 触发，但版本号始终在本地最新 tag 上打 patch**，
避免上游版本号与已发布的商店版本撞车（商店不接受已存在版本）。合并冲突或构建失败时，
fork 会开 issue 等人处理。

触发方式：

- **定时**：每周六 07:23 UTC 自动检查 ghcr 是否有新 semver tag
- **手动**：`gh workflow run lazycat.yml -R itgo067/ohmwork-lzcapp -f operation=publish-official`
- **tag**：在本仓推 `v*` tag 也会触发

## 必需 Secret

| Secret | 用途 |
|---|---|
| `LZC_API_TOKEN` | 开发者中心 PAT，用于自动建应用、上传 LPK、提交审核 |

必须显式映射，不能用 `secrets: inherit`（跨仓库 reusable workflow 不继承）：

```yaml
secrets:
  LZC_API_TOKEN: ${{ secrets.LZC_API_TOKEN }}
```

## 注意

- 应用信息已过审，Action 不重复上传，故无 `application` 块
- 上游自带的 `Deploy`、`PR assets inbox` workflow 已在 fork 里禁用
