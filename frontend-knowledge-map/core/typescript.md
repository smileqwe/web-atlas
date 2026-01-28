# TypeScript知识

## 1. TypeScript的基本概念

### 1.1 TypeScript是什么？
TypeScript是JavaScript的超集，它扩展了JavaScript的语法，添加了静态类型系统。TypeScript可以编译成纯JavaScript，在任何浏览器、Node.js环境或JavaScript引擎中运行。

### 1.2 TypeScript的特点
- **静态类型**：在编译时检查类型错误
- **面向对象**：支持类、接口、继承、多态等面向对象特性
- **类型推断**：自动推断变量类型，减少类型标注
- **JS兼容**：完全兼容JavaScript，可以直接使用JavaScript代码
- **工具支持**：强大的IDE支持，如VS Code
- **渐进式**：可以逐步将JavaScript项目迁移到TypeScript

### 1.3 TypeScript的应用场景
- **大型应用**：适合开发大型、复杂的应用
- **团队开发**：提高代码的可维护性和可读性
- **库开发**：为库提供类型定义
- **前端框架**：Angular、Vue 3等框架推荐使用TypeScript
- **Node.js开发**：提高Node.js应用的质量

## 2. 类型系统

### 2.1 基本类型
TypeScript支持以下基本类型：

| 类型 | 描述 | 示例 |
|------|------|------|
| `number` | 数字类型，包括整数和浮点数 | `let age: number = 18` |
| `string` | 字符串类型 | `let name: string = 'Alice'` |
| `boolean` | 布尔类型 | `let isActive: boolean = true` |
| `null` | 空值类型 | `let nullValue: null = null` |
| `undefined` | 未定义类型 | `let undefinedValue: undefined = undefined` |
| `symbol` | 符号类型，唯一且不可变 | `let symbolValue: symbol = Symbol('key')` |
| `bigint` | 大整数类型 | `let bigintValue: bigint = 100n` |

### 2.2 复合类型
TypeScript支持以下复合类型：

#### 2.2.1 数组
```typescript
// 方式1：类型[]
let numbers: number[] = [1, 2, 3];

// 方式2：Array<类型>
let strings: Array<string> = ['a', 'b', 'c'];
```

#### 2.2.2 元组
```typescript
// 元组：固定长度和类型的数组
let tuple: [string, number] = ['a', 1];
tuple[0] = 'b'; // 正确
tuple[1] = 2; // 正确
tuple[2] = 'c'; // 错误，超出长度
```

#### 2.2.3 对象
```typescript
// 对象类型
let person: {
  name: string;
  age: number;
  isActive?: boolean; // 可选属性
} = {
  name: 'Alice',
  age: 18
};
```

#### 2.2.4 联合类型
```typescript
// 联合类型：可以是多种类型中的一种
let value: string | number;
value = 'a'; // 正确
value = 1; // 正确
value = true; // 错误
```

#### 2.2.5 交叉类型
```typescript
// 交叉类型：同时具有多种类型的特性
interface A {
  a: number;
}

interface B {
  b: string;
}

let ab: A & B = {
  a: 1,
  b: 'b'
};
```

#### 2.2.6 字面量类型
```typescript
// 字面量类型：具体的值
let direction: 'up' | 'down' | 'left' | 'right';
direction = 'up'; // 正确
direction = 'top'; // 错误

let status: 0 | 1;
status = 0; // 正确
status = 2; // 错误
```

### 2.3 类型断言
类型断言用于告诉编译器变量的实际类型：

```typescript
// 方式1：as语法
let someValue: any = 'this is a string';
let strLength: number = (someValue as string).length;

// 方式2：尖括号语法
let someValue: any = 'this is a string';
let strLength: number = (<string>someValue).length;
```

### 2.4 类型推断
TypeScript会自动推断变量的类型，不需要显式标注：

```typescript
let name = 'Alice'; // 推断为string类型
let age = 18; // 推断为number类型
let isActive = true; // 推断为boolean类型
```

## 3. 接口与类型别名

### 3.1 接口
接口用于定义对象的结构，描述对象的形状：

```typescript
interface Person {
  name: string;
  age: number;
  isActive?: boolean; // 可选属性
  readonly id: string; // 只读属性
  sayHello(): void; // 方法
}

let person: Person = {
  id: '1',
  name: 'Alice',
  age: 18,
  sayHello() {
    console.log(`Hello, ${this.name}!`);
  }
};

person.id = '2'; // 错误，只读属性
```

