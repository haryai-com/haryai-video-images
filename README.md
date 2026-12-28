# HaryAI for Mira

English | [Chinese](README.zh-CN.md)

Make videos and images from any [Mira](https://mira.pro) session. Say what you want; the agent tells you the price, waits for your yes, then makes it and gives you the file.

![A frame from a video made on HaryAI](pro.mira/cover.jpg)

## Install

1. In Mira, open **Settings > Plugins** and install **HaryAI Video & Images**. If it isn't in the market yet, choose **Add your own > Sources** and add `haryai-com/haryai-video-images`.
2. Sign in to HaryAI when Mira asks. No API key to copy.
3. Start a new session and ask, for example: "Make a 5 second vertical clip of a paper boat in a rain gutter. Tell me the price first."

You need a [HaryAI account](https://haryai.com/en/dashboard?utm_source=mira&utm_medium=plugin&utm_campaign=haryai-video-images) with a balance. Videos and images are paid from it, not from Mira credit. Quotes are free.

## What's inside

- **An MCP server**, `https://haryai.com/api/mcp`: list models, quote, make videos and images, check a video, upload a reference. It is a remote address, so nothing is installed on or run from your computer.
- **A skill**, `haryai-mcp`: tells the agent to quote first, wait for your yes to a maximum price, submit each paid job once and check the result.

The plugin has no pages or functions of its own and asks for no Mira permissions.

## Models

- Video: Seedance 2.6, Seedance 2.6 Flash, Seedance 2.5, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 mini, HappyWan, Wan 3.0, Kling 4.5 Preview, Kling 4.5 Preview Unlock
- Images: Seedream 5.5, Nano Banana 3, Nano Banana 2.1, Nano Banana 2, GPT-Image 2.6 Sunburst, GPT-Image 2.6 Flare

Prices are on the [pricing page](https://haryai.com/en/pricing?utm_source=mira&utm_medium=plugin&utm_campaign=haryai-video-images).

## What leaves your computer

Your prompts and the reference files you choose go to HaryAI and to the provider of the model you pick. Files made are kept on HaryAI for 30 days. See the [privacy policy](https://haryai.com/en/legal/privacy?utm_source=mira&utm_medium=plugin&utm_campaign=haryai-video-images).

HaryAI is an independent service, not affiliated with Mira or the model makers. Questions: support@haryai.com

## License

[MIT](LICENSE)
