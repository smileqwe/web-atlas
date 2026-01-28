# Vue核心知识

## 1. Vue 2 vs Vue 3 差异

### 核心差异
| 特性 | Vue 2 | Vue 3 |
|------|-------|-------|
| 响应式系统 | Object.defineProperty | Proxy |
| 组件选项 | Options API | Options API + Composition API |
| 模板编译器 | 单一模式 | 支持多个编译模式 |
| 虚拟DOM | 全量更新 | 静态标记 + 按需更新 |
| 构建工具 | Vue CLI | Vite |
| TypeScript支持 | 部分支持 | 原生支持 |
| 性能 | 较好 | 显著提升 |

### Composition API 优势
- 更好的逻辑复用
- 更灵活的代码组织
- 更好的TypeScript支持
- 更小的生产包体积
- 更适合大型应用

## 2. 响应式原理

### Vue 2 响应式原理
- 使用`Object.defineProperty`劫持对象的属性
- 只能监听属性的读取和赋值，无法监听属性的添加和删除
- 无法监听数组的变化（需要重写数组方法）
- 深度监听需要递归遍历对象的所有属性

### Vue 3 响应式原理
- 使用`Proxy`代理整个对象
- 可以监听属性的添加和删除
- 可以监听数组的变化
- 只在访问属性时才会进行深度监听（惰性监听）
- 支持Map、Set等新数据类型

### 响应式系统的核心概念
- **Dep**：依赖收集器，用于存储订阅者
- **Watcher**：订阅者，用于监听数据变化并触发更新
- **Observer**：观察者，用于劫持对象属性
- **Scheduler**：调度器，用于控制更新顺序和频率

## 3. 组件通信

### 组件通信方式
1. **Props/Events**：父组件通过props向子组件传递数据，子组件通过events向父组件发送消息
2. **$refs**：父组件直接访问子组件实例
3. **$parent/$children**：组件之间直接访问父/子组件实例
4. **Provide/Inject**：祖先组件向后代组件传递数据
5. **Vuex/Pinia**：全局状态管理
6. **EventBus**：事件总线，用于任意组件之间的通信
7. **插槽（Slots）**：父组件向子组件传递HTML内容

### 组件通信示例
```vue
<!-- Props/Events -->
<!-- ParentComponent.vue -->
<template>
  <ChildComponent :message="message" @update-message="updateMessage" />
</template>

<script>
export default {
  data() {
    return {
      message: 'Hello'
    }
  },
  methods: {
    updateMessage(newMessage) {
      this.message = newMessage
    }
  }
}
</script>

<!-- ChildComponent.vue -->
<template>
  <div>
    <p>{{ message }}</p>
    <button @click="emitUpdate">Update Message</button>
  </div>
</template>

<script>
export default {
  props: {
    message: {
      type: String,
      required: true
    }
  },
  methods: {
    emitUpdate() {
      this.$emit('update-message', 'Updated Hello')
    }
  }
}
</script>

<!-- Provide/Inject -->
<!-- AncestorComponent.vue -->
<template>
  <div>
    <DescendantComponent />
  </div>
</template>

<script>
export default {
  provide() {
    return {
      theme: 'dark'
    }
  }
}
</script>

<!-- DescendantComponent.vue -->
<template>
  <div :class="theme">
    <p>Current theme: {{ theme }}</p>
  </div>
</template>

<script>
export default {
  inject: ['theme']
}
</script>
```

## 4. Vuex/Pinia状态管理

### Vuex核心概念
- **State**：存储状态
- **Getter**：计算属性
- **Mutation**：修改状态（同步）
- **Action**：异步操作
- **Module**：模块化

### Pinia核心概念
- **State**：存储状态
- **Getter**：计算属性
- **Action**：同步或异步操作
- **Module**：模块化（不需要命名空间）

### Vuex vs Pinia
| 特性 | Vuex | Pinia |
|------|------|-------|
| 模块化 | 需要命名空间 | 自动模块化 |
| TypeScript支持 | 复杂 | 简单 |
| API | 复杂 | 简洁 |
| 开发体验 | 一般 | 优秀 |
| 包体积 | 较大 | 较小 |

## 5. Vue Router路由

