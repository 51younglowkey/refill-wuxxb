# Refill 无限续杯

可乐能续杯，记性也能。  
说过的，做过的，都替你记着。

[看官网演示](https://refill.wuyiyang.me) · [English](#english)

我想知道，过去一周里，有哪些事我说了好几次想做，后来真的去做了？

为了回答这样的问题，我把小米手环、手机和 Mac 连了起来。Refill 把说过的话、身体活动和日常经历放到同一条时间线上，帮我回顾一天，也看看几天里反复出现的规律。

**目前公开的是技术预览。** 我还在日常使用中调整这套工具，也在梳理哪些部分适合公开。这里暂时没有可安装的应用、插件或源代码。

## 一句话，走三站

```mermaid
flowchart TD
    A["小米手环 10 NFC"] -->|蓝牙同步| B["手机插件"]
    B -->|录音与活动数据| C["Mac 本地处理"]
    C --> D["Qwen3-ASR · 语音转写"]
    C --> E["CAM++ · 说话人识别"]
    C --> F["SenseVoice / CED · 环境声音"]
    C --> G["活动与身体数据"]
    D & E & F & G --> H["按时间对齐"]
    H -->|转写文字和相关数据| I["Claude 云端分析"]
    I --> J["日常回顾"]
    I --> K["长期记忆"]
    I --> L["规律与发现"]
```

| 设备 | 在做什么 | 我目前用的方案 |
| --- | --- | --- |
| 手环 | 在获得许可的场合，用手环自带的录音功能记录对话，无需刷机 | 国行小米手环 10 NFC |
| 手机 | 通过蓝牙取回录音和活动数据，同步到电脑 | 安卓上的 OronBox 和自制插件 |
| Mac | 在本地转写，尝试分辨哪些话是我说的、周围有什么声音，再按时间对齐步数、心率和位置 | Qwen3-ASR、CAM++、SenseVoice、CED |

接下来，Mac 把用于分析的转写文字和相关信息发给 Claude，整理成一张张可以回看的事件卡片。手机和电脑都能查看。

## 一张卡片是怎么来的

举个虚构的例子。午饭后，我说了一句「出去走一圈吧」。接下来的二十分钟里，步数持续增加，位置绕了一圈又回到起点。

Refill 可以把这些线索放在一起，写成一张卡片。

> **午饭后出去散步**  
> 你提议出去走走，随后步行了约 20 分钟，又回到了出发的地方。

如果只有那句话，就只能说我提过想散步。等这样的记录多起来，才有机会回答另一个问题：过去一周，我有几天真的在午饭后出门走了走？

## 哪些数据会离开电脑

在我目前的配置里，原始音频在 Mac 上转写，不发给 Claude。云端分析用到的内容可能包括转写文字、心率、步数和地点。我可以把某段录音标成「不给 AI 看」，让它不参与后续的云端分析。

这里的例子完全虚构。交流时也请用虚构的例子，别在公开的 Issue 里贴真实对话、健康记录或位置截图。

## English

**Free refills for your memory.**  
Remembers what you said and did.

Which of the things I kept talking about last week did I actually do?

Refill is a personal AI tool I built to explore that question. It brings conversations, physical activity and everyday experiences together on a timeline. Saying “let’s go for a walk” tells me what I planned. A rise in my step count and a route back to where I started help me see whether I followed through.

I use a Xiaomi Smart Band 10 NFC (China edition), an Android phone with a custom OronBox plugin, and a Mac. My Mac transcribes audio locally. Claude receives selected transcripts and related details, which may include heart rate, step counts and location. It does not receive the original audio.

This repository is a technical preview. Source code, plugins and installers are not available here yet. Please use fictional examples in public issues.

[Explore the demo](https://refill.wuyiyang.me/en/)
