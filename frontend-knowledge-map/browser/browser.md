# 浏览器知识

## 1. 浏览器渲染机制

### 1.1 渲染流程
浏览器的渲染流程主要包括以下几个步骤：

1. **解析HTML**：将HTML文档解析成DOM树
2. **解析CSS**：将CSS文档解析成CSSOM树
3. **构建渲染树**：将DOM树和CSSOM树合并成渲染树（Render Tree）
4. **布局（Layout）**：计算渲染树中每个节点的位置和大小
5. **绘制（Painting）**：将渲染树绘制到屏幕上
6. **合成（Compositing）**：将绘制的图层合并并显示

### 1.2 关键渲染路径
关键渲染路径是指从HTML、CSS、JavaScript到像素显示在屏幕上的完整过程。优化关键渲染路径可以提高页面加载速度和渲染性能。

关键渲染路径的优化策略：
- **减少关键资源数量**：减少HTML、CSS、JavaScript等关键资源的数量
- **减少关键资源大小**：压缩HTML、CSS、JavaScript等关键资源
- **优化关键资源的加载顺序**：CSS放在头部，JavaScript放在尾部
- **使用异步加载**：对非关键JavaScript使用async或defer属性

### 1.3 重排与重绘

#### 1.3.1 重排（Reflow）
重排是指重新计算渲染树中元素的位置和大小，也称为回流。重排会导致布局变化，影响性能。

触发重排的操作：
- 修改元素的几何属性（width, height, margin, padding等）
- 修改元素的位置（top, left, right, bottom等）
- 添加或删除可见元素
- 调整浏览器窗口大小
- 滚动页面

#### 1.3.2 重绘（Repaint）
重绘是指重新绘制元素的外观，不影响布局。重绘的性能开销比重排小。

触发重绘的操作：
- 修改元素的颜色（color, background-color等）
- 修改元素的边框样式（border-style, border-color等）
- 修改元素的阴影（box-shadow, text-shadow等）
- 修改元素的透明度（opacity）

#### 1.3.3 优化建议
- **减少重排和重绘次数**：合并多次DOM操作，使用DocumentFragment或innerHTML
- **使用CSS Transform和Opacity**：修改transform和opacity不会触发重排，只会触发合成
- **避免使用table布局**：table布局会导致大量重排
- **使用will-change属性**：提前通知浏览器元素可能发生的变化，优化渲染
- **使用CSS containment**：限制元素的布局和绘制范围

### 1.4 渲染优化建议
- **使用语义化HTML**：提高渲染效率和SEO
- **优化CSS选择器**：避免使用复杂的选择器，减少CSSOM树的构建时间
- **使用CSS Grid和Flexbox**：提高布局效率
- **优化JavaScript执行**：避免在主线程上执行长时间运行的JavaScript
- **使用Web Workers**：将计算密集型任务放在Web Workers中执行
- **使用Service Workers**：实现离线缓存和资源预加载
- **使用响应式图片**：根据设备尺寸加载合适大小的图片
- **使用字体优化**：使用font-display属性，预加载关键字体

## 2. 事件模型

### 2.1 事件流
事件流描述了事件在DOM树中的传播过程，分为三个阶段：

1. **捕获阶段（Capture Phase）**：事件从window对象开始，向下传播到目标元素
2. **目标阶段（Target Phase）**：事件到达目标元素
3. **冒泡阶段（Bubble Phase）**：事件从目标元素向上传播到window对象

### 2.2 事件处理程序
事件处理程序是处理事件的函数，可以通过以下方式绑定：

#### 2.2.1 HTML属性绑定
```html
<button onclick="handleClick()">Click Me</button>
```

#### 2.2.2 DOM属性绑定
```javascript
const button = document.querySelector('button');
button.onclick = function() {
  console.log('Button clicked');
};
```

#### 2.2.3 addEventListener方法
```javascript
const button = document.querySelector('button');
button.addEventListener('click', function() {
  console.log('Button clicked');
});
```

addEventListener的优点：
- 可以绑定多个事件处理程序
- 可以控制事件阶段（捕获或冒泡）
- 可以移除事件处理程序

### 2.3 事件委托
事件委托是指将事件监听器添加到父元素，而不是每个子元素上。当子元素触发事件时，事件会冒泡到父元素，父元素的事件监听器会处理该事件。

