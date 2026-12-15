# 社区消防设施巡检与隐患整改系统

**项目编号** `010`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 010，社区消防设施巡检与隐患整改系统」。具体材料以回复为准。

## 项目简介

系统面向社区物业和消防安全管理人员，对消火器、消火栓、应急照明、疏散标识和通道等对象建档，实现巡检任务、现场记录、隐患分级、整改、复查和到期更换提醒。

#### 适用角色

- **巡检员**　接收任务、检查设施、上传照片和上报隐患。
- **维修人员**　接收整改工单、录入处理过程、材料和完成凭证。
- **社区安全专员**　制定计划、隐患分级、复查和统计。
- **物业管理员**　维护小区、楼栋、设施类型、检查模板和人员权限。

#### 核心功能

**设施台账与计划**

管理小区、楼栋、楼层、公共区域和消防设施空间关系。设施档案包含编号、类型、规格、安装日期、有效期、位置、状态和照片。检查模板按设施类型设置检查项、合格标准、频率、必拍要求和默认隐患级别。按周、月、季度生成巡检计划和任务，支持按楼栋批量派单。

**巡检与隐患**

巡检员按设施逐项检查，记录正常、异常、缺失或无法检查。异常记录必须包含问题描述和现场图片，系统自动生成隐患。安全专员将隐患判定为一般、较大或重大，设置整改责任人和时限。重大隐患需立即采取临时措施，并在首页高亮预警。

**整改、复查与更换**

维修人员接单后记录处理过程、更换设施编号、使用材料和完成照片。安全专员复查通过时关闭隐患，不通过时退回并保留复查意见。设施到期前生成更换任务，新旧设施档案保留替换关系。报废设施不可继续生成新任务，但历史巡检与隐患记录必须保留。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统把设施有效期、历史故障、隐患等级、人员密集程度和逾期天数换算为风险分，按楼栋和网格生成热力分布，巡检人员可先处理高风险区域。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **隐患整改中心**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **复查验收页**　单独呈现“消防风险热力与巡检优先级”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与规则**

- **任务**　待执行→执行中→已完成/已逾期。
- **隐患**　待判定→待整改→整改中→待复查→已关闭，驳回后回到整改中。
- 设施状态为报废时必须有报废原因，存在未关闭隐患时不可删除。
- 巡检、整改和复查不得由同一人在同一单据中全部完成。

- **主流程**　待巡检→巡检中→发现隐患→待整改→待复查→已闭环。

#### 系统设计

**技术要求**

移动端页面需方便现场巡检，支持设施照片、隐患图片和整改图片上传。用页面生成的设施编码/二维码模拟扫码巡检，不需真实定位硬件。

#### 可演示的业务场景

**统计与验收**

图表展示设施类型、楼栋完成率、隐患级别、逾期趋势、复查通过率和到期更换预测。验收覆盖任务批量生成、必拍校验、重大隐患预警、复查驳回、到期更换、报废锁定和角色分离。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/010/10.jpg)

### 功能要点

- 设施台账与计划

- 巡检与隐患

- 整改、复查与更换

### 演示视频

原项目包含演示视频。联系时发送「领取项目 010」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
