# Qecho 发布仓库交接

当前版本 v2.0。完整源码和固件在 Qecho-v2.0-Arduino.zip 中，修改代码前先解压为 QechoV2/。该目录入口QechoV2.ino；读取docs/使用说明.md、docs/开发经验与交接.md、docs/BUILD_REPORT.md。

不要混淆编译、主机模拟与实机结果。保留test2已验证的屏幕配网、亮度、音量和驱动；A男左/B女右，情绪retained，亲亲/ACK不retained，匹配对端ACK才算送达。普通升级不全擦NVS。

LVGL固定8.4.0，UI在主线程操作；原生WiFiClientSecure/setConnectionTimeout避免历史递归重启。并发编译不能共用build目录。关注3MB分区和内部RAM。

改动后运行相关检查，更新源码包、固件和哈希，不能把旧二进制写成新构建。不提交任何Wi-Fi/MQTT密码或令牌。
