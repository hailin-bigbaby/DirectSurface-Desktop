# DirectSurface Desktop

Official prebuilt native desktop runtime for DirectSurface.

这里提供 DirectSurface 桌面运行时的预编译文件。运行时独立发布，无需本地编译 C++。本仓库仅维护使用说明、二进制许可和发行记录。

## Windows x64

1. 从 [Releases](https://github.com/hailin-bigbaby/DirectSurface-Desktop/releases) 下载 Windows x64 ZIP 及同版本的 `SHA256SUMS.txt`。选择手动上传的运行时附件，GitHub 自动生成的 Source code 压缩包只包含仓库文档。
2. 在 PowerShell 中执行 `Get-FileHash .\DirectSurface-Desktop-win-x64-0.1.0-preview.1.zip -Algorithm SHA256`，与校验文件中的值比对。
3. 解压到独立目录。保持 EXE、DLL、ICU 数据及许可文件配套。
4. 将应用使用兼容的 DirectSurface Desktop 入口构建出的 `controls.js` 放到 EXE 同一目录。双击 `ds_ui_desktop.exe` 或在 PowerShell 中执行 `.\ds_ui_desktop.exe`。

```text
MyApp/
  ds_ui_desktop.exe
  ds_ui_vm.dll
  icudtl.dat
  LICENSE.txt
  THIRD_PARTY_NOTICES.txt
  controls.js                由应用开发者提供
```

运行时不含示例应用、JavaScript 包、SDK、数据库扩展或构建工具。运行已打包的应用不需要 Node.js。请仅使用可信来源的应用脚本。普通网页脚本和浏览器版应用不能直接替代 Desktop 入口。

如果双击后退出，先检查 `controls.js` 是否存在且非空，并核对文件扩展名。升级时将新版解压到新目录，复制自己的应用和配置进行验证，保留旧目录以便回退。

## 授权

可免费开发、商用并随应用原样分发，具体见[二进制许可](LICENSE.txt)。第三方组件适用各自许可，详见发行包内的 THIRD_PARTY_NOTICES.txt。

[版本记录](CHANGELOG.md) · [问题反馈](https://github.com/hailin-bigbaby/DirectSurface-Desktop/issues)
