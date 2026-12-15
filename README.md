# 基于SpringBoot+Vue的校园兼职信息发布平台设计与实现

**项目编号** `A-151`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-151，基于SpringBoot+Vue的校园兼职信息发布平台设计与实现」。具体材料以回复为准。

## 项目简介

随着大学生课余时间的增多以及生活成本的提高，越来越多的大学生希望通过兼职工作来锻炼自身能力、积累社会经验并获取一定的经济收入。然而，目前校园兼职信息来源分散、真实性难以保障，学生与商家之间缺乏高效的对接渠道。本平台旨在为在校大学生提供一个安全、便捷、可信的校园兼职信息发布与获取平台。

为商家提供兼职岗位发布与管理功能。

为学生提供兼职信息浏览、搜索、申请功能。

为管理员提供平台内容审核与用户管理功能。

#### 适用角色

- **学生（Student）**　平台主要用户，可浏览兼职信息、投递简历、管理个人申请记录。
- **商家（Employer）**　兼职岗位发布方，可发布、管理兼职岗位信息，筛选应聘学生。
- **管理员（Admin）**　平台管理者，负责用户管理、内容审核、数据统计等后台管理工作。
- **角色列表（角色名称、标识、描述、操作**　分配菜单 / 删除）。
- **"分配菜单"对话框**　树形菜单选择器。

#### 核心功能

**用户注册**

- **学生注册字段**　用户名、密码、确认密码、真实姓名、手机号、邮箱、学校名称、学号、所在院系。
- **商家注册字段**　用户名、密码、确认密码、企业名称、联系人、联系电话、邮箱、营业执照编号、企业地址。

根据角色不同跳转至不同首页（学生端 / 商家端 / 管理后台）。

**首页 / 兼职信息浏览**

- **支持按分类筛选（兼职类型**　家教、促销、服务员、线上兼职等）。
- **每个岗位卡片展示**　岗位名称、企业名称、薪资、工作地点、发布时间。

- **展示岗位完整信息**　岗位名称、岗位描述、岗位要求、工作时间、工作地点、薪资待遇、招聘人数、已申请人数、联系方式、发布时间。

- **申请时需填写**　自我介绍、可工作时间段、联系方式（自动填入，可修改）。

- **每条记录显示**　岗位名称、企业名称、申请时间、当前状态。

查看并编辑个人信息（真实姓名、手机号、邮箱、学校、院系、个人简介）。

- **展示商家相关统计数据**　已发布岗位数、进行中岗位数、收到的申请总数、待处理申请数。

提交后状态为"待审核"，需管理员审核通过后方可展示。

- **每条申请显示**　学生姓名、学校、院系、申请时间、自我介绍、状态。

查看并编辑企业信息（企业名称、联系人、联系电话、邮箱、企业地址、企业简介）。

- **接收系统通知（岗位审核结果通知**　审核通过 / 审核未通过）。

- **兼职类型分类列表（如**　家教、促销、服务员、传单派发、线上兼职、翻译、设计、其他）。

- **日志列表展示**　操作人、操作类型、操作内容、操作时间、IP地址。

共计21个功能模块，涵盖3个角色，25个前端页面，50+后端接口，11张数据库表。

#### 业务流程与规则

**业务流程**

商家发布岗位 → 默认 status=0(待审核) → 管理员审核 → 通过则 status=1，驳回则 status=2 + reject_reason → 自动发送通知到商家 → 商家收到结果。学生在"我的简历"中填写期望岗位、技能、教育/项目/工作经历、获奖、自我评价 → 保存到 resume 表（uk_user_id 保证一人一份）。商家在"申请管理"中可一键查看申请人简历。任何登录用户在岗位详情页可发表留言 → 内容校验（非空、≤500 字）→ 写入 job_comment 表 → 列表按时间倒序展示 → 作者本人或管理员可删除。

#### 系统设计

- **文件存储**　本地存储 / 阿里云OSS。

本系统采用前后端分离的 B/S 架构，由前端 SPA、后端 RESTful 服务和 MySQL 数据库组成。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/02.jpg)

[![演示视频 01:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/03.jpg)
[![演示视频 01:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/04.jpg)

[![流浪动物收藏模块效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/05.jpg)
[![浏览动物信息效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/06.jpg)

[![领养效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/07.jpg)
[![流浪动物花费效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/08.jpg)

[![个人信息效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/09.jpg)
[![动物助养效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-151/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-151」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
