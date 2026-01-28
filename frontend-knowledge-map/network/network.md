# 网络知识

## 1. HTTP/HTTPS协议

### 1.1 HTTP协议基础
HTTP（HyperText Transfer Protocol，超文本传输协议）是一种用于传输超媒体文档的应用层协议。它是基于TCP/IP协议的无状态协议，即服务器不会保留客户端的状态信息。

#### 1.1.1 HTTP请求结构
HTTP请求由以下部分组成：

- **请求行**：包含请求方法、URL和HTTP版本
  ```
  GET /index.html HTTP/1.1
  ```

- **请求头**：包含客户端信息、请求内容类型等
  ```
  Host: www.example.com
  User-Agent: Mozilla/5.0
  Content-Type: application/json
  ```

- **空行**：分隔请求头和请求体

- **请求体**：包含请求的具体数据（仅POST、PUT等方法有）
  ```json
  { "username": "admin", "password": "123456" }
  ```

#### 1.1.2 HTTP响应结构
HTTP响应由以下部分组成：

- **状态行**：包含HTTP版本、状态码和状态消息
  ```
  HTTP/1.1 200 OK
  ```

- **响应头**：包含服务器信息、响应内容类型等
  ```
  Server: Apache
  Content-Type: text/html
  Content-Length: 1024
  ```

- **空行**：分隔响应头和响应体

- **响应体**：包含响应的具体数据
  ```html
  <html><body>Hello World</body></html>
  ```

#### 1.1.3 HTTP方法
常见的HTTP方法包括：

| 方法 | 描述 | 是否安全 | 是否幂等 |
|------|------|----------|----------|
| GET | 获取资源 | 是 | 是 |
| POST | 提交数据 | 否 | 否 |
| PUT | 更新资源 | 否 | 是 |
| DELETE | 删除资源 | 否 | 是 |
| PATCH | 部分更新资源 | 否 | 否 |
| HEAD | 获取资源头信息 | 是 | 是 |
| OPTIONS | 获取服务器支持的方法 | 是 | 是 |
| CONNECT | 建立隧道连接 | 否 | 否 |
| TRACE | 追踪请求路径 | 是 | 是 |

- **安全**：不会修改服务器上的资源
- **幂等**：多次请求产生的效果与一次请求相同

#### 1.1.4 HTTP状态码
HTTP状态码分为5类：

- **1xx（信息性状态码）**：请求已接收，继续处理
  - 100 Continue：服务器已接收请求头，客户端可以继续发送请求体
  - 101 Switching Protocols：服务器同意切换协议

- **2xx（成功状态码）**：请求已成功处理
  - 200 OK：请求成功
  - 201 Created：资源创建成功
  - 204 No Content：请求成功，但无响应体
  - 206 Partial Content：部分内容请求成功

- **3xx（重定向状态码）**：需要进一步操作才能完成请求
  - 301 Moved Permanently：永久重定向
  - 302 Found：临时重定向
  - 304 Not Modified：资源未修改，使用缓存
  - 307 Temporary Redirect：临时重定向，保持原请求方法

- **4xx（客户端错误状态码）**：客户端请求有错误
  - 400 Bad Request：请求格式错误
  - 401 Unauthorized：未授权
  - 403 Forbidden：禁止访问
  - 404 Not Found：资源未找到
  - 405 Method Not Allowed：请求方法不允许
  - 413 Payload Too Large：请求体过大
  - 429 Too Many Requests：请求过于频繁

- **5xx（服务器错误状态码）**：服务器处理请求出错
  - 500 Internal Server Error：服务器内部错误
  - 501 Not Implemented：服务器不支持该请求方法
  - 502 Bad Gateway：网关错误
  - 503 Service Unavailable：服务不可用
  - 504 Gateway Timeout：网关超时

### 1.2 HTTPS协议
HTTPS（HyperText Transfer Protocol Secure）是HTTP的安全版本，它通过TLS/SSL协议对HTTP通信进行加密，确保数据传输的安全性。

#### 1.2.1 HTTPS的工作原理
1. **客户端发起HTTPS请求**：客户端向服务器发送HTTPS请求，包含支持的加密算法列表
2. **服务器返回证书**：服务器选择合适的加密算法，并返回数字证书
3. **客户端验证证书**：客户端验证证书的有效性
4. **客户端生成会话密钥**：客户端生成随机会话密钥，用服务器公钥加密后发送给服务器
5. **服务器解密会话密钥**：服务器用私钥解密会话密钥
6. **加密通信**：双方使用会话密钥进行加密通信

