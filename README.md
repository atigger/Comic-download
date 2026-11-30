# Comic-download · Python

Mangabz 漫画下载脚本的 Python 实现，用于学习 HTTP 请求、网页解析与文件保存流程。

使用 Python 3.8 开发。

> 这是历史学习项目，未验证当前网站接口和下载功能。仅在具有合法访问、下载权限的前提下使用，并先阅读[免责声明](DISCLAIMER.md)。代码开源不包含漫画内容授权。

## 运行方式

在项目根目录使用自行维护的 Python 3 环境执行以下 Windows PowerShell 示例：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install requests beautifulsoup4
.\.venv\Scripts\python.exe .\manhua_python\main.py
```

依赖未锁定版本；该依赖组合和其他 Python 版本的兼容性尚未验证。虚拟环境、缓存和 IDE 配置不随源码分发。

程序交互读取 HTTP 代理、起始章节、起始页码和保存目录。默认代理为 `127.0.0.1:10826`，保存目录为 `D:/漫画/`；自定义目录末尾请保留 `/`。

详情页及解析规则在源码中硬编码。请先核对规则，仅处理自有或已获授权的内容。没有统一限速机制，遇到限流或拒绝访问应停止操作。

## 开源协议

原创代码及文档采用 [MIT License](LICENSE)，第三方组件遵循各自许可证。不得将漫画、图片或网站内容视为 MIT 授权，详见[第三方组件说明](THIRD_PARTY_NOTICES.md)。
