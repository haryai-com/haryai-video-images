# HaryAI 的 Mira 插件

[English](README.md) | Chinese

在 [Mira](https://mira.pro) 的任何会话里做视频和图片。说出你想要什么，智能体会先告诉你价格，等你同意再生成，然后把文件给你。

![HaryAI 生成的视频里的一帧](pro.mira/cover.jpg)

## 安装

1. 在 Mira 里打开「设置 › 插件」，安装「HaryAI 视频和图片」。如果市场里还没有，就在「添加自己的 › 来源」里添加 `haryai-com/haryai-video-images`。
2. Mira 提示时登录 HaryAI，不用复制 API key。
3. 新开一个会话，直接说要什么，比如：「做一条 5 秒的竖屏视频，雨天的排水沟里漂着一只纸船。先告诉我价格。」

你需要一个有余额的 [HaryAI 账户](https://haryai.com/zh/dashboard?utm_source=mira&utm_medium=plugin&utm_campaign=haryai-video-images)。视频和图片从 HaryAI 余额里扣，不用 Mira 额度。报价免费。

## 插件里有什么

- **MCP 服务器** `https://haryai.com/api/mcp`：列出模型、报价、生成视频和图片、查询视频进度、上传参考文件。它是一个远程地址，不会在你的电脑上安装或运行程序。
- **技能** `haryai-mcp`：要求智能体先报价，等你同意最高价格，每个付费任务只提交一次，做好后检查结果。

插件没有自己的页面和函数，也不申请任何 Mira 权限。

## 模型

- 视频：Seedance 2.6、Seedance 2.6 Flash、Seedance 2.5、Seedance 2.5 Flash、Seedance 2.0、Seedance 2.0 Fast、Seedance 2.0 mini、HappyWan、Wan 3.0、Kling 4.5 Preview、Kling 4.5 Preview Unlock
- 图片：Seedream 5.5、Nano Banana 3、Nano Banana 2.1、Nano Banana 2、GPT-Image 2.6 Sunburst、GPT-Image 2.6 Flare

价格见[价格页](https://haryai.com/zh/pricing?utm_source=mira&utm_medium=plugin&utm_campaign=haryai-video-images)。

## 哪些内容会离开你的电脑

你的提示词和你选的参考文件会发给 HaryAI，以及你所选模型的提供方。生成的文件在 HaryAI 保留 30 天。详见[隐私政策](https://haryai.com/zh/legal/privacy?utm_source=mira&utm_medium=plugin&utm_campaign=haryai-video-images)。

HaryAI 是独立的服务，和 Mira、各模型厂商没有隶属关系。有问题请写信到 support@haryai.com。

## 许可证

[MIT](LICENSE)