### 核心概念
- **路由配置**：定义路由规则
- **路由导航**：页面跳转
- **路由守卫**：路由钩子函数
- **路由参数**：动态路由
- **嵌套路由**：路由嵌套
- **命名路由**：通过名称跳转
- **命名视图**：多个视图对应一个路由

### 路由守卫
1. **全局守卫**：
   - `router.beforeEach`：全局前置守卫
   - `router.beforeResolve`：全局解析守卫
   - `router.afterEach`：全局后置守卫

2. **路由独享守卫**：
   - `beforeEnter`：路由配置中的守卫

3. **组件内守卫**：
   - `beforeRouteEnter`：进入组件前
   - `beforeRouteUpdate`：组件更新前
   - `beforeRouteLeave`：离开组件前

### 路由懒加载
```javascript
const Home = () => import('../views/Home.vue')
const About = () => import('../views/About.vue')

const router = createRouter({
  routes: [
    { path: '/', component: Home },
    { path: '/about', component: About }
  ]
})
```

## 6. 自定义指令和插件开发

### 自定义指令
```vue
<!-- 全局指令 -->
Vue.directive('focus', {
  inserted(el) {
    el.focus()
  }
})

<!-- 局部指令 -->
export default {
  directives: {
    focus: {
      inserted(el) {
        el.focus()
      }
    }
  }
}

<!-- 使用指令 -->
<input v-focus>
```

### 插件开发
```javascript
// plugin.js
export default {
  install(app, options) {
    // 添加全局方法
    app.config.globalProperties.$myMethod = () => {
      console.log('My method')
    }
    
    // 添加全局指令
    app.directive('my-directive', {
      inserted(el) {
        // 指令逻辑
      }
    })
    
    // 提供依赖
    app.provide('my-provide', 'provide value')
  }
}

// main.js
import { createApp } from 'vue'
import App from './App.vue'
import myPlugin from './plugin'

const app = createApp(App)
app.use(myPlugin, { /* 选项 */ })
app.mount('#app')
```

## 7. 性能优化

### 代码层面优化
1. **使用v-if和v-show合理**：
   - v-if：条件渲染，适合不常变化的场景
   - v-show：条件显示，适合频繁变化的场景

2. **使用v-for时添加key**：
   - key应该是唯一的，最好是id
   - 不要使用index作为key

3. **避免在模板中使用复杂表达式**：
   - 使用computed属性替代

4. **使用keep-alive缓存组件**：
   - 适合频繁切换的组件
   - 可以使用include/exclude属性控制缓存范围

5. **避免不必要的重渲染**：
   - 使用v-once渲染静态内容
   - 使用computed属性缓存计算结果
   - 使用shallowRef和shallowReactive避免深度监听

### 构建层面优化
1. **路由懒加载**：减少初始加载时间
2. **组件懒加载**：按需加载组件
3. **Tree Shaking**：移除未使用的代码
4. **代码分割**：将代码分割成多个chunk
5. **压缩代码**：使用terser压缩JavaScript代码
6. **图片优化**：使用适当的图片格式和尺寸

### 运行时优化
1. **虚拟滚动**：处理大量数据列表
2. **防抖和节流**：控制事件触发频率
3. **事件委托**：减少事件监听器数量
4. **合理使用缓存**：缓存计算结果和API请求

## 8. 常见面试题

### 1. 请解释Vue的响应式原理
**答案**：
Vue的响应式原理是指当数据发生变化时，视图会自动更新。Vue 2和Vue 3的响应式原理有所不同：

**Vue 2响应式原理**：
- 使用`Object.defineProperty`劫持对象的属性
- 只能监听属性的读取和赋值，无法监听属性的添加和删除
- 无法监听数组的变化（需要重写数组方法）
- 深度监听需要递归遍历对象的所有属性

**Vue 3响应式原理**：
- 使用`Proxy`代理整个对象
- 可以监听属性的添加和删除
- 可以监听数组的变化
- 只在访问属性时才会进行深度监听（惰性监听）
- 支持Map、Set等新数据类型

响应式系统的核心概念：
- **Dep**：依赖收集器，用于存储订阅者
- **Watcher**：订阅者，用于监听数据变化并触发更新
- **Observer**：观察者，用于劫持对象属性
- **Scheduler**：调度器，用于控制更新顺序和频率

### 2. Vue 2和Vue 3的区别是什么？
**答案**：
Vue 2和Vue 3的主要区别包括：

