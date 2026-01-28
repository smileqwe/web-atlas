# Webpack和Vite工程化知识

## 1. Webpack

### 1.1 核心概念
Webpack是一个现代JavaScript应用的静态模块打包器，它会递归地构建一个依赖关系图，包含应用程序需要的每个模块，然后将所有这些模块打包成一个或多个bundle。

#### 1.1.1 Entry
Entry是Webpack构建依赖图的起点，指示Webpack应该从哪个模块开始构建。

```javascript
// webpack.config.js
module.exports = {
  entry: './src/index.js' // 单入口
  // 或
  entry: {
    main: './src/index.js', // 多入口
    vendor: './src/vendor.js'
  }
};
```

#### 1.1.2 Output
Output告诉Webpack在哪里输出它所创建的bundle，以及如何命名这些文件。

```javascript
// webpack.config.js
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js', // 带内容哈希的文件名
    clean: true // 自动清理dist目录
  }
};
```

#### 1.1.3 Loader
Loader让Webpack能够处理非JavaScript文件（如图片、CSS、TypeScript等），将它们转换为Webpack可以处理的有效模块。

```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'] // 从右到左执行
      },
      {
        test: /\.(png|jpe?g|gif)$/,
        type: 'asset/resource' // Webpack 5内置资源模块
      },
      {
        test: /\.ts$/,
        use: 'ts-loader',
        exclude: /node_modules/
      }
    ]
  }
};
```

#### 1.1.4 Plugin
Plugin用于执行范围更广的任务，包括打包优化、资源管理和注入环境变量等。

```javascript
// webpack.config.js
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html'
    }),
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css'
    })
  ]
};
```

#### 1.1.5 Mode
Mode指示Webpack使用相应模式的内置优化。

```javascript
// webpack.config.js
module.exports = {
  mode: 'development' // 或 'production'、'none'
};
```

### 1.2 工作原理
1. **解析配置**：读取webpack.config.js配置文件
2. **入口分析**：从Entry开始，递归分析所有依赖模块
3. **模块转换**：使用相应的Loader转换非JavaScript模块
4. **依赖图构建**：构建所有模块的依赖关系图
5. **代码生成**：根据依赖图生成最终的bundle文件

### 1.3 常见Loader
| Loader | 用途 |
|--------|------|
| `babel-loader` | 转译ES6+代码 |
| `ts-loader` | 转译TypeScript代码 |
| `css-loader` | 处理CSS文件中的`@import`和`url()` |
| `style-loader` | 将CSS注入到DOM中 |
| `MiniCssExtractPlugin.loader` | 将CSS提取为单独的文件 |
| `file-loader` | 处理文件资源（已被Webpack 5的资源模块替代） |
| `url-loader` | 处理文件资源，小文件转为DataURL（已被Webpack 5的资源模块替代） |
| `svg-inline-loader` | 将SVG转为内联HTML |
| `eslint-loader` | 检查JavaScript代码 |

### 1.4 常见Plugin
| Plugin | 用途 |
|--------|------|
| `HtmlWebpackPlugin` | 生成HTML文件 |
| `MiniCssExtractPlugin` | 提取CSS为单独文件 |
| `CleanWebpackPlugin` | 清理dist目录（Webpack 5已内置） |
| `DefinePlugin` | 注入环境变量 |
| `CopyWebpackPlugin` | 复制静态资源 |
| `BundleAnalyzerPlugin` | 分析bundle大小 |
| `HotModuleReplacementPlugin` | 启用热模块替换 |
| `TerserWebpackPlugin` | 压缩JavaScript代码 |
| `OptimizeCssAssetsWebpackPlugin` | 压缩CSS代码 |

### 1.5 性能优化

#### 1.5.1 代码分割
- **入口分割**：多入口配置
- **动态导入**：使用`import()`语法按需加载
- **SplitChunksPlugin**：自动分割公共模块

```javascript
// webpack.config.js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all', // 分割所有类型的chunk
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all'
        }
      }
    }
  }
};
```

#### 1.5.2 懒加载
```javascript
// 动态导入
button.addEventListener('click', async () => {
  const module = await import('./module.js');
  module.default();
});
```

#### 1.5.3 预加载
- **prefetch**：浏览器空闲时预加载
- **preload**：当前页面立即需要的资源

