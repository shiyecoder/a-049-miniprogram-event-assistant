# 基于SpringBoot+uni-app的赛事助手

**项目编号** `A-049`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-049，基于SpringBoot+uni-app的赛事助手」。具体材料以回复为准。

## 项目简介

为管理员提供Demo、流程、任务、Tool、认证、分类等后台管理能力，保证基础数据可维护、业务记录可追溯。

为普通用户提供Demo、流程、任务、Tool、认证等前台功能，覆盖从进入到办结的完整链路。

**功能范围覆盖**　赛事创建管理、AI 辅助赛程编排、胜率预测、战队组建、赛事报名、赛程赛果查看。

后端由 AuthController、CaptchaController 承载，对应前端页面 1 个。

#### 核心功能

进行中赛事数、待审核报名数、总用户数、总战队数、待办提醒、快捷入口。

用户列表（搜索/筛选）、用户详情、禁用/启用、选手认证审核（通过/拒绝）。

战队列表、战队详情（队员+战绩）、战队创建审核、编辑、删除。

创建赛事（名称/规则/赛制/时间/奖金）、编辑赛事、状态管理（报名中→抽签中→进行中→已结束）、删除。

报名列表、审核（通过/拒绝+原因）、审核后自动发站内通知。

一键 AI 生成赛程（根据赛制+报名队伍+战队数据）、手动微调、对阵图查看。

选择比赛、录入比分、上传截图、确认 → 自动将胜者填入下一轮 → 同步到小程序。

按赛事设置各名次奖励、记录发放状态、发放备注。

创建推送消息、选择目标（全部/赛事用户/单个）、推送记录。

赛事数量/热度、战队胜率排行、选手KDA/Rating（基础图表）。

**简化说明**

- **小程序登录**　账号密码登录（不对接微信授权），独立用户体系（csgo_app_user）。
- **微信订阅消息**　仅做站内消息，不对接微信模板推送。
- **实时推送**　前端轮询替代 WebSocket。
- **赛程编排**　调用 DeepSeek AI 生成赛程，管理员可手动微调。
- **文件存储**　不使用 OSS，直接存到本地（SpringBoot 静态资源映射）。
- **选手数据**　管理员手动录入，不做自动采集。
- **数据统计**　基础图表，不做复杂BI。
- **小程序端**　UniApp 从零开发，不用 ruoyi-app。
- **多租户**　默认租户 000000，不启用多租户隔离。

**模块说明**

admin 包：后台管理端的 Controller / Service / Mapper 等，供 Vue3 管理后台调用。WeChat_program 包：小程序端的所有后端代码集中在此包内，供 UniApp 小程序调用。

- **展示列**　小程序用户ID / 登录账号（唯一） / 登录密码（BCrypt加密存储） / 用户昵称 / 头像地址 / 手机号 / 性别：0女 1男 2未知 / CSGO游戏ID。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

**数据库初始化顺序**

再执行 script/sql/ry_job.sql → 初始化 SnailJob 任务调度表（sj_ 前缀）。最后执行 csgo-mini-program.sql → 创建 CSGO 业务表 + 追加字典/菜单/角色/客户端数据。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/01.jpg)
[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/02.jpg)

[![系统界面7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/03.jpg)
[![系统界面8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/04.jpg)

[![角色管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/05.jpg)
[![菜单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/06.jpg)

[![菜单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/07.jpg)
[![公告管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-049/08.jpg)

图片来自项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
