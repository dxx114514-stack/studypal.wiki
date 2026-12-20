> 最后更新：2026-12-20 / 适用版本 0.1.2

# 12 F-Droid 发布

F-Droid 只分发**从源码构建**、使用**宽松或自由许可**、**无广告无追踪**的应用，并且用 F-Droid 自己的密钥签名。本节记录本项目与之对齐的做法、已完成的准备，以及提交前仍需补齐的物料。

## 收录条件对照

| F-Droid 要求 | 本项目现状 | 结论 |
| --- | --- | --- |
| 自由软件许可 | MIT，`LICENSE` 在仓库根 | 满足 |
| 从源码可构建 | `android/` 工程入库，`npm ci` + `electron-vite build` + `cap sync` + Gradle | 满足 |
| 无预编译二进制 | 依赖全部经 npm / Maven 解析，`scandelete: node_modules` | 满足 |
| 无广告、无追踪、无遥测 | 无统计 SDK、无账号、无云端数据库 | 满足 |
| 依赖许可可分发 | 生产依赖仅 MIT / Apache-2.0 / BSD / ISC / 0BSD，`npm run licenses:check` 门禁 | 满足 |
| 应用名与描述 | `fastlane/metadata/android/{en-US,zh-CN}/` | 满足 |
| 图标与截图 | 目前仍是 Capacitor 默认图标，无截图 | **待补** |
| versionCode 单调递增 | 由 `android/app/build.gradle` 固定维护 | 满足 |

## 本次为 F-Droid 做的改动

| 改动 | 位置 | 说明 |
| --- | --- | --- |
| Android 工程入库 | `../android/` | 之前被 `.gitignore` 排除，CI 每次 `cap add android` 现场生成；现在改为提交工程、CI 只做 `cap sync` |
| 原生权限入库 | `../android/app/src/main/AndroidManifest.xml` | 相机、图片读取、通知、旧版存储权限与 `uses-feature` 直接写在清单里 |
| 签名与混淆入库 | `../android/app/build.gradle`、`proguard-rules.pro` | 签名仍由环境变量 `ANDROID_KEYSTORE_*` 决定，缺失时回退未签名 |
| 固定版本号 | `../android/app/build.gradle` | `versionCode 102`、`versionName "0.1.2"`，不再由 CI 运行号生成 |
| 版本一致性校验 | `../.github/workflows/release.yml` | 发版时校验 `versionName` 与 `package.json` 一致，不一致直接失败 |
| 双语商店元数据 | `../fastlane/metadata/android/` | 标题、简短描述、完整描述 |
| 配方草稿 | `../fdroid/org.dxx.studypal.yml` | 提交到 fdroiddata 时改名为 `metadata/org.dxx.studypal.yml` |
| **.gitignore 修正** | `../.gitignore` | 原来的 `android/` 是通配写法，连 `fastlane/metadata/android/` 一起忽略了；现已去掉该规则并保留 `ios/` |

## F-Droid 如何构建本项目

F-Droid 的构建机不接受预编译产物，配方里做三件事：

1. `npm ci` 安装依赖；
2. `npm run build` 生成 `out/renderer`，再 `npx cap sync android` 把 Web 产物与插件工程同步进 `android/`；
3. 用仓库内的 Gradle Wrapper 执行 `assembleRelease`（`gradle: - yes`）。

配方骨架（完整文件见 `../fdroid/org.dxx.studypal.yml`）：

```yaml
Builds:
  - versionName: 0.1.3
    versionCode: 103
    commit: v0.1.3
    subdir: android/app
    sudo:
      - apt-get update
      - apt-get install -y nodejs npm
    init:
      - cd ../..
      - npm ci
    prebuild:
      - cd ../..
      - npm run build
      - npx cap sync android
      - mkdir -p android/app/src/main/assets
      - cp THIRD_PARTY_NOTICES.md LICENSE android/app/src/main/assets/
    gradle:
      - yes
    scandelete:
      - node_modules
```

要点：

| 项 | 原因 |
| --- | --- |
| `subdir: android/app` | Capacitor 工程的 `settings.gradle` 在上一级，Gradle 会向上查找；`gradlew` 也在 `android/` |
| `prebuild` 里 `cd ../..` | 命令默认在 `subdir` 下执行，要回到仓库根才能跑 npm 脚本 |
| `scandelete: node_modules` | 扫描源码前剔除第三方依赖，避免被判定为携带预编译二进制；构建时由 `npm ci` 重新生成 |
| 复制许可证 | F-Droid 版同样需要随包分发 `THIRD_PARTY_NOTICES.md` 与 `LICENSE` |