事件委托的优点：
- 减少事件监听器的数量
- 可以处理动态添加的子元素
- 提高性能

示例：
```javascript
const ul = document.querySelector('ul');
ul.addEventListener('click', (e) => {
  if (e.target.tagName === 'LI') {
    console.log(`Clicked on ${e.target.textContent}`);
  }
});
```

### 2.4 事件对象
事件对象包含事件的详细信息，如事件类型、目标元素、位置信息等。

常见的事件对象属性和方法：
- **type**：事件类型
- **target**：事件的目标元素
- **currentTarget**：当前处理事件的元素
- **bubbles**：事件是否冒泡
- **cancelable**：事件是否可以取消
- **preventDefault()**：阻止事件的默认行为
- **stopPropagation()**：阻止事件冒泡
- **stopImmediatePropagation()**：阻止事件冒泡和后续事件处理程序
- **clientX/clientY**：事件发生时鼠标相对于浏览器窗口的位置
- **pageX/pageY**：事件发生时鼠标相对于文档的位置

### 2.5 常见事件类型

#### 2.5.1 鼠标事件
- **click**：鼠标点击
- **dblclick**：鼠标双击
- **mousedown**：鼠标按下
- **mouseup**：鼠标松开
- **mousemove**：鼠标移动
- **mouseenter**：鼠标进入元素
- **mouseleave**：鼠标离开元素
- **mouseover**：鼠标悬停在元素上
- **mouseout**：鼠标从元素上移开
- **contextmenu**：右键菜单

#### 2.5.2 键盘事件
- **keydown**：键盘按下
- **keyup**：键盘松开
- **keypress**：键盘按下并松开（已废弃）

#### 2.5.3 表单事件
- **submit**：表单提交
- **reset**：表单重置
- **input**：表单输入
- **change**：表单元素值改变
- **focus**：元素获得焦点
- **blur**：元素失去焦点

#### 2.5.4 窗口事件
- **load**：页面加载完成
- **unload**：页面卸载
- **resize**：窗口大小改变
- **scroll**：页面滚动
- **DOMContentLoaded**：DOM加载完成
- **beforeunload**：页面即将卸载

#### 2.5.5 触摸事件
- **touchstart**：触摸开始
- **touchmove**：触摸移动
- **touchend**：触摸结束
- **touchcancel**：触摸取消

## 3. 存储机制

### 3.1 Cookie
Cookie是一种存储在浏览器中的小型文本文件，用于存储用户信息和会话数据。

#### 3.1.1 Cookie的特点
- 大小限制：每个Cookie不超过4KB
- 数量限制：每个域名下最多50个Cookie
- 过期时间：可以设置过期时间，过期后自动删除
- 发送到服务器：每次HTTP请求都会将Cookie发送到服务器
- 安全性：默认情况下，Cookie可以被JavaScript访问，存在安全风险

#### 3.1.2 Cookie的设置和获取
```javascript
// 设置Cookie
document.cookie = 'name=value; expires=Fri, 31 Dec 2025 23:59:59 GMT; path=/; domain=example.com; secure; HttpOnly';

// 获取Cookie
const cookies = document.cookie;
console.log(cookies);

// 解析Cookie
function getCookie(name) {
  const cookieName = `${name}=`;
  const decodedCookie = decodeURIComponent(document.cookie);
  const cookieArray = decodedCookie.split(';');
  for (let i = 0; i < cookieArray.length; i++) {
    let cookie = cookieArray[i];
    while (cookie.charAt(0) === ' ') {
      cookie = cookie.substring(1);
    }
    if (cookie.indexOf(cookieName) === 0) {
      return cookie.substring(cookieName.length, cookie.length);
    }
  }
  return '';
}
```

### 3.2 LocalStorage
LocalStorage是一种持久化的存储机制，用于存储大量数据。

#### 3.2.1 LocalStorage的特点
- 大小限制：每个域名下最多5MB
- 持久化存储：数据不会自动过期，除非手动删除
- 不发送到服务器：数据只存储在浏览器中，不会随HTTP请求发送到服务器
- 同源策略：只能在同一域名下访问

#### 3.2.2 LocalStorage的使用
```javascript
// 设置数据
localStorage.setItem('name', 'Alice');

// 获取数据
const name = localStorage.getItem('name');
console.log(name); // Alice

// 删除数据
localStorage.removeItem('name');

// 清空所有数据
localStorage.clear();

// 遍历数据
for (let i = 0; i < localStorage.length; i++) {
  const key = localStorage.key(i);
  const value = localStorage.getItem(key);
  console.log(`${key}: ${value}`);
}
```

