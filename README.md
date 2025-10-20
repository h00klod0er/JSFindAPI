# JSFindAPI - Burp Suite 插件
  JSFindAPI是一款自动从html页面中获取js链接，并自动访问js提取js中的api路径，然后自动进行api未授权测试的插件，同时也可被动监听，当访问js时自动提取api进行访问，提取api接口主要根据AJAX，XMLHttpRequest，axios，Vue.js等各种api请求的写法去正则提取，准确性和数量都有提升，同时添加过滤一些无效api请求（过滤返回为前端页面的请求），添加前置路由（如/jeecg-boot，/api），一键发送api列表到intruter的功能，一键复制所有提取的api接口，方便继续测试。

主要是由于用熊猫头插件的时候老是自己手动复制粘贴，还不如一步到位，貌似熊猫头有时候提取的也不全，并且有时候需要看多个站点，希望能有一个一键梭哈的工具，所以就写了这个插件，（由cursor驱动（狗头）。

## 界面展示

### api测试界面

<img width="2508" height="877" alt="image" src="https://github.com/user-attachments/assets/34b91115-fcfc-4a1f-83b5-90c13f3b43cd" />


### 配置界面

<img width="1873" height="1180" alt="image" src="https://github.com/user-attachments/assets/66e182b5-610e-4fe2-a39a-408ad18d7775" />


## 使用

  第一次加载时会在burp启动页面生成配置文件，文件生成在burp启动目录下的jsapi.json，可以自己修改配置文件路径，加载插件后，点击启用插件，当访问站点时就会自动爬取js并且匹配api路径（不需要访问js，只需要访问到html页面，即可从html页面中爬取js并构造api界面）。

### 前置路由功能

  可在配置中添加前置路由路径（每行一个），提取api测试访问时，自动在提取的api前加上该路径，例如，提取到/test，前置路由路径加了/jeecg，则api测试会访问/test和/jeecg/test

<img width="1340" height="1140" alt="image" src="https://github.com/user-attachments/assets/426ed2bd-04f5-49c9-9aff-02dd618c5f36" />

### 一键发送到intruter功能

  站点列表选择站点，右键可一键发送到burp intruter页面，并且自动复制api路径到剪贴板，发送到intruter时，在payload页面点击粘贴即可食用。
  
<img width="810" height="662" alt="image" src="https://github.com/user-attachments/assets/7247b9b0-571a-47db-aaff-973706d78759" />


### api列表使用

  api列表页面右键可以复制js路径，api路径和完整url
  
<img width="1664" height="536" alt="image" src="https://github.com/user-attachments/assets/6e053321-082d-460f-89dc-d628b2f14406" />

### 搜索功能

  搜索功能可对api路径，响应码等进行搜索过滤。方便找到你要的api和响应码

<img width="2097" height="692" alt="image" src="https://github.com/user-attachments/assets/a90f5142-323f-413f-b43e-62de8dec1f41" />

<img width="2090" height="650" alt="image" src="https://github.com/user-attachments/assets/e5dbf862-4585-4b49-892f-0d240325242f" />

### 一键过滤无效api

  勾选此处可以一键过滤响应为前端页面的api接口，更方便查看有数据的api
  勾选前：
  <img width="2385" height="673" alt="image" src="https://github.com/user-attachments/assets/b6195980-d4be-411d-8000-a786bd2536fc" />
  勾选后：
  <img width="2429" height="584" alt="image" src="https://github.com/user-attachments/assets/097c0086-ee72-4814-ab87-8ced0275b438" />

## 🔍 工作原理

1. **监听流量**：插件监听 Burp 的 HTTP 流量
2. **识别 HTML**：检测到 HTML 响应时，提取其中的 `<script src="xxx.js">` 标签
3. **获取 JS 文件**：自动请求提取到的 JS 文件
4. **正则匹配**：使用多个正则表达式从 JS 代码中提取 API 路径，如果有设定前置路由路径，每个提取的api还会多请求一次你添加的路由路径+api路径
5. **过滤静态资源**：自动排除 .js、.css、.png 等静态资源路径
6. **自动测试**：使用原始请求的 Headers 重放请求到发现的 API
7. **记录日志**：详细记录整个过程（可通过 UI 开关）
8. **结果展示**：在 UI 界面中展示测试结果

## 📋 API 提取规则

插件使用以下正则表达式提取 API：

```java
        // === 常见HTTP客户端库 ===
        // 1. fetch API  fetch\\s*\\(['\"`]([^'\"]+)['\"`]"
        // 2. axios - 各种方法 axios\\.(?:get|post|put|delete|patch|head|options|request)\\s*\\(['\"`]([^'\"]+)['\"`]
        // 3. jQuery AJAX "\\$\\.(?:ajax|get|post|getJSON)\\s*\\(['\"`]([^'\"]+)['\"`]
        // ......除了以上列出还有其他请求方法的正则表达式
```

### 自动排除的路径

- **静态资源**：`.js`, `.css`, `.jpg`, `.png`, `.gif`, `.svg`, `.ico`, `.woff`, `.ttf`, `.mp4`, `.mp3`, `.pdf`, `.zip`
- **静态目录**：`/static/`, `/assets/`, `/public/`, `/dist/`, `/build/`, `/img/`, `/images/`, `/css/`, `/fonts/`


## 💡 适用场景

- **API 未授权测试**：发现可能存在未授权访问的 API 端点
- **API 资产收集**：快速收集目标网站的所有 API
- **安全测试**：作为渗透测试的信息收集阶段工具
- **开发调试**：帮助开发者了解前端调用了哪些 API
- **多版本 API 测试**：使用前置路由功能测试 `/v1/api`、`/v2/api` 等不同版本
- **多网关测试**：测试不同网关路由（如 `/api`、`/gateway`、`/admin`）

## ⚠️ 免责声明

本工具仅用于授权的企业安全建设：
- 使用本工具时需确保符合当地法律法规
- 使用本工具造成的任何非法后果由使用者承担
- 使用本工具即视为同意本免责声明

本工具仅能在取得足够合法授权的企业安全建设中使用，在使用本工具过程中，您应确保自己所有行为符合当地的法律法规。
如您在使用本工具的过程中存在任何非法行为，您将自行承担所有后果，本工具所有开发者和所有贡献者不承担任何法律及连带责任。

除非您已充分阅读、完全理解并接受本协议所有条款，否则，请您不要安装并使用本工具。
您的使用行为或者您以其他任何明示或者默示方式表示接受本协议的，即视为您已阅读并同意本协议的约束。

---
⭐️ 如果这个项目对你有帮助，欢迎 Star！
