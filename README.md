# WeatherBot

WeatherBot 从 OpenWeather One Call API 3.0 获取指定地点的天气，并通过企业微信群机器人发送中文日报。日报包含当前天气、今日最高和最低气温、降雨概率、紫外线指数，以及按天气情况生成的提示。

## 在 GitHub Actions 上运行

1. 在 [`daily_weather.py`](daily_weather.py) 中将 `LAT` 和 `LON` 改为目标地点的纬度和经度。
2. 准备可调用 OpenWeather One Call 3.0 的 API Key，并在接收日报的企业微信群中添加群机器人。
3. 在仓库的 **Settings → Secrets and variables → Actions** 添加以下两个仓库密钥。

   | 密钥 | 值 |
   | --- | --- |
   | `OWM_API_KEY` | OpenWeather API Key |
   | `WECOM_KEY` | 企业微信机器人 Webhook URL 中 `key=` 后的值 |

4. 在 **Actions → Daily Weather Push** 选择 **Run workflow**，然后查看群消息与运行日志。测试会向已配置的群实际发送一条日报。

[`weather.yml`](.github/workflows/weather.yml) 当前按每天 UTC 22:00（北京时间次日 06:00）调度。要调整时间，请修改工作流中的 `cron`。消息日期取自脚本进程的时区。在使用 UTC 的 runner 上，推送时间可能已经是北京时间次日，而正文日期仍是 UTC 当日。

## 本地运行

工作流使用 Python 3.9，脚本依赖 `requests`。在当前终端设置好 `OWM_API_KEY` 和 `WECOM_KEY` 后运行以下命令。

```bash
python -m pip install requests
python daily_weather.py
```

如果工作流显示完成但群里没有收到消息，请检查日志中的「获取天气失败」或「推送结果」。脚本会记录请求错误，部分失败仍会以正常退出码结束。密钥请保存在本地环境变量或 GitHub Actions Secrets 中。