#### 1.2.2 HTTPS的优势
- **数据加密**：防止数据在传输过程中被窃取
- **身份认证**：确保通信双方的身份真实性
- **数据完整性**：防止数据在传输过程中被篡改
- **SEO优势**：搜索引擎优先收录HTTPS网站
- **AI时代的重要性**：
  - 随着AI技术发展，数据安全和隐私保护越来越重要，HTTPS成为基本要求
  - AI系统依赖大量数据传输，加密通信确保数据安全
  - SSL证书成为网站可信度的重要标识，影响AI系统对网站的评价
  - 未来AI可能会将HTTPS作为网站质量评分的重要指标
  - 边缘AI和云AI之间的通信需要可靠的加密保障

## 2. HTTP版本差异

### 2.1 HTTP 1.1 vs HTTP 2

| 特性 | HTTP 1.1 | HTTP 2 |
|------|----------|--------|
| 连接方式 | 单连接，串行请求 | 单连接，多路复用 |
| 头部压缩 | 无 | HPACK压缩 |
| 二进制协议 | 否，文本协议 | 是 |
| 服务器推送 | 无 | 支持 |
| 流优先级 | 无 | 支持 |
| 队头阻塞 | 有 | 无 |

### 2.2 HTTP 2 vs HTTP 3

| 特性 | HTTP 2 | HTTP 3 |
|------|--------|--------|
| 传输层协议 | TCP | QUIC（基于UDP） |
| 连接建立时间 | 慢（需要TCP三次握手） | 快（0-RTT或1-RTT） |
| 队头阻塞 | 无（应用层），但TCP层仍有 | 无（完全消除） |
| 连接迁移 | 无 | 支持（基于连接ID） |
| 安全性 | 可选（但通常使用HTTPS） | 强制使用TLS 1.3 |
| 部署难度 | 高（需要服务器和客户端支持） | 较低（基于UDP，绕过中间设备） |

## 3. 浏览器缓存机制

### 3.1 缓存的分类
- **强缓存**：直接从浏览器缓存中获取资源，不发送请求到服务器
- **协商缓存**：发送请求到服务器，由服务器决定是否使用缓存

### 3.2 强缓存
强缓存通过HTTP响应头中的`Expires`或`Cache-Control`字段控制。

#### 3.2.1 Expires
- 基于服务器时间的绝对时间戳
- 格式：`Expires: Wed, 21 Oct 2025 07:28:00 GMT`
- 问题：客户端和服务器时间可能不一致

#### 3.2.2 Cache-Control
- 基于相对时间的缓存控制
- 常用值：
  - `max-age=<seconds>`：缓存有效期（秒）
  - `no-cache`：不使用强缓存，需要协商缓存
  - `no-store`：不使用任何缓存
  - `public`：允许任何缓存（包括CDN）缓存该资源
  - `private`：只允许浏览器缓存该资源
  - `immutable`：资源永不变，客户端可以永远使用缓存

### 3.3 协商缓存
协商缓存通过HTTP响应头中的`Last-Modified`/`If-Modified-Since`或`ETag`/`If-None-Match`字段控制。

#### 3.3.1 Last-Modified / If-Modified-Since
- `Last-Modified`：资源最后修改时间
- `If-Modified-Since`：客户端发送的请求头，包含上次请求时服务器返回的`Last-Modified`值
- 工作原理：
  1. 服务器返回资源时，包含`Last-Modified`头
  2. 客户端再次请求时，发送`If-Modified-Since`头
  3. 服务器比较时间，如果资源未修改，返回304 Not Modified

#### 3.3.2 ETag / If-None-Match
- `ETag`：资源的唯一标识符，基于资源内容生成
- `If-None-Match`：客户端发送的请求头，包含上次请求时服务器返回的`ETag`值
- 工作原理：
  1. 服务器返回资源时，包含`ETag`头
  2. 客户端再次请求时，发送`If-None-Match`头
  3. 服务器比较ETag，如果资源未修改，返回304 Not Modified

### 3.4 缓存的优先级
1. 检查`Cache-Control: no-store`，如果有，不使用任何缓存
2. 检查强缓存（`Cache-Control: max-age`或`Expires`），如果未过期，使用强缓存
3. 检查协商缓存（`If-None-Match`或`If-Modified-Since`），如果资源未修改，使用协商缓存
4. 从服务器获取新资源

