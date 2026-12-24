# FrameDAG Edge

**FrameDAG Edge** 是 FrameDAG 媒体服务器体系的独立边缘接入与管理控制面仓库，包含：

- **Portal (`portal/`)**：WebSocket / WHIP / WHEP 信令与接入网关（`framedag_portal`）
- **Management API (`management_api/`)**：HTTP REST、SQLite 状态存储、API Key / JWT / OIDC / Token 签发（`framedag_management_api`）
- **Management Console (`management_console/`)**：React + Vite 管理控制台
- **Demo (`demo/`)**：单文件浏览器测试控制台
- **Contracts (`contracts/proto/`)**：与 framedag 媒体核心的 proto 契约快照
- **SDK (`sdk/`)**：edge 所需的 auth / net / common / cluster client 公共能力
- **Tests (`tests/`)**：Management API、Portal、认证与 WHIP/WHEP 集成测试

## 与 framedag 媒体核心的关系

```text
浏览器 / 客户端 / 管理员
        │ HTTP / WS / WHIP / WHEP
        ▼
┌────────────── framedag-edge ──────────────┐
│ Portal │ Management API │ Console         │
└─────────┴───────┬────────┴───────────────┘
                  │ gRPC / Cluster Manager
                  ▼
┌────────────── framedag ───────────────────┐
│ Cluster Manager + WebRTC/Audio/Video/     │
│ MediaHub/Recording/Streaming/SIP agents   │
└───────────────────────────────────────────┘
```

- `framedag-edge` 不包含任何媒体编解码/媒体转发实现；
- Portal 以 `purpose="portal"` 注册到 Cluster Manager，并通过 MediaHub gRPC 完成信令与媒体订阅编排；
- Management API 管理会话、端点、Token、API Key 与 Portal 配置；
- Management API 与 Portal 通过 `FRAMEDAG_INTERNAL_TOKEN` 以及 `/internal/tokens/consume`、`/.well-known/jwks.json` 契约协作。

## 构建（C++20 / CMake）

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

默认使用同级 `../framedag` 源码与 `../framedag/build` 构建目录进行集成测试。若路径不同，可显式指定：

```bash
cmake -S . -B build -G Ninja \
  -DFRAMEDAG_CORE_ROOT=/path/to/framedag \
  -DFRAMEDAG_CORE_BUILD=/path/to/framedag/build
```

仅构建二进制（不运行集成测试）：

```bash
cmake -S . -B build -G Ninja -DFRAMEDAG_EDGE_BUILD_TESTS=OFF
```

构建产物：

- `build/bin/framedag_management_api`
- `build/bin/framedag_portal`

## 构建 Management Console

```bash
cd management_console
npm ci
npm run build
```

Management API 可通过 `--demo-dir <path>` 托管控制台构建产物（`management_console/dist` 或 `demo/`）。

## 运行

先启动 framedag 媒体核心（Cluster Manager 与各媒体 Agent），再启动 edge 服务：

```bash
./scripts/start_edge.sh start
./scripts/start_edge.sh status
./scripts/start_edge.sh stop
```

共用环境变量：

- `FRAMEDAG_PID_DIR`（默认 `/tmp/framedag-cpp20`，与 framedag 核心共享 `internal.token`）
- `FRAMEDAG_IP`、`FRAMEDAG_CLUSTER_PORT`、`FRAMEDAG_MEDIA_HUB_PORT`
- `FRAMEDAG_MGMT_PORT`、`FRAMEDAG_PORTAL_PORT`、`FRAMEDAG_DB_PATH`
- `FRAMEDAG_BOOTSTRAP_API_KEY`、`FRAMEDAG_TLS_CERT`、`FRAMEDAG_TLS_KEY`、`FRAMEDAG_DEMO_DIR`

## 测试

```bash
ctest --test-dir build --output-on-failure --timeout 60
```

测试覆盖：

- `test_management_api`：REST API、会话、媒体流 OAM 代理
- `test_auth_and_oidc`：Ed25519 JWT、Refresh Cookie 轮换、API Key、OIDC
- `test_p1_reliability`：Cluster Worker 重连、Portal/Management 可靠性
- `test_portal_e2e`：完整 Portal WebSocket / SFU / MCU 工作流
- `test_streaming_and_whip_whep`：Streaming Agent + Portal WHIP/WHEP
- `test_tls_wss_https`：HTTPS / WSS / Token 校验
