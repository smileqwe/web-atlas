# JavaScript基础知识

## 核心知识点

### 1. 原型链
- JavaScript是基于原型的语言，每个对象都有一个原型对象
- 对象可以从原型继承属性和方法
- 原型链是由对象的原型组成的链式结构，用于属性查找
- `__proto__`属性指向对象的原型，`prototype`属性是函数特有的，指向其原型对象

### 2. 闭包
- 闭包是指有权访问另一个函数作用域中变量的函数
- 闭包可以访问外部函数的变量，即使外部函数已经执行完毕
- 闭包的应用场景：模块化、私有变量、函数柯里化

### 3. 异步编程
- JavaScript是单线程语言，异步编程是处理耗时操作的关键
- 异步编程的发展：回调函数 → Promise → async/await
- Event Loop：JavaScript的事件循环机制，用于处理异步操作
- 宏任务(macro task)和微任务(micro task)：不同类型的异步任务

### 4. ES6+新特性
- 块级作用域(let/const)
- 箭头函数
- 模板字符串
- 解构赋值
- 扩展运算符
- 类(class)
- 模块化(import/export)
- Promise
- async/await
- 迭代器和生成器
- 集合数据类型(Map/Set/WeakMap/WeakSet)

### 5. DOM操作
- 选择元素：`querySelector`, `querySelectorAll`, `getElementById`, `getElementsByClassName`
- 创建元素：`createElement`, `createTextNode`
- 修改元素：`innerHTML`, `textContent`, `setAttribute`, `style`
- 事件处理：`addEventListener`, `removeEventListener`

### 6. BOM
- 浏览器对象模型，包含与浏览器窗口交互的对象
- `window`对象：全局对象，包含`document`, `location`, `navigator`, `history`等
- `location`对象：包含当前URL信息
- `navigator`对象：包含浏览器信息
- `history`对象：包含浏览器历史记录

## 常见面试题

### 1. 请解释JavaScript的原型链
**答案**：
JavaScript的原型链是实现继承的机制。每个对象都有一个原型对象，对象可以从原型继承属性和方法。当访问一个对象的属性或方法时，如果对象本身没有该属性或方法，JavaScript会沿着原型链向上查找，直到找到该属性或方法或者到达原型链的末尾(null)。

原型链的关键概念：
- `__proto__`属性：指向对象的原型
- `prototype`属性：函数特有的属性，指向其原型对象
- `constructor`属性：指向创建对象的构造函数

示例：
```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function() {
  console.log(`Hello, ${this.name}!`);
};

const person = new Person('Alice');
person.sayHello(); // Hello, Alice!

console.log(person.__proto__ === Person.prototype); // true
console.log(Person.prototype.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__); // null
```

### 2. 什么是闭包？闭包有哪些应用场景？
**答案**：
闭包是指有权访问另一个函数作用域中变量的函数。当一个函数定义在另一个函数内部时，内部函数可以访问外部函数的变量，即使外部函数已经执行完毕。

闭包的应用场景：
- 模块化：创建私有变量和方法，避免全局污染
- 函数柯里化：将接受多个参数的函数转换为接受单个参数的函数
- 防抖和节流：控制函数的执行频率
- 维持变量状态：在异步操作中保存变量的状态

示例：
```javascript
// 模块化
function createCounter() {
  let count = 0;
  return {
    increment: function() {
      count++;
      return count;
    },
    decrement: function() {
      count--;
      return count;
    }
  };
}

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.decrement()); // 1
```

### 3. 请解释JavaScript的事件循环机制
**答案**：
JavaScript的事件循环(Event Loop)是处理异步操作的机制，因为JavaScript是单线程语言，需要通过事件循环来处理并发任务。

事件循环的基本流程：
1. 执行同步代码，将异步任务加入相应的队列
2. 同步代码执行完毕后，检查微任务队列
3. 执行所有微任务，直到微任务队列为空
4. 执行一个宏任务
5. 重复步骤2-4

