# Xiaomi-CarSickFix

「晕车缓解」开启后，部分应用的按钮点不动。原因是那层遮罩带着 `FLAG_WINDOW_IS_OBSCURED`，被防点击劫持机制拦了。这个 LSPosed 模块给遮罩补上可信标记，其余行为不变。

An LSPosed module that stops the MIUI car-sickness overlay from swallowing touch events.

## 现象

打开「设置 → 无障碍 / 晕车缓解」后：

- 微信、QQ、支付宝、地图这类应用正常；
- **GitHub 客户端、Chrome 里的部分页面、还有一些用 `setFilterTouchesWhenObscured` 的应用**：点按钮没反应，滑动却正常。

关掉晕车缓解立刻恢复。

## 原因

晕车缓解是 `SecurityCenterCarSickness`（`com.miui.securitycenter`）创建的一个 `TYPE_SYSTEM_OVERLAY` 窗口，alpha 0.8。它没有带 `PRIVATE_FLAG_TRUSTED_OVERLAY`，Android 就认为覆盖这个窗口的应用可能是恶意遮挡，凡是声明了 `filterTouchesWhenObscured` 的视图都会收到 `MotionEvent.FLAG_WINDOW_IS_OBSCURED`，然后**把事件丢掉**。

跟透明度无关：把 alpha 从 0.8 调到 0.1，现象不变，只要窗口还在，标记就还在。

## 做法

hook `WindowManagerImpl#addView` 和 `WindowManagerGlobal#addView`，检查窗口标题是否含 `carsick`（实际值是 `carsick-overlay` 一类），命中就给 `WindowManager.LayoutParams` 补上 `PRIVATE_FLAG_TRUSTED_OVERLAY`。这个常量是 `@hide` 的，用反射从 `WindowManager.LayoutParams` 里读。

改的是标志位，不是窗口本身——遮罩照样显示、照样跟着车动，只是不再被当成可疑窗口。

## 验证

```sh
dumpsys input | sed -n '/TouchStatesByDisplay/,+4p'
```

点屏幕时看 `targetFlags`：修复前带 `WINDOW_IS_OBSCURED`，修复后没有，`dumpsys window` 里该窗口的 `mPrivateFlags` 多出 `0x00080000`。

## 安装

预编译包见 [Releases](https://github.com/YunYanShaoKaoJiang/Xiaomi-CarSickFix/releases)。

- 包名 `com.kernel.xiaomicarsickfix`，版本 1.1。
- 作用域：`com.miui.securitycenter`、`com.miui.securitycore`、`com.miui.securityadd`（`res/values/values.xml` 里的数组）。
- 启用后重启一次「安全中心」相关进程，或直接重启手机。

## 构建

```sh
bash build.sh
```

脚本开头几行把 `SDK`、`BT`、`AJ`、`AAPT2` 写死成了构建机的路径，换机器改那几行就行；`keystore.jks` 不存在时会自动生成一个再签名。依赖是 JDK 和 build-tools 里的 `d8`/`aapt2`/`zipalign`/`apksigner`。

## 已知限制

- 只认标题里带 `carsick` 的窗口。如果哪天 MIUI 改了窗口标题，需要同步改匹配规则。
- 只对「晕车缓解」这一类遮罩生效，不处理其他系统级全屏覆盖（那是另一回事）。
- 不影响 `FLAG_SECURE`（防截屏）相关的行为。

## 许可

MIT
