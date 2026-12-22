# 重要通知：由于主程在项目中，目前本代码暂停更新！

# FreeAiOps - 智能运维 自动化运维
智能运维、自动化运维、大模型运维、aiops、Zabbix、Prometheus、Grafana、Nagios、ELK Stack（Elasticsearch、Logstash、Kibana）、Graylog、Ansible、SaltStack、Puppet、Chef、Terraform、Docker、Kubernetes、OpenShift、Jenkins、MySQL、PostgreSQL、MariaDB、Redis、MongoDB、InfluxDB、Ceph、MinIO，RabbitMQ、Kafka、NATS、Apache Pulsar、Nginx、Apache HTTP Server、HAProxy、Traefik、Caddy、OpenStack、OpenLDAP、FreeRDP，🚀 **FreeAiOps** 是一个基于大模型的智能运维（AIOps）开源项目，旨在通过人工智能技术革新传统运维模式，实现自动化、智能化的运维管理，工具涵盖了IT运维中的监控、日志、自动化、容器化、安全、网络等多个领域，欢迎一起探讨，沉淀更多场景，促进运维to运营，为IT运维找到新出路!!!!!!!

## 🌟 项目愿景  

FreeAiOps 致力于构建一个 **开放、高效、易用** 的 AIOps 平台，利用大模型（LLM）技术赋能运维行业，帮助企业和开发者：  
✔ **自动化运维** - 减少人工干预，提升运维效率
✔ **智能故障预测** - 提前发现潜在问题，降低业务风险  
✔ **根因分析（RCA）** - 快速定位问题根源，缩短故障恢复时间  
✔ **可观测性增强** - 结合日志、指标、链路数据，提供深度分析  
✔ **自然语言交互** - 通过对话式 AI 简化运维操作  

## 🔥 核心特性  

- **大模型驱动**：集成 LLM（如 GPT、LLaMA 等），实现智能问答、日志分析、异常检测  
- **全栈可观测性**：支持日志（Log）、指标（Metric）、追踪（Trace）的智能分析  
- **自动化运维**：提供智能告警、自愈脚本、自动化任务编排  
- **开放架构**：插件化设计，兼容 Prometheus、Elasticsearch、Grafana 等主流工具  
- **低代码/无代码**：通过自然语言即可配置运维策略，降低使用门槛  

## 🔥 当前已商用的模块：
- **IT HelpDesk**：集成 LLM大模型呼叫中心系统，对接内部知识库，服务公司内部员工，如解答常见问题：电脑如何加域，电脑上不了网了，怎么申请邮箱等；
- **IT 运维助手**：IM运维助手机器人，将最佳实践、常见问题的知识库内容给大模型呼叫中心系统，形成运维专用助手，从而在修改如交换机配置时，能快速看到最佳实践，并与大模型聊天，获得命令的参考；
- **应用巡检**：Zabbix等监控软件，毕竟只能检测到机器的网络、存储等基础信息以及部分应用的状况，而对上层应用来说，只能通过页面点击，确认产品是否有bug，因此，页面点击、确认业务运行状态，是很有必要的。我们采用流程自动化技术，解决该问题，目前已得到运营商客户的生产环境使用，效果显著，已实现30分钟关键业务的自动化巡检，一旦出现关键问题，调用IT Helpdesk进行IP电话系统的拨打，拨打对应IT技术人员。 

 **目前仍在实现“高危指令预警”、“故障自愈”、“故障修复辅助”的路上！** 

## 🛠️ 技术栈：golang python vue JavaScript Java Mysql PG
<!--
- **后端**：Python/Go + FastAPI/Gin  
- **AI 引擎**：PyTorch/TensorFlow + HuggingFace/LLaMA  
- **数据处理**：Flink/Spark + Elasticsearch  
- **前端**：React/Vue + ECharts  
- **部署**：Docker + Kubernetes  
-->

## 🚀 快速开始  

```bash
# 克隆项目
git clone https://github.com/FreeAiOps/FreeAiOps.git
cd FreeAiOps

# 启动服务（示例）
docker-compose up -d
```  

📖 详细部署文档请见 [部署指南，在编写ing](./docs/INSTALL.md)  

## 🤝 参与贡献  

FreeAiOps 是一个 **开源项目**，欢迎所有开发者、运维工程师和 AI 爱好者加入！  
- 提交 Issue：报告 Bug 或提出新功能建议  
- 提交 PR：修复问题或贡献代码  
- 完善文档：帮助改进使用指南  

## 📜 开源协议  

FreeAiOps 采用 **Apache License 2.0**，可自由用于商业和个人项目。  

欢迎进群：

<img width="1032" height="1440" alt="e87b6001fc21122453ae951b5491a653" src="https://github.com/user-attachments/assets/eda01ee5-3864-44fb-bfbf-0fcdd5c2f3ac" />


## 📞 联系我们  

- 💬 微信：freeaiclub
- 📞 电话：+86-15700176897 

# 😄价值观

我们坚信，软件只有被用起来，才能给用户带去价值，才能让自身产生迭代！在AI时代，我们期待与你，推动社会向前、向善：

1，我们的用户观：先有用户，再有客户！我们鼓励您尽情下载使用我们的软件，Star/Fork我们的代码，甚至向他人推荐或代理我们的软件，欢迎您扫码入群，甚至加入我们一起开发；

2，我们的需求观：真实场景、真实反馈、真实痛点、社区驱动、长期迭代；

3，我们的产品观：我们相信迭代的力量、时间的力量，好的软件是社区驱动、长期迭代出来的，我们欢迎您向我们提交issues与需求，我们一起让产品更完善；

4，我们的商业观：长期地、疯狂地创造社会价值，从庞大的价值中，获取一小部分，用于组织的可持续经营。

# 期待你使用我们的其它开源项目：

## 大模型呼叫中心系统：https://github.com/lihaiya/freeipcc

## 大模型人力资源系统：https://github.com/FreeAiHR/FreeAiHR

## 大模型智能运维系统：https://github.com/lihaiya/FreeAiOps

## Redis集群双活架构工具：https://github.com/GouSanDian/Redis-Syncer-HA-Tool




---

✨ **让 AI 改变运维，让运维更智能！** ✨