## 4. CORS跨域解决方案

### 4.1 什么是跨域？
跨域是指浏览器的同源策略限制，当一个域名的网页请求另一个域名的资源时，就会发生跨域。

同源策略是浏览器的安全机制，它要求两个URL的协议、域名和端口都相同。

### 4.2 常见的跨域场景
| 场景 | 示例 | 是否跨域 |
|------|------|----------|
| 同一域名，不同端口 | http://example.com:8080 → http://example.com:3000 | 是 |
| 同一域名，不同协议 | http://example.com → https://example.com | 是 |
| 不同域名 | http://example.com → http://api.example.com | 是 |
| 不同域名 | http://example.com → http://example.org | 是 |

### 4.3 CORS（Cross-Origin Resource Sharing）
CORS是W3C标准，用于解决跨域资源共享问题。它需要浏览器和服务器的共同支持。

#### 4.3.1 简单请求
简单请求必须满足以下条件：
- 请求方法为GET、POST或HEAD
- 请求头只包含简单头（Accept、Accept-Language、Content-Language、Content-Type等）
- Content-Type只能是text/plain、multipart/form-data或application/x-www-form-urlencoded

简单请求的处理流程：
1. 客户端发送请求，包含Origin头
2. 服务器检查Origin，如果允许，返回响应，包含Access-Control-Allow-Origin头
3. 浏览器检查Access-Control-Allow-Origin，如果允许，处理响应

#### 4.3.2 预检请求（Preflight）
非简单请求需要先发送预检请求，询问服务器是否允许跨域。

预检请求的处理流程：
1. 客户端发送OPTIONS请求，包含Origin、Access-Control-Request-Method、Access-Control-Request-Headers等头
2. 服务器返回响应，包含Access-Control-Allow-Origin、Access-Control-Allow-Methods、Access-Control-Allow-Headers等头
3. 如果服务器允许，客户端发送实际请求
4. 服务器处理实际请求，返回响应

#### 4.3.3 CORS响应头
- **Access-Control-Allow-Origin**：允许的源
- **Access-Control-Allow-Methods**：允许的方法
- **Access-Control-Allow-Headers**：允许的请求头
- **Access-Control-Allow-Credentials**：是否允许携带凭证（cookies）
- **Access-Control-Max-Age**：预检请求的缓存时间
- **Access-Control-Expose-Headers**：允许客户端访问的响应头

### 4.4 其他跨域解决方案

#### 4.4.1 JSONP
- 利用script标签不受同源策略限制的特性
- 只支持GET请求
- 存在安全风险（可能注入恶意代码）

示例：
```javascript
function handleResponse(data) {
  console.log(data);
}

const script = document.createElement('script');
script.src = 'http://api.example.com/data?callback=handleResponse';
document.body.appendChild(script);
```

#### 4.4.2 代理服务器
- 在同源服务器上设置代理，转发请求到目标服务器
- 适合开发环境和生产环境

示例：
```javascript
// webpack-dev-server配置
module.exports = {
  devServer: {
    proxy: {
      '/api': {
        target: 'http://api.example.com',
        changeOrigin: true
      }
    }
  }
};
```

#### 4.4.3 WebSocket
- WebSocket协议不受同源策略限制
- 适合实时通信场景

示例：
```javascript
const socket = new WebSocket('ws://api.example.com');

socket.onopen = () => {
  socket.send('Hello Server!');
};

socket.onmessage = (event) => {
  console.log('Message from server:', event.data);
};
```

## 5. TCP/IP协议基础

### 5.1 TCP/IP协议栈
TCP/IP协议栈分为4层：

1. **应用层**：HTTP、HTTPS、FTP、SMTP、DNS等
2. **传输层**：TCP、UDP等
3. **网络层**：IP、ICMP、ARP等
4. **链路层**：以太网、Wi-Fi等

### 5.2 TCP协议
TCP（Transmission Control Protocol）是一种面向连接的、可靠的传输层协议。

#### 5.2.1 TCP的特点
- **面向连接**：通信前需要建立连接
- **可靠传输**：通过序列号、确认应答、重传机制等保证数据可靠性
- **字节流**：数据以字节流的形式传输
- **全双工**：通信双方可以同时发送和接收数据
- **拥塞控制**：通过慢启动、拥塞避免、快重传、快恢复等机制进行拥塞控制

