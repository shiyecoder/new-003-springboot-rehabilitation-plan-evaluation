# 基于SpringBoot+Vue的康复训练计划与效果评估系统

**项目编号** `NEW-003`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-003，基于SpringBoot+Vue的康复训练计划与效果评估系统」。具体材料以回复为准。

## 项目简介

把康复计划拆成可执行的每日训练项，患者在手机上跟着视频练并打卡，治疗师按周评估并调整强度，系统自动汇总完成率与关节活动度等指标，形成可视化康复曲线。

术后和卒中患者的康复训练高度依赖治疗师口头指导，回家后动作是否标准、练了几组无人知晓。复诊时只能靠患者回忆，训练强度和进展缺乏数据支撑，治疗师也难以同时管理几十个患者。

#### 适用角色

- **患者**　查看每日训练计划、跟练视频、打卡记录疼痛与完成情况。
- **治疗师**　制定与调整训练计划、查看打卡、做阶段性评估。
- **康复科主任**　审核方案、查看科室整体康复进度与疗效。
- **系统管理员**　维护训练动作库、视频与评估量表。

#### 核心功能

**计划制定**

- 治疗师的核心操作，要求快速且可复用。
- **动作库检索**　按部位、难度筛选动作，查看示范视频与注意事项。
- **周计划编排**　拖拽方式把动作排到具体星期，自动带出默认组次。
- **计划模板**　常见病种（膝关节置换、卒中偏瘫）预置模板，一键套用。
- **计划调整**　执行中可修改后续周次，已打卡记录不受影响。

**居家训练**

- 患者端，重点是提醒和低门槛打卡。
- **今日任务**　按星期展示当天动作，视频可全屏播放。
- **打卡**　填写完成组数、疼痛评分，支持补卡（限 3 天内）。
- **训练统计**　本周完成率、连续打卡天数、疼痛趋势。
- **提醒推送**　每天固定时间推送未完成提醒。

**评估与报告**

- 把打卡数据变成可解释的疗效证据。
- **阶段评估录入**　录入关节活动度、肌力、平衡量表。
- **康复曲线**　按时间轴对比初评与各阶段指标变化。
- **完成率分析**　按动作维度统计完成率，识别依从性差的环节。
- **结疗报告**　生成 PDF，含目标达成情况与家庭训练建议。

#### 业务流程与规则

**核心业务流程**

治疗师初评，记录关节活动度、肌力、疼痛评分，确定康复目标。按目标从动作库选择训练项，设定组数、次数、频次，生成周计划。患者在小程序查看当日任务，跟练视频后打卡，记录实际完成组数与疼痛。治疗师每周查看打卡数据，未完成或疼痛加重时调整计划。每两周做一次量表评估，生成康复曲线对比初评。疗程结束输出康复报告，含完成率、指标变化与后续建议。

**关键业务规则**

计划结束日期不得早于开始日期，且不超过 12 周。同一个患者同一时间只能有一个执行中的计划。补卡仅限 3 天内，超过需治疗师手动补录。疼痛评分 ≥ 7 分时，打卡页面强制提示联系治疗师。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **康复患者**　相关记录包括关联账号、姓名、0 未知 1 男 2 女、年龄、康复诊断、手术日期、责任治疗师。
- **训练动作库**　相关记录包括动作名称、训练部位、示范视频、默认组数、默认次数、注意事项、启用、停用。
- **康复计划**　相关记录包括患者、制定人、康复目标、开始日期、结束日期、草稿、执行中、已完成、已终止。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-003/10.jpg)

### 功能要点

- 计划制定

- 居家训练

- 评估与报告

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-003」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