## 提交流程

1. Fork [fdroiddata](https://gitlab.com/fdroid/fdroiddata)。
2. 把 `../fdroid/org.dxx.studypal.yml` 复制为 `metadata/org.dxx.studypal.yml`，把 `commit` 改成真实的 tag 或 SHA。
3. 本地校验（需要 `fdroidserver`）：

   ```bash
   fdroid readmeta
   fdroid lint org.dxx.studypal
   fdroid rewritemeta org.dxx.studypal
   ```

4. 发起 Merge Request，标题写 `New app: dxx's StudyPal (org.dxx.studypal)`。
5. 审核通过后由 F-Droid 构建机签名并上架；后续版本只需在 `Builds` 里追加条目。
6. 首次收录后，可以在 `metadata/org.dxx.studypal/` 里补充 `en-US` 与 `zh-CN` 的截图、`featureGraphic` 等物料。

## 签名与安装注意

| 事项 | 说明 |
| --- | --- |
| 签名密钥 | F-Droid 用自己的密钥签名，与 GitHub Release 的 `dxxself.jks` 不同 |
| 覆盖安装 | 同一包名但签名不同，**不能互相覆盖升级**，切换渠道需要先卸载（本地数据会丢，先导出备份） |
| `mapping.txt` | 只对自签名渠道有意义，F-Droid 渠道的崩溃栈以 F-Droid 构建为准 |
| 更新节奏 | F-Droid 上架有滞后，新版本以 fdroiddata 的 `Builds` 条目为准 |

## 版本号策略

`versionCode` 规则：`主版本 × 10000 + 次版本 × 100 + 修订号`。

| 版本 | versionCode |
| --- | --- |
| 0.1.2 | 102 |
| 0.1.3 | 103 |
| 0.2.0 | 200 |
| 1.0.0 | 10000 |

发版时必须同时修改三处并保持一致：`package.json` 的 `version`、`android/app/build.gradle` 的 `versionName` 与 `versionCode`。CI 会校验前两者，`versionCode` 只增不减，避免 F-Droid 判定为降级。

## AntiFeatures 与使用条款

当前不声明任何 AntiFeatures，理由：

- **不是 NonFreeNet**：应用不内置任何服务端，模型端点由用户填写，可指向本机 Ollama / LocalAI；不连接开发者运营的服务器。
- **不是 Tracking / Ads / Telemetry**：无统计、无广告、无账号，数据只在本机 IndexedDB。
- **不是 NonFreeAdd / NonFreeDep**：没有非自由插件或推荐的非自由应用。

首次启动的 EULA 弹窗只是一份免责与使用边界声明，不限制运行、修改、再分发等自由，不属于 AntiFeature。若审核提问，答复要点：

1. 不勾选同意则不进入主界面，属于免责声明的常见做法，不是账号或付费墙；
2. 不同意可直接卸载，或从源码自行构建并移除该组件；
3. 文本内容见 [11-使用条款](11-使用条款.md)，源码见 `../core/legal/eula.ts`。

## 待补物料清单

| 物料 | 规格 | 放置位置 |
| --- | --- | --- |
| 应用图标 | 512 × 512 PNG，另需 adaptive icon 前景 / 背景 | 商店物料放 fdroiddata；应用内图标替换 `../android/app/src/main/res/mipmap-*` |
| 手机截图 | 至少 2 张，建议 1080 × 1920 或更高 | `fastlane/metadata/android/<locale>/images/phoneScreenshots/` 与 fdroiddata 同名目录 |
| 功能图 | 1024 × 500 PNG，可选 | `fastlane/metadata/android/<locale>/images/featureGraphic.png` |
| 应用描述 | 已就绪，≤ 80 字符简短描述 + 完整描述 | `fastlane/metadata/android/` |

## 当前限制

- 应用界面只有中文，英文语境下仅模型输入输出可用；`en-US` 元数据已写明这一点。
- 图标仍是 Capacitor 默认图标，未替换前不建议正式提交收录。
- 仓库未提供 `fdroidserver` 本地构建脚本，首次构建结果以 F-Droid 构建机日志为准。

---

**相关页面**：[Home](Home.md) · [01-项目简介](01-项目简介.md) · [08-跨端打包发布](08-跨端打包发布.md) · [10-贡献与开源协议](10-贡献与开源协议.md) · [11-使用条款](11-使用条款.md)
