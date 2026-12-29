# 第三方组件、许可与对应源码

## EnergyMind 1.0.0-rc.12 · Apple 芯片 · macOS 26 及以上

安装应用时，从 [1.0.0-rc.12 发行页](https://github.com/EugeneJian/EnergyMind-Releases/releases/tag/v1.0.0-rc.12)下载安装包，用同一页的 `SHA256SUMS.txt` 校验。第三方源码供查阅和重新构建组件时使用。早期 5.x 用户请按[升级步骤](docs/user-guide.md#检查更新)手动替换应用，再创建或解锁[本机密钥库](docs/user-guide.md#本机密钥库)。

在 Finder 中右键点击 `EnergyMind.app`，选择「显示包内容」，打开 `Contents/Resources/ThirdParty/`。随包的 `THIRD-PARTY-NOTICES.md` 列出组件版本和许可文件，`SOURCE-PROVENANCE.md` 记录源码来源。EnergyMind 自有软件的许可见 `Contents/Resources/LICENSE`。

### 源码下载与校验

1.0.0-rc.12 沿用 [1.0.0-beta.1](https://github.com/EugeneJian/EnergyMind-Releases/releases/tag/v1.0.0-beta.1) 发布的第三方源码包和校验清单。下载文件名中的 `beta.1` 对应这份源码包的首次发布版本。

[下载第三方源码与重建材料](https://github.com/EugeneJian/EnergyMind-Releases/releases/download/v1.0.0-beta.1/EnergyMind-1.0.0-beta.1-ThirdParty-Sources.zip) · [下载对应的 SHA-256 清单](https://github.com/EugeneJian/EnergyMind-Releases/releases/download/v1.0.0-beta.1/ThirdParty-SHA256SUMS.txt)

将这两个文件放在同一目录。打开终端，进入该目录并运行 `shasum -a 256 -c ThirdParty-SHA256SUMS.txt`。解压后进入归档根目录，运行 `shasum -a 256 -c SOURCE-ARCHIVES.sha256` 校验内容。归档中的清单与随包的 `SOURCE-ARCHIVES.sha256` 相同。

### 组件许可与替换

- Pi 1.12.0 中的 `pi-agent-core`、`pi-ai` 和 `pi-coding-agent` 使用[网关重试修订版](https://github.com/EugeneJian/pi/releases/tag/pi-1.12.0-retry.1)。各包的下载地址和 SHA-512 见随包的 `LICENSES/Vault-Pi/PRODUCTION-LOCK.tsv`。
- Qt、PySide6 Essentials 和 Shiboken6 6.12.1 以动态库形式提供。LGPL v3、GPL v3 及各组件署名见随包的 `LICENSES/Qt/` 和 `QT-ATTRIBUTIONS.tsv`。
- lxml 6.2.1 扩展静态链接 GNU libiconv 1.18（LGPL 2.1）。共用归档附带 lxml、原生库源码和补丁。修改库后可按归档内的构建说明重新链接扩展，并在本地应用副本中替换。
- 本版使用 Mermaid 13.0.0 标准构建，许可与署名见 `Contents/Resources/mermaid-assets/`。从 rc.12 起，安装包不再包含 ELK。共享源码归档保留了 rc.11 及更早版本使用的 Eclipse ELK 和 elkjs 源码（EPL 2.0）。EMF、Xtext 和 Xtend 相关源码与 EPL 1.0、2.0 许可见 `elk-java/`。
- certifi 中的 Mozilla CA 数据和 setuptools 中来自 validate-pyproject 的文件按 MPL 2.0 提供。请参阅各自的许可与 NOTICE 文件。

### 在自己的 Mac 上替换 Qt

复制整个应用到自己可写的目录，保留可随时使用的官方版本。Qt 框架位于副本的 `Contents/Frameworks/PySide6/Qt/lib/`，绑定与运行库位于 `Contents/Frameworks/PySide6/` 和 `Contents/Frameworks/shiboken6/`。使用相同架构和兼容 ABI，保留文件名、符号链接以及原来的动态库加载路径（可用 `otool -L` 查看）。

以下示例假定终端当前目录包含你的测试副本 `EnergyMind.app`，已将自编译的 arm64 QtCore 替换进该框架。安装 Xcode 命令行工具后可运行：

```sh
framework="EnergyMind.app/Contents/Frameworks/PySide6/Qt/lib/QtCore.framework"
install_name_tool -id @rpath/QtCore "$framework/Versions/A/QtCore"
codesign --force --sign - "$framework"
codesign --force --sign - EnergyMind.app
codesign --verify --deep --strict EnergyMind.app
EnergyMind.app/Contents/MacOS/EnergyMind
```

如更换多个框架或插件，先给改动的每个嵌套组件签名，再签整个副本。自行签名的副本使用本地身份，原发行者的 Apple 公证票据和专属 iCloud 容器权限仅用于官方签名版本。