### 3.2 类型别名
类型别名用于给类型起一个新的名称：

```typescript
type Name = string;
type Age = number;
type Person = {
  name: Name;
  age: Age;
};

let person: Person = {
  name: 'Alice',
  age: 18
};
```

### 3.3 接口与类型别名的区别
| 特性 | 接口 | 类型别名 |
|------|------|----------|
| 扩展 | 可以使用extends关键字扩展 | 可以使用&交叉类型扩展 |
| 合并 | 同名接口会自动合并 | 同名类型别名会报错 |
| 实现 | 可以被类实现 | 不能被类实现 |
| 类型 | 只能描述对象类型 | 可以描述任意类型 |
| 计算属性 | 支持 | 支持 |

## 4. 泛型

### 4.1 泛型的基本概念
泛型允许在定义函数、接口或类时不指定具体类型，而是在使用时指定类型：

```typescript
// 泛型函数
function identity<T>(value: T): T {
  return value;
}

let result1 = identity<string>('Hello'); // 明确指定类型
let result2 = identity(123); // 类型推断

// 泛型接口
interface GenericIdentityFn<T> {
  (arg: T): T;
}

let myIdentity: GenericIdentityFn<number> = identity;

// 泛型类
class GenericNumber<T> {
  zeroValue: T;
  add: (x: T, y: T) => T;
}

let myGenericNumber = new GenericNumber<number>();
myGenericNumber.zeroValue = 0;
myGenericNumber.add = function(x, y) { return x + y; };
```

### 4.2 泛型约束
泛型约束用于限制泛型的类型范围：

```typescript
// 接口约束
interface Lengthwise {
  length: number;
}

function loggingIdentity<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);
  return arg;
}

loggingIdentity('abc'); // 正确
loggingIdentity([1, 2, 3]); // 正确
loggingIdentity(123); // 错误，number没有length属性

// 类型参数约束
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

let obj = { a: 1, b: 2, c: 3 };
getProperty(obj, 'a'); // 正确
getProperty(obj, 'd'); // 错误，obj没有d属性
```

### 4.3 泛型默认类型
泛型默认类型允许为泛型参数设置默认值：

```typescript
function createArray<T = string>(length: number, value: T): T[] {
  let result: T[] = [];
  for (let i = 0; i < length; i++) {
    result[i] = value;
  }
  return result;
}

let stringArray = createArray(3, 'a'); // string[]
let numberArray = createArray<number>(3, 1); // number[]
```

## 5. 装饰器

### 5.1 装饰器的基本概念
装饰器是一种特殊类型的声明，可以附加到类、方法、属性或参数上，用于修改类的行为。装饰器使用`@expression`语法，其中`expression`必须是一个函数。

### 5.2 装饰器的类型
TypeScript支持以下装饰器：

#### 5.2.1 类装饰器
类装饰器应用于类的构造函数，用于修改或替换类的定义：

```typescript
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

@sealed
class Greeter {
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
  greet() {
    return `Hello, ${this.greeting}`;
  }
}
```

#### 5.2.2 方法装饰器
方法装饰器应用于方法的属性描述符，用于修改或替换方法的定义：

```typescript
function enumerable(value: boolean) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    descriptor.enumerable = value;
  };
}

class Greeter {
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
  
  @enumerable(false)
  greet() {
    return `Hello, ${this.greeting}`;
  }
}
```

#### 5.2.3 属性装饰器
属性装饰器应用于属性，用于修改属性的定义：

```typescript
function configurable(value: boolean) {
  return function (target: any, propertyKey: string) {
    const descriptor: PropertyDescriptor = {
      configurable: value
    };
    return descriptor;
  };
}

class Greeter {
  @configurable(false)
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
  greet() {
    return `Hello, ${this.greeting}`;
  }
}
```

#### 5.2.4 参数装饰器
参数装饰器应用于函数参数，用于修改参数的定义：

```typescript
function required(target: any, propertyKey: string, parameterIndex: number) {
  console.log(`Parameter at index ${parameterIndex} is required`);
}

class Greeter {
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
  greet(@required name: string) {
    return `Hello, ${name}, ${this.greeting}`;
  }
}
```

