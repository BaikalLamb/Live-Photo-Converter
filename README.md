# Live Photo Converter for realme GT5 Pro

面向真我 GT5 Pro（内部型号 `RMX3888`）的 Windows 图库实况转换工具。

> 当前为预发布版本。应用源码暂不公开，本仓库用于发布 Windows 二进制成品、使用说明与第三方许可证。

## 功能

- GIF / MP4 转 RMX3888 系统图库实况照片
- realme/OPPO 实况照片导出为 MP4 或 GIF
- 3～10 秒时间片段选择
- 应用内动画预览、播放与暂停
- 无声素材自动补充 AAC 音轨
- 所有文件仅在本机处理，不上传到网络

## 下载

前往仓库的 **Releases** 页面下载最新版：

- `LivePhotoConverter-v0.1.0-RMX3888-Windows-x64.exe`：直接运行
- `LivePhotoConverter-v0.1.0-RMX3888-Windows-x64.zip`：包含 EXE、许可证和说明
- `SHA256SUMS.txt`：文件完整性校验

程序未购买商业代码签名证书，Windows 可能显示“未知发布者”。

## 使用

### GIF / MP4 转实况

1. 打开“GIF / MP4 转实况”。
2. 选择 GIF 或 MP4，并设置开始位置与片段时长。
3. 选择输出质量和保存位置。
4. 点击“生成实况照片”。
5. 将生成的 JPG 原样复制到手机 `DCIM/Camera`，等待系统媒体库扫描。

不要通过微信、QQ 的图片发送或图片重新保存传输，相关操作可能删除 JPEG 尾部的视频数据。

### 实况转 MP4 / GIF

支持：

- realme/OPPO 系统图库生成实况
- realme/OPPO 相机实况，包括 Gain Map 和厂商尾部
- 通用 Google Motion Photo

## 适配范围

本版本根据真我 GT5 Pro（`RMX3888`）系统“视频转实况”文件格式适配，包含：

- `MotionPhotoFeatureFlag=1`
- EXIF `UserComment=Oplus_8388608`
- H.264 `avc1`、AAC 44.1 kHz 立体声
- 首帧封面与时间戳 0
- `ftyp/free/mdat/moov` MP4 顺序
- RMX3888 `gallery.artifact.info/wtmk` 尾部

其他 OPPO/realme 设备和系统版本尚未验证。Apple HEIC + MOV Live Photo 不在支持范围内。

## 校验下载

PowerShell：

```powershell
Get-FileHash .\LivePhotoConverter-v0.1.0-RMX3888-Windows-x64.exe -Algorithm SHA256
```

将输出值与 Release 中的 `SHA256SUMS.txt` 对比。

## 许可证与第三方组件

- 原始项目代码保留 MIT License 与原作者版权声明
- 内置 FFmpeg 7.1 GPLv3 构建，包含 libx264
- Pillow 使用 HPND License

详见仓库中的 `LICENSE`、`THIRD_PARTY_NOTICES.txt`、`COPYING.GPLv3.txt` 和 `LICENSE.Pillow.txt`。

## 反馈

提交 Issue 时请提供：

- 手机品牌和完整型号
- realme UI / ColorOS 版本
- 系统相册版本
- 输入格式、时长和分辨率
- 是否通过原文件方式传输到 `DCIM/Camera`

请勿上传包含私人画面的原始照片或视频。
