<img src="icon.png" alt="虹桥和漕船游戏图标" width="96">

# 汴京漫游 · 清明上河图

选一位行者，从城外郊野走到汴河码头，看漕船穿过虹桥，再进城逛街市。画里藏着 17 处互动和 12 枚朱印。收齐朱印，就能拿到自己的通关文牒。

**[下载桌面游戏（ZIP，含两首完整配乐）](https://github.com/Renly1994/bianjing-paperwalk/releases/latest/download/Bianjing-Paperwalk.zip)**

解压整个 ZIP，双击 `index.html`，用支持 WebGL 2 的新版 Edge、Chrome 或 Safari 打开。第一次进入会生成纸艺场景，进度条走完即可行走。下载后可离线玩。`music` 文件夹要和 HTML 放在一起。

## 给豆包的一句话

在豆包电脑版打开「工作任务」，选择「本地电脑」，复制下面这段。首次使用时，按豆包提示授权它保存游戏和创建桌面入口。

> 请下载 https://github.com/Renly1994/bianjing-paperwalk/releases/latest/download/Bianjing-Paperwalk.zip ，完整解压并保留两首配乐。请按仓库说明在我桌面创建名为「汴京漫游」的游戏入口，用包里的虹桥图标。完成后检查入口可以打开游戏，告诉我保存位置。

## 桌面游戏图标

- **Windows**：将游戏文件保存在当前用户的 `%LOCALAPPDATA%\Xiaotang\BianjingPaperwalk`。在桌面创建「汴京漫游」快捷方式，目标是游戏目录里的 `index.html`，在快捷方式属性里用「更改图标」选择同目录的 `icon.ico`。之后双击虹桥即可游玩。
- **macOS**：把解压后的文件夹放进自己的「文稿」。在访达选中 `index.html`，选择「文件 → 制作替身」，将替身移到桌面并命名为「汴京漫游」。用「预览」打开 `icon.png`，全选并拷贝图像，再打开替身的「显示简介」，选中左上角小图标并粘贴。

豆包在 Windows 上可以用系统的快捷方式接口完成这一步。完整解压到上述目录后，在 PowerShell 中运行：

```powershell
$gameDir = Join-Path $env:LOCALAPPDATA 'Xiaotang\BianjingPaperwalk'
$gamePage = Join-Path $gameDir 'index.html'
$gameIcon = Join-Path $gameDir 'icon.ico'
foreach ($name in @('index.html', 'icon.ico', 'music\bianhe.m4a', 'music\hongqiao.m4a')) {
    if (!(Test-Path -LiteralPath (Join-Path $gameDir $name) -PathType Leaf)) {
        throw "请先完整解压游戏，缺少 $name"
    }
}
$desktopDir = [Environment]::GetFolderPath('DesktopDirectory')
$linkPath = Join-Path $desktopDir '汴京漫游.lnk'
$shell = New-Object -ComObject WScript.Shell
$link = $shell.CreateShortcut($linkPath)
if ((Test-Path -LiteralPath $linkPath) -and ($link.TargetPath -ne $gamePage)) {
    throw '桌面已有同名的其他快捷方式，请先选一个不同的名称。'
}
$link.TargetPath = $gamePage
$link.WorkingDirectory = $gameDir
$link.IconLocation = "$gameIcon,0"
$link.Description = '走进清明上河图，收集十二枚朱印'
$link.Save()
```

## 怎么玩

| 操作 | 按键 |
| --- | --- |
| 行走 | WASD 或方向键 |
| 跳跃 | 空格，可边走边跳 |
| 与附近人物互动、继续对白 | E |
| 打开或关闭长卷导览 | M |
| 切换时辰 | N |
| 切换行者 | C |

背景音乐为《汴河》和《虹桥》。走到虹桥附近时配乐会切换，可在画面中关闭配乐。网页内保留了 Papercraft 和 Three.js 的第三方许可声明。
