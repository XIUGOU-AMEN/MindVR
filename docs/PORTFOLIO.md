# 展示站（portfolio）部署说明

展示站是 MindVR 的对外门面：一个**零依赖 Node 服务**，负责静态托管、漂流瓶持久化，并把
`/api/v1/*` 反向代理到后端。它与主应用（`http://<host>:8080`）共用同一套 FastAPI 后端。

- 线上地址：`https://mindvr.duckdns.org:3001`
- 容器：`mindvr-portfolio`（Node，内部端口 3001）+ `mindvr-portfolio-tls`（nginx，对外 3001 → 内部 8443）

---

## 1. 目录结构

```text
portfolio/
├── index.html              粒子首页 / 手势 / 漂流瓶 UI（单文件，含内联 CSS）
├── server.js               静态托管 + 漂流瓶 API + /api/v1 反向代理（无外部依赖）
├── assets/
│   ├── gesture.js          MediaPipe Hands 手势识别（懒加载）
│   ├── i18n/               7 种语言文案
│   └── mediapipe/          MediaPipe 的 wasm / tflite / data（本地化，见第 4 节）
├── mindvr/                 MindVR 3D 演示的构建产物（Vite + three.js）
├── models/                 GLB 场景模型
├── Dockerfile              node:20-alpine
└── nginx-tls.conf          HTTPS 入口配置
```

---

## 2. 启动

```bash
docker compose up -d --build portfolio portfolio-tls
docker compose ps
```

环境变量（已在 `docker-compose.yml` 中设好）：

| 变量 | 作用 |
| --- | --- |
| `PORT` | Node 服务监听端口，默认 `3001` |
| `MINDVR_API` | 反向代理目标，容器内填 `http://backend:8000` |
| `XL_DATA_DIR` | 漂流瓶数据目录，默认 `/app/data` |

漂流瓶数据挂在命名卷 `portfolio-data` 上，容器重建不丢。

---

## 3. HTTPS（摄像头功能的硬前提）

浏览器只在**安全上下文**（`https://` 或 `localhost`）下暴露 `navigator.mediaDevices`。
用 `http://` 访问时 `navigator.mediaDevices` 为 `undefined`，手势模块会静默返回，表现为
「点『开启手势』没反应」——这不是缺文件。

`nginx-tls.conf` 在 8443 端口监听 TLS，并把请求转发到 `portfolio:3001`，对外仍暴露 3001：
`0.0.0.0:3001 → 容器 8443`。

### 3.1 证书选择

| 方式 | 是否受信任 | 适用 |
| --- | --- | --- |
| Let's Encrypt（DNS-01）| ✅ 全部浏览器 | 生产/演示，需一个域名 |
| 自签证书 | ❌ 首次访问需手动放行 | 仅内网或临时调试 |

推荐 Let's Encrypt。以 DuckDNS 为例：

```bash
# 1) 建子域名并指向服务器 IP
curl "https://www.duckdns.org/update?domains=mindvr&token=<TOKEN>&ip=<PUBLIC_IP>"

# 2) 用 acme.sh 做 DNS-01 验证（不需要 80 端口，也不需要备案）
export DuckDNS_Token="<TOKEN>"
~/.acme.sh/acme.sh --issue --dns dns_duckdns -d mindvr.duckdns.org --server letsencrypt

# 3) 安装到 nginx 挂载目录并重载
~/.acme.sh/acme.sh --install-cert -d mindvr.duckdns.org --ecc \
  --key-file       ./tls/key.pem \
  --fullchain-file ./tls/cert.pem \
  --reloadcmd      "docker restart current-portfolio-tls-1"
```

`tls/` 含私钥，已在 `.gitignore` 中排除，**不得提交**。

### 3.2 验收

```bash
# 不要加 -k：要让系统 CA 真正校验一次
curl -s -o /dev/null -w "%{http_code}\n" https://<域名>:3001/
echo | openssl s_client -connect <域名>:3001 -servername <域名> 2>&1 | grep "Verify return code"
# 期望：200 与 "Verify return code: 0 (ok)"
```

---

## 4. MediaPipe 资源本地化（必做）

`assets/gesture.js` 默认从 `cdn.jsdelivr.net` 拉取 wasm 与模型（合计约 24 MB）。该 CDN 在国内
访问不稳定，加载失败时**不报错、只静默不响应**，表现为摄像头已授权但挥手无反应。

因此把资源落到同源目录，并改写基址：

```bash
BASE="https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1675469240"
mkdir -p assets/mediapipe
for f in hand_landmark_full.tflite hand_landmark_lite.tflite hands.binarypb hands.js \
         hands_solution_packed_assets.data hands_solution_packed_assets_loader.js \
         hands_solution_simd_wasm_bin.js hands_solution_simd_wasm_bin.wasm \
         hands_solution_wasm_bin.js hands_solution_wasm_bin.wasm; do
  curl -sL -o "assets/mediapipe/$f" "$BASE/$f"
done

# gesture.js 中：
#   var MP_BASE = "https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1675469240/";
# 改为：
#   var MP_BASE = "/assets/mediapipe/";
```

改完后必须**重建镜像**（资源是 `COPY` 进镜像的），并让浏览器强刷（`Ctrl + Shift + R`）以丢弃旧的 `gesture.js`。

---

## 5. 反向代理与漂流瓶

`server.js` 同时承担三件事：

1. 托管 `portfolio/` 下的静态文件（`index.html`、`mindvr/`、`assets/`）；
2. 漂流瓶接口：`GET/POST /api/bottles`、回信、删除（删除需 `ADMIN_TOKEN`）；
3. 把 `/api/v1/*` 转发到 `MINDVR_API`，因此前端用**相对路径**请求即可，不存在跨域与混合内容问题。

> 注意：静态路由对无扩展名且不以 `/` 结尾的路径会自动补 `.html`，
> 所以 `/mindvr` 会 404，正确入口是 `/mindvr/index.html`（首页已按此链接）。

---

## 6. 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 点「开启手势」无反应、无授权弹窗 | 页面不是 `https://` | 用 HTTPS 入口，或本机 `localhost` |
| 摄像头已授权，挥手无响应 | MediaPipe 资源加载失败 | 按第 4 节本地化并强刷 |
| `http://<ip>:3001` 返回 400 | nginx 只接受 TLS | 改用 `https://` |
| 证书警告 | 自签证书 | 换 Let's Encrypt，见 3.1 |
| 漂流瓶数据丢失 | 未挂卷 | 确认 `portfolio-data` 卷存在 |