### 3.3 SessionStorage
SessionStorage是一种会话级别的存储机制，用于存储会话数据。

#### 3.3.1 SessionStorage的特点
- 大小限制：每个域名下最多5MB
- 会话级存储：数据在会话结束后自动删除
- 不发送到服务器：数据只存储在浏览器中，不会随HTTP请求发送到服务器
- 同源策略：只能在同一域名下访问
- 同一浏览器的不同标签页之间不共享数据

#### 3.3.2 SessionStorage的使用
```javascript
// 设置数据
sessionStorage.setItem('name', 'Alice');

// 获取数据
const name = sessionStorage.getItem('name');
console.log(name); // Alice

// 删除数据
sessionStorage.removeItem('name');

// 清空所有数据
sessionStorage.clear();
```

### 3.4 IndexedDB
IndexedDB是一种低级别的API，用于存储大量结构化数据。

#### 3.4.1 IndexedDB的特点
- 大小限制：理论上没有限制，取决于浏览器和磁盘空间
- 持久化存储：数据不会自动过期，除非手动删除
- 支持事务：确保数据的一致性和完整性
- 支持索引：提高数据查询效率
- 支持二进制数据：可以存储Blob、File等二进制数据
- 异步API：所有操作都是异步的，不会阻塞主线程

#### 3.4.2 IndexedDB的使用
```javascript
// 打开数据库
const request = indexedDB.open('myDatabase', 1);

// 数据库升级事件
request.onupgradeneeded = (event) => {
  const db = event.target.result;
  // 创建对象存储空间
  const objectStore = db.createObjectStore('customers', { keyPath: 'id' });
  // 创建索引
  objectStore.createIndex('name', 'name', { unique: false });
  objectStore.createIndex('email', 'email', { unique: true });
};

// 数据库打开成功事件
request.onsuccess = (event) => {
  const db = event.target.result;
  // 开始事务
  const transaction = db.transaction(['customers'], 'readwrite');
  const objectStore = transaction.objectStore('customers');
  
  // 添加数据
  const customer = { id: 1, name: 'Alice', email: 'alice@example.com' };
  const addRequest = objectStore.add(customer);
  
  addRequest.onsuccess = () => {
    console.log('Customer added successfully');
  };
  
  // 获取数据
  const getRequest = objectStore.get(1);
  
  getRequest.onsuccess = () => {
    console.log('Customer:', getRequest.result);
  };
  
  // 提交事务
  transaction.oncomplete = () => {
    db.close();
  };
};

// 数据库打开失败事件
request.onerror = (event) => {
  console.error('Database error:', event.target.errorCode);
};
```

### 3.5 Web Storage API vs Cookie

| 特性 | Cookie | LocalStorage | SessionStorage |
|------|--------|--------------|----------------|
| 大小限制 | 4KB | 5MB | 5MB |
| 过期时间 | 可以设置 | 永久 | 会话结束 |
| 发送到服务器 | 是 | 否 | 否 |
| 存储位置 | 浏览器和服务器 | 浏览器 | 浏览器 |
| API复杂度 | 低 | 高 | 高 |
| 同源策略 | 是 | 是 | 是 |
| 安全性 | 较低 | 较高 | 较高 |

## 4. 浏览器安全

### 4.1 同源策略
同源策略是浏览器的安全机制，它要求两个URL的协议、域名和端口都相同，否则就会被视为跨域。

同源策略限制的行为：
- XMLHttpRequest和Fetch请求
- Cookie、LocalStorage和SessionStorage的访问
- DOM操作（如iframe的访问）
- WebSocket连接

### 4.2 XSS攻击及防范
XSS（Cross-Site Scripting，跨站脚本）是一种攻击方式，攻击者在网站中注入恶意脚本，当用户访问网站时，脚本会在用户的浏览器中执行，窃取用户的cookie、session等敏感信息。

#### 4.2.1 XSS攻击的类型
- **存储型XSS**：恶意脚本存储在服务器端，如论坛帖子、评论等
- **反射型XSS**：恶意脚本通过URL参数传递，如搜索框、表单等
- **DOM型XSS**：恶意脚本通过DOM操作注入，不涉及服务器

