# 微信小程序知识

## 1. 小程序架构

### 1.1 小程序的基本结构
微信小程序采用了**双线程**架构，主要包含以下两个线程：

1. **渲染线程**：
   - 负责页面渲染，包括WXML模板和WXSS样式
   - 运行在WebView中
   - 与逻辑线程隔离，通过通信桥进行数据交换

2. **逻辑线程**：
   - 负责JavaScript代码执行
   - 运行在单独的JSCore中
   - 处理业务逻辑、数据请求等

### 1.2 小程序的文件结构
一个典型的小程序项目包含以下文件类型：

| 文件类型 | 作用 |
|---------|------|
| .json | 配置文件，包括全局配置、页面配置和组件配置 |
| .wxml | 页面结构模板，类似于HTML |
| .wxss | 页面样式表，类似于CSS，扩展了rpx单位 |
| .js | 页面逻辑文件，处理页面的生命周期和业务逻辑 |
| .wxs | 小程序脚本语言，用于WXML中进行数据处理 |

### 1.3 小程序的运行机制
1. **启动阶段**：
   - 冷启动：首次打开或小程序被销毁后重新打开
   - 热启动：小程序切换到后台，一段时间后重新打开

2. **页面生命周期**：
   - 从页面加载到页面卸载的整个过程
   - 包括onLoad、onShow、onReady、onHide、onUnload等生命周期函数

3. **组件生命周期**：
   - 从组件创建到组件销毁的整个过程
   - 包括created、attached、ready、moved、detached等生命周期函数

## 2. 生命周期

### 2.1 页面生命周期
| 生命周期函数 | 触发时机 | 作用 |
|------------|---------|------|
| onLoad | 页面加载时触发，只触发一次 | 初始化数据，获取页面参数 |
| onShow | 页面显示时触发，每次页面切换都会触发 | 刷新数据，恢复页面状态 |
| onReady | 页面初次渲染完成时触发，只触发一次 | 获取DOM节点，初始化第三方库 |
| onHide | 页面隐藏时触发，如切换到其他页面或小程序后台 | 保存页面状态，清理定时器 |
| onUnload | 页面卸载时触发，如返回上一页或关闭小程序 | 清理资源，取消订阅 |
| onPullDownRefresh | 下拉刷新时触发 | 刷新页面数据 |
| onReachBottom | 上拉触底时触发 | 加载更多数据 |
| onShareAppMessage | 用户点击分享时触发 | 自定义分享内容 |
| onResize | 页面尺寸变化时触发（仅在小程序框架支持时） | 处理屏幕旋转等场景 |

### 2.2 组件生命周期
| 生命周期函数 | 触发时机 | 作用 |
|------------|---------|------|
| created | 组件实例创建时触发，只触发一次 | 初始化数据，设置初始属性 |
| attached | 组件挂载到页面节点树时触发 | 获取组件实例，初始化DOM操作 |
| ready | 组件初次渲染完成时触发 | 获取DOM节点，初始化第三方库 |
| moved | 组件移动到新的节点树时触发 | 处理组件位置变化 |
| detached | 组件从页面节点树移除时触发 | 清理资源，取消订阅 |
| error | 组件发生错误时触发 | 错误处理，上报日志 |

## 3. 组件化开发

### 3.1 自定义组件
小程序支持自定义组件，允许开发者将页面拆分为多个可复用的组件。

**组件的创建**：
1. 创建组件目录（通常在components目录下）
2. 编写组件的.json、.wxml、.wxss、.js文件
3. 在页面的.json文件中注册组件

**组件的使用**：
```json
// page.json
{
  "usingComponents": {
    "my-component": "/components/my-component/my-component"
  }
}
```

```html
<!-- page.wxml -->
<my-component prop1="value1" bind:custom-event="handleEvent"></my-component>
```

### 3.2 组件通信
组件通信的主要方式：

1. **属性传递**：父组件通过属性向子组件传递数据
2. **事件传递**：子组件通过事件向父组件发送消息
3. **selectComponent**：父组件通过ID或类名获取子组件实例
4. **getRelationNodes**：组件通过关系获取关联组件实例
5. **globalData**：通过全局数据进行通信
6. **状态管理库**：如mobx-miniprogram、miniprogram-redux等

