# Gemini 安卓版

复刻 Gemini 网页版界面的安卓客户端，内置模型对话能力，**仅支持安卓安装**。

## 下载安装

前往 [Releases](https://github.com/src-1234/Gemini-Android/releases) 下载 `Gemini.apk`，安装时允许「安装未知来源应用」。

## 功能

- 首页与 Gemini 网页版一致：Hello / What should we do today? / 四张快捷卡片 / 底部输入框
- 输入框上方品牌标识与模型切换：点击左上角「2.0 Flash」即可切换模型
- 内置 API Key，安装即用，无需任何配置
- 流式输出、多轮上下文、Markdown 渲染（代码块、列表、加粗）

## 可用模型

| 界面名称 | 模型 |
| --- | --- |
| Gemini 2.0 Flash（默认） | gemini-4-argon |
| Gemini 4 Carbon | gemini-4-carbon |
| Gemini 4 Hydrogen | gemini-4-hydrogen |
| Gemini 4 Neon | gemini-4-neon |

## 说明

- 仅安卓（Android 7.0 及以上），不提供 iOS 版本
- 应用通过 `api.apibox.cc` 调用 Gemini 通道，Key 已内置在应用内
