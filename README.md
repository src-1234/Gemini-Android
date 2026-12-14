# Gemini 安卓版

复刻 Gemini 网页版界面的安卓客户端，对话能力直连 **DeepSeek**，**仅支持安卓安装**。

## 下载安装

前往 [Releases](https://github.com/src-1234/Gemini-Android/releases) 下载 `Gemini.apk`，安装时允许「安装未知来源应用」。

## 功能

- 首页与 Gemini 网页版一致：Hello / What should we do today? / 四张快捷卡片 / 底部输入框
- 界面上没有任何模型设置入口，点击即用，固定走 DeepSeek
- 内置 API Key，安装即用，无需任何配置
- 流式输出、多轮上下文、Markdown 渲染（代码块、列表、加粗）

## 说明

- 仅安卓（Android 7.0 及以上），不提供 iOS 版本
- 对话接口：`api.deepseek.com`，模型 `deepseek-flash`
- 若提示「账户余额不足」，属于 API 账户侧充值问题，应用本身无需改动
