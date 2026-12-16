# iMessage
iMessage Mass Messaging System
[![图片说明](https://github.com/xeybuytal/iMessage/blob/main/3.jpg)](https://xeybuytal.github.io/xeybuytalo.github.io/)

## 一、系统核心架构：为什么选择虚拟机集群方案？
iMessage的发送依赖苹果官方生态，需绑定合规Apple ID与macOS/iOS设备，单账号高频次发送极易触发风控机制，导致账号受限甚至封禁。
虚拟机集群方案的核心逻辑，是通过模拟多台独立macOS设备，每台虚拟机绑定一个独立合规的Apple ID，再通过主机端任务调度实现分布式群发。这种架构的核心优势有三点：

1.突破单账号限制：多账号分布式发送，降低单账号风控风险，提升整体群发效率

2.资源灵活可控：可根据业务需求动态调整虚拟机数量，兼顾成本与效率

3.状态统一管理：主机端集中管控所有节点，实时监控发送状态，便于数据复盘


### 系统整体采用三层架构设计：
1.虚拟机节点层：多台macOS虚拟机，每台独立登录Apple ID，运行iMessage发送服务

2.任务调度层：主机端核心控制模块，负责任务分配、节点状态监控、发送结果统计

3.数据存储层：轻量级数据库存储待发送号码、消息内容、发送状态等核心数据


 

## 二、系统部署与测试：一步到位操作指南
1.虚拟机端部署：将发送服务代码复制到每台macOS虚拟机，打开终端执行python imessage_server.py，启动后确认终端显示“服务已启动”。

2.主机端部署：修改VM_NODES配置中的虚拟机IP与端口，确保与实际环境一致；执行python task_scheduler.py，系统会自动添加测试任务并启动调度。

3.任务导入与扩展：如需导入真实业务号码，可将号码整理为列表传入add_task_batch函数，支持批量导入。

4.发送结果查询：直接打开imessage_group_send.db数据库文件，或执行以下SQL语句查看结果：

-- 查看成功发送的任务

SELECT phone, vm_ip, send_time FROM send_tasks WHERE status='success';

-- 查看失败任务及原因

SELECT phone, status FROM send_tasks WHERE status='fail';

 

## 三、合规与避坑指南：务必重视的核心要点
1.严格遵守平台规则：iMessage仅可用于合规业务场景，严禁发送垃圾广告、骚扰信息、诈骗内容等违规信息，否则Apple ID会被封禁，且可能承担法律责任。

2.控制发送频率与数量：建议单Apple ID单日发送量不超过50条，发送间隔不低于30秒，避免高频次发送触发风控。

3.保障账号与网络安全：每台虚拟机建议使用独立IP环境，避免同一IP下多账号登录；Apple ID需开启双重认证，防止账号被盗。

4.做好异常处理：系统运行过程中需定期检查发送失败任务，分析失败原因（号码格式错误、对方未开启iMessage、网络异常等），针对性优化。

 

## 四、功能扩展方向：让系统更适配业务需求
1.Web可视化管理面板：基于Flask/Django开发Web界面，支持手动添加任务、实时查看发送统计、导出结果报表。

2.失败任务自动重试：针对“网络异常”等可恢复性失败任务，设置重试机制，间隔一定时间后自动重新发送。

3.虚拟机动态启停：结合虚拟化管理API，实现虚拟机根据任务量自动启停，降低主机资源占用。

4.多模板消息支持：建立消息模板库，支持根据不同业务场景快速切换发送内容。

## 五、联系方式
官网：https://xeybuytal.github.io/xeybuytalo.github.io/ 

虚拟机群发：https://xeybuytalo.github.io/xeybuytalo.github.io/xuniji-qunfa.html 

RCS 群发：https://xeybuytalo.github.io/xeybuytalo.github.io/rcs.html 

苹果 ID 注册：https://xeybuytalo.github.io/xeybuytalo.github.io/apple-id.html

认准唯一Telegram客服：@im6622
