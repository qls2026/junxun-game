# 岗位值守 · 安卓 App（WebView 壳）

把「校园岗位值守管理」网页打包成安卓 App。网页本体不修改，App 就是一个轻量 WebView 外壳：全屏、无地址栏、有启动页、断网有重试页、支持返回键与下拉刷新。

## 功能

- 启动即进入值守表页面（URL 已内置）
- 全屏 WebView，跟随页面自身的移动端布局
- 返回键：网页内可回退就回退，否则再按一次退出
- 下拉刷新（页面顶部时）
- 离线/加载失败显示重试页
- 外部链接（电话、短信、其他应用）交给系统处理
- 自适应图标、启动页

## 技术参数

| 项 | 值 |
| --- | --- |
| 包名 | `com.qls.campusduty` |
| 版本 | 1.0.0 (versionCode 1) |
| minSdk | 24（Android 7.0+） |
| targetSdk / compileSdk | 34 |
| 依赖 | 无（纯 framework WebView） |

## 修改网址

编辑 `app/src/main/java/com/qls/campusduty/MainActivity.java` 顶部的 `START_URL` 常量。

## 构建

推送到 `main` 分支即触发 GitHub Actions，产物在 Actions → 对应 run → Artifacts（`campus-duty-apk`）。

本地构建需要 Android SDK：

```bash
gradle assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

## 安装

1. 电脑下载 artifact 里的 `app-debug.apk`
2. 传到安卓手机（微信/QQ/数据线均可）
3. 手机安装时如提示「未知来源」，允许安装即可

debug 包用通用调试证书签名，可直接安装；如需长期自签证书发布，可在 workflow 里加 keystore 步骤。