### 3.3 组件的属性和方法
- **properties**：组件的对外属性，用于接收父组件传递的数据
- **data**：组件的内部数据，用于渲染页面
- **methods**：组件的方法，用于处理业务逻辑
- **observers**：属性监听器，用于监听属性变化
- **lifetimes**：组件的生命周期函数
- **pageLifetimes**：组件所在页面的生命周期函数

## 4. 小程序与H5的差异

| 特性 | 微信小程序 | H5 |
|------|-----------|----|
| 运行环境 | 微信客户端（双线程架构） | 浏览器 |
| 开发语言 | WXML、WXSS、JavaScript | HTML、CSS、JavaScript |
| 渲染机制 | 基于WebView渲染，逻辑与渲染分离 | 浏览器直接渲染 |
| API支持 | 微信提供的原生API | 浏览器API |
| 性能 | 启动速度快，渲染性能好 | 依赖浏览器性能，启动较慢 |
| 缓存机制 | 本地缓存、会话缓存、全局数据 | Cookie、LocalStorage、SessionStorage |
| 调试工具 | 微信开发者工具 | 浏览器开发者工具 |
| 发布流程 | 需要微信审核，发布到小程序平台 | 部署到服务器即可 |
| 访问限制 | 需要通过微信搜索或扫码访问 | 可以通过URL直接访问 |
| 功能限制 | 受微信平台限制，如不能跳转外部链接 | 功能较为自由 |

## 5. 性能优化

### 5.1 启动优化
1. **减少代码包体积**：
   - 移除无用代码和资源
   - 压缩代码和资源
   - 按需加载代码

2. **预加载数据**：
   - 在app.js中预加载公共数据
   - 使用wx.loadFontFace预加载字体

3. **优化页面加载顺序**：
   - 优先加载首屏内容
   - 延迟加载非首屏内容

### 5.2 渲染优化
1. **减少WXML节点数量**：
   - 避免嵌套过深的节点结构
   - 使用条件渲染（wx:if）替代隐藏（hidden）

2. **优化WXSS样式**：
   - 避免使用复杂的选择器
   - 减少样式文件的大小

3. **使用virtual-list**：
   - 对于长列表，使用虚拟列表减少DOM节点数量
   - 只渲染可视区域内的列表项

4. **避免频繁更新数据**：
   - 合并多次setData调用
   - 避免在onPageScroll中频繁setData

### 5.3 网络优化
1. **使用HTTP/2**：
   - 支持多路复用，减少连接数
   - 头部压缩，减少数据传输量

2. **缓存API请求**：
   - 对于不经常变化的数据，使用缓存
   - 设置合理的缓存过期时间

3. **使用WebSocket**：
   - 对于实时数据，使用WebSocket替代轮询
   - 减少HTTP请求次数

4. **图片优化**：
   - 使用合适的图片格式（如WebP）
   - 压缩图片大小
   - 使用cdn加速

### 5.4 内存优化
1. **及时清理定时器**：
   - 在页面卸载时清理所有定时器
   - 避免定时器泄漏

2. **释放DOM节点**：
   - 及时移除动态创建的DOM节点
   - 避免DOM节点泄漏

3. **减少全局变量**：
   - 避免使用过多的全局变量
   - 及时释放不再使用的变量

4. **优化第三方库**：
   - 按需引入第三方库
   - 移除未使用的库

## 6. 常见API

### 6.1 网络请求API
- **wx.request**：发起HTTP请求
- **wx.uploadFile**：上传文件
- **wx.downloadFile**：下载文件
- **wx.connectSocket**：创建WebSocket连接

### 6.2 界面交互API
- **wx.showToast**：显示消息提示框
- **wx.showLoading**：显示加载提示框
- **wx.showModal**：显示模态对话框
- **wx.showActionSheet**：显示操作菜单
- **wx.navigateTo**：跳转到新页面
- **wx.redirectTo**：重定向到新页面
- **wx.switchTab**：切换tabBar页面
- **wx.navigateBack**：返回上一页

