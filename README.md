# air-apk-64bit

> Adobe AIR APK：32位 → 64位 ARM 完整转换工作流

## 触发方式

```
/air-apk-64bit
```

或直接描述需求，例如"把这个 APK 转成 64 位"、"移除 CloudInject 重新打包"。

## 适用场景

- 32 位 Adobe AIR APK 需要添加 arm64-v8a 支持
- 移除 CloudInject / 云注入等第三方注入层
- AndroidManifest 现代化（targetSdk=33, 适配 Android 13+）
- Harman AIR SDK 组件的下载与匹配

## 核心流程

```
分析 → 清洗注入层 → 更新Manifest → 下载匹配SDK → 合并DEX → 替换原生库 → 打包签名 → 模拟器验证
```

## 关键洞察

`runtimeClasses.jar` 和 `libCore.so` **必须来自同一个 AIR SDK 版本**。

- Java 运行时：`lib/android/lib/runtimeClasses.jar`
- ARM64 原生库：`runtimes/air/android/device/arm8/Runtime.apk` → `lib/arm64-v8a/libCore.so`

版本不匹配会导致 `Failed to register native method` 崩溃。

## 依赖

| 工具 | 用途 |
|------|------|
| apktool | APK 解码/重建 |
| d8 (Android SDK) | JAR → DEX |
| baksmali | DEX → Smali |
| zipalign + apksigner | 对齐 + 签名 |
| curl (+ proxy :7890) | 下载 Harman AIR SDK |

## 8 个阶段

| # | 阶段 | 要点 |
|---|------|------|
| 1 | 分析 | 识别原生库架构、注入框架、AIR 版本 |
| 2 | 清洗 | 删除 classes2.dex、cloudinject、libysshared.so |
| 3 | 下载 SDK | 通过 `api.airsdk.harman.com` REST API，约 570 MB |
| 4 | 提取运行时 | 从 SDK ZIP 中提取 runtimeClasses.jar + Runtime.apk |
| 5 | 转换 Smali | d8 转换 JAR→DEX，baksmali 反编译 |
| 6 | 合并 DEX | 新运行时为底，保留原包独有的 ADT 生成类 |
| 7 | 替换原生库 | 用 Runtime.apk 中的 libCore.so 替换 |
| 8 | 打包测试 | zipalign → apksigner → adb install → logcat 验证 |

## 常见问题速查

| 错误 | 原因 | 修复 |
|------|------|------|
| `Failed to register native method` | runtime + libCore 版本不匹配 | 确保同版本 |
| `MANIFEST_MALFORMED` | 缺少 `android:exported` | 为 LAUNCHER activity 添加 |
| `resources.arsc must be uncompressed` | targetSdk ≥ 30 要求 | apktool.yml 加 `doNotCompress: [arsc]` |
| `ClassNotFoundException: CameraUIProvider` | ADT 生成类丢失 | 合并时保留原始独有类 |
| `NO_MATCHING_ABIS` | 模拟器不兼容架构 | 使用 Google APIs 镜像（含 ARM 翻译） |

## 安装

```bash
# 导入技能文件
claude skills install air-apk-64bit.skill
```
