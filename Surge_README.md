# Surge 配置功能增强与规则统一

本项目提供了增强版的 Surge 配置文件，整合了 Quantumult X 的功能特性，实现了规则统一和功能增强。

## 文件说明

### 主要配置文件

1. **Surge_Enhanced.conf** - 完整增强版配置
   - 包含所有策略组和规则
   - 支持三种节点选择模式（手动、故障转移、自动测速）
   - 完整的脚本和重写规则
   - 适合高级用户

2. **Surge_Enhanced_Simple.conf** - 简化版配置
   - 核心功能配置
   - 简化的策略组结构
   - 适合快速部署和使用

3. **Surge_Enhanced.module** - 功能增强模块
   - 可选的高级功能模块
   - 额外的规则和脚本
   - 可在主配置中引用

## 功能特性

### 1. 扩展策略组

#### 服务专用策略组
- **Google** - Google 服务专用
- **AI** - AI 服务（替换原 Intelligence）
- **X(Twitter)** - Twitter 服务专用
- **PikPak** - PikPak 云存储
- **OneDrive** - Microsoft OneDrive
- **Steam** - Steam 游戏平台
- **PayPal** - PayPal 支付服务
- **大陆地区** - 中国大陆服务
- **广告拦截** - 广告拦截策略

#### 地区节点策略组
每个地区提供三种选择模式：
- **手动模式** - 手动选择节点
- **故障转移模式** - 自动故障转移
- **自动测速模式** - 基于延迟自动选择

支持地区：
- 🇭🇰 香港节点
- 🇺🇸 美国节点  
- 🇯🇵 日本节点
- 🇹🇼 台湾节点
- 🇰🇷 韩国节点
- 🇸🇬 狮城节点

### 2. 统一规则集

规则按优先级排序：
1. **广告拦截**（优先级最高）
2. **AI 服务**
3. **Google & YouTube**
4. **GitHub**
5. **PikPak & OneDrive**
6. **Microsoft & Steam**
7. **社交平台**
8. **流媒体**
9. **PayPal**
10. **Apple**
11. **游戏平台**
12. **大陆服务**
13. **GFW & Global**
14. **局域网**
15. **Final**

### 3. 定时脚本功能

- **每日摸鱼** - 每日摸鱼信息
- **每天60秒** - 60秒读懂世界
- **今日热搜** - 热搜榜单
- **今日油价** - 油价信息
- **网络变化信息** - 网络状态监控

### 4. URL 重写规则

- Google.cn 重定向到 Google.com

## 使用方法

### 1. 基础配置

1. 下载对应的配置文件
2. 在 `[Proxy]` 部分添加您的代理服务器
3. 导入 Surge

### 2. 代理服务器配置示例

```ini
# Shadowsocks 示例
HK1 = ss, hk.example.com, 443, encrypt-method=aes-256-gcm, password=your-password

# VMess 示例  
US1 = vmess, ws, us.example.com, 443, uuid=your-uuid, path=/path, tls=true

# Trojan 示例
JP1 = trojan, jp.example.com, 443, password=your-password, sni=jp.example.com
```

### 3. 模块使用

在主配置中添加模块引用：

```ini
[General]
# 引用增强模块
module = https://raw.githubusercontent.com/Toperlock/Quantumult/main/Surge_Enhanced.module
```

## 配置说明

### 策略组逻辑

- **广告拦截**：优先拦截广告和恶意域名
- **AI 服务**：智能选择最优节点访问 AI 服务
- **流媒体**：针对不同流媒体平台优化节点选择
- **游戏平台**：低延迟优先，确保游戏体验
- **大陆地区**：直连优先，必要时走代理

### 规则集说明

所有规则集均使用稳定的源：
- blackmatrix7/ios_rule_script - 主要规则集来源
- ACL4SSR - 补充规则集
- DivineEngine - 系统级规则

### 脚本功能

定时脚本提供日常信息查询功能：
- 汇率、油价、热搜等实用信息
- 网络状态监控
- 节点可用性检测

## 注意事项

1. **节点配置**：请确保在 `[Proxy]` 部分正确配置您的代理服务器
2. **规则更新**：规则集会自动更新，建议定期检查
3. **脚本依赖**：部分脚本需要网络访问，请确保网络通畅
4. **MITM 配置**：如需 HTTPS 解密，请正确配置 MITM 证书

## 兼容性

- **Surge iOS** 4.0+
- **Surge Mac** 4.0+
- **支持模块**：是
- **支持脚本**：是

## 更新日志

### v1.0.0
- 初始版本发布
- 整合 Quantumult X 功能
- 实现规则统一
- 添加增强策略组
- 支持定时脚本

## 贡献

欢迎提交 Issue 和 Pull Request 来改进配置文件。

## 致谢

感谢以下项目的贡献者：
- Quantumult X 开发团队
- blackmatrix7/ios_rule_script
- ACL4SSR
- DivineEngine
- 以及所有开源社区的贡献者

## 许可证

本项目采用 MIT 许可证。