### 6.3 设备API
- **wx.getSystemInfo**：获取设备信息
- **wx.getNetworkType**：获取网络类型
- **wx.getLocation**：获取地理位置
- **wx.startAccelerometer**：开始监听加速度
- **wx.startCompass**：开始监听罗盘

### 6.4 媒体API
- **wx.chooseImage**：选择图片
- **wx.previewImage**：预览图片
- **wx.startRecord**：开始录音
- **wx.playVoice**：播放语音
- **wx.chooseVideo**：选择视频

### 6.5 存储API
- **wx.setStorage**：设置本地缓存
- **wx.getStorage**：获取本地缓存
- **wx.removeStorage**：移除本地缓存
- **wx.clearStorage**：清除本地缓存
- **wx.setStorageSync**：同步设置本地缓存
- **wx.getStorageSync**：同步获取本地缓存

## 7. 状态管理

### 7.1 小程序的状态管理方案
1. **globalData**：
   - 小程序内置的全局数据管理方式
   - 适合简单的全局状态管理
   - 缺点：缺乏状态监听和更新机制

2. **mobx-miniprogram**：
   - 基于MobX的状态管理库
   - 支持响应式数据更新
   - 适合中等复杂度的应用

3. **miniprogram-redux**：
   - 基于Redux的状态管理库
   - 支持单向数据流
   - 适合复杂应用

4. **自定义状态管理**：
   - 基于发布-订阅模式实现
   - 适合简单的组件间通信

### 7.2 使用mobx-miniprogram示例
```javascript
// store.js
import { observable, action } from 'mobx-miniprogram'

export const store = observable({
  // 状态
  count: 0,
  
  // 计算属性
  get doubleCount() {
    return this.count * 2
  },
  
  // 方法
  increment: action(function() {
    this.count++
  }),
  
  decrement: action(function() {
    this.count--
  })
})
```

```javascript
// page.js
import { createStoreBindings } from 'mobx-miniprogram-bindings'
import { store } from '../../store'

Page({
  onLoad() {
    this.storeBindings = createStoreBindings(this, {
      store,
      fields: ['count', 'doubleCount'],
      actions: ['increment', 'decrement']
    })
  },
  
  onUnload() {
    this.storeBindings.destroyStoreBindings()
  },
  
  handleIncrement() {
    this.increment()
  },
  
  handleDecrement() {
    this.decrement()
  }
})
```

## 8. 常见面试题

### 1. 微信小程序的双线程架构是什么？
**答案**：
微信小程序采用了双线程架构，主要包含以下两个线程：

1. **渲染线程**：
   - 负责页面渲染，包括WXML模板和WXSS样式
   - 运行在WebView中
   - 与逻辑线程隔离，通过通信桥进行数据交换

2. **逻辑线程**：
   - 负责JavaScript代码执行
   - 运行在单独的JSCore中
   - 处理业务逻辑、数据请求等

双线程架构的优势：
- 提高了小程序的安全性，逻辑代码无法直接操作DOM
- 优化了渲染性能，渲染和逻辑分离
- 便于微信客户端进行统一管理和监控

### 2. 小程序的生命周期函数有哪些？
**答案**：
小程序的生命周期函数包括页面生命周期和组件生命周期：

**页面生命周期**：
- `onLoad`：页面加载时触发，只触发一次
- `onShow`：页面显示时触发，每次页面切换都会触发
- `onReady`：页面初次渲染完成时触发，只触发一次
- `onHide`：页面隐藏时触发，如切换到其他页面或小程序后台
- `onUnload`：页面卸载时触发，如返回上一页或关闭小程序
- `onPullDownRefresh`：下拉刷新时触发
- `onReachBottom`：上拉触底时触发
- `onShareAppMessage`：用户点击分享时触发

**组件生命周期**：
- `created`：组件实例创建时触发，只触发一次
- `attached`：组件挂载到页面节点树时触发
- `ready`：组件初次渲染完成时触发
- `moved`：组件移动到新的节点树时触发
- `detached`：组件从页面节点树移除时触发
- `error`：组件发生错误时触发

### 3. 小程序与H5有什么区别？
**答案**：
小程序与H5的主要区别包括：

