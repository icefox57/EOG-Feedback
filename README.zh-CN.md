[English](https://github.com/icefox57/EOG-Feedback) · **简体中文** · [日本語](README.ja.md)

# Echoes of Greed: Chaos Void

[**在 Patreon 支持 EOG**](https://www.patreon.com/icefox57) · [在 X 关注 @icefox_lab](https://x.com/icefox_lab) · [itch.io 游戏主页](https://icefoxlab.itch.io/echoes-of-greed)

[![Godot 版游戏主界面：官方 Logo、暮色中的阳台，以及城市上空的黑洞](media/title-zh.webp)](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006)

**在一座围绕黑洞重建的城市里生活。** 走进街巷，跟随不同角色的故事，再决定要不要越过封锁线，去黑洞里冒一次险。Icefox Lab 制作的剧情视觉小说与像素 RPG。

[在 Patreon 看完整里程碑视频](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006) · [反馈填写指南](#reporting-guide)

> **开发中 · 18+** Godot 版还没有公开下载，发布消息以 itch.io 为准。旧 Ren’Py 原型的存档不能继承。

## 角色不再只是静态立绘

![十位角色的 Live2D 实机合集，横向展示各自的服装、待机与动作](media/live2d-cast.webp)

目前的主要角色在已支持的服装下都有 Live2D 立绘。换装之外，还能看到呼吸、眨眼、发丝摆动和表情变化。

[下载角色合集原画质视频（MP4）](https://raw.githubusercontent.com/icefox57/EOG-Feedback/main/media/live2d-cast.mp4)

## 畅聊：在自己的电脑上和角色对话

![李安娜在实机畅聊里用英文回复玩家](media/local-ai-conversation.gif)

目前可与李安娜、西莉亚畅聊。接入本机或局域网内的兼容模型，角色会按自己的人设回应，也能跟着对话改变表情或切换已支持的服装。对话记忆随存档保存，支持中、英、日三种语言。

## 真正走进这座城市

[![双手托起黑洞中的商业街微缩模型，来自实机 3D 场景巡游](media/world-tour.webp)](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006)

穿过高架桥下的道路，走进商业街；别墅、医院、学校和火车站也都做成了可行走的 3D 场景，保留像素小人在其中活动的感觉。

[在 Patreon 看完整 3D 场景巡游](https://www.patreon.com/icefox57/posts/eog-milestone-ai-178721006)

## Echo Clash：一手牌，打三拍

![新版 Echo Clash 实机画面：三拍结算、打断敌方，以及单独结算的招式](media/echo-clash.gif)

凑出牌型只是第一步，还要决定**哪一拍出哪张牌**。出手时机对了就能打断蓄力，第三拍之后还有机会触发绑定招式。

[下载完整实战视频（MP4）](https://raw.githubusercontent.com/icefox57/EOG-Feedback/main/media/echo-clash.mp4) · [阅读里程碑开发日志](https://icefoxlab.itch.io/echoes-of-greed/devlog/1880543/eog-milestone-live2d-characters-local-ai-and-a-new-combat-system)

<a name="reporting-guide"></a>

## 反馈填写指南

[**报告 Bug**](https://github.com/icefox57/EOG-Feedback/issues/new?template=bug-report.yml) · [**提出功能建议**](https://github.com/icefox57/EOG-Feedback/issues/new?template=feature-request.yml) · [搜索已有 Issue](https://github.com/icefox57/EOG-Feedback/issues)

先搜再发。同一个问题，补充到已有 Issue；不同问题分开，每条只写一个。**用对应表单，保留它自动生成的标题前缀和字段标题。** 表单字段名固定，回答可用中文、英文或日文。关键步骤、报错请写成文字，不要只放在截图里。

### 报告 Bug

标题：**`[Bug] [区域] 一句话写清现象`**。例：**`[Bug] [别墅] 从电脑椅站起来后不能再次坐下`**。表单已自动填入 `[Bug]`，在后面写区域和现象即可。

| 字段 | 怎么填 |
| --- | --- |
| Build version / 游戏版本 **（必填）** | 游戏里显示的版本号或构建日期；都找不到才填 `Unknown`。 |
| Platform / 系统 **（必填）** | 操作系统；涉及输入时写明键鼠或手柄，如「Windows 11，Xbox 手柄」。 |
| Location or feature / 位置或功能 | 场景、任务、菜单或玩法，如「别墅 → 主角卧室」。 |
| Steps to reproduce / 复现步骤 **（必填）** | 按 1、2、3 写最短步骤，先写必要前置。例：「1. 坐到电脑椅上。2. 站起来。3. 再靠近椅子尝试坐下。」 |
| Expected result / 预期结果 **（必填）** | 例：「应该重新出现‘坐下’提示。」 |
| Actual result / 实际结果 **（必填）** | 例：「尝试 3 次都没有提示，离开房间再回来才恢复。」这里也说明是否崩溃、丢进度或卡主线。 |
| Optional evidence / 补充说明 | 可贴简短的报错原文，或打码、裁去无关内容的非露骨截图。涉及剧情请标明剧透。 |

### 提出功能建议

标题：**`[Suggestion] [区域] 希望有什么变化`**。例：**`[Suggestion] [设置] 重启后保留上次的文字速度`**。表单已自动填入 `[Suggestion]`，不用重复打。

| 字段 | 怎么填 |
| --- | --- |
| Part of the game / 涉及功能 **（必填）** | 例：「视觉小说 → 设置」。 |
| What are you trying to do? / 你想解决什么问题？ **（必填）** | 例：「想延续上次的阅读节奏，但每次启动都要重新设文字速度。」 |
| What change would help? / 建议怎么改？ **（必填）** | 例：「记住上次设定的文字速度。」写希望看到的结果，不需要提供代码。 |
| Optional examples / 补充示例 | 什么情况下最影响你、发生频率，或者你现在怎么绕开。 |

**Issue 是公开的。** 不要上传存档、未删敏的日志、密码、私人信息或露骨截图。建议提交成功不代表已经排期。

[**在 Patreon 支持 EOG**](https://www.patreon.com/icefox57) · [在 X 关注 @icefox_lab](https://x.com/icefox_lab) · [itch.io 游戏主页](https://icefoxlab.itch.io/echoes-of-greed) · [开发日志归档](https://icefoxlab.itch.io/echoes-of-greed/devlog)
