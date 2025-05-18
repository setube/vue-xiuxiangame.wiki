# 镜像信息
[https://github.com/setube/vue-xiuxiangame/pkgs/container/vue-xiuxiangame](https://github.com/setube/vue-xiuxiangame/pkgs/container/vue-xiuxiangame)
# 构建镜像
```
docker build -t ghcr.io/setube/vue-xiuxiangame:latest .
```

# 拉取镜像
```
docker pull ghcr.io/setube/vue-xiuxiangame:latest
```

# 运行容器

```
docker run -d -p 8080:8080 --name vue-xiuxiangame ghcr.io/setube/vue-xiuxiangame:latest
```

# Docker Compose 示例配置：
```yaml
version: '3.9'
services:
    vue-xiuxiangame:
        image: ghcr.io/setube/vue-xiuxiangame:latest
        ports:
            - '8080:8080'
        container_name: xiuxian
        tty: true
        stdin_open: true
```

**提示：使用 NGINX 作为反向代理时，请注意请求地址为 `localhost` 或 `127.0.0.1`**