# xiaoaiplay

基于小爱音箱的音乐播放服务：通过小爱音箱播放本地或在线音乐，使用 yt-dlp 下载歌曲，并提供统一的网页播放器和设置面板。

项目地址：https://github.com/qwasddd/xiaoaiplay

## 功能

- 小爱音箱语音控制播放本地音乐与在线搜索歌曲
- 统一网页播放器，支持歌单管理、在线音乐搜索、歌曲下载工具、歌单合并工具
- 支持 B 站、YouTube 等来源的音频下载（依赖 yt-dlp）
- 网页端配置小米账号、设备、音乐目录、播放控制与定时任务等参数
- 支持 Docker 多架构部署（amd64 / arm64 / armv7）

## Docker 部署

直接使用本项目的 GitHub Container Registry 镜像：

```bash
docker run -d \
  --name xiaomusic \
  --restart always \
  -p 8090:8090 \
  -e TZ=Asia/Shanghai \
  -v /xiaomusic_music:/app/music \
  -v /xiaomusic_conf:/app/conf \
  ghcr.io/qwasddd/xiaoaiplay:latest
```

也可以先拉取指定版本：

```bash
docker pull ghcr.io/qwasddd/xiaoaiplay:latest
```

`conf` 目录存放配置文件，`music` 目录存放音乐文件。启动后访问 `http://NAS_IP:8090`，在网页设置页填写小米账号密码并保存，即可获取设备列表。

### Docker Compose

```yaml
services:
  xiaomusic:
    image: ghcr.io/qwasddd/xiaoaiplay:latest
    container_name: xiaomusic
    restart: always
    ports:
      - "8090:8090"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - /xiaomusic_music:/app/music
      - /xiaomusic_conf:/app/conf
```

## 本地运行

需要 Python 3.10+：

```bash
pip install -e .
xiaomusic -p 8090
```

也可以直接运行：

```bash
python xiaomusic.py
```

## 配置说明

- 首次使用时在设置页面填写小米账号和密码，保存后可选择小爱设备
- 音乐目录、下载目录、临时目录、代理、FFmpeg 路径等均可在网页端配置
- 在线下载功能依赖 yt-dlp 与 FFmpeg，请确保运行环境可用