```javascript
// 预fetch
const module = await import(/* webpackPrefetch: true */ './module.js');

// 预load
const module = await import(/* webpackPreload: true */ './module.js');
```

#### 1.5.4 优化解析
```javascript
// webpack.config.js
module.exports = {
  resolve: {
    extensions: ['.js', '.ts', '.vue'], // 自动解析的扩展名
    alias: {
      '@': path.resolve(__dirname, 'src') // 路径别名
    },
    modules: ['node_modules'] // 模块搜索目录
  },
  module: {
    noParse: /jquery|lodash/, // 不解析某些模块
    rules: [/* ... */]
  }
};
```

#### 1.5.5 缓存
```javascript
// webpack.config.js
module.exports = {
  cache: {
    type: 'filesystem' // 使用文件系统缓存
  },
  output: {
    filename: '[name].[contenthash].js' // 内容哈希，实现长效缓存
  }
};
```

## 2. Vite

### 2.1 核心概念
Vite是一种新型前端构建工具，能够显著提升前端开发体验。它主要由两部分组成：
- 一个开发服务器，基于原生ES模块提供了丰富的内建功能
- 一套构建指令，使用Rollup打包代码，输出高度优化的静态资源

### 2.2 工作原理

#### 2.2.1 开发模式
- **ESM优先**：利用浏览器原生ES模块支持，无需打包
- **按需编译**：只编译当前请求的模块
- **HMR**：基于原生ESM的热模块替换，速度极快
- **预构建**：对依赖进行预构建，将CommonJS转为ESM

#### 2.2.2 生产模式
- 使用Rollup进行打包
- 代码分割
- 按需加载
-  tree shaking
- 懒加载

