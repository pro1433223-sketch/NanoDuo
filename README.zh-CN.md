# NanoDuo 2.2

[English](README.md) | 简体中文

<img src="icon.png" width="112" height="112" alt="NanoDuo 2.2 应用图标">

NanoDuo 把 **iPod nano 第 7 代**变成蓝牙鼠标和短视频翻页遥控器。2.2 将原来分开的 NanoMouse 与 NanoFlip 合为一个应用。

## 下载与安装

**先在 iPod nano 第 7 代上安装 [NanoApps](https://github.com/nfzerox/NanoApps#download-and-install-nanoapps)。** 确认主屏上的 NanoApps 应用能正常打开，再安装 NanoDuo。这个 ZIP 只包含 NanoDuo 和第三方声明，未包含 NanoApps 或系统固件。

**[下载 NanoDuo 2.2 安装包（ZIP，177 KiB）](https://github.com/pro1433223-sketch/NanoDuo/releases/download/v2.2/NanoDuo-2.2-nano7.zip)** · [安装步骤](#安装步骤) · [版本说明](https://github.com/pro1433223-sketch/NanoDuo/releases/tag/v2.2)

![NanoDuo 蓝牙连接、指针调速和按键设置动图](preview.gif)

**想先试界面？** 在 [preview.zh-CN.html](preview.zh-CN.html) 文件页选择下载，在电脑浏览器打开（也可以查看 [English](preview.html) 版本）。它是互动演示，不会连接真实的蓝牙设备。

## 用 NanoDuo 在 iPad 上刷抖音

<table>
  <tr><th>遥控主界面</th><th>翻页方式</th></tr>
  <tr>
    <td><img src="douyin-remote.png" width="240" alt="右边上箭头切到上一条，下箭头切到下一条"></td>
    <td><img src="douyin-settings.png" width="240" alt="已选中键盘翻页"></td>
  </tr>
</table>

在 iPad 上播放视频，用 nano 遥控。上图展示的是 NanoDuo 2.2 的操作界面。

1. [安装并配对](#安装步骤)后，在 iPad 上打开抖音，进入短视频播放页。
2. 轻点右侧上箭头看上一条，点下箭头看下一条。沿滑条上下滑动可以滚页。菱形键默认发送播放或暂停指令，长按可更换动作。
3. 如果箭头没有翻页，先确认抖音处在视频播放页，再打开 nano 左上角的齿轮，点上下箭头和滑杆图标，确认已选「键盘翻页」。也可以试试「滑动翻页」。

不同版本的 iPadOS 和抖音对键盘与媒体键的响应可能不同。可在交互预览里选择「鼠标与遥控」或「翻页设置」查看界面。

## 安装步骤

适用于 **iPod nano 第 7 代**。本版按固件 1.1.2（39A10023）开发，其他固件的兼容性未验证。

1. **备份并准备 NanoApps。** 先备份 nano 上的数据。如果还在用出厂系统，请按 [NanoApps 安装指南](https://github.com/nfzerox/NanoApps#download-and-install-nanoapps) 选择对应机型并完成安装。已经能打开 NanoApps 应用的用户可直接继续。
2. **下载并解压** [NanoDuo-2.2-nano7.zip](https://github.com/pro1433223-sketch/NanoDuo/releases/download/v2.2/NanoDuo-2.2-nano7.zip)。在 GitHub 的 **Assets** 中选择这个文件。GitHub 自动生成的 **Source code** 压缩包只包含仓库文件。
3. **复制应用。** 用 USB 数据线连接电脑，将解压得到的整个 `NanoDuo.nanoapp` 文件夹复制到 nano 磁盘根目录的 `Apps/` 中。复制后应能看到 `Apps/NanoDuo.nanoapp/manifest.napp`。保留原有的 `Library/` 和 `Data/`。
4. **安全推出** nano 再拔线。在主屏打开 NanoDuo。若图标没有出现，先检查文件夹层级和 NanoApps 是否能正常运行。
5. **配对。** 关闭 nano 原系统的蓝牙，保持 Mac 或 iPad 蓝牙开启。打开 NanoDuo，点「开始配对」，在 Mac 或 iPad 上选择「NanoDuo」。确认两边的六位数字相同后再接受配对。

**从旧版升级**　先将旧应用文件夹备份到电脑。已有 NanoDuo 时，替换同名文件夹。原来使用双应用版的用户，确认新版可用后，可将 `NanoMouse.nanoapp` 和 `NanoFlip.nanoapp` 移出 `Apps/`，只留一个 NanoDuo 入口。

## 操作和退出

- 在左侧点阵区滑动控制指针，底部是鼠标左右键。短按机身音量＋或－调节指针速度，长按分别向上或向下滚动。
- 启动页齿轮可以保存按键默认值。连接后在「齿轮 → 按键设置」里做的修改只对本次运行生效。
- 短按顶部电源键手动锁屏或唤醒。锁屏后侧键仍可触发操作。想暂时停止输入并保留本次配对，可选「齿轮 → 暂停控制」，再点「恢复控制」继续。
- 右上角双箭头可切换 Mac 和 iPad。同一次运行最多记住两台设备，一次控制一台。
- **返回原系统会重启 nano，并清除本次配对。** 点「齿轮 → 退出 → 重启」即可返回。如果再次配对失败，只在对应的 Mac 或 iPad 上忽略这台 nano 的旧蓝牙记录，再重新配对。

## 安装包校验

`NanoDuo-2.2-nano7.zip` 的 SHA-256 校验值为

```text
f945b823a886f91aab5393078c23bfd6f9be79ba387e0c056126fa90d253a11c
```

## 依赖与使用说明

NanoDuo 依赖 [NanoApps](https://github.com/nfzerox/NanoApps) 加载，使用 [NanoOS](https://github.com/j-w-i/NanoOS)、[NanoEmu](https://github.com/tenspav/NanoEmu) 和 [BTstack](https://github.com/bluekitchen/btstack) 的组件。仅供个人非商业使用。请保留压缩包中的 `第三方声明.txt`。NanoOS 的再分发许可尚未确认。项目与 Apple、抖音无隶属关系。
