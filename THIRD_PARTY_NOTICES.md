# 第三方组件说明

根目录的 [MIT License](LICENSE) 仅适用于项目作者有权授权的原创代码及文档，不替代第三方组件的许可证，也不授予漫画、图片或网站内容的使用权。

## Python 实现

`manhua_python/main.py` 直接使用 `requests` 和 `beautifulsoup4`。

当前源码快照不随附 Python 虚拟环境或第三方库文件。请创建独立环境，并按实际安装版本核对依赖及传递依赖的许可证。

## Java 实现

`manhua_java/pom.xml` 声明了以下依赖：

- `com.squareup.okhttp3:okhttp`
- `org.slf4j:slf4j-nop`
- `org.jsoup:jsoup`
- `com.alibaba:fastjson`
- `org.projectlombok:lombok`
- `net.sourceforge.htmlunit:htmlunit`

是否被入口代码直接调用，不影响再分发时对实际随附组件的许可义务。请按实际解析的版本和分发内容核对许可证、版权声明及其他通知要求。

## 再分发提示

保留组件要求保留的版权、许可及通知文件。请勿将仓库全部文件、历史虚拟环境或构建产物一概标注为 MIT 授权。

本文仅列出从当前源码和构建配置中可见的直接依赖，不是完整物料清单、许可证兼容性结论或安全审计报告。打包或再分发前，请按最终交付物补充核查。