### 2.3 配置文件
Vite使用`vite.config.js`或`vite.config.ts`作为配置文件：

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import path from 'path';

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src')
    }
  },
  server: {
    port: 3000,
    open: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true
      }
    }
  },
  build: {
    outDir: 'dist',
    sourcemap: false,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['vue', 'vue-router', 'pinia']
        }
      }
    }
  }
});
```

### 2.4 插件系统
Vite的插件系统基于Rollup的插件API，同时添加了Vite特有的钩子。

#### 2.4.1 常用插件
- **@vitejs/plugin-vue**：Vue 3单文件组件支持
- **@vitejs/plugin-vue-jsx**：Vue 3 JSX支持
- **@vitejs/plugin-legacy**：生成传统浏览器兼容代码
- **vite-plugin-pwa**：PWA支持
- **vite-plugin-eslint**：ESLint集成
- **vite-plugin-style-import**：按需导入样式

### 2.5 与Webpack的比较

| 特性 | Webpack | Vite |
|------|---------|------|
| 开发模式 | 基于打包，启动慢 | 基于ESM，启动快 |
| HMR | 较慢 | 极快 |
| 构建速度 | 较慢 | 较快（基于Rollup） |
| 配置复杂度 | 较高 | 较低 |
| 生态系统 | 成熟，插件丰富 | 较新，快速发展 |
| 适用场景 | 大型复杂应用 | 现代前端应用，尤其是Vue/React项目 |
| 浏览器支持 | 广泛 | 现代浏览器（开发模式需要ESM支持） |

## 3. 面试题

### 1. Webpack的核心概念有哪些？
**答案**：
Webpack的核心概念包括：

- **Entry**：构建依赖图的起点
- **Output**：输出bundle的位置和命名规则
- **Loader**：处理非JavaScript文件
- **Plugin**：执行更广范围的任务，如打包优化、资源管理等
- **Mode**：指示Webpack使用相应模式的内置优化
- **Chunk**：代码块，由多个模块组成
- **Bundle**：最终输出的文件

### 2. Webpack和Vite的区别是什么？
**答案**：
Webpack和Vite的主要区别包括：

| 特性 | Webpack | Vite |
|------|---------|------|
| 开发模式 | 基于打包，启动慢 | 基于ESM，启动快 |
| HMR | 较慢 | 极快 |
| 构建速度 | 较慢 | 较快（基于Rollup） |
| 配置复杂度 | 较高 | 较低 |
| 生态系统 | 成熟，插件丰富 | 较新，快速发展 |
| 适用场景 | 大型复杂应用 | 现代前端应用，尤其是Vue/React项目 |
| 浏览器支持 | 广泛 | 现代浏览器（开发模式需要ESM支持） |

### 3. Webpack的Loader和Plugin有什么区别？
**答案**：
- **Loader**：用于转换非JavaScript模块，将它们转换为Webpack可以处理的有效模块。Loader在module.rules中配置，执行顺序是从右到左。

- **Plugin**：用于执行范围更广的任务，包括打包优化、资源管理和注入环境变量等。Plugin在plugins中配置，可以在Webpack生命周期的不同阶段执行。

### 4. Vite的工作原理是什么？
**答案**：
Vite的工作原理分为开发模式和生产模式：

**开发模式**：
- 利用浏览器原生ES模块支持，无需打包
- 只编译当前请求的模块，按需编译
- 对依赖进行预构建，将CommonJS转为ESM
- 基于原生ESM的热模块替换，速度极快

**生产模式**：
- 使用Rollup进行打包
- 代码分割
- 按需加载
- Tree shaking
- 懒加载

### 5. 如何优化Webpack的构建速度？
**答案**：
优化Webpack构建速度的方法：

1. **使用更快的构建工具**：如使用Vite替代Webpack
2. **优化解析**：
   - 减少resolve.extensions的长度
   - 配置resolve.alias简化路径
   - 使用noParse跳过某些模块的解析
3. **使用缓存**：
   - 启用cache.type: 'filesystem'
   - 使用cache-loader或hard-source-webpack-plugin
4. **并行构建**：
   - 使用thread-loader启用多线程构建
   - 使用HappyPack（Webpack 4）
5. **减少模块数量**：
   - 按需导入第三方库
   - 移除未使用的代码（Tree shaking）
6. **优化构建目标**：
   - 使用mode: 'production'启用内置优化
   - 配置target: 'web'或'tnode'
7. **使用DllPlugin**：预打包第三方库

### 6. 如何优化Webpack的打包体积？
**答案**：
优化Webpack打包体积的方法：

1. **Tree shaking**：移除未使用的代码
2. **代码分割**：
   - 多入口配置
   - 动态导入
   - SplitChunksPlugin
3. **懒加载**：按需加载模块
4. **预加载**：合理使用prefetch和preload
5. **压缩代码**：
   - TerserWebpackPlugin压缩JavaScript
   - OptimizeCssAssetsWebpackPlugin压缩CSS
   - html-webpack-plugin压缩HTML
6. **使用CDN**：将第三方库托管到CDN
7. **替换重型库**：使用轻量级替代方案
8. **图片优化**：
   - 使用Webpack 5的资源模块
   - 压缩图片
   - 使用WebP格式
   - 懒加载图片

### 7. 什么是Tree shaking？如何实现？
**答案**：
Tree shaking是指移除JavaScript代码中未使用的部分，从而减小打包体积。

实现Tree shaking的条件：
1. 使用ES模块语法（import/export）
2. 启用mode: 'production'
3. 确保代码没有副作用，或使用sideEffects配置

```javascript
// package.json
{
  "sideEffects": false // 整个包没有副作用
  // 或
  "sideEffects": ["*.css", "*.vue"] // 指定有副作用的文件
}
```

### 8. 什么是热模块替换（HMR）？Webpack和Vite的HMR有什么区别？
**答案**：
热模块替换（HMR）是指在应用运行时，修改模块后无需刷新整个页面，只更新修改的部分。

Webpack和Vite的HMR区别：

- **Webpack**：
  - 基于打包后的bundle
  - 需要重新构建修改的模块及其依赖
  - 速度较慢
  - 需要配置HotModuleReplacementPlugin

- **Vite**：
  - 基于原生ES模块
  - 只编译修改的模块
  - 速度极快
  - 内置HMR支持，无需额外配置

### 9. 如何配置Webpack支持TypeScript？
**答案**：
配置Webpack支持TypeScript的步骤：

1. 安装依赖：`npm install -D typescript ts-loader`
2. 创建tsconfig.json文件：`npx tsc --init`
3. 配置webpack.config.js：

```javascript
// webpack.config.js
module.exports = {
  entry: './src/index.ts',
  module: {
    rules: [
      {
        test: /\.ts$/,
        use: 'ts-loader',
        exclude: /node_modules/
      }
    ]
  },
  resolve: {
    extensions: ['.ts', '.js']
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js'
  }
};
```

### 10. Vite如何处理CSS？
**答案**：
Vite对CSS有很好的支持：

1. **CSS预处理器**：内置支持Sass、Less、Stylus，只需安装相应依赖即可使用
2. **CSS Modules**：自动支持，文件命名为`*.module.css`即可
3. **PostCSS**：默认启用，可以通过postcss.config.js配置
4. **CSS提取**：生产模式下自动提取为单独文件
5. **HMR**：CSS修改后立即生效，无需刷新页面

```css
/* style.module.css */
.container {
  color: red;
}
```

```javascript
// 使用CSS Modules
import styles from './style.module.css';