1. **响应式系统**：Vue 2使用`Object.defineProperty`，Vue 3使用`Proxy`
2. **组件选项**：Vue 3引入了Composition API，与Options API并存
3. **模板编译器**：Vue 3支持多个编译模式，生成更高效的渲染函数
4. **虚拟DOM**：Vue 3使用静态标记和按需更新，性能更好
5. **构建工具**：Vue 3推荐使用Vite，替代了Vue CLI
6. **TypeScript支持**：Vue 3原生支持TypeScript，类型推断更准确
7. **性能**：Vue 3的渲染性能和更新性能都有显著提升
8. **包体积**：Vue 3的生产包体积更小

### 3. 组件通信有哪些方式？
**答案**：
Vue组件通信的方式有：

1. **Props/Events**：父组件通过props向子组件传递数据，子组件通过events向父组件发送消息
2. **$refs**：父组件直接访问子组件实例
3. **$parent/$children**：组件之间直接访问父/子组件实例
4. **Provide/Inject**：祖先组件向后代组件传递数据
5. **Vuex/Pinia**：全局状态管理，适合任意组件之间的通信
6. **EventBus**：事件总线，用于任意组件之间的通信
7. **插槽（Slots）**：父组件向子组件传递HTML内容

### 4. Vuex和Pinia有什么区别？
**答案**：
Vuex和Pinia都是Vue的状态管理库，主要区别包括：

| 特性 | Vuex | Pinia |
|------|------|-------|
| 模块化 | 需要命名空间，配置复杂 | 自动模块化，配置简单 |
| TypeScript支持 | 复杂，需要额外的类型定义 | 简单，原生支持 |
| API | 复杂，需要commit和dispatch | 简洁，直接调用方法 |
| 开发体验 | 一般，需要遵循严格的规则 | 优秀，更符合直觉 |
| 包体积 | 较大 | 较小 |
| 支持的Vue版本 | Vue 2和Vue 3 | 主要支持Vue 3 |

Pinia是Vue 3推荐的状态管理库，提供了更好的开发体验和性能。

### 5. Vue Router的路由守卫有哪些？
**答案**：
Vue Router的路由守卫包括：

1. **全局守卫**：
   - `router.beforeEach`：全局前置守卫，在路由跳转前触发
   - `router.beforeResolve`：全局解析守卫，在所有组件内守卫和异步路由组件被解析后触发
   - `router.afterEach`：全局后置守卫，在路由跳转后触发

2. **路由独享守卫**：
   - `beforeEnter`：在路由配置中定义，只针对当前路由生效

3. **组件内守卫**：
   - `beforeRouteEnter`：在进入组件前触发，此时组件实例还未创建
   - `beforeRouteUpdate`：在组件更新前触发，例如路由参数变化时
   - `beforeRouteLeave`：在离开组件前触发，可以用于确认离开操作

### 6. 如何优化Vue应用的性能？
**答案**：
Vue应用的性能优化可以从以下几个方面入手：

1. **代码层面优化**：
   - 合理使用v-if和v-show
   - 使用v-for时添加唯一的key
   - 避免在模板中使用复杂表达式
   - 使用keep-alive缓存组件
   - 避免不必要的重渲染

2. **构建层面优化**：
   - 路由懒加载
   - 组件懒加载
   - Tree Shaking
   - 代码分割
   - 压缩代码
   - 图片优化

3. **运行时优化**：
   - 虚拟滚动
   - 防抖和节流
   - 事件委托
   - 合理使用缓存

4. **响应式系统优化**：
   - 使用shallowRef和shallowReactive避免深度监听
   - 使用markRaw跳过响应式转换
   - 使用toRaw获取原始对象

5. **第三方库优化**：
   - 按需引入第三方库
   - 使用CDN加载大型库
   - 替换重型库为轻量级库

### 7. 什么是Vue的生命周期？
**答案**：
Vue的生命周期是指组件从创建到销毁的整个过程，包括以下阶段：

