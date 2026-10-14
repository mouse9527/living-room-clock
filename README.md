# 客厅时钟

横屏全屏的 24 小时制时钟，给放在客厅、插电常亮的旧手机用。

- 黑底大字，时:分 + 小号秒，下方一行日期、星期和农历
- 只横屏，按重力在左右两个横向之间切换（忽略系统旋转锁）、隐藏状态栏和导航栏、保持屏幕常亮
- 锁屏状态下也能显示
- 每 5 分钟轻微挪动位置，防止残影
- 不申请任何权限，不联网；界面在 `app/src/main/assets/clock.html`

## 构建

推送到 `main` 后由 GitHub Actions 构建，APK 在对应 run 的 Artifacts 里；推送 `v*` tag 会同时发布到 Releases。

## 安装

```sh
adb install -r living-room-clock.apk
```

## 开机自启

Android 14 不允许 App 在开机广播里拉起界面，所以开机自启由设备上的 Magisk 模块负责：
开机完成后执行 `am start -n com.mouse.clock/.ClockActivity`。

## 签名

Release 包用固定密钥签名，CI 从仓库 Secrets 读取：

- `SIGNING_KEYSTORE_BASE64`：PKCS12 keystore 的 base64（alias `clock`）
- `SIGNING_PASSWORD`：keystore 与 key 的密码

没有这两个 Secret 时退回 debug 签名，此时升级可能需要先卸载。