宏任务和微任务的类型：
- 宏任务(macro task)：setTimeout, setInterval, setImmediate, I/O, UI渲染
- 微任务(micro task)：Promise.then, Promise.catch, Promise.finally, process.nextTick, MutationObserver

示例：
```javascript
console.log('1');

setTimeout(() => {
  console.log('2');
}, 0);

Promise.resolve().then(() => {
  console.log('3');
});

console.log('4');

// 输出顺序：1, 4, 3, 2
```

### 4. let, const和var有什么区别？
**答案**：
| 特性 | var | let | const |
|------|-----|-----|-------|
| 作用域 | 函数作用域 | 块级作用域 | 块级作用域 |
| 变量提升 | 有 | 无 | 无 |
| 重复声明 | 允许 | 不允许 | 不允许 |
| 重新赋值 | 允许 | 允许 | 不允许 |
| 初始值 | 可选 | 可选 | 必须 |

- var声明的变量具有函数作用域，存在变量提升，可以重复声明和重新赋值
- let声明的变量具有块级作用域，不存在变量提升，不允许重复声明，但可以重新赋值
- const声明的变量具有块级作用域，不存在变量提升，不允许重复声明和重新赋值，必须初始化

### 5. 箭头函数和普通函数有什么区别？
**答案**：
箭头函数和普通函数的主要区别：
- 语法更简洁
- 没有自己的`this`，继承外部作用域的`this`
- 没有`arguments`对象
- 不能作为构造函数使用，不能使用`new`关键字
- 没有`prototype`属性

示例：
```javascript
// 普通函数
function add(a, b) {
  return a + b;
}

// 箭头函数
const add = (a, b) => a + b;

// this的区别
const obj = {
  name: 'Alice',
  sayHello1: function() {
    console.log(`Hello, ${this.name}!`); // Hello, Alice!
  },
  sayHello2: () => {
    console.log(`Hello, ${this.name}!`); // Hello, undefined!
  }
};
```

### 6. 请解释Promise的三种状态
**答案**：
Promise有三种状态：
- **Pending(进行中)**：初始状态，既不是成功也不是失败
- **Fulfilled(已成功)**：操作成功完成
- **Rejected(已失败)**：操作失败

Promise的状态一旦改变，就不会再变。状态改变的两种方式：
- 从Pending变为Fulfilled
- 从Pending变为Rejected