| 特性 | 微信小程序 | H5 |
|------|-----------|----|
| 运行环境 | 微信客户端（双线程架构） | 浏览器 |
| 开发语言 | WXML、WXSS、JavaScript | HTML、CSS、JavaScript |
| 渲染机制 | 基于WebView渲染，逻辑与渲染分离 | 浏览器直接渲染 |
| API支持 | 微信提供的原生API | 浏览器API |
| 性能 | 启动速度快，渲染性能好 | 依赖浏览器性能，启动较慢 |
| 缓存机制 | 本地缓存、会话缓存、全局数据 | Cookie、LocalStorage、SessionStorage |
| 调试工具 | 微信开发者工具 | 浏览器开发者工具 |
| 发布流程 | 需要微信审核，发布到小程序平台 | 部署到服务器即可 |

### 4. 小程序的组件通信方式有哪些？
**答案**：
小程序的组件通信方式主要有：

1. **属性传递**：父组件通过属性向子组件传递数据
2. **事件传递**：子组件通过事件向父组件发送消息
3. **selectComponent**：父组件通过ID或类名获取子组件实例
4. **getRelationNodes**：组件通过关系获取关联组件实例
5. **globalData**：通过全局数据进行通信
6. **状态管理库**：如mobx-miniprogram、miniprogram-redux等

### 5. 如何优化小程序的性能？
**答案**：
小程序的性能优化可以从以下几个方面入手：

1. **启动优化**：
   - 减少代码包体积
   - 预加载数据
   - 优化页面加载顺序

2. **渲染优化**：
   - 减少WXML节点数量
   - 优化WXSS样式
   - 使用virtual-list处理长列表
   - 避免频繁更新数据

3. **网络优化**：
   - 使用HTTP/2
   - 缓存API请求
   - 使用WebSocket
   - 优化图片加载

4. **内存优化**：
   - 及时清理定时器
   - 释放DOM节点
   - 减少全局变量
   - 优化第三方库

### 6. 小程序的setData方法有什么注意事项？
**答案**：
使用setData方法时需要注意以下几点：

1. **避免频繁调用**：
   - 频繁调用setData会导致性能问题
   - 应该合并多次setData调用

2. **避免在onPageScroll中调用**：
   - onPageScroll会频繁触发，在其中调用setData会导致性能问题
   - 可以使用节流或防抖优化

3. **避免设置过大的数据**：
   - setData的数据会通过通信桥传递，过大的数据会影响性能
   - 应该只设置必要的数据

4. **使用局部更新**：
   - 对于数组或对象，可以使用下标或属性名进行局部更新
   - 例如：setData({ 'array[0]': 1 })

5. **避免在循环中调用**：
   - 在循环中调用setData会导致多次通信
   - 应该先构建数据，然后一次性调用setData

### 7. 小程序的缓存机制有哪些？
**答案**：
小程序的缓存机制主要包括：

1. **本地缓存**：
   - 使用wx.setStorage/wx.getStorage等API进行存储
   - 存储容量限制为10MB
   - 数据持久化存储，除非手动清除

2. **会话缓存**：
   - 小程序切换到后台，一段时间后会被销毁
   - 存储在内存中的数据会丢失

3. **全局数据**：
   - 通过app.js中的globalData进行存储
   - 存储在内存中，小程序销毁后会丢失

4. **云开发存储**：
   - 使用云开发的存储能力进行数据存储
   - 适合存储大量数据或需要跨设备访问的数据

### 8. 小程序的路由跳转方式有哪些？
**答案**：
小程序的路由跳转方式主要有：

1. **wx.navigateTo**：
   - 保留当前页面，跳转到应用内的某个页面
   - 可以通过wx.navigateBack返回原页面
   - 最多可以打开10层页面

2. **wx.redirectTo**：
   - 关闭当前页面，跳转到应用内的某个页面
   - 无法返回原页面

3. **wx.switchTab**：
   - 跳转到tabBar页面，并关闭其他所有非tabBar页面
   - 只能跳转到tabBar中定义的页面

4. **wx.reLaunch**：
   - 关闭所有页面，跳转到应用内的某个页面
   - 可以跳转到任意页面