#### 5.2.2 TCP三次握手
TCP三次握手用于建立连接：

1. **客户端发送SYN包**：客户端向服务器发送SYN包（同步序列编号），表示请求建立连接
2. **服务器返回SYN+ACK包**：服务器接收SYN包，返回SYN+ACK包，表示同意建立连接
3. **客户端发送ACK包**：客户端接收SYN+ACK包，返回ACK包，表示连接建立成功

#### 5.2.3 TCP四次挥手
TCP四次挥手用于关闭连接：

1. **客户端发送FIN包**：客户端向服务器发送FIN包（结束标志），表示请求关闭连接
2. **服务器返回ACK包**：服务器接收FIN包，返回ACK包，表示同意关闭连接
3. **服务器发送FIN包**：服务器完成数据发送后，发送FIN包，表示准备关闭连接
4. **客户端返回ACK包**：客户端接收FIN包，返回ACK包，表示连接关闭成功

### 5.3 UDP协议
UDP（User Datagram Protocol）是一种无连接的、不可靠的传输层协议。

#### 5.3.1 UDP的特点
- **无连接**：通信前不需要建立连接
- **不可靠传输**：不保证数据的可靠性，可能丢失、重复或乱序
- **面向报文**：数据以报文的形式传输
- **开销小**：头部只有8个字节，开销比TCP小
- **实时性好**：适合实时通信场景

#### 5.3.2 TCP vs UDP

| 特性 | TCP | UDP |
|------|-----|-----|
| 连接方式 | 面向连接 | 无连接 |
| 可靠性 | 可靠 | 不可靠 |
| 传输方式 | 字节流 | 面向报文 |
| 头部开销 | 20-60字节 | 8字节 |
| 拥塞控制 | 支持 | 不支持 |
| 流量控制 | 支持 | 不支持 |
| 适用场景 | 可靠传输，如HTTP、FTP | 实时传输，如视频、音频、DNS |

## 6. WebSocket

### 6.1 WebSocket的基本概念
WebSocket是一种全双工通信协议，允许浏览器和服务器之间建立持久连接，实现实时通信。

### 6.2 WebSocket的特点
- **全双工**：通信双方可以同时发送和接收数据
- **持久连接**：连接建立后保持打开状态
- **低延迟**：实时通信，延迟低
- **跨域支持**：支持跨域通信
- **二进制支持**：支持二进制数据传输

### 6.3 WebSocket的工作原理
1. **客户端发起握手**：客户端向服务器发送HTTP请求，包含Upgrade: websocket头
2. **服务器返回握手响应**：服务器返回101 Switching Protocols响应，表示同意切换到WebSocket协议
3. **建立WebSocket连接**：双方使用WebSocket协议进行通信
4. **数据传输**：双方可以随时发送数据
5. **关闭连接**：双方可以随时关闭连接

### 6.4 WebSocket的使用示例
```javascript
// 客户端
const socket = new WebSocket('ws://api.example.com');

socket.onopen = () => {
  console.log('WebSocket连接已建立');
  socket.send('Hello Server!');
};

socket.onmessage = (event) => {
  console.log('收到消息:', event.data);
};

socket.onerror = (error) => {
  console.error('WebSocket错误:', error);
};

socket.onclose = (event) => {
  console.log('WebSocket连接已关闭:', event.code, event.reason);
};
```

## 7. 面试题

### 1. HTTP和HTTPS的区别是什么？
**答案**：
HTTP和HTTPS的主要区别包括：

| 特性 | HTTP | HTTPS |
|------|------|-------|
| 安全性 | 无加密，明文传输 | 使用TLS/SSL加密传输 |
| 端口 | 默认80 | 默认443 |
| 协议头 | HTTP/1.1, HTTP/2 | HTTPS/1.1, HTTPS/2 |
| 证书 | 不需要 | 需要数字证书 |
| 性能 | 较快（无加密开销） | 较慢（有加密开销） |
| 搜索引擎排名 | 较低 | 较高（Google优先收录） |
| 同源策略 | 有 | 有 |

### 2. HTTP 1.1、HTTP 2和HTTP 3的主要区别是什么？
**答案**：
HTTP 1.1、HTTP 2和HTTP 3的主要区别包括：