Promise的链式调用：
```javascript
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

### 7. async/await和Promise有什么关系？
**答案**：
async/await是基于Promise的语法糖，使异步代码看起来更像同步代码。

- async函数返回一个Promise对象
- await关键字只能在async函数内部使用，用于等待Promise对象的解析
- await会暂停async函数的执行，直到Promise对象解析完成
- async/await可以使用try/catch来处理错误

示例：
```javascript
async function fetchData() {
  try {
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

fetchData();
```

### 8. 什么是事件委托？有什么好处？
**答案**：
事件委托是指将事件监听器添加到父元素，而不是每个子元素上。当子元素触发事件时，事件会冒泡到父元素，父元素的事件监听器会处理该事件。

事件委托的好处：
- 减少事件监听器的数量，提高性能
- 可以处理动态添加的子元素
- 简化代码，提高可维护性

示例：
```javascript
// 事件委托
const ul = document.querySelector('ul');
ul.addEventListener('click', (e) => {
  if (e.target.tagName === 'LI') {
    console.log(`Clicked on ${e.target.textContent}`);
  }
});
```

### 9. 什么是防抖和节流？有什么区别？
**答案**：
防抖(Debounce)和节流(Throttle)是两种控制函数执行频率的技术。

- **防抖**：在事件触发n秒后才执行函数，如果在n秒内又触发了事件，则重新计时。
  - 应用场景：搜索框输入、窗口大小调整、按钮点击等

- **节流**：在一段时间内，只允许函数执行一次。
  - 应用场景：滚动事件、鼠标移动事件、游戏中的射击等

示例：
```javascript
// 防抖
function debounce(func, delay) {
  let timer;
  return function() {
    clearTimeout(timer);
    timer = setTimeout(() => func.apply(this, arguments), delay);
  };
}

// 节流
function throttle(func, delay) {
  let lastTime = 0;
  return function() {
    const now = Date.now();
    if (now - lastTime >= delay) {
      func.apply(this, arguments);
      lastTime = now;
    }
  };
}
```

### 10. 请解释JavaScript的执行上下文
**答案**：
执行上下文是JavaScript代码执行的环境，包含以下内容：

- **变量对象**：包含变量、函数声明和函数参数
- **作用域链**：用于查找变量和函数的链式结构
- **this**：指向当前执行上下文的对象

执行上下文的类型：
- **全局执行上下文**：默认的执行上下文，全局代码执行时创建
- **函数执行上下文**：函数调用时创建
- **Eval执行上下文**：eval函数执行时创建

执行上下文的生命周期：
1. **创建阶段**：创建变量对象、建立作用域链、确定this指向
2. **执行阶段**：执行代码，变量赋值、函数调用
3. **销毁阶段**：执行上下文出栈，等待垃圾回收

### 11. 请解释作用域和作用域链
**答案**：
- **作用域**：变量和函数的可访问范围，决定了代码块中变量和函数的可见性。
  - 全局作用域：整个程序都可以访问
  - 函数作用域：函数内部可以访问
  - 块级作用域：ES6引入，由`{}`包裹的代码块

- **作用域链**：由当前作用域和所有父级作用域的变量对象组成的链式结构，用于变量和函数的查找。
  - 当访问一个变量时，JavaScript会先在当前作用域查找，如果找不到，就会沿着作用域链向上查找，直到找到该变量或者到达全局作用域。

示例：
```javascript
const globalVar = 'global';

function outer() {
  const outerVar = 'outer';
  
  function inner() {
    const innerVar = 'inner';
    console.log(innerVar); // inner
    console.log(outerVar); // outer
    console.log(globalVar); // global
  }
  
  inner();
}

outer();
```

### 12. 什么是深拷贝和浅拷贝？如何实现深拷贝？
**答案**：
- **浅拷贝**：只复制对象的第一层属性，对于嵌套对象，只复制引用。
  - 实现方式：`Object.assign()`, 扩展运算符(`...`), `Array.prototype.slice()`, `Array.prototype.concat()`

- **深拷贝**：复制对象的所有层级属性，包括嵌套对象。
  - 实现方式：
    1. JSON序列化/反序列化：`JSON.parse(JSON.stringify(obj))`
    2. 递归拷贝
    3. 使用第三方库：如Lodash的`_.cloneDeep()`

示例：
```javascript
// 浅拷贝
const obj1 = { a: 1, b: { c: 2 } };
const obj2 = { ...obj1 };
obj2.b.c = 3;
console.log(obj1.b.c); // 3

// 深拷贝
const obj3 = { a: 1, b: { c: 2 } };
const obj4 = JSON.parse(JSON.stringify(obj3));
obj4.b.c = 3;
console.log(obj3.b.c); // 2

// 递归实现深拷贝
function deepClone(obj) {
  if (obj === null || typeof obj !== 'object') {
    return obj;
  }
  
  if (obj instanceof Date) {
    return new Date(obj.getTime());
  }
  
  if (obj instanceof Array) {
    return obj.map(item => deepClone(item));
  }
  
  if (typeof obj === 'object') {
    const clonedObj = {};
    for (const key in obj) {
      if (obj.hasOwnProperty(key)) {
        clonedObj[key] = deepClone(obj[key]);
      }
    }
    return clonedObj;
  }
}
```

## 总结
JavaScript是前端开发的核心语言，掌握好原型链、闭包、异步编程、ES6+新特性等核心概念对于面试和实际开发都非常重要。同时，熟悉DOM操作和BOM也是前端开发的必备技能。