### 5.3 装饰器工厂
装饰器工厂是一个函数，返回一个装饰器函数，用于传递参数：

```typescript
function log(message: string) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    const originalMethod = descriptor.value;
    descriptor.value = function (...args: any[]) {
      console.log(`${message}: ${propertyKey} called with ${args}`);
      const result = originalMethod.apply(this, args);
      console.log(`${message}: ${propertyKey} returned ${result}`);
      return result;
    };
    return descriptor;
  };
}

class Greeter {
  greeting: string;
  constructor(message: string) {
    this.greeting = message;
  }
  
  @log('GREETER')
  greet(name: string) {
    return `Hello, ${name}, ${this.greeting}`;
  }
}
```

## 6. 高级类型

### 6.1 交叉类型
交叉类型用于合并多个类型的特性：

```typescript
interface A {
  a: number;
}

interface B {
  b: string;
}

let ab: A & B = {
  a: 1,
  b: 'b'
};
```

### 6.2 联合类型
联合类型用于表示值可以是多种类型中的一种：

```typescript
let value: string | number;
value = 'a'; // 正确
value = 1; // 正确
value = true; // 错误
```

### 6.3 类型保护
类型保护用于在运行时检查类型，确保类型安全：

```typescript
// typeof类型保护
function isString(value: any): value is string {
  return typeof value === 'string';
}

// instanceof类型保护
class Animal {
  name: string;
  constructor(name: string) {
    this.name = name;
  }
}

class Dog extends Animal {
  bark() {
    console.log('Woof!');
  }
}

function isDog(animal: Animal): animal is Dog {
  return animal instanceof Dog;
}

// in类型保护
interface Cat {
  name: string;
  meow(): void;
}

interface Dog {
  name: string;
  bark(): void;
}

function makeSound(animal: Cat | Dog) {
  if ('meow' in animal) {
    animal.meow();
  } else {
    animal.bark();
  }
}
```

### 6.4 映射类型
映射类型用于从现有类型创建新类型：

```typescript
interface Person {
  name: string;
  age: number;
  isActive: boolean;
}

// Readonly：将所有属性变为只读
type ReadonlyPerson = Readonly<Person>;

// Partial：将所有属性变为可选
type PartialPerson = Partial<Person>;

// Required：将所有属性变为必填
type RequiredPerson = Required<Person>;

// Pick：从类型中选择指定属性
type PickPerson = Pick<Person, 'name' | 'age'>;

// Omit：从类型中排除指定属性
type OmitPerson = Omit<Person, 'isActive'>;

// Record：创建键值对类型
type RecordPerson = Record<string, Person>;
```

### 6.5 条件类型
条件类型用于根据条件选择类型：

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false

// 分布式条件类型
type Flatten<T> = T extends Array<infer U> ? U : T;

type C = Flatten<Array<string>>; // string
type D = Flatten<number>; // number
type E = Flatten<Array<number> | string>; // number | string

// Exclude：排除类型
type F = Exclude<string | number | boolean, boolean>; // string | number

// Extract：提取类型
type G = Extract<string | number | boolean, boolean>; // boolean

// NonNullable：排除null和undefined
type H = NonNullable<string | number | null | undefined>; // string | number

// ReturnType：获取函数返回类型
type I = ReturnType<() => string>; // string

// Parameters：获取函数参数类型
type J = Parameters<(a: string, b: number) => void>; // [string, number]
```

## 7. 模块化

### 7.1 模块化的基本概念
TypeScript支持两种模块化规范：CommonJS和ES模块。

### 7.2 ES模块
ES模块是TypeScript默认的模块化规范：

```typescript
// module.ts
export const name = 'Module';

export function sayHello() {
  console.log(`Hello, ${name}!`);
}

export default {
  name,
  sayHello
};

// app.ts
import { name, sayHello } from './module';
import moduleDefault from './module';

console.log(name); // Module
sayHello(); // Hello, Module!
console.log(moduleDefault.name); // Module
moduleDefault.sayHello(); // Hello, Module!
```

### 7.3 CommonJS模块
TypeScript也支持CommonJS模块化规范：

```typescript
// module.ts
const name = 'Module';

function sayHello() {
  console.log(`Hello, ${name}!`);
}

module.exports = {
  name,
  sayHello
};