5. **wx.navigateBack**：
   - 返回上一页或指定页面
   - 通过delta参数指定返回的层数

### 9. 小程序的自定义组件如何创建和使用？
**答案**：
创建和使用自定义组件的步骤：

1. **创建组件目录**：
   - 在components目录下创建组件文件夹
   - 包含.json、.wxml、.wxss、.js文件

2. **配置组件**：
   ```json
   // component.json
   {
     "component": true
   }
   ```

3. **编写组件逻辑**：
   ```javascript
   // component.js
   Component({
     properties: {
       // 组件属性
       prop1: {
         type: String,
         value: 'default value'
       }
     },
     
     data: {
       // 组件内部数据
     },
     
     methods: {
       // 组件方法
       onTap() {
         this.triggerEvent('customEvent', { data: 'value' })
       }
     }
   })
   ```

4. **在页面中注册组件**：
   ```json
   // page.json
   {
     "usingComponents": {
       "my-component": "/components/my-component/my-component"
     }
   }
   ```

5. **在页面中使用组件**：
   ```html
   <!-- page.wxml -->
   <my-component prop1="value" bind:custom-event="handleEvent"></my-component>
   ```

### 10. 小程序的云开发是什么？
**答案**：
小程序的云开发是微信提供的一套完整的后端解决方案，包括：

1. **云函数**：
   - 在云端运行的JavaScript函数
   - 无需搭建服务器，直接调用
   - 支持Node.js环境

2. **云数据库**：
   - 基于MongoDB的NoSQL数据库
   - 支持JSON格式数据存储
   - 提供丰富的查询和更新API

3. **云存储**：
   - 用于存储图片、音频、视频等文件
   - 自动生成CDN链接
   - 支持文件的上传、下载和删除

4. **云调用**：
   - 直接在云函数中调用微信API
   - 无需配置复杂的权限
   - 支持多种微信服务，如模板消息、订阅消息等

云开发的优势：
- 无需搭建服务器
- 无需管理数据库
- 无需配置域名和HTTPS
- 开发效率高，成本低

### 11. 小程序的WXS是什么？
**答案**：
WXS（WeiXin Script）是小程序的脚本语言，用于在WXML中进行数据处理。

WXS的特点：
- 与JavaScript语法类似，但有一些差异
- 运行在渲染线程中，不影响逻辑线程
- 可以直接在WXML中调用
- 适合处理简单的数据转换和计算

WXS的使用示例：
```wxs
// utils.wxs
var formatPrice = function(price) {
  return '¥' + (price / 100).toFixed(2)
}

module.exports = {
  formatPrice: formatPrice
}
```

```html
<!-- page.wxml -->
<wxs src="../../utils/utils.wxs" module="utils"></wxs>
<view>{{ utils.formatPrice(1990) }}</view> <!-- 输出：¥19.90 -->
```

### 12. 小程序的分包加载是什么？
**答案**：
小程序的分包加载是指将小程序的代码包分割成多个包，按需加载，减少初始加载时间。

分包加载的优势：
- 减少初始加载时间
- 提高小程序的启动速度
- 支持更大的代码包体积

分包加载的配置：
```json
// app.json
{
  "pages": [
    "pages/index/index",
    "pages/logs/logs"
  ],
  "subpackages": [
    {
      "root": "packageA",
      "pages": [
        "pages/cat/cat",
        "pages/dog/dog"
      ]
    },
    {
      "root": "packageB",
      "pages": [
        "pages/apple/apple",
        "pages/banana/banana"
      ]
    }
  ]
}
```

分包加载的注意事项：
- 主包体积不能超过2MB
- 单个分包体积不能超过2MB
- 所有分包体积总和不能超过20MB
- 分包之间不能直接引用资源，需要通过主包或使用绝对路径

## 总结
微信小程序是一种全新的应用形态，具有启动速度快、用户体验好、开发成本低等优势。掌握小程序的架构、生命周期、组件化开发、性能优化等核心知识点，对于面试和实际开发都非常重要。同时，了解小程序与H5的差异、状态管理、云开发等内容，也能帮助开发者更好地开发高质量的小程序应用。