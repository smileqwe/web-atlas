# Node.js知识

## 1. Node.js的基本概念

### 1.1 Node.js是什么？
Node.js是一个基于Chrome V8引擎的JavaScript运行环境，用于构建高性能的网络应用。它采用事件驱动、非阻塞I/O模型，使得Node.js具有轻量和高效的特点。

### 1.2 Node.js的特点
- **事件驱动**：通过事件循环机制处理异步操作
- **非阻塞I/O**：I/O操作不会阻塞主线程
- **单线程**：主线程是单线程的，但通过事件循环和异步I/O可以处理大量并发请求
- **跨平台**：可以在Windows、Linux、macOS等平台上运行
- **模块化**：采用CommonJS模块化规范
- **高性能**：基于V8引擎，执行JavaScript代码速度快

### 1.3 Node.js的应用场景
- **Web服务器**：构建高性能的Web服务器
- **API服务**：提供RESTful API服务
- **实时应用**：如聊天室、实时协作工具
- **微服务**：构建微服务架构
- **命令行工具**：开发命令行工具
- **数据流处理**：处理大量数据流

## 2. 事件循环机制

### 2.1 事件循环的基本概念
Node.js的事件循环是其核心机制，用于处理异步操作。事件循环负责监听事件并执行相应的回调函数。

### 2.2 事件循环的阶段
Node.js的事件循环分为6个阶段，每个阶段都有一个回调队列：

1. **timers**：执行setTimeout和setInterval的回调函数
2. **pending callbacks**：执行I/O回调函数（除了close callbacks、timers、setImmediate）
3. **idle, prepare**：内部使用，用于node.js内部的一些操作
4. **poll**：轮询阶段，处理I/O事件，是事件循环中最重要的阶段
   - 如果poll队列不为空，执行队列中的回调函数，直到队列为空或达到系统限制
   - 如果poll队列为空，检查是否有setImmediate回调，如果有，进入check阶段
   - 否则，等待新的I/O事件，直到有事件到达或超时
5. **check**：执行setImmediate的回调函数
6. **close callbacks**：执行close事件的回调函数，如socket.on('close', ...)

### 2.3 事件循环的执行顺序
1. 执行同步代码
2. 执行所有微任务（process.nextTick、Promise.then/catch/finally）
3. 进入事件循环，依次执行每个阶段的回调函数
4. 每个阶段执行完后，检查是否有微任务，如果有，先执行所有微任务
5. 重复步骤3-4，直到所有阶段的回调函数都执行完毕

### 2.4 事件循环的示例
```javascript
console.log('1');

setTimeout(() => {
  console.log('2');
  process.nextTick(() => {
    console.log('3');
  });
  new Promise(resolve => {
    console.log('4');
    resolve();
  }).then(() => {
    console.log('5');
  });
}, 0);

new Promise(resolve => {
  console.log('6');
  resolve();
}).then(() => {
  console.log('7');
});

process.nextTick(() => {
  console.log('8');
});

console.log('9');

// 输出顺序：1, 6, 9, 8, 7, 2, 4, 3, 5
```

## 3. 异步编程

### 3.1 异步编程的实现方式
Node.js的异步编程主要有以下几种实现方式：

1. **回调函数**：最早的异步编程方式
2. **Promise**：ES6引入的异步编程方式，解决了回调地狱问题
3. **async/await**：ES7引入的异步编程方式，基于Promise，使异步代码看起来像同步代码
4. **事件**：基于EventEmitter的事件驱动方式

### 3.2 回调函数
回调函数是Node.js最早的异步编程方式，它的特点是：
- 函数作为参数传递给另一个函数
- 当异步操作完成时，调用回调函数

回调函数的问题：
- 回调地狱：多层嵌套的回调函数，代码难以维护
- 错误处理困难：需要在每个回调函数中处理错误

示例：
```javascript
fs.readFile('file1.txt', 'utf8', (err, data1) => {
  if (err) throw err;
  fs.readFile('file2.txt', 'utf8', (err, data2) => {
    if (err) throw err;
    fs.writeFile('output.txt', data1 + data2, (err) => {
      if (err) throw err;
      console.log('File written successfully');
    });
  });
});
```

### 3.3 Promise
Promise是ES6引入的异步编程方式，它的特点是：
- 代表一个异步操作的最终完成或失败
- 有三种状态：pending（进行中）、fulfilled（已成功）、rejected（已失败）
- 状态一旦改变，就不会再变

