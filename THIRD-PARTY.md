# 第三方组件、许可与对应源码

## macOS 5.2.52 和 5.2.50

两版均适用于 Apple 芯片 Mac。请按系统版本选择安装包，并使用对应发行页的 `SHA256SUMS.txt` 校验应用。

- **macOS 26 及以上**　[下载 5.2.52](https://github.com/EugeneJian/EnergyMind-Releases/releases/tag/v5.2.52)。从 5.2.50 首次升级时，请完全退出 EnergyMind，手动下载并解压 `macOS26-arm64.zip` 结尾的安装包，替换「应用程序」中的旧版。[升级步骤](docs/user-guide.md#检查更新)
- **macOS 14 或 15**　[下载或保留 5.2.50](https://github.com/EugeneJian/EnergyMind-Releases/releases/tag/v5.2.50)。升级到 macOS 26 或更高版本后再安装 5.2.52。

在 Finder 中右键点击 `EnergyMind.app`，选择「显示包内容」，打开 `Contents/Resources/ThirdParty/`。随包的 `THIRD-PARTY-NOTICES.md` 列出组件版本和许可文件，`SOURCE-PROVENANCE.md` 记录源码来源，`SOURCE-ARCHIVES.sha256` 列出上游归档的校验值。EnergyMind 自有软件的许可见 `Contents/Resources/LICENSE`。

### 源码下载与校验

两个版本共用部分组件。5.2.50 安装包内的历史下载地址如发生变化，请使用下面的链接。归档与应用分开提供，安装 EnergyMind 时无需下载源码。

- [5.2.52 和 5.2.50 共用的第三方源码与重建材料](https://github.com/EugeneJian/EnergyMind-Releases/releases/download/v5.2.52/EnergyMind-5.2.52-ThirdParty-Sources.zip)包含 Qt、PySide、Shiboken、GNU libiconv 与 lxml 扩展的构建材料、ELK 系列源码、certifi 的 CA 数据和 setuptools 中来自 validate-pyproject 的文件。
- [5.2.50 运行时重建材料](https://github.com/EugeneJian/EnergyMind-Releases/releases/download/v5.2.52/EnergyMind-5.2.50-Runtime-Sources.zip)用于替换旧版运行时中静态链接的库。5.2.52 的 Pi 由 Node.js 运行，无需此归档。

下载[源码归档校验清单](https://github.com/EugeneJian/EnergyMind-Releases/releases/download/v5.2.52/ThirdParty-SHA256SUMS.txt)，在下载目录执行 `shasum -a 256 文件名`，与清单里的同名条目核对。将两份归档分别解压，按各自 README 的说明校验和重建。5.2.50 随包清单记录的是当时的上游文件，外层 ZIP 使用上面的新清单。

### 组件许可与替换

- Qt、PySide6 Essentials 和 Shiboken6 6.12.1 以动态库形式提供。LGPL v3、GPL v3 及各组件署名见随包的 `LICENSES/Qt/` 和 `QT-ATTRIBUTIONS.tsv`。
- lxml 6.2.1 扩展静态链接 GNU libiconv 1.18（LGPL 2.1）。共用归档附带 lxml、原生库源码和补丁。修改库后可按归档内的构建说明重新链接扩展，并在本地应用副本中替换。
- Eclipse ELK 和 elkjs 0.12.0 的源码按 EPL 2.0 提供。EMF、Xtext 和 Xtend 相关源码及 EPL 1.0 和 2.0 许可见 `elk-java/`。
- certifi 中的 Mozilla CA 数据和 setuptools 中来自 validate-pyproject 的文件按 MPL 2.0 提供。请参阅各自的许可与 NOTICE 文件。
- 5.2.50 的运行时使用 Bun 1.4.4，包含 WebKit 的 JavaScriptCore 和 TinyCC。相关文件适用 LGPL 等随附许可。可在可写副本中重建运行时、替换可执行文件并重新签名。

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
