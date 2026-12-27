# 冀有奇

中国海洋大学 · 软件工程本科（2028 届）

**C++ 开发 / 测试开发 / Python 后端方向**

## 代表项目

### [cpp-heartbeat-monitor](https://github.com/dich121/cpp-heartbeat-monitor)

用 C++17 + Linux epoll 实现的定时任务心跳监控服务：非阻塞 HTTP/1.1 keep-alive、mutex / condition_variable 定时线程、超时 → 恢复正常的状态机，39 个 GoogleTest；ASan/UBSan 与 GitHub Actions CI 通过。

### [Healthchecks 复刻版](https://github.com/dich121/healthchecks-replica)

基于 Django 的定时任务心跳监控与告警平台：固定周期 / Cron + 宽限期、事务内状态迁移、`select_for_update`、事务 outbox 去重、通知失败重试与退避、同渠道保序、Webhook HMAC-SHA256 签名；37 个 unittest / Django TestCase 测试。

### [GreenShield 绿盾](https://github.com/dich121/GreenShield)

作物病害初筛与复核系统（软件工程课程项目 · 3 人团队）。负责开放集拒识、图像鲁棒性评测与质量门：20 组受控退化实验，Energy 未知样本拦截率 70.87%、已知样本误拒率 5.29%。

## 技术栈

C++17 · Linux · epoll · CMake · GoogleTest · Python · Django · MySQL / SQLite · Git · Docker Compose · PyTorch
