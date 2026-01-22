# Mihomo Docker Compose Template

基于 Docker Compose 的 Mihomo (Clash.Meta) 代理服务部署模板，包含 Metacubexd Web 界面。

## 功能特性

- 🚀 一键部署 Mihomo 代理服务
- 🎨 内置 Metacubexd Web 界面进行可视化配置
- 🔄 支持订阅节点自动更新
- 📊 健康检查与节点自动测速
- 🌐 支持局域网访问

## 快速开始

### 前置要求

- Docker
- Docker Compose

### 配置步骤

1. 复制配置文件：
```bash
cp config.yaml.example config.yaml
```

2. 编辑 `config.yaml`，修改订阅地址：
```yaml
proxy-providers:
  your_proxy_service_name:
    type: http
    url: "your_proxy_service_subscription_url"  # 替换为你的订阅地址
```

3. 启动服务：
```bash
docker-compose up -d
```

## 服务说明

### Metacubexd

- **端口**: 1234
- **访问地址**: http://localhost:1234
- **功能**: Mihomo 的 Web 管理界面，提供可视化配置、节点选择、规则管理等功能

### Mihomo

- **配置端口**: 9090 (RESTful API)
- **代理端口**: 10801 (混合端口，支持 HTTP/SOCKS5)
- **配置文件路径**: `./config.yaml`

## 配置说明

### 端口映射

| 容器端口 | 宿主机端口 | 说明 |
|---------|-----------|------|
| 80 | 1234 | Metacubexd Web 界面 |
| 9090 | 9090 | Mihomo API 端口 |
| 10801 | 10801 | 代理混合端口 |

### 运行模式

Mihomo 支持三种运行模式：
- `global` - 全局代理，所有流量走代理
- `rule` - 规则模式，按规则分流（推荐）
- `direct` - 直连模式，不走代理

在 `config.yaml` 中修改 `mode` 字段即可切换模式。

## 常用命令

```bash
# 启动服务
docker-compose up -d

# 停止服务
docker-compose down

# 查看日志
docker-compose logs -f

# 重启服务
docker-compose restart

# 更新配置（修改 config.yaml 后）
docker-compose restart mihomo
```

## 目录结构

```
.
├── docker-compose.yaml    # Docker Compose 配置文件
├── config.yaml.example    # Mihomo 配置文件模板
└── README.md              # 项目说明文档
```

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 代理测试

Linux 系统可以使用以下命令测试代理是否正常工作：

```bash
# 使用 SOCKS5 代理测试
curl --socks5-hostname [宿主机IP地址]:10801 https://www.google.com

# 使用 HTTP 代理测试
curl -x http://[宿主机IP地址]:10801 https://www.google.com
```

## 注意事项

1. 请确保订阅地址有效，否则节点无法加载
2. 首次启动建议查看日志确认服务正常启动
3. 配置文件修改后需要重启 Mihomo 容器才能生效
4. 生产环境请根据需求调整端口映射和访问限制
5. 局域网访问时，请确保防火墙已放行相应端口