#### 4.2.2 XSS攻击的防范
- **输入过滤**：对用户输入进行过滤，移除或转义特殊字符
- **输出编码**：对输出到页面的数据进行编码，防止脚本执行
- **使用Content-Security-Policy（CSP）**：限制资源的加载来源
- **使用HttpOnly Cookie**：设置Cookie的HttpOnly属性，防止JavaScript访问
- **使用iframe的sandbox属性**：限制iframe的权限
- **使用React、Vue等框架**：这些框架会自动进行XSS防护

### 4.3 CSRF攻击及防范
CSRF（Cross-Site Request Forgery，跨站请求伪造）是一种攻击方式，攻击者诱导用户点击恶意链接或访问恶意网站，在用户不知情的情况下，以用户的身份发送请求到目标网站。

#### 4.3.1 CSRF攻击的防范
- **使用CSRF Token**：服务器生成CSRF Token，客户端请求时携带，服务器验证Token的有效性
- **验证Referer头**：检查请求的Referer头，确保请求来自合法来源
- **使用SameSite Cookie**：设置Cookie的SameSite属性为Strict或Lax，防止跨站发送Cookie
- **使用验证码**：在关键操作（如转账、修改密码）中使用验证码
- **使用双重认证**：在关键操作中使用双重认证

### 4.4 CSP (Content Security Policy)
CSP是一种安全机制，用于限制资源的加载来源，防止XSS攻击和数据注入攻击。

#### 4.4.1 CSP的使用
可以通过HTTP响应头或meta标签设置CSP：

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted-scripts.example.com;
```

或

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' https://trusted-scripts.example.com">
```

#### 4.4.2 CSP的常见指令
- **default-src**：默认的资源加载策略
- **script-src**：JavaScript的加载策略
- **style-src**：CSS的加载策略
- **img-src**：图片的加载策略
- **font-src**：字体的加载策略
- **connect-src**：AJAX请求的加载策略
- **frame-src**：iframe的加载策略
- **report-uri**：报告CSP违规的URL

### 4.5 HTTPS
HTTPS（HyperText Transfer Protocol Secure）是HTTP的安全版本，它通过TLS/SSL协议对HTTP通信进行加密，确保数据传输的安全性。

HTTPS的优势：
- **数据加密**：防止数据在传输过程中被窃取
- **身份认证**：确保通信双方的身份真实性
- **数据完整性**：防止数据在传输过程中被篡改

### 4.6 安全头
安全头是HTTP响应头，用于增强网站的安全性。

常见的安全头：
- **Strict-Transport-Security**：强制使用HTTPS
- **X-Content-Type-Options**：防止MIME类型嗅探
- **X-Frame-Options**：防止点击劫持
- **X-XSS-Protection**：启用浏览器的XSS防护
- **Referrer-Policy**：控制Referer头的发送
- **Content-Security-Policy**：限制资源的加载来源
- **Permissions-Policy**：控制浏览器API的访问权限

## 5. 浏览器API

### 5.1 DOM API
DOM（Document Object Model）API用于操作HTML和XML文档。

常见的DOM API：
- **选择元素**：`querySelector`, `querySelectorAll`, `getElementById`, `getElementsByClassName`, `getElementsByTagName`
- **创建元素**：`createElement`, `createTextNode`, `cloneNode`
- **修改元素**：`innerHTML`, `textContent`, `setAttribute`, `style`
- **添加/移除元素**：`appendChild`, `removeChild`, `insertBefore`, `replaceChild`
- **事件处理**：`addEventListener`, `removeEventListener`

### 5.2 BOM API
BOM（Browser Object Model）API用于操作浏览器窗口。

常见的BOM API：
- **window对象**：全局对象，包含`document`, `location`, `navigator`, `history`等
- **location对象**：包含当前URL信息，如`href`, `protocol`, `host`, `pathname`, `search`, `hash`
- **navigator对象**：包含浏览器信息，如`userAgent`, `platform`, `language`
- **history对象**：包含浏览器历史记录，如`back()`, `forward()`, `go()`
- **screen对象**：包含屏幕信息，如`width`, `height`, `availWidth`, `availHeight`
- **alert**, **confirm**, **prompt**：对话框函数

### 5.3 Web API
Web API是浏览器提供的一系列API，用于实现各种功能。

