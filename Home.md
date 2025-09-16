Welcome to the AI_PocketCompanion wiki!

# 一句话
基于初心（定位识别 + 文化讲解 + 解闷陪伴，成本 ≤500 元），来调研设计产品方案，可拆成“硬件 + 软件 + 商业模型”三块，基本形成一套“能落地、能赚钱、能迭代”的三叶扇方案。

# 基本架构
端云结合如图示意。
<img width="775" height="1174" alt="Screenshot from 2025-09-15 18-47-41" src="https://github.com/user-attachments/assets/a86030ae-690d-4925-a292-2e7d7bc28a54" />

# 代码方案
C++17 主运行流程框架。代码以“**MCU 侧 ESP32-S3**”为运行载体（FreeRTOS + ESP-IDF），同时预留“**MPU 侧 RK3308 Linux 端**”的 Unix Domain Socket 接口，方便后期把算法搬到 Linux。  
整套框架用“**消息总线 + 状态机 + 插件注册**”模式写成，新增功能（蓝牙、支付、夜拍补光……）只需写一个新 Plugin 并注册即可，**无需改动主流程**。

# 扩展指南
## 新增“蓝牙配网”功能
> 新建 plugin_ble.cpp，继承 Plugin，在 pipeline 里插入即可。
## 算法搬家到 RK3308
> 只改 VisionLocPlugin::matchRef() 里把图片通过 Socket 发到 Linux，返回结果再回灌事件总线，零改动状态机。
## 单元测试
> 所有 core/ 目录都是 header-only，可直接用 googletest 在 PC 侧跑；插件层用 esp-idf 的 unity 框架。
# 一键编译 & 烧录 （待更新）
idf.py set-target esp32s3
idf.py menuconfig     # 打开启用 PSRAM、Camera 驱动
idf.py build flash monitor
# 小结
* 消息总线 + 状态机 + 插件管道 = 核心三者解耦，新增功能只加插件。
* 全部 C++17，无动态内存泄漏（事件用固定队列、图像用预分配环形缓冲）。
* 同一套源码，ESP32-S3 量产固件与Linux 端单元测试都能编译通过，方便 CI。
* 直接拷贝到 ESP-IDF 工程即可 idf.py build，当晚就能出样机。
