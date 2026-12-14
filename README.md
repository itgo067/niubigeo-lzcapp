# niubigeo-lzcapp

NiubiGEO 的**懒猫微服打包仓**。只放打包相关文件，源码与移植补丁在 fork 里：

- 源码 fork：https://github.com/itgo067/niubigeo （分支 `lazycat`）
- 镜像：`ghcr.io/itgo067/niubigeo`，由 fork CI 在推 `v*` tag 时构建

## 文件

| 文件 | 作用 |
|---|---|
| `package.yml` | 包名、版本、多语言、权限、平台支持 |
| `lzc-manifest.yml` | 服务、路由、BYOK 环境变量透传 |
| `lzc-build.yml` | 打包配置 |
| `lzc-deploy-params.yml` | 安装参数（可选填各家 API Key） |
| `icon.png` | 图标 |
| `.github/lazycat-action.yml` | 版本源、镜像来源、商店提交 |
| `.github/workflows/lazycat.yml` | 调用 `ca-x/lazycat-github-action@v1` |

## 工作流

```
上游 Albert-Weasker/niubigeo 发新版
    ↓ 手动 git merge（冲突在此暴露）
itgo067/niubigeo 分支 lazycat
    ↓ 打 tag vX.Y.Z 并 push → fork CI 构建镜像
ghcr.io/itgo067/niubigeo:X.Y.Z
    ↓ 本仓 Action 按镜像版本源跟版
自动 bump → 打包 → 复制镜像到懒猫仓 → 提交审核
```

## 必需 Secret

`LZC_API_TOKEN`（开发者中心 PAT），**必须显式映射**：

```yaml
secrets:
  LZC_API_TOKEN: ${{ secrets.LZC_API_TOKEN }}
```

`secrets: inherit` 对跨仓库 reusable workflow 不生效。

## 注意

- 应用信息（名称/简介/截图）已在商店审核通过，Action **不会重复上传**，因此配置里没有 `application` 块。
  （若加上 `support_pc: true` 而没有至少 2 张截图，配置校验会直接失败。）
- `operation: auto` 才会按镜像新 tag 自动 bump；`publish-official` 是显式提交当前版本。