| 特性 | HTTP 1.1 | HTTP 2 | HTTP 3 |
|------|----------|--------|--------|
| 连接方式 | 单连接，串行请求 | 单连接，多路复用 | 单连接，多路复用 |
| 头部压缩 | 无 | HPACK压缩 | QPACK压缩 |
| 二进制协议 | 否，文本协议 | 是 | 是 |
| 服务器推送 | 无 | 支持 | 支持 |
| 流优先级 | 无 | 支持 | 支持 |
| 传输层协议 | TCP | TCP | QUIC（基于UDP） |
| 队头阻塞 | 有 | 无（应用层），但TCP层仍有 | 无（完全消除） |
| 连接建立时间 | 慢（需要TCP三次握手） | 慢（需要TCP三次握手） | 快（0-RTT或1-RTT） |

### 3. 浏览器缓存机制是什么？如何配置缓存？
**答案**：
浏览器缓存机制分为强缓存和协商缓存：

- **强缓存**：直接从浏览器缓存中获取资源，不发送请求到服务器
  - 配置：使用`Expires`或`Cache-Control`响应头
  - 示例：`Cache-Control: max-age=31536000`（缓存1年）

- **协商缓存**：发送请求到服务器，由服务器决定是否使用缓存
  - 配置：使用`Last-Modified`/`If-Modified-Since`或`ETag`/`If-None-Match`响应头
  - 示例：`ETag: "abc123"`

缓存的优先级：强缓存 > 协商缓存 > 从服务器获取新资源。

### 4. 什么是CORS？如何解决跨域问题？
**答案**：
CORS（Cross-Origin Resource Sharing）是W3C标准，用于解决跨域资源共享问题。

解决跨域问题的方法：

1. **CORS**：在服务器端设置`Access-Control-Allow-Origin`等响应头
2. **JSONP**：利用script标签不受同源策略限制的特性，只支持GET请求
3. **代理服务器**：在同源服务器上设置代理，转发请求到目标服务器
4. **WebSocket**：WebSocket协议不受同源策略限制
5. **document.domain**：适用于同一主域下的不同子域
6. **postMessage**：用于页面间通信，不受同源策略限制

### 5. TCP三次握手和四次挥手的过程是什么？
**答案**：

**TCP三次握手**：
1. **客户端发送SYN包**：客户端向服务器发送SYN包（seq=x），表示请求建立连接
2. **服务器返回SYN+ACK包**：服务器接收SYN包，返回SYN+ACK包（seq=y, ack=x+1），表示同意建立连接
3. **客户端发送ACK包**：客户端接收SYN+ACK包，返回ACK包（ack=y+1），表示连接建立成功

**TCP四次挥手**：
1. **客户端发送FIN包**：客户端向服务器发送FIN包（seq=a），表示请求关闭连接
2. **服务器返回ACK包**：服务器接收FIN包，返回ACK包（ack=a+1），表示同意关闭连接
3. **服务器发送FIN包**：服务器完成数据发送后，发送FIN包（seq=b），表示准备关闭连接
4. **客户端返回ACK包**：客户端接收FIN包，返回ACK包（ack=b+1），表示连接关闭成功

### 6. TCP和UDP的区别是什么？
**答案**：
TCP和UDP的主要区别包括：

| 特性 | TCP | UDP |
|------|-----|-----|
| 连接方式 | 面向连接 | 无连接 |
| 可靠性 | 可靠 | 不可靠 |
| 传输方式 | 字节流 | 面向报文 |
| 头部开销 | 20-60字节 | 8字节 |
| 拥塞控制 | 支持 | 不支持 |
| 流量控制 | 支持 | 不支持 |
| 适用场景 | 可靠传输，如HTTP、FTP、邮件 | 实时传输，如视频、音频、DNS、游戏 |
| 速度 | 较慢 | 较快 |
| 连接建立 | 需要三次握手 | 不需要 |

### 7. 什么是WebSocket？它与HTTP有什么区别？
**答案**：
WebSocket是一种全双工通信协议，允许浏览器和服务器之间建立持久连接，实现实时通信。

WebSocket与HTTP的区别：

| 特性 | WebSocket | HTTP |
|------|-----------|------|
| 连接方式 | 持久连接 | 短连接（HTTP 1.1支持长连接） |
| 通信方式 | 全双工 | 半双工 |
| 协议头 | ws://或wss:// | http://或https:// |
| 数据格式 | 支持文本和二进制 | 主要是文本（如HTML、JSON） |
| 实时性 | 高（实时通信） | 低（请求-响应模式） |
| 头部开销 | 小（建立连接后） | 大（每次请求都需要完整头部） |
| 服务器推送 | 支持 | 不支持（HTTP 2支持服务器推送，但仍是请求-响应模式） |
| 跨域支持 | 支持 | 需要CORS |