Promise的优势：
- 解决了回调地狱问题
- 统一的错误处理方式
- 支持链式调用

示例：
```javascript
fs.promises.readFile('file1.txt', 'utf8')
  .then(data1 => fs.promises.readFile('file2.txt', 'utf8'))
  .then(data2 => fs.promises.writeFile('output.txt', data1 + data2))
  .then(() => console.log('File written successfully'))
  .catch(err => console.error(err));
```

### 3.4 async/await
async/await是ES7引入的异步编程方式，它的特点是：
- 基于Promise
- 使异步代码看起来像同步代码
- 更易于阅读和维护
- 支持try/catch错误处理

示例：
```javascript
async function writeFile() {
  try {
    const data1 = await fs.promises.readFile('file1.txt', 'utf8');
    const data2 = await fs.promises.readFile('file2.txt', 'utf8');
    await fs.promises.writeFile('output.txt', data1 + data2);
    console.log('File written successfully');
  } catch (err) {
    console.error(err);
  }
}

writeFile();
```

### 3.5 EventEmitter
EventEmitter是Node.js的事件驱动机制，它的特点是：
- 可以发射事件和监听事件
- 支持多个监听器
- 支持事件的移除

示例：
```javascript
const EventEmitter = require('events');

class MyEmitter extends EventEmitter {}

const myEmitter = new MyEmitter();

myEmitter.on('event', () => {
  console.log('Event occurred');
});

myEmitter.emit('event');
```

## 4. Express和Koa框架

### 4.1 Express框架
Express是Node.js最流行的Web框架，它的特点是：
- 简洁、灵活
- 强大的路由系统
- 丰富的中间件生态
- 支持模板引擎
- 易于扩展

Express的基本使用：
```javascript
const express = require('express');
const app = express();

// 中间件
app.use(express.json());
app.use(express.urlencoded({ extended: false }));

// 路由
app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.get('/api/users', (req, res) => {
  res.json([{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }]);
});

// 启动服务器
const port = process.env.PORT || 3000;
app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

### 4.2 Koa框架
Koa是Express团队开发的新一代Web框架，它的特点是：
- 更轻量，核心代码只有几K
- 基于async/await
- 中间件采用洋葱模型
- 没有内置路由，需要单独安装
- 更现代的API设计

Koa的基本使用：
```javascript
const Koa = require('koa');
const Router = require('@koa/router');
const bodyParser = require('koa-bodyparser');

const app = new Koa();
const router = new Router();

// 中间件
app.use(bodyParser());

// 路由
router.get('/', (ctx) => {
  ctx.body = 'Hello World!';
});

router.get('/api/users', (ctx) => {
  ctx.body = [{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }];
});

// 使用路由
app.use(router.routes());
app.use(router.allowedMethods());

// 启动服务器
const port = process.env.PORT || 3000;
app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

### 4.3 Express和Koa的区别
| 特性 | Express | Koa |
|------|---------|-----|
| 核心大小 | 较大，内置了很多功能 | 很小，核心只有几K |
| 中间件模型 | 线性模型 | 洋葱模型 |
| 异步支持 | 回调函数 | async/await |
| 路由 | 内置路由 | 需要单独安装 |
| 模板引擎 | 内置支持 | 需要单独安装 |
| 错误处理 | 中间件处理 | try/catch或错误事件 |
| 社区生态 | 成熟，有大量中间件 | 较新，中间件较少 |

## 5. 中间件开发

### 5.1 中间件的基本概念
中间件是指在请求和响应之间执行的函数，它可以访问请求对象、响应对象和next函数。中间件可以用于处理请求、修改响应、执行日志记录、身份验证等。

### 5.2 Express中间件
Express中间件的类型：
- **应用级中间件**：绑定到app对象上的中间件
- **路由级中间件**：绑定到router对象上的中间件
- **错误处理中间件**：处理错误的中间件，有4个参数(err, req, res, next)
- **内置中间件**：Express内置的中间件，如express.json()
- **第三方中间件**：第三方提供的中间件，如body-parser

Express中间件的示例：
```javascript
// 应用级中间件
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url} ${Date.now()}`);
  next();
});

// 路由级中间件
router.use('/api', (req, res, next) => {
  console.log('API request');
  next();
});

// 错误处理中间件
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