// app.ts
const module = require('./module');
console.log(module.name); // Module
module.sayHello(); // Hello, Module!
```

### 7.4 类型声明文件
类型声明文件用于为JavaScript库提供类型定义，扩展名为`.d.ts`：

```typescript
// jquery.d.ts
declare module 'jquery' {
  interface JQuery {
    (selector: string): JQuery;
    html(html: string): JQuery;
    on(event: string, handler: () => void): JQuery;
  }
  
  const $: JQuery;
  
  export default $;
}

// app.ts
import $ from 'jquery';

$('#app').html('Hello, World!');
$('#app').on('click', () => {
  console.log('Clicked!');
});
```

## 8. TypeScript与JavaScript的差异

| 特性 | TypeScript | JavaScript |
|------|------------|------------|
| 类型系统 | 静态类型，编译时检查 | 动态类型，运行时检查 |
| 面向对象 | 支持类、接口、继承、多态等 | ES6后支持类和继承 |
| 编译 | 需要编译成JavaScript | 直接在浏览器或Node.js中运行 |
| 工具支持 | 强大的IDE支持 | 较弱的IDE支持 |
| 代码质量 | 更高，减少运行时错误 | 依赖开发者经验 |
| 学习曲线 | 较陡，需要学习类型系统 | 较平缓 |
| 生态 | 逐渐成熟，越来越多的库支持 | 成熟，拥有大量库 |

## 9. 常见面试题

### 1. TypeScript和JavaScript的区别是什么？
**答案**：
TypeScript和JavaScript的主要区别包括：

| 特性 | TypeScript | JavaScript |
|------|------------|------------|
| 类型系统 | 静态类型，编译时检查 | 动态类型，运行时检查 |
| 面向对象 | 支持类、接口、继承、多态等 | ES6后支持类和继承 |
| 编译 | 需要编译成JavaScript | 直接在浏览器或Node.js中运行 |
| 工具支持 | 强大的IDE支持 | 较弱的IDE支持 |
| 代码质量 | 更高，减少运行时错误 | 依赖开发者经验 |
| 学习曲线 | 较陡，需要学习类型系统 | 较平缓 |

### 2. 什么是泛型？泛型有什么好处？
**答案**：
泛型允许在定义函数、接口或类时不指定具体类型，而是在使用时指定类型。

泛型的好处：
- **类型安全**：在编译时检查类型错误
- **代码复用**：可以编写通用的代码，适用于多种类型
- **可读性**：提高代码的可读性和可维护性
- **性能**：避免运行时类型转换

### 3. 接口和类型别名有什么区别？
**答案**：
接口和类型别名的主要区别包括：

| 特性 | 接口 | 类型别名 |
|------|------|----------|
| 扩展 | 可以使用extends关键字扩展 | 可以使用&交叉类型扩展 |
| 合并 | 同名接口会自动合并 | 同名类型别名会报错 |
| 实现 | 可以被类实现 | 不能被类实现 |
| 类型 | 只能描述对象类型 | 可以描述任意类型 |
| 计算属性 | 支持 | 支持 |

### 4. 什么是类型断言？有哪几种方式？
**答案**：
类型断言用于告诉编译器变量的实际类型，允许开发者覆盖编译器的类型推断。

类型断言有两种方式：

1. **as语法**：
   ```typescript
   let someValue: any = 'this is a string';
   let strLength: number = (someValue as string).length;
   ```

2. **尖括号语法**：
   ```typescript
   let someValue: any = 'this is a string';
   let strLength: number = (<string>someValue).length;
   ```

注意：在JSX中只能使用as语法。

### 5. 什么是装饰器？装饰器有哪些类型？
**答案**：
装饰器是一种特殊类型的声明，可以附加到类、方法、属性或参数上，用于修改类的行为。装饰器使用`@expression`语法，其中`expression`必须是一个函数。

装饰器的类型包括：
- **类装饰器**：应用于类的构造函数
- **方法装饰器**：应用于方法的属性描述符
- **属性装饰器**：应用于属性
- **参数装饰器**：应用于函数参数

### 6. 什么是映射类型？常用的映射类型有哪些？
**答案**：
映射类型用于从现有类型创建新类型，它会遍历现有类型的所有属性，并对每个属性应用相同的转换。

常用的映射类型包括：
- **Readonly**：将所有属性变为只读
- **Partial**：将所有属性变为可选
- **Required**：将所有属性变为必填
- **Pick**：从类型中选择指定属性
- **Omit**：从类型中排除指定属性
- **Record**：创建键值对类型

### 7. 什么是条件类型？常用的条件类型有哪些？
**答案**：
条件类型用于根据条件选择类型，它使用`T extends U ? X : Y`语法。

常用的条件类型包括：
- **Exclude**：排除类型
- **Extract**：提取类型
- **NonNullable**：排除null和undefined
- **ReturnType**：获取函数返回类型
- **Parameters**：获取函数参数类型
- **InstanceType**：获取构造函数实例类型

### 8. 什么是类型保护？类型保护有哪些方式？
**答案**：
类型保护用于在运行时检查类型，确保类型安全，允许在条件块中使用特定类型的属性和方法。

类型保护的方式包括：
- **typeof类型保护**：检查值的类型
- **instanceof类型保护**：检查值是否为类的实例
- **in类型保护**：检查对象是否有指定属性
- **自定义类型保护**：返回类型谓词的函数

### 9. TypeScript的编译选项有哪些？
**答案**：
TypeScript的编译选项在tsconfig.json文件中配置，常用的编译选项包括：

- **target**：编译目标JavaScript版本
- **module**：编译目标模块系统
- **lib**：包含的库文件
- **outDir**：输出目录
- **strict**：启用严格模式
- **esModuleInterop**：启用ES模块互操作
- **skipLibCheck**：跳过库类型检查
- **resolveJsonModule**：允许导入JSON文件
- **declaration**：生成类型声明文件
- **sourceMap**：生成源映射文件

### 10. 如何将JavaScript项目迁移到TypeScript？
**答案**：
将JavaScript项目迁移到TypeScript的步骤：

1. **安装TypeScript**：`npm install -D typescript`
2. **创建tsconfig.json文件**：`npx tsc --init`
3. **配置tsconfig.json**：根据项目需求配置编译选项
4. **将.js文件重命名为.ts文件**：可以逐步重命名
5. **添加类型标注**：为变量、函数、类等添加类型标注
6. **处理类型错误**：修复编译过程中出现的类型错误
7. **使用类型声明文件**：为第三方库添加类型声明
8. **更新构建脚本**：修改构建脚本，添加TypeScript编译步骤
9. **测试**：确保迁移后的项目能正常运行

### 11. 什么是类型推断？
**答案**：
类型推断是TypeScript的一个特性，它可以自动推断变量的类型，不需要显式标注。

类型推断的场景：
- **变量初始化**：`let name = 'Alice';` 推断为string类型
- **函数返回值**：`function add(a: number, b: number) { return a + b; }` 推断返回值为number类型
- **上下文推断**：`const numbers = [1, 2, 3];` 推断为number[]类型
- **类型断言**：`let someValue: any = 'this is a string'; let strLength = (someValue as string).length;`

### 12. 什么是命名空间？
**答案**：
命名空间是TypeScript中用于组织代码的一种方式，它可以将相关的代码组织在一起，避免命名冲突。

命名空间的使用：
```typescript
namespace Validation {
  export interface StringValidator {
    isAcceptable(s: string): boolean;
  }
  
  const lettersRegexp = /^[A-Za-z]+$/;
  const numberRegexp = /^[0-9]+$/;
  
  export class LettersOnlyValidator implements StringValidator {
    isAcceptable(s: string) {
      return lettersRegexp.test(s);
    }
  }
  
  export class ZipCodeValidator implements StringValidator {
    isAcceptable(s: string) {
      return s.length === 5 && numberRegexp.test(s);
    }
  }
}

// 使用命名空间
let validator1 = new Validation.LettersOnlyValidator();
let validator2 = new Validation.ZipCodeValidator();
```

注意：命名空间已经被ES模块取代，推荐使用ES模块来组织代码。

## 总结
TypeScript是JavaScript的超集，它扩展了JavaScript的语法，添加了静态类型系统。掌握TypeScript的核心知识点，如类型系统、接口与类型别名、泛型、装饰器、高级类型等，对于面试和实际开发都非常重要。同时，了解TypeScript与JavaScript的差异、模块化、编译选项等内容，也能帮助开发者更好地使用TypeScript。