export function Component() {
  return <div className={styles.container}>Hello</div>;
}
```

### 11. 什么是Code Splitting？如何实现？
**答案**：
Code Splitting是指将代码分割成多个bundle，按需加载，从而减小初始加载体积，提高加载速度。

实现Code Splitting的方法：

1. **多入口配置**：
   ```javascript
   module.exports = {
     entry: {
       main: './src/index.js',
       vendor: './src/vendor.js'
     }
   };
   ```

2. **动态导入**：
   ```javascript
   button.addEventListener('click', async () => {
     const module = await import('./module.js');
     module.default();
   });
   ```

3. **SplitChunksPlugin**：
   ```javascript
   module.exports = {
     optimization: {
       splitChunks: {
         chunks: 'all',
         cacheGroups: {
           vendor: {
             test: /[\\/]node_modules[\\/]/,
             name: 'vendors',
             chunks: 'all'
           }
         }
       }
     }
   };
   ```

### 12. 如何配置Vite支持Vue 3？
**答案**：
配置Vite支持Vue 3的步骤：

1. 安装依赖：`npm install -D vite @vitejs/plugin-vue`
2. 创建vite.config.js文件：

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue()]
});
```

3. 创建index.html文件作为入口：

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vite + Vue</title>
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

4. 创建src/main.js文件：

```javascript
import { createApp } from 'vue';
import App from './App.vue';

createApp(App).mount('#app');
```

### 13. Webpack的构建流程是什么？
**答案**：
Webpack的构建流程包括：

1. **初始化**：读取配置文件，创建Compiler实例
2. **编译**：
   - 从Entry开始，递归分析所有依赖模块
   - 使用Loader转换非JavaScript模块
   - 构建依赖关系图
3. **输出**：
   - 根据依赖图生成Chunk
   - 使用Plugin优化Chunk
   - 将Chunk打包成Bundle
   - 输出到指定目录

### 14. 什么是Loader链？执行顺序是怎样的？
**答案**：
Loader链是指对同一个文件使用多个Loader进行处理。Loader的执行顺序是从右到左，从下到上。

```javascript
// 执行顺序：sass-loader -> css-loader -> style-loader
module.exports = {
  module: {
    rules: [
      {
        test: /\.scss$/,
        use: [
          'style-loader', // 3. 将CSS注入到DOM
          'css-loader',   // 2. 处理CSS中的@import和url()
          'sass-loader'   // 1. 将SCSS转换为CSS
        ]
      }
    ]
  }
};
```

### 15. 如何使用Webpack实现懒加载？
**答案**：
使用Webpack实现懒加载的方法是使用动态导入（`import()`语法），Webpack会自动将动态导入的模块打包成单独的chunk。

```javascript
// 懒加载组件
const LazyComponent = () => import('./LazyComponent.vue');

// 路由懒加载
const router = createRouter({
  routes: [
    {
      path: '/lazy',
      component: () => import('./LazyPage.vue')
    }
  ]
});

// 条件懒加载
button.addEventListener('click', async () => {
  const module = await import('./module.js');
  module.default();
});
```

## 总结
Webpack和Vite是现代前端开发中常用的构建工具，它们各有优缺点。Webpack是一个成熟的打包器，适合各种规模的应用；Vite是一个新型的构建工具，基于ESM和Rollup，提供了更快的开发体验和构建速度。掌握这两种工具的核心概念、工作原理和优化方法，对于面试和实际开发都非常重要。