<img src="logo/aim-master-icon.png" width="96" alt="Aim Master">

# Aim Master

<a href="https://discord.gg/9y4JvAytqr"><img src="https://img.shields.io/badge/%E5%8A%A0%E5%85%A5%E6%88%91%E4%BB%AC-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="加入我们的 Discord" height="36"></a>

<img src="images/gameplay.webp" alt="Aim Master 实战画面" width="100%">

练枪软件，基于 [openVaim](https://github.com/unkwsr/open-aim) 1.5.1。支持 64 位 Windows 10 / 11。

## 下载

到右侧的 **Releases** 下载 `Aim-Master-Setup.exe`，双击安装。

- 安装包没有数字签名，Windows 可能会提示“未知发布者”。可以用同一页的 `SHA256SUMS.txt` 核对文件。
- 软件内的更新来自 openVaim 原作者，装了会变回 openVaim。
- 设置和训练记录保存在 `%APPDATA%\AimTrainer`，与 openVaim 共用。

## 这个仓库里有什么

- `aim-master.patch`：相对 openVaim 的全部改动
- `logo/`：logo 和图标
- `.github/workflows/build.yml`：取 openVaim 源码、打上补丁、打包、试装，再发布到 Releases

## 来源与许可

openVaim 的代码使用 MIT 许可，见 `LICENSE`。地图、模型和美术素材不在 MIT 许可范围内。
本项目与 Riot Games 无关，也未获其认可。VALORANT 及其地图、美术素材归 Riot Games 所有。