### 8. 什么是HTTP状态码？常见的状态码有哪些？
**答案**：
HTTP状态码是服务器对客户端请求的响应状态标识，分为5类：

- **1xx（信息性状态码）**：100 Continue, 101 Switching Protocols
- **2xx（成功状态码）**：200 OK, 201 Created, 204 No Content, 206 Partial Content
- **3xx（重定向状态码）**：301 Moved Permanently, 302 Found, 304 Not Modified, 307 Temporary Redirect
- **4xx（客户端错误状态码）**：400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 429 Too Many Requests
- **5xx（服务器错误状态码）**：500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout

### 9. 什么是同源策略？它的作用是什么？
**答案**：
同源策略是浏览器的安全机制，它要求两个URL的协议、域名和端口都相同，否则就会被视为跨域。

同源策略的作用：
- 保护用户数据的安全
- 防止恶意网站窃取数据
- 防止CSRF（跨站请求伪造）攻击
- 防止XSS（跨站脚本）攻击

同源策略限制的行为：
- XMLHttpRequest和Fetch请求
- Cookie、LocalStorage和SessionStorage的访问
- DOM操作（如iframe的访问）
- WebSocket连接

### 10. 什么是CSRF攻击？如何防范？
**答案**：
CSRF（Cross-Site Request Forgery，跨站请求伪造）是一种攻击方式，攻击者诱导用户点击恶意链接或访问恶意网站，在用户不知情的情况下，以用户的身份发送请求到目标网站。

防范CSRF攻击的方法：
- **使用CSRF Token**：服务器生成CSRF Token，客户端请求时携带，服务器验证Token的有效性
- **验证Referer头**：检查请求的Referer头，确保请求来自合法来源
- **使用SameSite Cookie**：设置Cookie的SameSite属性为Strict或Lax，防止跨站发送Cookie
- **使用验证码**：在关键操作（如转账、修改密码）中使用验证码
- **使用双重认证**：在关键操作中使用双重认证

### 11. 什么是XSS攻击？如何防范？
**答案**：
XSS（Cross-Site Scripting，跨站脚本）是一种攻击方式，攻击者在网站中注入恶意脚本，当用户访问网站时，脚本会在用户的浏览器中执行，窃取用户的cookie、session等敏感信息。

防范XSS攻击的方法：
- **输入过滤**：对用户输入进行过滤，移除或转义特殊字符
- **输出编码**：对输出到页面的数据进行编码，防止脚本执行
- **使用Content-Security-Policy（CSP）**：限制资源的加载来源
- **使用HttpOnly Cookie**：设置Cookie的HttpOnly属性，防止JavaScript访问
- **使用iframe的sandbox属性**：限制iframe的权限
- **使用React、Vue等框架**：这些框架会自动进行XSS防护

### 12. 什么是DNS？DNS的工作原理是什么？
**答案**：
DNS（Domain Name System，域名系统）是将域名转换为IP地址的系统。

DNS的工作原理：
1. **客户端发送DNS查询**：客户端向本地DNS服务器发送DNS查询请求
2. **本地DNS服务器缓存检查**：本地DNS服务器检查缓存，如果有，直接返回结果
3. **递归查询**：如果本地DNS服务器没有缓存，向根DNS服务器发送查询请求
4. **根DNS服务器响应**：根DNS服务器返回顶级域名服务器的IP地址
5. **顶级域名服务器响应**：顶级域名服务器返回权威DNS服务器的IP地址
6. **权威DNS服务器响应**：权威DNS服务器返回域名对应的IP地址
7. **本地DNS服务器缓存结果**：本地DNS服务器缓存结果，并返回给客户端
8. **客户端缓存结果**：客户端缓存结果，并使用IP地址访问服务器

## 总结
网络知识是前端开发中的重要组成部分，掌握HTTP/HTTPS协议、HTTP版本差异、浏览器缓存机制、CORS跨域解决方案、TCP/IP协议基础和WebSocket等知识，对于面试和实际开发都非常重要。同时，了解常见的网络安全问题和防范措施，也能帮助开发者构建更安全的Web应用。