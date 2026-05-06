# ImageForge Studio Clone

这是目标站点的本地静态版本，包含页面、样式、交互逻辑和案例数据。

## 本地运行

```powershell
npm start
```

然后打开：

```text
http://localhost:5200/
```

## 功能说明

- 支持商品图、风格复刻、服装组图、图片精修、生成、编辑、案例专区、历史记录。
- API Key 和接口地址保存在浏览器本地存储中。
- 生成、编辑和 AI 润色默认调用 `https://openai.newbotai.cn`，也可以在设置里改成你的 OpenAI 兼容接口地址。
- 案例数据已保存到 `data/gallery-cases.js`，案例图片仍使用原案例库的远程图片地址。
