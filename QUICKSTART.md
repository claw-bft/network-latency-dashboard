# 网络延迟监控器

## 快速开始

```bash
# 安装要求: Python 3.8+
python3 network_monitor.py
```

## 文件说明

- `network_monitor.py` - 核心监控脚本
- `latency_report.html` - 生成的可视化报告
- `latency_data.json` - 历史数据存储

## 监控目标

默认监控以下节点：
- GitHub (github.com) - 开发者必备
- Google (google.com) - 国际网络质量
- Baidu (baidu.com) - 国内网络质量

## 定时运行

```bash
# 每小时执行一次监控
crontab -e
# 添加: 0 * * * * cd /path/to/dashboard && python3 network_monitor.py
```
