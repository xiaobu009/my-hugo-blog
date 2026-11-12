---
title: "2026.11 - AWS 注册教程：走传统入口自选区域，怎么拿满 200 美元额度"
date: 2026-11-02
lastmod: 2026-11-02
draft: true
description: "AWS 官网的注册按钮现在默认跳到新入口，区域会按地址锁死。这篇手把手走传统入口注册：要准备什么卡、8 个注册步骤、注册后检查什么，以及 5 个任务怎么做、做完要删什么，才能把 200 美元额度一分不少拿到手。"
keywords: ["AWS注册教程", "AWS注册", "AWS免费套餐", "AWS 200美元额度", "AWS传统入口", "AWS Free Tier"]
url: "aws-registration-guide"
categories:
  - VPS
tags:
  - AWS
  - 免费VPS
  - 注册教程
series: ["AWS VPS"]
series_order: 2
---

<!-- 完整访问地址：https://smallstep.one/aws-registration-guide/ -->

## 做完这篇你能得到什么

如果你也经常关注自建节点的内容，对亚马逊云（AWS）一定不陌生，今天我们就在亚马逊新规则下，手把手带大家注册一个，可自由选择机房区域的 AWS 新账户，以及完成 5 个任务，拿到满额的 200 美元额度。

还没搞懂新规的话，建议先看上一篇 [AWS 免费套餐 2026 新规全解析](https://smallstep.one/aws-free-tier-2026-guide/)，里面讲了免费计划和付费计划的区别、额度怎么算。

> 下面的步骤依据 AWS 官方文档《Sign up for AWS (advanced)》整理，资料截至 2026 年 10 月。AWS 页面经常微调，按钮文字以你看到的为准。

------

## 先选对入口：为什么走传统入口

2026 年 10 月起，AWS 的注册分成了两个入口，地址只差最后一个参数：

| 入口名称：                                   | 入口地址：                                                  |
| -------------------------------------------- | ----------------------------------------------------------- |
| **新入口**（Sign up for AWS · new）：        | https://signin.aws.amazon.com/signup?request_type=builderId |
| **传统入口**（Sign up for AWS · advanced）： | https://signin.aws.amazon.com/signup?request_type=register  |
|                                              |                                                             |

| | 新入口（new） | 传统入口（advanced） |
|---|---|---|
| 登录方式 | Google、GitHub、Apple、Amazon 等已有账号 | 邮箱 + root 用户 |
| 信用卡 | 大多数新客户不需要 | **必须** |
| 计划 | 自动进入免费计划 | 注册时选 Free / Paid |
| 区域 | ⚠️ **按联系地址的国家自动分配**，<br />只有俄亥俄、斯德哥尔摩、悉尼三个，之后不能改 | ✅ **可自选**，东京、新加坡、美东都能用 |

如果是用来搭节点，这里我们**推荐传统入口**，理由有三个：

1. **区域自由**：官方文档写得很明确：新入口按**联系地址里的国家**分配区域，只有三个选项，美国用户分到美东（**俄亥俄** us-east-2），欧洲用户分到欧洲（**斯德哥尔摩** eu-north-1），亚太用户分到亚太（**悉尼** ap-southeast-2）。所以在中国区域注册会被分到悉尼。东京、新加坡这些离中国近的机房根本不在选项里。用 VPN 定位也没用，决定区域的是**地址，不是 IP**。
2. **早晚都要绑卡**：新入口不绑卡只能停留在免费计划，想延长使用就要升级付费计划，那时还是要绑卡。
3. **绑了卡也不会乱扣钱**：传统入口注册时选**免费计划**，同样不会扣卡，以后想延长再升级就行。

> ⚠️ AWS 官网首页的「Create account」按钮现在**默认跳到新入口**，一定要手动打开传统入口的地址。
>
> 💡 不建议为了分到某个区域，故意在新入口填写不真实的地址。地址信息和风控、账单都有关联，信息对不上很容易触发账户审核。

------

## 注册前准备好三样东西

- **一个专用邮箱**：会成为 root 用户的登录名，以后找回账户也靠它。
- **一张能付美元的信用卡**：最稳的是 Visa / Mastercard 外币信用卡；银联信用卡也可以，但必须支持美元结算。验证时会预授权约 1 美元，几天后退回。国内只能刷人民币的借记卡基本用不了；官方也不建议用预付卡，扣款失败可能导致账户被暂停。
- **一个能收短信的手机号**：用来做身份验证（可用国内手机号）。

------

## 传统入口注册：一步步来

### 第 1 步：打开传统入口注册页

浏览器打开：

```
https://signin.aws.amazon.com/signup?request_type=register
```

确认页面要你填的是「Root user email address」和「AWS account name」。如果看到的是「用 Google / GitHub 登录」，说明进了新入口，关掉重来。

### 第 2 步：填邮箱和账户名，验证邮箱

输入 root 用户邮箱和账户名称（账户名以后可以改，比如 `xiaobu-vps`），点 **Verify email address**。去邮箱复制验证码，填回页面，点 **Verify**。

### 第 3 步：设置 root 密码

密码要求：8～128 位，至少包含大写、小写、数字、符号中的三种，不能和邮箱或账户名相同。输两遍，点 **Continue**。

### 第 4 步：选择计划，选 Free

这一步选 **Free plan（免费计划）**。免费计划不扣卡，以后随时能升级；但付费计划降不回免费计划，所以先选 Free 最稳妥。

### 第 5 步：填写联系信息

账户类型选 **Personal（个人）**，按真实情况填写姓名、地址、电话，阅读并勾选同意 AWS 客户协议。

### 第 6 步：填写付款信息

输入卡号、有效期、持卡人姓名。没有添加有效的付款方式，就无法进入下一步。

### 第 7 步：手机验证

选择国家代码，填写手机号，完成图形验证码，点 **Send SMS**，把收到的验证码填进去。

### 第 8 步：选支持计划，完成注册

选 **Basic support（免费）**，点 **Complete sign up**。

### 跑起来看看对不对

去邮箱（包括垃圾箱）找 AWS 发来的激活邮件。一般几分钟就到，有时最长要 24 小时。收到后登录 [AWS 控制台](https://console.aws.amazon.com/)，再确认两件事：

1. **区域可以切换**：点控制台右上角的区域名称，下拉列表里能看到东京、新加坡、美东等区域，说明你走对了入口。香港这类区域需要先在账户设置里手动开启才能用。
2. **100 美元已到账**：在首页「Explore AWS」小部件，或者 Billing 控制台的 **Credits** 页面能看到。

------

## 5 个任务，再拿 100 美元

注册完先别急着开机器，把剩下的 100 美元拿到手。任务在控制台首页的 **Explore AWS** 小部件里，筛选「Earn AWS credits」就能看到：

| 顺序 | 任务 | 要做什么 | 做完要处理 |
|---|---|---|---|
| ① | AWS Budgets | 创建一个成本预算 | 保留，正好当扣费提醒 |
| ② | Amazon EC2 | 启动一个实例，再终止它 | 确认已 **Terminate**（终止），不是 Stop |
| ③ | AWS Lambda | 创建一个带 Function URL 的函数 | 可以保留，有永久免费额度 |
| ④ | Amazon Bedrock | 在 Playground 里提交一次文本提示 | 无需处理 |
| ⑤ | Amazon RDS | 用基础配置创建一个数据库 | ⚠️ **立刻删除**，并取消「创建最终快照」 |

### 做任务的几个小窍门

- **先做 Budgets**：最简单，预算金额设成 **1 美元**，以后有任何扣费马上收到邮件。
- **RDS 最后做、做完马上删**：EC2、Lambda、Bedrock、RDS 这几项都会产生少量费用，从额度里扣。其中 RDS 数据库忘了删，是最容易悄悄吃掉额度的一项，如果担心被扣费，这几项创建完成后直接删除即可。
- **6 个月内做完**：过了期限就拿不到了。另外，一旦加入 AWS Organization 或启用高级功能，无法再通过任务拿额度。

### 怎么确认额度到账了

每做完一个任务，去 Billing 控制台的 **Credits** 页面看一眼。到账最多要等 30 分钟，5 个都做完，总额度应该是 200 美元。

------

## 常见报错与解决

**报错：卡验证失败**
原因：发卡行拒绝了预授权，或者卡不支持境外交易。
解决：确认卡片开通了境外/外币交易；换一张 Visa 或 Mastercard 双币信用卡再试。

**现象：一直收不到激活邮件**
原因：邮件进了垃圾箱，或者账户还在人工审核。
解决：先查垃圾箱；超过 24 小时还没收到，登录控制台看提示，或联系 AWS 支持。

**现象：点官网「Create account」进的是 Google / GitHub 登录页**
原因：官网按钮默认跳转到新入口。
解决：关掉页面，直接打开传统入口地址 `https://signin.aws.amazon.com/signup?request_type=register`。

**现象：做完任务，额度没有增加**
原因：到账有延迟，或者任务没有真正完成。
解决：等 30 分钟再刷新 Credits 页面；回到 Explore AWS 小部件，看看这个任务是否显示为已完成。

**现象：控制台右上角找不到东京、新加坡**
原因：你可能是用新入口注册的，区域已经被锁定。
解决：新入口账户只能通过「启用高级功能」解除区域限制，但启用后不能再做任务拿额度，也回不到免费计划。如果还没投入太多，可以考虑换一个邮箱，用传统入口重新注册。

------

## 总结

- 注册走**传统入口**：`request_type=register`，区域随时自选
- 准备一张**能付美元的信用卡**，Visa / Mastercard 双币卡最稳
- 计划选 **Free**，绑了卡也不会扣钱
- 注册送 100 美元，**5 个任务**再拿 100 美元，RDS 做完马上删

账户和额度都准备好了，下一篇在 Lightsail 上选好区域开一台机器，一步步装好 3X-UI 和 Reality 节点。

------

## 系列导航

- 上一篇：[AWS 免费套餐改了！2026 新规全解析](https://smallstep.one/aws-free-tier-2026-guide/)
- 下一篇：在 Lightsail 上搭 3X-UI + Reality 节点（即将发布）
- 返回系列目录：AWS VPS 系列（即将发布）

------

## 参考来源

- [AWS 文档：Sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.md)
- [AWS 文档：Compare sign-up options](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html)
- [AWS 文档：AWS Regions for your projects](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html)
- [AWS 文档：Earning additional credits](https://docs.aws.eu/de_de/awsaccountbilling/latest/aboutv2/free-tier-plans-activities.html)
- [AWS Free Tier FAQs](https://aws.amazon.com/free/free-tier-faqs/)
- [AWS News Blog：Free Tier update, up to $200 in credits](https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits)
- [AWS re:Post：Which payment methods can I use to pay my AWS bill?](https://www.repost.aws/knowledge-center/accepted-payment-methods)