### 5.3 Koa中间件
Koa中间件采用洋葱模型，中间件的执行顺序是：
1. 从外到内执行中间件的代码
2. 遇到await next()时，暂停当前中间件，执行下一个中间件
3. 当内层中间件执行完毕后，继续执行当前中间件的剩余代码

Koa中间件的示例：
```javascript
app.use(async (ctx, next) => {
  console.log('1');
  await next();
  console.log('6');
});

app.use(async (ctx, next) => {
  console.log('2');
  await next();
  console.log('5');
});

app.use(async (ctx, next) => {
  console.log('3');
  await next();
  console.log('4');
  ctx.body = 'Hello World!';
});

// 输出顺序：1, 2, 3, 4, 5, 6
```

## 6. 模块化

### 6.1 CommonJS模块化
Node.js采用CommonJS模块化规范，它的特点是：
- 使用require()加载模块
- 使用module.exports或exports导出模块
- 同步加载模块
- 每个模块是一个独立的作用域

示例：
```javascript
// module.js
const name = 'Module';

function sayHello() {
  console.log(`Hello, ${name}!`);
}

module.exports = {
  name,
  sayHello
};

// app.js
const module = require('./module');
console.log(module.name); // Module
module.sayHello(); // Hello, Module!
```

### 6.2 ES模块化
Node.js也支持ES模块化，需要在package.json中设置"type": "module"，或者使用.mjs扩展名。ES模块化的特点是：
- 使用import加载模块
- 使用export导出模块
- 异步加载模块
- 支持静态分析

示例：
```javascript
// module.js
export const name = 'Module';

export function sayHello() {
  console.log(`Hello, ${name}!`);
}

// app.js
import { name, sayHello } from './module.js';
console.log(name); // Module
sayHello(); // Hello, Module!
```

## 7. 性能优化

### 7.1 代码优化
1. **使用异步I/O**：避免使用同步I/O操作
2. **合理使用缓存**：缓存频繁访问的数据
3. **使用Stream处理大文件**：避免一次性加载大文件到内存
4. **避免阻塞事件循环**：不要在事件循环中执行CPU密集型操作
5. **使用Worker Threads**：将CPU密集型操作放在Worker Threads中执行

### 7.2 服务器优化
1. **使用Cluster模块**：利用多核CPU，创建多个进程
2. **使用PM2**：进程管理工具，用于管理Node.js应用
3. **优化数据库查询**：使用索引，避免全表扫描
4. **使用Redis**：缓存热点数据，减少数据库查询
5. **使用CDN**：加速静态资源的加载

### 7.3 内存优化
1. **避免内存泄漏**：
   - 及时清理定时器
   - 避免全局变量
   - 及时解绑事件监听器
   - 避免闭包引用大量数据

2. **使用内存监控工具**：
   - node --inspect：调试Node.js应用
   - heapdump：生成内存快照
   - clinic.js：性能分析工具

## 8. 常见API

### 8.1 文件系统API
- **fs.readFile**：异步读取文件
- **fs.writeFile**：异步写入文件
- **fs.appendFile**：异步追加文件
- **fs.mkdir**：异步创建目录
- **fs.readdir**：异步读取目录
- **fs.unlink**：异步删除文件
- **fs.rmdir**：异步删除目录
- **fs.stat**：异步获取文件信息

### 8.2 网络API
- **http.createServer**：创建HTTP服务器
- **http.request**：发起HTTP请求
- **net.createServer**：创建TCP服务器
- **net.connect**：创建TCP连接
- **dgram.createSocket**：创建UDP套接字

### 8.3 进程API
- **process.argv**：获取命令行参数
- **process.env**：获取环境变量
- **process.cwd**：获取当前工作目录
- **process.exit**：退出进程
- **process.on**：监听进程事件

### 8.4 事件API
- **events.EventEmitter**：事件发射器类
- **emitter.on**：监听事件
- **emitter.emit**：发射事件
- **emitter.off**：移除事件监听器
- **emitter.once**：监听事件一次

## 9. 常见面试题

### 1. Node.js的特点是什么？
**答案**：
Node.js的特点包括：
- **事件驱动**：通过事件循环机制处理异步操作
- **非阻塞I/O**：I/O操作不会阻塞主线程
- **单线程**：主线程是单线程的，但通过事件循环和异步I/O可以处理大量并发请求
- **跨平台**：可以在Windows、Linux、macOS等平台上运行
- **模块化**：采用CommonJS模块化规范
- **高性能**：基于V8引擎，执行JavaScript代码速度快

