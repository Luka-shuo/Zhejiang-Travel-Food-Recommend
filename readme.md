使用方法：
# 项目运行指南

1. **安装环境依赖**
   请根据项目需求安装所需的 Python 包（具体参考 `src2.01/backend/requirements.txt` 和 `src2.01/requirements.txt`）。

2. **配置项目**
   使用 VSCode 打开当前项目的根目录。

3. **启动增强型后端服务（AI/向量库相关）**
   打开 `src2.01/backend/app_enhanced.py`，点击右上角“在专用终端中运行python文件”。
   - *提示*：初次运行可能需要开启 VPN 以下载相关模型。正常情况下不需要重新构建向量库。

4. **启动常规后端服务**
   打开 `后端/app.py`，同样点击右上角“在专用终端中运行python文件”。

5. **启动前端页面**
   在 VSCode 中打开 `前端/cesium-demo.html`，建议使用 Live Server 插件在浏览器中预览和运行。