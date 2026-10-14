# 客厅时钟

横屏全屏的 24 小时制时钟，给放在客厅、插电常亮的旧手机用。

- 黑底大字，时:分 + 小号秒，下方一行日期、星期和农历
- 强制横屏（支持左右翻转）、隐藏状态栏和导航栏、保持屏幕常亮
- 锁屏状态下也能显示，开机后自动打开
- 每 5 分钟轻微挪动位置，防止残影
- 只申请开机广播权限，不联网；界面在 `app/src/main/assets/clock.html`

## 构建

推送到 `main` 后由 GitHub Actions 构建，APK 在对应 run 的 Artifacts 里；推送 `v*` tag 会同时发布到 Releases。

## 安装

```sh
adb install -r living-room-clock.apk
```
