---
name: iot-platform-service-procurement-radar
version: "1.0.0"
display_name: "物联网平台服务招投标商机雷达"
display_name_en: "IoT Platform Service Procurement Radar"
description_zh: "查询物联网平台建设、设备接入、数据采集、规则告警、系统集成、升级运维及技术服务项目。"
description_en: "Find procurement opportunities for IoT platform construction and services, including device access, data collection, rules and alarms, integration, upgrades, operations and support."
description: "面向物联网平台厂商、软件服务商和系统集成商查询平台建设与服务商机；默认查全国近30个自然日第1页，按设备接入、管理、数据处理或平台交付证据排除纯传感器设备、纯网络专网、视频监控、SCADA、云资源租赁和泛软件开发，分析默认近6个月有限样本。"
examples_zh:
  - "查全国近30天物联网平台建设和技术服务项目，先看第1页。"
  - "查江苏物联网设备接入、数据采集、规则告警和平台集成商机。"
  - "分析近6个月物联网平台服务中标线索，说明样本和金额口径。"
examples_en:
  - "Find nationwide IoT platform construction and service opportunities from the past 30 days, starting with page one."
  - "Find IoT device access, data collection, rule alarm and platform integration opportunities in Jiangsu."
  - "Analyze six months of IoT platform service awards and state the sample and amount basis."
---

# 物联网平台服务招投标商机雷达

## 定位与边界
面向物联网平台厂商、软件服务商、系统集成商及运营维护服务商发现公开招采线索。聚焦物联网平台新建、开发、部署、扩容、升级、迁移、运营和技术支持，覆盖设备注册认证与接入、协议适配、边缘网关、设备生命周期管理、物模型或数字孪生、数据采集与消息处理、规则引擎、告警联动、可视化、开放 API、多租户、权限日志、第三方系统集成和实施运维。

仅采购传感器、仪表、通信模组、网关等设备且无平台服务，纯 5G、专网、网络或云资源租赁，纯视频监控、工业控制或 SCADA，未披露设备接入管理的通用数据平台，以及没有物联网平台证据的泛软件开发、智慧城市、园区、楼宇项目，不因标题含“物联网”“智慧”“数字化”“平台”就进入主清单。综合项目仅保留已明确披露物联网平台实质交付范围的候选。

## 商机筛选标准
1. **A级明确命中**：标题或摘要明确出现物联网平台建设、开发、升级、运维或运营服务，并披露设备接入管理、协议适配、数据采集、规则告警、物模型、开放接口或平台实施等实质交付。
2. **B级条件命中**：标题只写“智慧园区平台”“城市运行平台”“设备管理平台”“数字化改造”或“数据中台”，但摘要或正文已证实物联网平台是实质建设内容。未读正文时只列为“待核验候选”。
3. **排除或降级**：纯硬件零采、网络或云资源、视频监控、SCADA、泛数据治理、泛软件开发，以及仅出现物联网兼容要求而无平台交付证据的，不进入主清单。
4. 采购意向、招标采购、候选公示、中标成交、合同及废标结果分别标注阶段。主题命中只证明业务相关，不自动证明公开可参与、资质符合或方案适配。

## 查询与核验
1. 用户未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用“物联网平台建设”“物联网平台开发”“物联网平台升级”“物联网平台运维”“物联网设备管理平台”“物联网接入平台”“物联网应用支撑平台”“物联网开放平台”等组合词，不单独用“物联网”“平台”“智慧”作宽泛默认词。
2. 快速列表返回原始标题、地区、采购人、公告类型、发布时间、已披露金额及口径、原文入口、匹配级别和证据。说明实际日期、地域、页次、原始与筛选后条数，并注明“本次默认展示第1页，并非全部数据”。筛选后不足10条时不自动翻页补齐。
3. 用户选定项目或要求详核时，按需读取正文、有效更正及必要附件，核验部署位置与交付模式、设备种类和数量、并发接入量、MQTT、CoAP、HTTP、Modbus 等已披露协议、网关与边缘范围、注册认证、设备影子或物模型、生命周期、采集频率、消息吞吐、数据留存、规则告警与联动、API 和第三方集成、多租户、角色权限、日志审计、安全要求、数据归属、可用性、响应 SLA、迁移培训、验收及售后支持。只记录原文已披露内容，不推测协议、规模、性能、功能或品牌。
4. 金额须区分平台软件许可或订阅、实施开发、接口集成、网关及设备、云资源、迁移培训和运营维护。综合智慧化项目无分项金额时不把整包预算或成交额当作物联网平台服务金额，不按设备数量自行估算。
5. 用户明确要求下一页且前页有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小和筛选规则，仅请求下一页。按公告 ID 与发布时间去重；末页、全页重复、错误页码或业务失败时停止。页大小回显0不等于请求0，关键数据有效时可执行用户授权的单页续查。
6. 统计或趋势分析未指定时间时，按日历回溯近6个月至执行日（含执行日）。无适用且已核实的聚合接口时最多读取5页有限样本，说明日期字段、页数、原始与筛选后条数、去重单位、金额口径和截断限制。不把样本占比称为市场份额，不混加预算、中标价和合同额。
7. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试1次；鉴权、权限、额度、参数或业务异常立即停止并保留有效结果。失败时说明是否已发出业务请求，不把失败当作无商机。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段、分页与解析边界见 `references/bbiao-api-contract-v1.112.md`。`--dry-run` 不读密钥、不联网，真实查询需联网、获授权凭据与可用额度。
```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area "江苏" --classes "招标信息"
python scripts/query_bid.py analysis --classes "招标信息,中标信息" --max-pages 5
```
按明确要求使用 `--page` 续页，并传入原起止日期及已知前页标识。需要详情时使用实际返回的 ID 和发布时间调用 `detail`。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥；如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

不自动注册、猜测密钥或显示真实密钥及完整请求地址。密钥优先存入平台安全凭据库并同步为用户级环境变量；无法设置时使用权限受限的本地凭据文件，无法安全持久化时必须说明。自定义服务地址须经用户确认且获授权。以公告及采购文件原文为准，本技能不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天物联网平台建设和技术服务项目，先看第1页。
2. 查江苏物联网设备接入、数据采集、规则告警和平台集成商机。
3. 分析近6个月物联网平台服务中标线索，说明样本和金额口径。
