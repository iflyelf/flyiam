# FlyIAM Helm Chart

[![Chart Version](https://img.shields.io/badge/Chart%20Version-1.0.0-blue)](https://github.com/iflyelf/flyiam)
[![App Version](https://img.shields.io/badge/App%20Version-1.0.0-green)](https://github.com/iflyelf/flyiam)

FlyIAM 统一用户管理系统的 Helm Chart，**内置 Casdoor 认证中心**，采用 Helmfile 结构，支持全量环境变量覆盖。

## 特性

- ✅ **内置 Casdoor**（`casbin/casdoor:latest`，中文 / 上海时区）
- ✅ **零手工初始化**：自动建表、自动创建组织 / 应用 / 管理员
- ✅ **Helmfile + 本地固定版本 Chart**：源码位于 `templates/flyiam`，打包为 `charts/flyiam-<version>.tgz`，由 `values/_base.yaml.gotmpl` 的 `chartVersion` 固定版本
- ✅ **SWR 镜像与滚动更新**：FlyIAM 应用默认使用华为云 SWR 镜像，`imagePullPolicy: IfNotPresent`；FlyIAM 与 Casdoor 均采用 `RollingUpdate`（`maxUnavailable: 0`、`maxSurge: 1`）
- ✅ **全量环境变量覆盖**（`{{ env "VAR" | default "值" }}`）
- ✅ **部署前置条件检查**（hooks）
- ✅ **高可用**：多副本 + 硬性节点亲和性 + Pod 硬反亲和性 + HPA
- ✅ **AppArmor 兼容**：所有 Pod/容器设置 `appArmorProfile.type: Unconfined`，保留 seccomp `RuntimeDefault`
- ✅ **自动清理**：`helmfile destroy` 强制清理 PVC/PV/VolumeAttachment/命名空间；CronJob 场景统一 TTL 清理
- ✅ 外置 PostgreSQL / Redis（密码集中在 `values/_base.yaml.gotmpl`）

## 前置要求

- Kubernetes 1.24+、Helm 3.x、Helmfile 0.150+
- 外置 PostgreSQL（已创建空库 `flyiam`）
- 外置 Redis（可选）
- **目标节点已打上 `flyiam=true` 标签**（硬性节点亲和性要求，见[节点亲和性配置](#节点亲和性配置)）

## 快速开始

```bash
cd charts/flyiam-chart

export FLYIAM_DB_HOST="postgres.default.svc.cluster.local"
export FLYIAM_DB_PORT="5432"
export FLYIAM_DB_NAME="flyiam"
export FLYIAM_DB_USER="flyiam"
export FLYIAM_DB_PASSWORD="your-db-password"
export FLYIAM_JWT_SECRET="your-jwt-secret-at-least-32-chars"
export FLYIAM_ADMIN_PASSWORD="your-admin-password"

# 为目标节点打标签（硬性节点亲和性要求）
kubectl get nodes
kubectl label nodes <node-1> flyiam=true
kubectl label nodes <node-2> flyiam=true

helmfile sync
```

首次启动会自动：建表 → 创建 Casdoor 组织/应用/管理员 → 回填应用凭据。

## Chart 更新与生命周期

```bash
# 重新打包本地 Chart（默认使用 templates/flyiam/Chart.yaml 版本）
bash update-charts.sh

# 指定版本并同步更新 values/_base.yaml.gotmpl 中的 chartVersion
bash update-charts.sh --version 1.1.0

# 预览/部署（默认 wait:false，不等待镜像拉取和 Pod Ready）
helmfile -f helmfile.yaml.gotmpl diff
helmfile -f helmfile.yaml.gotmpl sync

# 卸载并自动强制清理 PVC/PV/VolumeAttachment/命名空间
helmfile -f helmfile.yaml.gotmpl destroy
```

> `helmfile sync` 使用本地固定版本 `charts/flyiam-<chartVersion>.tgz`，不会自动联网拉取 Chart。
> 卸载时 cleanup hook 会清理残留 PVC/PV/VolumeAttachment 和命名空间；若命名空间仍处于 `Terminating`，下一次 `presync` 会自动等待其删除完成。
> `prepare` hook 会自动修正旧 Helm release 遗留资源的归属元数据（如 `flyiam-secret`、Deployment、Service、ConfigMap 等）。
> 当前 Chart 不包含 CronJob 和数据库备份脚本；如果后续新增定时任务，请遵循统一规范：CronJob 设置 `ttlSecondsAfterFinished: 3600` 自动清理历史 Job/Pod，备份脚本使用 `EXIT trap` 确保备份失败时也清理过期备份文件。

## 项目结构

```
charts/flyiam-chart/
├── helmfile.yaml.gotmpl          # Helmfile 主配置（多环境、hooks、自动清理）
├── update-charts.sh              # 本地 Chart 打包/版本更新脚本
├── values/
│   ├── _base.yaml.gotmpl        # 公共默认值（唯一需要编辑的配置文件）
│   └── flyiam.yaml.gotmpl       # Chart 值模板
├── templates/
│   └── flyiam/                   # 本地 Chart 源码
│       ├── Chart.yaml
│       ├── values.yaml           # helm lint / 独立安装默认值
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── secret.yaml
│           ├── serviceaccount.yaml
│           ├── hpa.yaml
│           ├── casdoor-configmap.yaml
│           ├── casdoor-deployment.yaml
│           ├── casdoor-service.yaml
│           └── NOTES.txt
└── charts/
    └── flyiam-1.0.0.tgz          # 固定版本打包产物（helmfile 引用）
```

## 多环境

| 环境 | 命名空间 | 副本数 | Casdoor |
|------|---------|--------|---------|
| default | flyiam | 2 | 2 |
| dev | flyiam-dev | 1 | 1 |
| staging | flyiam-staging | 2 | 2 |
| prod | flyiam | 3 | 2 |

> ⚠️ Pod 反亲和为**硬性打散**（`required`），但**按组件隔离**：应用（`component=server`）
> 与 Casdoor（`component=casdoor`）互不排斥、可调度到同一节点。
> 因此带 `flyiam=true` 标签的节点数需 **≥ max(应用副本数, Casdoor 副本数)**
> （default/staging 为 `max(2,2)=2`，prod 为 `max(3,2)=3`）。
> 启用 HPA 时上限同样受节点数限制（`maxReplicas` 过大将出现 Pending）。

> ⚠️ Casdoor 多副本**必须共享会话**（默认已开启 Redis 会话，会话 DB 为 `1`），
> 否则登录会出现 `Unauthorized operation`。关闭 `CASDOOR_REDIS_SESSION_ENABLED`
> 时 `CASDOOR_REPLICAS` 必须为 `1`（前置检查会强制校验）。

## 关键配置

`values/_base.yaml.gotmpl` 集中管理（全部支持环境变量覆盖）：

| 变量 | 说明 | 默认 |
|------|------|------|
| `FLYIAM_NAMESPACE` | 命名空间 | `flyiam` |
| `FLYIAM_REPLICAS` | 应用副本数 | `2` |
| `FLYIAM_IMAGE_REGISTRY` | 应用镜像仓库（华为云，国内可访问） | `swr.cn-east-3.myhuaweicloud.com` |
| `FLYIAM_IMAGE_REPOSITORY` | 应用镜像路径 | `iflyelf/flyiam` |
| `FLYIAM_IMAGE_TAG` | 应用镜像标签 | `latest` |
| `FLYIAM_CHART_VERSION` | 本地打包 Chart 版本（对应 `charts/flyiam-<version>.tgz`） | `1.0.0` |
| `FLYIAM_IMAGE_PULL_POLICY` | 应用镜像拉取策略 | `IfNotPresent` |
| `FLYIAM_NODE_LABEL` / `FLYIAM_NODE_LABEL_VALUE` | 硬性节点亲和性标签 | `flyiam` / `true` |
| `FLYIAM_DB_HOST` / `FLYIAM_DB_PASSWORD` | 数据库 | - |
| `FLYIAM_REDIS_HOST` / `FLYIAM_REDIS_PASSWORD` | 缓存 | - |
| `FLYIAM_JWT_SECRET` | JWT 密钥 | - |
| `FLYIAM_ADMIN_PASSWORD` | 管理员密码 | - |
| `FLYIAM_CASDOOR_ENDPOINT` | Casdoor 后端地址（集群内） | `http://casdoor:8000` |
| `FLYIAM_CASDOOR_PUBLIC_ENDPOINT` | Casdoor 浏览器地址（外置域名，标准端口 80/443） | - |
| `FLYIAM_CASDOOR_AUTO_SETUP` | 自动初始化 Casdoor | `true` |
| `FLYIAM_CASDOOR_DEFAULT_PASSWORD` | 新用户默认密码（**必填**） | - |
| `FLYIAM_PERMISSION_ADMIN_USERS` | 超级管理员名单（逗号分隔） | 空（依赖 Casdoor `isAdmin`） |
| `FLYIAM_CASDOOR_PROTECTED_USERS` | 受保护用户（逗号分隔，同步/删除时跳过） | 空（`<组织>/admin` 始终受保护） |
| `FLYIAM_CASDOOR_ALLOWED_REDIRECT_HOSTS` | 回调地址主机白名单（逗号分隔） | 空 |
| `FLYIAM_CASDOOR_COUNTRY_CODE` | 手机号区域代码 | `CN` |
| `FLYIAM_CASDOOR_SYNC_ENABLED` | 启用同步到 Casdoor | `true` |
| `FLYIAM_CASDOOR_SYNC_AUTO` | 数据源变更后自动同步 | `true` |
| `FLYIAM_CASDOOR_SYNC_BATCH_SIZE` | 批量同步大小 | `50` |
| `FLYIAM_CASDOOR_SYNC_RETRY_TIMES` | 失败重试次数 | `3` |
| `FLYIAM_CASDOOR_SYNC_RETRY_INTERVAL` | 重试间隔（秒） | `5` |

> **引导必需（Chart 保留）**：`FLYIAM_DB_*`、`FLYIAM_REDIS_*`、`FLYIAM_JWT_SECRET`、
> `FLYIAM_ADMIN_PASSWORD`、`FLYIAM_CASDOOR_ENDPOINT` / `_PUBLIC_ENDPOINT` /
> `_ORGANIZATION` / `_APPLICATION` / `_CERTIFICATE` / `_DEFAULT_PASSWORD` /
> `_AUTO_SETUP`，以及内置 Casdoor 部署参数（`CASDOOR_*`）。
> 原因：登录、首次自动初始化与启动校验依赖它们，且登录前无法访问设置页。
> 启动时先加载数据库页面设置、**之后**才校验 Casdoor 连接，因此
> **已有 `app_settings` 记录的实例可去掉 `CASDOOR_*` 环境变量**，仅靠数据库启动。
>
> **页面可配置（已从 Chart 移除）**：安全/跨域、审计、权限、日志、JWT 过期/签发者、
> 管理员用户名/邮箱、服务间调用令牌等，均存于数据库
> （**DB 优先 / env 兜底**），在「系统设置」页面修改后**保存即生效**，Pod 重启后仍生效。
>
> 其中 **Casdoor 连接**修改后会**原子热重载**客户端，**无需重启 Pod**；
> 若重建失败（如地址不可达），配置已保存但旧客户端仍继续服务并提示错误。
| `CASDOOR_ENABLED` | 部署内置 Casdoor | `true` |
| `CASDOOR_REPLICAS` | Casdoor 副本数 | `2` |
| `CASDOOR_REDIS_SESSION_ENABLED` | Casdoor 会话是否用 Redis 共享（多副本必须开启） | 跟随 `FLYIAM_REDIS_ENABLED`（默认 `true`） |
| `CASDOOR_REDIS_DB` | Casdoor 会话 Redis 数据库编号（地址/端口/密码复用 `FLYIAM_REDIS_*`） | `12` |
| `CASDOOR_IMAGE_TAG` | Casdoor 镜像标签 | `latest` |
| `CASDOOR_IMAGE_PULL_POLICY` | Casdoor 镜像拉取策略 | `IfNotPresent` |
| `CASDOOR_INIT_IMAGE_TAG` | Casdoor initContainer 镜像标签（生成 app.conf） | `1.36` |
| `CASDOOR_TIMEZONE` | Casdoor 时区 | `Asia/Shanghai` |

> Chart 仅暴露 ClusterIP Service，不包含 Ingress；域名/HTTPS 请在集群入口层（Ingress Controller / Gateway）统一配置。

> ⚠️ **敏感值不再提供内置默认口令**：`FLYIAM_DB_PASSWORD`、`FLYIAM_REDIS_PASSWORD`、
> `FLYIAM_JWT_SECRET`、`FLYIAM_ADMIN_PASSWORD`、`FLYIAM_CASDOOR_DEFAULT_PASSWORD`
> 均需显式设置（环境变量或 `existingSecret`），否则部署前置检查/启动校验会失败。

> **Service 选择器（重要）**：应用与内置 Casdoor 的 Pod 都带有 `app.kubernetes.io/name=flyiam`，
> 因此两个 Service 必须用 `app.kubernetes.io/component` 区分：
> 应用 Service 选 `component=server`（`flyiam:8081`），Casdoor Service 选 `component=casdoor`（`casdoor:8000`）。
> 若应用 Service 遗漏该条件，Casdoor 会被选入同一 Endpoints，访问应用域名时会随机跳到 Casdoor 页面。
>
> ⚠️ 从旧版本升级时，运行中的旧 Pod 还没有 `component=server` 标签，
> 需等新 Pod 滚动就绪后才会加入 Endpoints（期间可能短暂无端点）。

### 外置域名访问 Casdoor

集群入口以域名暴露 Casdoor 时，`FLYIAM_CASDOOR_PUBLIC_ENDPOINT` 填写域名即可，
**默认走标准端口，无需显式书写端口号**：

```
https://casdoor.example.com   → 443
http://casdoor.example.com    → 80
```

非标准端口才需写成 `https://casdoor.example.com:8443`。该地址同时写入内置 Casdoor 的
`origin`（app.conf），用于生成正确的登录跳转地址。

## 节点亲和性配置

FlyIAM 应用与内置 Casdoor 均配置了**硬性节点亲和性**，必须调度到带
`flyiam=true` 标签的 Linux 节点。部署前需为目标节点打标签：

```bash
# 查看节点
kubectl get nodes

# 为节点打标签
kubectl label nodes <node-1> flyiam=true
kubectl label nodes <node-2> flyiam=true

# 确认标签
kubectl get nodes -l flyiam=true
```

渲染后的亲和性规则：

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: flyiam        # nodeLabel
              operator: In
              values:
                - "true"          # nodeLabelValue
            - key: kubernetes.io/os
              operator: In
              values:
                - linux
  podAntiAffinity:            # 硬性打散：同组件副本不共节点（应用 component=server）
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app.kubernetes.io/name
              operator: In
              values:
                - flyiam
            - key: app.kubernetes.io/component
              operator: In
              values:
                - server
        topologyKey: kubernetes.io/hostname
```

内置 Casdoor 使用同样规则，但限定 `component=casdoor`，因此**应用与 Casdoor 可同节点**。

标签由 `FLYIAM_NODE_LABEL` / `FLYIAM_NODE_LABEL_VALUE` 控制（默认 `flyiam` / `true`）：

```bash
export FLYIAM_NODE_LABEL="flyiam"
export FLYIAM_NODE_LABEL_VALUE="true"
```

> ⚠️ **硬性调度**：节点数不满足时 Pod 会一直 `Pending`，可用
> `kubectl describe pod -n flyiam <pod>` 查看调度事件（典型报错
> `didn't match pod anti-affinity rules` / `didn't match Pod's node affinity`）。
>
> 打散为硬性（`required`）且按组件隔离，**带 `flyiam=true` 标签的节点数需
> ≥ max(应用副本数, Casdoor 副本数)**。
> 节点不足时可下调副本数：`FLYIAM_REPLICAS` / `CASDOOR_REPLICAS`。

## 安装后验证

```bash
kubectl get pods -n flyiam
kubectl logs -n flyiam deploy/flyiam | grep -E "初始化|Casdoor"
```

预期：

```
✅ 数据库初始化完成
✅ Casdoor 组织已创建: flyiam
✅ Casdoor 应用已创建: flyiam (clientId=...)
✅ Casdoor 管理员账号已创建: flyiam/admin
✅ Casdoor 自动初始化完成
```

## 使用 existingSecret（推荐生产环境）

```bash
kubectl create secret generic flyiam-secret \
  --from-literal=DB_PASSWORD='...' \
  --from-literal=REDIS_PASSWORD='...' \
  --from-literal=JWT_SECRET='...' \
  --from-literal=ADMIN_PASSWORD='...' \
  -n flyiam

export FLYIAM_EXISTING_SECRET="flyiam-secret"
helmfile sync
```

> Secret 需包含 key：`DB_PASSWORD`、`REDIS_PASSWORD`、`JWT_SECRET`、`ADMIN_PASSWORD`。
> 若应用凭据由自动初始化生成，则无需在 Secret 中提供 `CASDOOR_CLIENT_ID/SECRET`。

## 运维操作

统一在 `charts/flyiam-chart` 目录执行：

```bash
# 安装部署
helmfile -f helmfile.yaml.gotmpl sync

# 更新（修改配置/镜像后重新同步）
helmfile -f helmfile.yaml.gotmpl diff     # 查看变更
helmfile -f helmfile.yaml.gotmpl sync     # 应用变更

# 指定环境
helmfile -f helmfile.yaml.gotmpl -e prod sync

# 卸载
helmfile -f helmfile.yaml.gotmpl destroy
```

## 故障排查

| 现象 | 处理 |
|------|------|
| Pod Pending（节点亲和性不满足） | `kubectl get nodes -l flyiam=true` 确认节点已打标签，或调整 `FLYIAM_NODE_LABEL` |
| Pod CrashLoopBackOff | `kubectl logs` 查看；确认数据库可达、`JWT_SECRET` 与 `ADMIN_PASSWORD` 已设置 |
| Casdoor 未就绪 | FlyIAM 启动时会等待 Casdoor（最多 60s），确认 Casdoor Pod 正常 |
| 登录报 Redirect URI 错误 | 开启 `FLYIAM_CASDOOR_AUTO_REDIRECT_URI=true` 或手工加入白名单 |
| 浏览器跳转 localhost | 设置 `FLYIAM_CASDOOR_PUBLIC_ENDPOINT` 为浏览器可达的外置域名（标准端口 80/443） |

## 更多文档

- [Kubernetes 部署](../docs/deployment/kubernetes.md)
- [Casdoor 配置](../docs/deployment/casdoor.md)
- [架构设计](../docs/design/architecture.md)
