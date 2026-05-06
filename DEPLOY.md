# 部署说明

这个项目是静态前端站点，核心文件是 `index.html`、`style.css`、`app.js` 和 `data/gallery-cases.js`。

## 会不会影响服务器上的其他程序

正常不会影响，前提是不要占用其他程序正在使用的端口、域名路径或 Nginx 配置。

主要注意三点：

- 端口不要冲突。比如其他程序已经用了 `80`、`443`、`5200`，就换一个端口。
- Nginx/宝塔/1Panel 配置不要覆盖其他站点的 server block。
- 如果放在子路径，例如 `https://你的域名/imageforge/`，需要确保静态资源也从这个路径下访问。

## 推荐部署方式一：Nginx 静态目录

把整个项目上传到服务器，例如：

```text
/var/www/imageforge
```

Nginx 配置示例：

```nginx
server {
    listen 80;
    server_name imageforge.example.com;

    root /var/www/imageforge;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

这种方式最稳，不需要长期运行 Node 进程。

## 推荐部署方式二：Node 静态服务

进入项目目录：

```bash
npm start
```

默认监听：

```text
http://127.0.0.1:5200/
```

如果要换端口：

```bash
PORT=5300 npm start
```

然后用 Nginx 反向代理到这个端口。

## API 相关

页面里的 API Key 和 API Base 都保存在用户浏览器本地，不会保存到服务器。

如果部署后测试连接出现：

```text
HTTP 401
```

通常是 API Key 无效，或者 API Key 和 API Base 不匹配。需要在页面右上角设置里填入你的接口地址。

