# 什么值得买自动签到

本仓库通过 GitHub Actions 定时运行 [enwaiax/smzdm-bot](https://github.com/enwaiax/smzdm-bot)，完成每日签到、签到奖励、免费抽奖和每日任务。上游代码版本固定在已核对的提交，需要升级时更新 `.github/workflows/checkin.yaml` 中的 `ref` 即可。

## Secrets 配置

进入仓库的 `Settings -> Secrets and variables -> Actions` 添加以下配置：

- `SMZDM_COOKIE`：必填。手机抓包获取什么值得买 App 请求头里的完整 Cookie。
  - Android 端 Cookie 需包含 `sess`、`smzdm_id`、`device_id`，程序会自动计算 `sk`，无需单独填 `SMZDM_SK`。
  - iPhone 端 Cookie 需包含 `sess` 和 `device_smzdm=iphone`，不需要 `sk`。
- `SMZDM_USERS`：可选，多账号 JSON 数组，配置后优先于 `SMZDM_COOKIE`。
- 通知渠道按需配置，填了哪项就自动启用哪项：
  - 钉钉：`SMZDM_DINGTALK_WEBHOOK`、`SMZDM_DINGTALK_SECRET`
  - 飞书：`SMZDM_FEISHU_WEBHOOK`、`SMZDM_FEISHU_SECRET`
  - Bark：`SMZDM_BARK_PUSH`
  - 企业微信：`SMZDM_WECOM_WEBHOOK`
  - PushPlus：`SMZDM_PUSH_PLUS_TOKEN`
  - ServerChan：`SMZDM_SC_KEY`
  - Telegram：`SMZDM_TG_BOT_TOKEN`、`SMZDM_TG_USER_ID`

## 定时与手动触发

- 定时执行：每天 UTC `00:23`，即北京时间 `08:23`。
- 手动执行：在 `Actions -> SMZDM Checkin` 页面点击 `Run workflow`。
- GitHub 对连续 60 天无提交的仓库可能会暂停定时任务，建议定期检查运行状态或在失效时手动重新启用。
