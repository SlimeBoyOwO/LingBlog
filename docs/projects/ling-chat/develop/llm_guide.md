---
title: LingChat 模型配置教程
description: 了解如何为 LingChat 配置各种需要的大模型
---

# LingChat 大模型配置教程

## 一、基础对话大模型与视觉模型配置教程

目前主流推荐接入 Deepseek，优势是量大管饱，便宜够玩。DeepSeek 支持视觉和基础聊天，响应快，适合软件中其他辅助的Agent，是通用的好模型，推荐无论你主对话是否用 DeepSeek，都要接入一个 DeepSeek。视觉大模型强烈推荐和主模型使用同一个。

1. 进入 [Deepseek API 平台，点击进入](https://platform.deepseek.com/usage)
2. 登录账号，点击充值，刚开始的话随便充几元就行。
3. 点击左侧导航栏的 `API Keys`，点击 `创建 API Key`，创建一个 API Key。
4. 复制 API Key 的内容。
5. 进入 LingChat 的设置，进入`高级设置`->`大模型管理`，点击`添加模型`->`对话大模型`
6. 点击`DeepSeek 预设`即可，填入刚刚复制的 API Key，下滑到多模态，点击`支持视觉识别`，并点击`保存`。
7. 在`下方`可以选择对话模型和其他模型，`对话模型`和`视觉模型`选择刚刚添加的 DeepSeek 模型即可，并把`高级上帝`设定为 DeepSeek 模型。
8. 重启软件即可生效（好像不重启也行）

## 二、生图大模型配置

生图大模型可以为你创作图片，生成相册或者游戏 CG，我个人并不推荐接入 GPT Image，太慢而且效果太糟糕。这里我推荐 Novelai，速度快，效果好。

1. 进入 [Novelai 网站，点击进入](https://novelai.net/image/)
2. 注册账号，充值点数即可，不用买会员，需要可以国际贸易的卡（如银联万事达），也可以在淘宝等平台购买账号。
3. 点击左上角 `Anlas` 右边 `+` 号的 菜单栏符号，点击 `Account Settings`
4. 点击左侧栏的 `Account`，点击 `Get Persistent API Key`，即可获得 API Key，复制
5. 进入 LingChat 的设置，进入`高级设置`->`大模型管理`，点击`添加模型`->`生图大模型`，`提供商类型` 选择 `NovelAI`，填入刚刚复制的 API Key，点击`保存`。
6. 最后在下方的生图大模型选择刚刚添加的 NovelAI 模型即可。
7. 重启软件即可生效

## 三、音频大模型配置

这部分比较特殊，如果你希望唱歌给大模型听或者让大模型自动识别你添加的音乐的风格的话，你可以额外接入一个音频大模型，推荐渠道是阿里云平台，操作示范如下：

1. [阿里云百炼大模型平台，点击进入](https://bailian.console.aliyun.com/)
2. 登录账号之类的
3. 然后进入 API Key 页面：[阿里云 API Key 页面，点击进入](https://bailian.console.aliyun.com/cn-beijing/model/settings/api-key)
4. 点击 `创建 API Key`，创建一个 API Key，复制下来即可。
5. 进入 LingChat 的设置，进入`高级设置`->`大模型管理`，点击`添加模型`->`音频大模型`，`提供商类型` 选择 `OpenAI 兼容`，
6. 模型名称填写`qwen3.8-omni-flash`, `API 地址` 填写 `https://llm-uubu5owpz8eq2ujn.cn-beijing.maas.aliyuncs.com/compatible-mode/v1`，`API Key` 填写刚刚复制的 API Key，下滑到多模态，点击`支持音频识别`，并点击`保存`。
7. 重启软件即可生效

## 四、额外提示

- 对话模型即和聊天的角色所使用的大模型，`DeepSeek`综合表现可以，`Gemini` 的角色扮演很好
- `上帝Agent`的几个档次无特殊需求就用`DeepSeek`，像是记忆压缩和整理，好感度更新，以及各种其他辅助功能比如自动选歌都是`上帝Agent`做的。高级版本仅插件可以用，用于比如生成建筑蓝图等功能。
- 以上配置只是示范和方便新手入门，有本地接入大模型或者选择其他模型的可以自由根据软件提示搭配