### 2. 请解释Node.js的事件循环机制
**答案**：
Node.js的事件循环是其核心机制，用于处理异步操作。事件循环分为6个阶段，每个阶段都有一个回调队列：

1. **timers**：执行setTimeout和setInterval的回调函数
2. **pending callbacks**：执行I/O回调函数
3. **idle, prepare**：内部使用
4. **poll**：轮询阶段，处理I/O事件
5. **check**：执行setImmediate的回调函数
6. **close callbacks**：执行close事件的回调函数

事件循环的执行顺序：
- 执行同步代码
- 执行所有微任务（process.nextTick、Promise.then/catch/finally）
- 进入事件循环，依次执行每个阶段的回调函数
- 每个阶段执行完后，检查是否有微任务，如果有，先执行所有微任务
- 重复上述步骤，直到所有阶段的回调函数都执行完毕

### 3. Express和Koa有什么区别？
**答案**：
Express和Koa的主要区别包括：

| 特性 | Express | Koa |
|------|---------|-----|
| 核心大小 | 较大，内置了很多功能 | 很小，核心只有几K |
| 中间件模型 | 线性模型 | 洋葱模型 |
| 异步支持 | 回调函数 | async/await |
| 路由 | 内置路由 | 需要单独安装 |
| 模板引擎 | 内置支持 | 需要单独安装 |
| 错误处理 | 中间件处理 | try/catch或错误事件 |
| 社区生态 | 成熟，有大量中间件 | 较新，中间件较少 |

### 4. 什么是中间件？中间件的执行顺序是什么？
**答案**：
中间件是指在请求和响应之间执行的函数，它可以访问请求对象、响应对象和next函数。中间件可以用于处理请求、修改响应、执行日志记录、身份验证等。

Express中间件的执行顺序是线性的，按照中间件注册的顺序执行。

Koa中间件采用洋葱模型，执行顺序是：
1. 从外到内执行中间件的代码
2. 遇到await next()时，暂停当前中间件，执行下一个中间件
3. 当内层中间件执行完毕后，继续执行当前中间件的剩余代码

### 5. 什么是回调地狱？如何解决回调地狱？
**答案**：
回调地狱是指多层嵌套的回调函数，代码难以维护和阅读。

解决回调地狱的方法：
- **Promise**：使用Promise的链式调用
- **async/await**：使用async/await使异步代码看起来像同步代码
- **模块化**：将回调函数拆分为多个函数
- **事件驱动**：使用EventEmitter处理异步事件

### 6. Node.js如何处理并发请求？
**答案**：
Node.js通过事件循环和异步I/O处理并发请求：

1. **事件驱动**：Node.js使用事件循环机制，当有请求到达时，将请求放入事件队列中
2. **非阻塞I/O**：I/O操作不会阻塞主线程，主线程可以继续处理其他请求
3. **线程池**：Node.js有一个线程池，用于处理I/O操作，线程池的默认大小是4
4. **异步回调**：当I/O操作完成时，将回调函数放入事件队列中，事件循环会执行回调函数

通过这种方式，Node.js可以处理大量并发请求，而不会阻塞主线程。

### 7. 什么是内存泄漏？Node.js中内存泄漏的原因有哪些？
**答案**：
内存泄漏是指程序中已动态分配的堆内存由于某种原因程序未释放或无法释放，造成系统内存的浪费，导致程序运行速度减慢甚至系统崩溃等严重后果。

Node.js中内存泄漏的原因：
- **全局变量**：全局变量不会被垃圾回收
- **定时器未清理**：setTimeout和setInterval的回调函数如果没有被清理，会导致内存泄漏
- **事件监听器未解绑**：事件监听器如果没有被解绑，会导致内存泄漏
- **闭包引用**：闭包引用了大量数据，导致数据无法被垃圾回收
- **Stream未正确处理**：Stream如果没有正确处理，会导致内存泄漏

### 8. 如何优化Node.js应用的性能？
**答案**：
Node.js应用的性能优化可以从以下几个方面入手：

1. **代码优化**：
   - 使用异步I/O
   - 合理使用缓存
   - 使用Stream处理大文件
   - 避免阻塞事件循环
   - 使用Worker Threads处理CPU密集型操作

2. **服务器优化**：
   - 使用Cluster模块利用多核CPU
   - 使用PM2管理进程
   - 优化数据库查询
   - 使用Redis缓存热点数据
   - 使用CDN加速静态资源加载

