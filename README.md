# 冀有奇

中国海洋大学 · 软件工程本科（2028 届）

**C++ 后台开发 / 测试开发 / Python 后端方向**

## 代表项目

### [cpp-heartbeat-monitor](https://github.com/dich121/cpp-heartbeat-monitor)

用 C++17 + Linux epoll 实现的定时任务心跳监控服务：非阻塞 HTTP/1.1 keep-alive、mutex / condition_variable 定时线程、超时 → 恢复正常的状态机，50 个 GoogleTest；ThreadPool 超时回调与 /metrics 指标接口；ASan/UBSan 与 GitHub Actions CI 通过。

### [cpp-webserver-replica](https://github.com/dich121/cpp-webserver-replica)

基于 MIT 开源项目 linyacool/WebServer 的 C++11 学习复刻：主从 Reactor、epoll ET、EventLoopThreadPool、小根堆定时器与异步日志；新增 LRU 静态文件缓存、sendfile 大文件传输和管线化解析修复，压测中位提升 2.58×/2.92×。

### [Healthchecks 复刻版](https://github.com/dich121/healthchecks-replica)

基于 Django 的定时任务心跳监控与告警平台：固定周期 / Cron + 宽限期、事务内状态迁移、`select_for_update`、事务 outbox 去重、通知失败重试与退避、同渠道保序、Webhook HMAC-SHA256 签名；新增 healthagent 工具调用层（6 个 JSON Schema 工具、MCP stdio server、OpenAI-compatible function-calling loop），59 个测试。

### [GreenShield 绿盾](https://github.com/dich121/GreenShield)

作物病害初筛与复核系统（软件工程课程项目 · 3 人团队）。负责开放集拒识、图像鲁棒性评测与质量门：20 组受控退化实验，Energy 未知样本拦截率 70.87%、已知样本误拒率 5.29%。

## 技术栈

C++17 / C++11 · Linux · epoll · Reactor · CMake · GoogleTest · Python · Django · MySQL / SQLite · Git · Docker Compose · PyTorch