常见的Web API：
- **XMLHttpRequest**：用于发送HTTP请求
- **Fetch API**：用于发送HTTP请求，替代XMLHttpRequest
- **WebSocket**：用于建立实时通信连接
- **Geolocation API**：用于获取用户地理位置
- **Web Storage API**：用于存储数据，包括LocalStorage和SessionStorage
- **IndexedDB API**：用于存储大量结构化数据
- **Canvas API**：用于绘制图形
- **Web Audio API**：用于处理音频
- **Web Video API**：用于处理视频
- **Web Workers API**：用于在后台运行JavaScript
- **Service Workers API**：用于实现离线缓存和推送通知
- **Notification API**：用于发送桌面通知
- **Clipboard API**：用于操作剪贴板
- **Drag and Drop API**：用于实现拖放功能

## 6. 面试题

### 1. 浏览器的渲染流程是什么？
**答案**：
浏览器的渲染流程主要包括以下几个步骤：

1. **解析HTML**：将HTML文档解析成DOM树
2. **解析CSS**：将CSS文档解析成CSSOM树
3. **构建渲染树**：将DOM树和CSSOM树合并成渲染树（Render Tree）
4. **布局（Layout）**：计算渲染树中每个节点的位置和大小
5. **绘制（Painting）**：将渲染树绘制到屏幕上
6. **合成（Compositing）**：将绘制的图层合并并显示

### 2. 什么是重排和重绘？如何优化？
**答案**：

**重排（Reflow）**：重新计算渲染树中元素的位置和大小，也称为回流。重排会导致布局变化，影响性能。

**重绘（Repaint）**：重新绘制元素的外观，不影响布局。重绘的性能开销比重排小。

**优化建议**：
- **减少重排和重绘次数**：合并多次DOM操作，使用DocumentFragment或innerHTML
- **使用CSS Transform和Opacity**：修改transform和opacity不会触发重排，只会触发合成
- **避免使用table布局**：table布局会导致大量重排
- **使用will-change属性**：提前通知浏览器元素可能发生的变化，优化渲染
- **使用CSS containment**：限制元素的布局和绘制范围

### 3. 事件流的三个阶段是什么？
**答案**：
事件流描述了事件在DOM树中的传播过程，分为三个阶段：

1. **捕获阶段（Capture Phase）**：事件从window对象开始，向下传播到目标元素
2. **目标阶段（Target Phase）**：事件到达目标元素
3. **冒泡阶段（Bubble Phase）**：事件从目标元素向上传播到window对象

### 4. 什么是事件委托？它的优点是什么？
**答案**：
事件委托是指将事件监听器添加到父元素，而不是每个子元素上。当子元素触发事件时，事件会冒泡到父元素，父元素的事件监听器会处理该事件。

事件委托的优点：
- **减少事件监听器的数量**：提高性能
- **可以处理动态添加的子元素**：不需要重新绑定事件监听器
- **简化代码**：减少重复代码

### 5. 浏览器的存储机制有哪些？它们的区别是什么？
**答案**：
浏览器的存储机制包括：

- **Cookie**：用于存储用户信息和会话数据，大小限制为4KB，每次HTTP请求都会发送到服务器
- **LocalStorage**：持久化存储，大小限制为5MB，数据不会自动过期
- **SessionStorage**：会话级存储，大小限制为5MB，数据在会话结束后自动删除
- **IndexedDB**：低级别的API，用于存储大量结构化数据，理论上没有大小限制

它们的区别：

| 特性 | Cookie | LocalStorage | SessionStorage | IndexedDB |
|------|--------|--------------|----------------|-----------|
| 大小限制 | 4KB | 5MB | 5MB | 理论上无限制 |
| 过期时间 | 可以设置 | 永久 | 会话结束 | 永久 |
| 发送到服务器 | 是 | 否 | 否 | 否 |
| 存储类型 | 字符串 | 字符串 | 字符串 | 结构化数据 |
| API复杂度 | 低 | 高 | 高 | 很高 |

### 6. 什么是XSS攻击？如何防范？
**答案**：
XSS（Cross-Site Scripting，跨站脚本）是一种攻击方式，攻击者在网站中注入恶意脚本，当用户访问网站时，脚本会在用户的浏览器中执行，窃取用户的cookie、session等敏感信息。

