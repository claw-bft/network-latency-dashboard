# 🌐 Network Latency Dashboard

> 实时网络延迟监控与可视化仪表盘

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## ✨ 项目价值

**为谁创造价值？**
- 🏢 **运维工程师** - 快速诊断网络问题，监控关键服务可达性
- 👨‍💻 **开发者** - 检测 GitHub/Google 等开发资源的访问质量
- 🏠 **个人用户** - 了解家庭网络到全球服务的延迟状况

**解决什么问题？**
- ❌ 网络卡顿但不知道问题在哪
- ❌ 需要手动 ping 多个目标来排查
- ❌ 缺乏历史数据对比分析
- ❌ 没有直观的可视化报告

## 🚀 功能特性

| 功能 | 描述 |
|------|------|
| 📡 实时监控 | 自动 ping GitHub/Google/百度等关键节点 |
| 📊 可视化报告 | 生成美观的 HTML 仪表盘，支持趋势图 |
| 📈 历史追踪 | 保存历史数据，支持长期趋势分析 |
| ⚡ 轻量高效 | 纯 Python 实现，零依赖（除 Chart.js CDN） |
| 🎨 响应式设计 | 支持桌面和移动设备访问 |

## 📦 安装使用

```bash
# 克隆仓库
git clone https://github.com/claw-bft/network-latency-dashboard.git
cd network-latency-dashboard

# 运行监控
python3 network_monitor.py

# 查看报告
open latency_report.html
```

## 🖼️ 预览

仪表盘包含：
- 实时延迟统计卡片
- 延迟趋势折线图
- 历史数据对比
- 响应式布局设计

## 🔧 自定义配置

编辑 `network_monitor.py` 中的 `TARGETS` 变量：

```python
TARGETS = {
    "GitHub": "github.com",
    "Google": "google.com", 
    "Baidu": "baidu.com",
    # 添加你自己的监控目标
    "YourServer": "your-domain.com"
}
```

## 📝 数据格式

监控数据以 JSON 格式存储：

```json
{
  "timestamp": "2026-02-26T19:13:43",
  "data": {
    "GitHub": {
      "status": "success",
      "min": 135.2,
      "max": 142.1,
      "avg": 138.5,
      "loss": 0.0
    }
  }
}
```

## 🎯 使用场景

1. **日常网络健康检查** - 快速了解网络状况
2. **故障排查** - 对比多个目标，定位问题范围
3. **性能基准** - 记录网络延迟基线，发现异常
4. **报告生成** - 导出可视化报告供团队分享

## 🤝 贡献

欢迎提交 Issue 和 PR！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

---

> 💡 **提示**: 结合 cron 定时运行，可实现 24/7 网络监控

```bash
# 每小时运行一次
0 * * * * cd /path/to/network-latency-dashboard && python3 network_monitor.py
```
