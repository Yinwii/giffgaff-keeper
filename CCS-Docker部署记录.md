# CCS 服务器 Docker 部署记录

> 服务器：CCS / ColoCrossing `<服务器IP>`，SSH 端口 `<SSH端口>`（root + 密码登录）
> 两个服务均为 `docker run` 部署，`--restart=always` 开机自启，未使用 docker-compose
> 记录日期：2026-12-12

## 网络说明（重要）

- CCS 公网只放行 **80** 和 **<SSH端口>** 端口；8080 / 3002 / 443 从公网进不来。
- 80 端口已被 `plane-app-proxy` 容器占用。
- 因此 8080 / 3002 目前仅供服务器本地 / 内网访问，外网访问需另配反向代理（当前未配）。

---

## 一、FileBrowser Quantum

Web 文件管理器（官方镜像），管理整个服务器根目录。

### 部署命令

```bash
mkdir -p /root/docker_data/filebrowser/data

docker run -d --restart=always -p 8080:80 \
  --user root \
  -v /root/docker_data/filebrowser/data:/home/filebrowser/data \
  -v /:/host \
  --name filebrowser \
  gtstef/filebrowser:latest
```

### 配置文件

路径：`/root/docker_data/filebrowser/data/config.yaml`

```yaml
http:
  port: 80
  baseURL:  "/"
server:
  logging:
    - levels: "info|error|warning|debug"
      apiFilter: 'disabled'
  sources:
    - path: "/host"
auth:
  methods:
    password:
      enabled: true
      minLength: 5
      signup: false
    passkey:
      enabled: false
```

### 关键信息

| 项目 | 值 |
|------|-----|
| 容器名 | `filebrowser` |
| 镜像 | `gtstef/filebrowser:latest` |
| 端口映射 | `8080:80` |
| 访问（内网） | `http://<服务器IP>:8080` |
| 账号 | `admin` |
| 初始密码 | `<初始密码>`（首次启动日志生成） |
| 配置/数据库 | `/root/docker_data/filebrowser/data` |
| 管理文件 | 整个根目录 `/` → 容器 `/host` |

### 部署要点

1. 官方镜像启动必须有 `config.yaml`，否则 FATAL 循环重启。配置从镜像内 `/home/filebrowser/config.yaml` 模板改写。
2. 容器内是 uid 1000 用户，挂载目录需 `chown -R 1000:1000 /root/docker_data/filebrowser`（本项目用 `--user root` 读全盘，仍建议保留属主设置）。
3. 数据源最初挂空目录 `/srv` 导致列表为空；后改为挂整个根目录 `-v /:/host` + config `path: "/host"`。
4. 首次进页面弹 "Welcome / 创建了新数据库" 是正常提示，点 ACKNOWLEDGE 即可。
5. ⚠️ 整个根目录为**可读写**挂载，能看到并修改系统文件。如只需浏览，改为只读 `-v /:/host:ro`。

---

## 二、Sun-Panel

导航面板（官方镜像），版本 2.0.2。

### 部署命令

```bash
mkdir -p /root/docker_data/sun-panel/conf

docker run -d --restart=always -p 3002:3002 \
  -v /root/docker_data/sun-panel/conf:/app/conf \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --name sun-panel \
  hslr/sun-panel:latest
```

### 关键信息

| 项目 | 值 |
|------|-----|
| 容器名 | `sun-panel` |
| 镜像 | `hslr/sun-panel:latest`（当前 v2.0.2） |
| 端口映射 | `3002:3002` |
| 访问（内网） | `http://<服务器IP>:3002` |
| 账号 | `admin@sun.cc` |
| 初始密码 | `<初始密码>` |
| 配置目录 | `/root/docker_data/sun-panel/conf` |

### 备份导入说明

- v2 的"设置 → 导出导入"只认 **ZIP** 包，内部文件必须是 `config.json`。
- v1.x 的 `.json` 备份不能直接导入：外层 `version` 必须为 `"2.0"`，且字段结构需转换（children→items、平铺字段→cardData 等）。
- 已转换好的备份：`SunPanel-Data-v2-for-import.zip`（本地 `D:\LeStoreDownload\03-配置脚本\`，服务器 `/root/`）。
- 导入时在 UI 选该 ZIP 即可；若提示"低版本配置"属正常，点继续。

---

## 三、常用运维命令

```bash
# 查看两个容器状态
docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}' | grep -E 'filebrowser|sun-panel'

# 重启
docker restart filebrowser
docker restart sun-panel

# 看日志
docker logs -f filebrowser
docker logs -f sun-panel

# 停止 / 删除（删除会丢容器，数据卷目录仍在）
docker stop filebrowser
docker rm filebrowser
```

## 附：SSH 连接 CCS

本机到 CCS 用密码认证（端口 <SSH端口>）。若用 OpenSSH 非交互登录，可配合 askpass：

```bash
cat > /tmp/askp.sh <<'EOF'
#!/bin/sh
echo '<密码>'
EOF
chmod +x /tmp/askp.sh
SSH_ASKPASS=/tmp/askp.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0 \
  ssh -p <SSH端口> -o StrictHostKeyChecking=no \
  -o PreferredAuthentications=password -o PubkeyAuthentication=no \
  -n root@<服务器IP> "<远程命令>"
```
