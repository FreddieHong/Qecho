# Qecho v2.0 验证记录

日期：2026-11-30，Mac 本地。

## 编译与固件

Arduino IDE 随附 arduino-cli，Arduino-ESP32 3.3.10-cn / IDF 5.5.4；GFX Library for Arduino 1.7.0，XPowersLib 0.3.3。工程附带 LVGL 8.4.0、PubSubClient 2.8。

```
esp32:esp32:esp32s3:USBMode=hwcdc,CDCOnBoot=cdc,UploadMode=default,FlashMode=dio,FlashSize=4M,PartitionScheme=huge_app,PSRAM=disabled,UploadSpeed=115200
```

最终编译通过：

```
Sketch uses 2827925 bytes (89%) of program storage space. Maximum is 3145728 bytes.
Global variables use 133176 bytes (40%) of dynamic memory, leaving 194504 bytes for local variables. Maximum is 327680 bytes.
```

静态 RAM 统计不包括运行时 Wi-Fi、TLS 和任务开销。14 张情绪图和亲亲图标占 1,092,288 字节 RGB565 数据，位于 Flash；没有分配完整 PNG 或全屏帧缓冲，不依赖 PSRAM。

esptool 5.3.0 `image-info` 校验通过：ESP32-S3，DIO / 80MHz / 4MB，应用镜像 2,828,080 字节，Checksum 和 Validation hash 均有效。

## 网络与状态协议

`tests/mood_test.cpp` 使用 clang++、C++11、`-Wall -Wextra -Werror -fsanitize=address,undefined` 通过。

覆盖每侧独立修改、七种情绪循环、版本顺序、重复/乱序消息、存储恢复、retained 恢复、身份冲突、输入解析边界、亲亲时效/去重/回执匹配、配对身份绑定。

`TestNetwork.cpp` 中从 `wifiState()` 到 `buildTopics()` 前的屏幕配网实现，与已实机成功的 test2 基线逐字一致。域名、认证和 Wi-Fi 配置格式继续兼容 test2。具体输出见 `preview/network-validation.txt`。

情绪 retained，亲亲/回执不 retained；发送成功和对端回执区分。去重缓存为运行期 RAM 环；接收设备若在消息 20 秒有效期内重启，仍可能把收到的重试当作新的亲亲。普通断线重连期间的重复消息会去重。

## LVGL 界面与交互

`tools/preview_ui.py` 编译本工程相同的 UI、图片、字体和 LVGL，以模拟网络状态渲染。

已检查男/女主界面、控制中心、Wi-Fi、键盘、IP 页和四种亲亲状态，共 11 张预览。验证：

- 自己一侧单击换情绪，对方单击不修改、双击发送。
- 下拉、拖动、对方长按不误触。
- 男/女身份映射、蓝/粉分隔线及身份锁定提示。
- 亲亲发送中、送达、失败及接收，键盘/面板期间收到时延后弹层。
- 时钟、亮度/音量滑条、选网、大小写及全部 95 个可打印 ASCII 密码字符。
- 20 个网络分页和开放网络。

固定 64 KiB LVGL 池：最终主界面使用 79%，空闲 13,992 字节、最大连续块 10,416 字节；交互过程观察到最高约 82%，空闲 12,192 字节。输出见 `preview/validation.txt`。

UI/网络/情绪名称的中文子集覆盖检查通过：279 字符，位图 33,016 字节。

## 素材

原始 14 张 PNG 的文件保持不变。清理版仅对 `Normal_girl`、`Stressed_girl` 指定右下角区域置透明，并验证区域外像素不变；其余 12 张文件直接复制。素材来源和区域记录在 `assets/manifest.json`。

设备图保持比例，合成纯黑底并转换为 RGB565；亲亲图为本项目绘制的矢量图，提供 SVG 和透明 PNG。

## 实机范围

用户已确认 test2 的联网、同步、亮度和音量实机可用。本次 Qecho 新固件尚未烧录，新增情绪同步、音效及亲亲互动需在两台设备上验证。电脑端检查不能替代真实网络、触摸和音频验证。

`firmware/SHA256SUMS.txt` 校验固件；`firmware/SOURCE_SHA256SUMS.txt` 记录对应编译源文件。
