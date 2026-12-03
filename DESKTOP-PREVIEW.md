# 图片 PDF 工作台｜桌面试验版

这是一份独立补丁。保留现有 Web 和离线单文件构建；桌面版用 Tauri 2，以主分支提交 `78c4fe3` 为基准（含 PDF 签章跟随原页面及防串档修复），加载同一份 Vite Web 构建 `dist/`，不重写处理引擎。Tauri 端不开放自定义命令或文件系统权限，使用网页已有的导入和导出方式。

| 环境 | 架构 | 试用产物 |
| --- | --- | --- |
| macOS 13.3+（包括 M5 Air） | Apple Silicon arm64 | `.dmg` |
| Windows | x64 | NSIS `-setup.exe` |

## 构建

安装 Node.js 24、Rust stable，并准备对应系统的 [Tauri 构建依赖](https://v2.tauri.app/start/prerequisites/)。在仓库根目录运行 `npm ci`。开发预览用 `npm run desktop:dev`。

- Mac：`rustup target add aarch64-apple-darwin`，然后 `npm run desktop:build -- --target aarch64-apple-darwin --bundles dmg`。
- Windows：`rustup target add x86_64-pc-windows-msvc`，然后 `npm run desktop:build -- --target x86_64-pc-windows-msvc --bundles nsis`。

也可以在独立的 `desktop-preview` 分支上运行 GitHub Actions。补丁附带工作流，推送该分支会构建两端，在运行详情的 Artifacts 下载。工作流不发布 Release，不修改主分支，不使用发布证书。Mac 试装包只做临时签名，未公证；Windows 试装包不带正式发行签名。Windows 的安装程序若遇到缺失 WebView2 的设备，安装依赖可能需要联网。

## 首次真机验收

1. 打开程序后断网，确认能导入 PDF、调整顺序、转图、保存；另用两份虚构 PDF 和模拟印章确认盖章不串档，整理页面后印章仍随原页。关掉再打开可正常使用。
2. 断网测试 HEIC、AI 人脸打码、证件照换底；确认首次打开功能时所需资源也在包内。
3. 在 Finder、资源管理器分别拖入文件，试导出 ZIP、保存拼图工程、复制 PNG，并粘贴到相应系统的其他应用。WebView 剪贴板和下载行为不能靠 Linux Web 构建代替验收。
4. 同一台机、同一份 PDF、同一导出尺寸；分别记录 Web 版与桌面版空闲占用和导出峰值。把桌面 WebView 子进程计入，不拿 Mac 与 Windows 的绝对数字直接比。

这里的补丁不是安装包。首次双端构建和真机安装尚待确认。
