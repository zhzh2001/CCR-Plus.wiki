# Windows 构建方法

## 下载源代码

你可以通过下列两种方式获取源代码：

- 下载[压缩文件](https://github.com/zhzh2001/CCR-Plus/archive/master.zip)(不推荐)

- 使用`git`克隆仓库：

  - 安装`git`<https://git-scm.com/download/win>或GitHub Desktop<https://desktop.github.com/>

  - `git clone https://github.com/zhzh2001/CCR-Plus.git`或点击`Open in Desktop`

## 下载Qt

在<https://www.qt.io/>自行探索合适的版本下载安装。

## 构建方法

推荐使用的方法：

- 用Qt Creator打开CCR-Plus.pro文件，配置项目。

- 选择构建方式为Release。

- 点击`构建项目`，并自行解决所有编译错误（如果有）。

- 创建一个目录保存二进制文件，推荐使用/build/bin（已经设置为gitignore）。

- 将CCR-Plus.exe复制到该目录，并创建checker子目录，并把fulltext.exe复制到该目录。

- 打开Qt命令行，切换到该目录，并运行`windeployqt --release .`。尽情的使用吧！

最终效果类似于：

```
.
│  CCR-Plus.exe
│  D3Dcompiler_47.dll
│  libEGL.dll
│  libgcc_s_dw2-1.dll
│  libGLESV2.dll
│  libstdc++-6.dll
│  libwinpthread-1.dll
│  opengl32sw.dll
│  Qt5Core.dll
│  Qt5Gui.dll
│  Qt5Svg.dll
│  Qt5Widgets.dll
│  Qt5Xml.dll
│
├─checker
│      fulltext.exe
│
├─iconengines
│      qsvgicon.dll
│
├─imageformats
│      qgif.dll
│      qicns.dll
│      qico.dll
│      qjpeg.dll
│      qsvg.dll
│      qtga.dll
│      qtiff.dll
│      qwbmp.dll
│      qwebp.dll
│
├─platforms
│      qwindows.dll
│
└─translations
        qt_bg.qm
        qt_ca.qm
        qt_cs.qm
        qt_da.qm
        qt_de.qm
        qt_en.qm
        qt_es.qm
        qt_fi.qm
        qt_fr.qm
        qt_gd.qm
        qt_he.qm
        qt_hu.qm
        qt_it.qm
        qt_ja.qm
        qt_ko.qm
        qt_lv.qm
        qt_pl.qm
        qt_ru.qm
        qt_sk.qm
        qt_uk.qm
```