**Vue 2生命周期钩子**：
- `beforeCreate`：实例创建前，数据和事件还未初始化
- `created`：实例创建后，数据和事件已初始化，但DOM还未生成
- `beforeMount`：DOM挂载前，模板已编译，但还未挂载到DOM上
- `mounted`：DOM挂载后，可以访问DOM元素
- `beforeUpdate`：数据更新前，DOM还未更新
- `updated`：数据更新后，DOM已更新
- `beforeDestroy`：实例销毁前，可以做一些清理工作
- `destroyed`：实例销毁后，所有事件监听器和子组件已被移除

**Vue 3生命周期钩子**：
- `setup`：组件初始化前，替代beforeCreate和created
- `onBeforeMount`：替代beforeMount
- `onMounted`：替代mounted
- `onBeforeUpdate`：替代beforeUpdate
- `onUpdated`：替代updated
- `onBeforeUnmount`：替代beforeDestroy
- `onUnmounted`：替代destroyed
- `onErrorCaptured`：捕获组件错误
- `onRenderTracked`：跟踪渲染依赖
- `onRenderTriggered`：触发渲染更新

### 8. 什么是Vue的虚拟DOM？
**答案**：
虚拟DOM是Vue的核心概念之一，它是一个轻量级的JavaScript对象，用于描述真实DOM的结构。Vue通过虚拟DOM来优化DOM操作，提高性能。

虚拟DOM的工作原理：
1. 当数据发生变化时，Vue会生成新的虚拟DOM树
2. 与旧的虚拟DOM树进行比较，找出差异（diff算法）
3. 只将差异部分更新到真实DOM上

虚拟DOM的优势：
- 减少DOM操作，提高性能
- 跨平台，支持SSR和Weex等
- 抽象DOM操作，简化开发
- 支持组件化开发

### 9. 什么是Vue的diff算法？
**答案**：
Vue的diff算法是用于比较新旧虚拟DOM树差异的算法，它的核心思想是：

1. **同层比较**：只比较同一层级的节点，不跨层级比较
2. **节点类型不同**：直接替换节点
3. **节点类型相同**：比较节点的属性和子节点
4. **使用key优化**：通过key标识节点，提高比较效率

Vue 3的diff算法进一步优化，使用静态标记和按需更新，只比较动态节点，性能更好。

### 10. 什么是Vue的单向数据流？
**答案**：
Vue的单向数据流是指数据只能从父组件流向子组件，子组件不能直接修改父组件传递的数据。如果子组件需要修改数据，应该通过事件向父组件发送消息，由父组件来修改数据。

单向数据流的优势：
- 数据流向清晰，便于调试和维护
- 避免数据混乱，提高代码的可预测性
- 便于实现时间旅行等高级功能

### 11. 什么是Vue的mixin？
**答案**：
Vue的mixin是一种复用组件选项的方式，它允许将多个组件共享的选项提取到一个单独的对象中，然后在组件中通过`mixins`选项引入。

mixin的使用示例：
```javascript
// myMixin.js
export default {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}

// MyComponent.vue
<template>
  <div>
    <p>{{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script>
import myMixin from './myMixin'

export default {
  mixins: [myMixin]
}
</script>
```

mixin的问题：
- 命名冲突
- 隐式依赖
- 难以追踪数据来源
- 不支持TypeScript

Vue 3推荐使用Composition API替代mixin，提供更好的逻辑复用方式。

### 12. 什么是Vue的自定义指令？
**答案**：
Vue的自定义指令是一种扩展HTML元素功能的方式，它允许开发者定义自己的指令，用于操作DOM元素。

自定义指令的钩子函数：
- `created`：指令绑定到元素前触发
- `beforeMount`：指令绑定到元素后，DOM挂载前触发
- `mounted`：DOM挂载后触发
- `beforeUpdate`：元素更新前触发
- `updated`：元素更新后触发
- `beforeUnmount`：指令解绑前触发
- `unmounted`：指令解绑后触发

自定义指令的使用示例：
```javascript
// 全局指令
app.directive('focus', {
  mounted(el) {
    el.focus()
  }
})

// 局部指令
export default {
  directives: {
    focus: {
      mounted(el) {
        el.focus()
      }
    }
  }
}

// 使用指令
<input v-focus>
```

## 总结
Vue是一款优秀的前端框架，具有响应式系统、组件化开发、虚拟DOM等核心特性。Vue 3引入了Composition API，提供了更好的逻辑复用和TypeScript支持。掌握Vue的核心概念和原理，对于面试和实际开发都非常重要。