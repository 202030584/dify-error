# Dify 错误

关于 Dify 1.16 版本一直出现同步数据的错误

---

## 1. 问题现象

链接访问 Dify 工作台，出现同步网络一直稍等，查看 console 存在 WebSocket 链接错误。

---

## 2. 配置 `.env` 文件

### 2.1 配置创建数据库

Dify 1.16.1 的 Plugin Daemon 需要独立的 `dify_plugin` 数据库。

```bash
docker exec docker-db_postgres-1 psql -U postgres -c "CREATE DATABASE dify_plugin;"
echo "DB_PLUGIN_DATABASE_URL=postgresql://postgres:你的密码@db_postgres:5432/dify_plugin" >> .env
```

### 2.2 前端地址配置错误

修改 `.env` 配置文件（浏览器从 Windows 访问虚拟机，使用 `localhost` 指向的是 Windows 自己而非虚拟机）。

（1）获取虚拟机地址：

```bash
hostname -I
```

（2）配置：

```bash
CONSOLE_API_URL=虚拟地址
APP_API_URL=虚拟地址
CONSOLE_WEB_URL=虚拟地址
APP_WEB_URL=虚拟地址
NEXT_PUBLIC_SOCKET_URL=ws://虚拟地址
```

### 2.3 Console 存在 Connection rejected by server 错误

因为 `SECRET_KEY` 为空导致所有认证 token 签名验证失败，服务端主动拒绝 WebSocket 连接。

（1）配置 `.env`：

生成随机密钥：

```bash
NEW_SECRET=$(openssl rand -base64 42)
```

配置更新密钥：

```bash
sed -i "s#^SECRET_KEY=.*#SECRET_KEY=$NEW_SECRET#" .env
```

验证修改：

```bash
grep "^SECRET_KEY=" .env
```

---

## 3. 重启服务

```bash
docker compose down
docker compose up -d
```