防范XSS攻击的方法：
- **输入过滤**：对用户输入进行过滤，移除或转义特殊字符
- **输出编码**：对输出到页面的数据进行编码，防止脚本执行
- **使用Content-Security-Policy（CSP）**：限制资源的加载来源
- **使用HttpOnly Cookie**：设置Cookie的HttpOnly属性，防止JavaScript访问
- **使用iframe的sandbox属性**：限制iframe的权限
- **使用React、Vue等框架**：这些框架会自动进行XSS防护

### 7. 什么是CSRF攻击？如何防范？
**答案**：
CSRF（Cross-Site Request Forgery，跨站请求伪造）是一种攻击方式，攻击者诱导用户点击恶意链接或访问恶意网站，在用户不知情的情况下，以用户的身份发送请求到目标网站。

防范CSRF攻击的方法：
- **使用CSRF Token**：服务器生成CSRF Token，客户端请求时携带，服务器验证Token的有效性
- **验证Referer头**：检查请求的Referer头，确保请求来自合法来源
- **使用SameSite Cookie**：设置Cookie的SameSite属性为Strict或Lax，防止跨站发送Cookie
- **使用验证码**：在关键操作（如转账、修改密码）中使用验证码
- **使用双重认证**：在关键操作中使用双重认证

### 8. 什么是CSP？它的作用是什么？
**答案**：
CSP（Content Security Policy）是一种安全机制，用于限制资源的加载来源，防止XSS攻击和数据注入攻击。

CSP的作用：
- **防止XSS攻击**：限制JavaScript的加载来源，防止恶意脚本执行
- **防止数据注入攻击**：限制数据的来源，防止恶意数据注入
- **防止点击劫持**：限制iframe的加载来源
- **报告违规行为**：可以配置报告URL，收集CSP违规信息

### 9. 浏览器的同源策略是什么？它的作用是什么？
**答案**：
同源策略是浏览器的安全机制，它要求两个URL的协议、域名和端口都相同，否则就会被视为跨域。

同源策略的作用：
- **保护用户数据的安全**：防止恶意网站窃取用户数据
- **防止CSRF攻击**：防止恶意网站以用户的身份发送请求
- **防止XSS攻击**：限制DOM操作，防止恶意脚本修改页面内容

### 10. 什么是Service Worker？它的作用是什么？
**答案**：
Service Worker是一种Web Worker，用于在后台运行JavaScript，实现离线缓存、推送通知等功能。

Service Worker的作用：
- **离线缓存**：缓存资源，实现离线访问
- **推送通知**：向用户发送推送通知
- **后台同步**：在用户在线时同步数据
- **网络代理**：拦截和修改网络请求
- **提高性能**：预加载资源，提高页面加载速度

### 11. 什么是Web Workers？它的作用是什么？
**答案**：
Web Workers是一种JavaScript线程，用于在后台运行JavaScript，不会阻塞主线程。

Web Workers的作用：
- **处理计算密集型任务**：将计算密集型任务放在Web Workers中执行，提高页面响应速度
- **处理数据密集型任务**：处理大量数据，如排序、过滤等
- **实现后台任务**：在后台执行长时间运行的任务
- **提高性能**：充分利用多核CPU

### 12. 浏览器的事件循环机制是什么？
**答案**：
浏览器的事件循环机制是处理异步操作的机制，它负责监听事件并执行相应的回调函数。

浏览器的事件循环分为两个部分：

1. **主线程**：执行同步代码，处理DOM事件，绘制页面
2. **事件队列**：存储异步事件的回调函数

事件循环的基本流程：
1. 执行同步代码，将异步事件的回调函数放入事件队列
2. 同步代码执行完毕后，检查微任务队列
3. 执行所有微任务，直到微任务队列为空
4. 执行一个宏任务
5. 重复步骤2-4，直到所有事件队列都为空

微任务和宏任务的类型：
- **微任务（Micro Task）**：Promise.then/catch/finally, process.nextTick, MutationObserver
- **宏任务（Macro Task）**：setTimeout, setInterval, setImmediate, I/O, UI渲染

## 总结
浏览器知识是前端开发中的重要组成部分，掌握浏览器渲染机制、事件模型、存储机制和浏览器安全等知识，对于面试和实际开发都非常重要。同时，了解浏览器API和性能优化策略，也能帮助开发者构建更高效、更安全的Web应用。