3. **内存优化**：
   - 避免内存泄漏
   - 使用内存监控工具
   - 及时清理资源

### 9. 什么是Cluster模块？如何使用Cluster模块？
**答案**：
Cluster模块是Node.js的内置模块，用于创建多个进程，利用多核CPU，提高应用的性能和可靠性。

Cluster模块的工作原理：
- 主进程（master）负责创建和管理子进程
- 子进程（worker）负责处理请求
- 主进程通过IPC（进程间通信）与子进程通信
- 主进程可以将请求分发给子进程

使用Cluster模块的示例：
```javascript
const cluster = require('cluster');
const http = require('http');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
  console.log(`Master ${process.pid} is running`);

  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker, code, signal) => {
    console.log(`worker ${worker.process.pid} died`);
    // 重启子进程
    cluster.fork();
  });
} else {
  // Workers can share any TCP connection
  // In this case it is an HTTP server
  http.createServer((req, res) => {
    res.writeHead(200);
    res.end('Hello World!\n');
  }).listen(8000);

  console.log(`Worker ${process.pid} started`);
}
```

### 10. Node.js中的模块化是如何实现的？
**答案**：
Node.js支持两种模块化规范：CommonJS和ES模块化。

**CommonJS模块化**：
- 使用require()加载模块
- 使用module.exports或exports导出模块
- 同步加载模块
- 每个模块是一个独立的作用域

示例：
```javascript
// module.js
const name = 'Module';

export function sayHello() {
  console.log(`Hello, ${name}!`);
}

module.exports = {
  name,
  sayHello
};

// app.js
const module = require('./module');
console.log(module.name); // Module
module.sayHello(); // Hello, Module!
```

**ES模块化**：
- 需要在package.json中设置"type": "module"，或者使用.mjs扩展名
- 使用import加载模块
- 使用export导出模块
- 异步加载模块
- 支持静态分析

示例：
```javascript
// module.mjs
export const name = 'Module';

export function sayHello() {
  console.log(`Hello, ${name}!`);
}

// app.mjs
import { name, sayHello } from './module.mjs';
console.log(name); // Module
sayHello(); // Hello, Module!
```

### 11. 什么是EventEmitter？如何使用EventEmitter？
**答案**：
EventEmitter是Node.js的事件驱动机制，它是一个类，用于处理事件。EventEmitter的实例可以发射事件和监听事件。

EventEmitter的主要方法：
- **on(event, listener)**：监听事件，可多次触发
- **once(event, listener)**：监听事件，只触发一次
- **emit(event, [...args])**：发射事件
- **off(event, listener)**：移除事件监听器
- **removeAllListeners([event])**：移除所有事件监听器

使用EventEmitter的示例：
```javascript
const EventEmitter = require('events');

class MyEmitter extends EventEmitter {}

const myEmitter = new MyEmitter();

// 监听事件
myEmitter.on('event', (arg1, arg2) => {
  console.log(`Event occurred with args: ${arg1}, ${arg2}`);
});

// 发射事件
myEmitter.emit('event', 'arg1', 'arg2');
```

### 12. Node.js中的process和thread有什么区别？
**答案**：
- **进程**：是程序的执行实例，每个进程有自己独立的内存空间
- **线程**：是进程内的执行单元，共享进程的内存空间

Node.js的特点：
- 主线程是单线程的
- 可以通过Worker Threads创建多个线程
- 可以通过Cluster模块创建多个进程
- 进程之间通过IPC通信
- 线程之间通过SharedArrayBuffer和Atomics通信

进程和线程的区别：
| 特性 | 进程 | 线程 |
|------|------|------|
| 内存空间 | 独立 | 共享 |
| 通信方式 | IPC | 直接共享内存 |
| 上下文切换 | 慢 | 快 |
| 资源占用 | 多 | 少 |
| 稳定性 | 高，一个进程崩溃不影响其他进程 | 低，一个线程崩溃会导致整个进程崩溃 |

## 总结
Node.js是一个基于Chrome V8引擎的JavaScript运行环境，采用事件驱动、非阻塞I/O模型，具有轻量和高效的特点。掌握Node.js的核心概念，如事件循环机制、异步编程、Express和Koa框架、中间件开发、模块化等，对于面试和实际开发都非常重要。同时，了解Node.js的性能优化和内存管理，也能帮助开发者构建高性能、可靠的Node.js应用。