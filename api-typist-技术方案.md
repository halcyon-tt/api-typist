# api-typist 技术方案

## 1. 定位

**前后端 API 契约运行时** — 不是 ORM，不是状态管理，而是前后端数据交换的类型安全桥梁。

核心解决两个痛点：
1. 前端重复定义类型 + 手写字段映射
2. 前后端字段命名风格不一致（snake_case ↔ camelCase）

## 2. 设计原则

- **只做契约映射，不做业务逻辑** — 没有钩子、没有中间件、没有事件
- **一个装饰器解决问题** — 只有 `@Column`，没有 `@Expose` `@Exclude` `@Transform`
- **零配置即可用** — 命名转换自动完成，不需要手动指定每个字段的后端名
- **渐进式** — 运行时核心可独立使用，CLI 工具按需引入

## 3. 整体架构

```
api-typist/
├── 运行时核心（@api-typist/core）
│   ├── TypeBase          # 基类：fromJSON / toJSON
│   ├── @Column            # 装饰器：元数据收集
│   ├── naming             # 命名策略：camel ↔ snake
│   └── type-coercion      # 类型强转：string→number、timestamp→Date
│
└── CLI 工具（@api-typist/cli）（二期）
    ├── pull               # 从 Swagger/YApi 生成 DTO class
    ├── diff               # 对比 DTO 和接口文档差异
    └── adapters           # 数据源适配：Swagger / YApi / Apifox
```

## 4. 核心 API 设计

### 4.1 @Column 装饰器

```typescript
interface ColumnOptions {
  name?: string                    // 自定义后端字段名（不传则自动 camelToSnake）
  default?: any | (() => any)      // 默认值（函数形式避免引用共享）
  childType?: new () => TypeBase  // 嵌套类型（对象或数组元素）
  type?: 'number' | 'boolean' | 'string' | 'date'  // 强制类型转换
}

function Column(options?: ColumnOptions): PropertyDecorator
```

**设计决策：**
- `name` 绝大多数情况不需要传，自动转换覆盖 99% 场景
- `default` 支持函数形式，`() => []` 避免多个实例共享同一数组引用
- `childType` 只需要指定类引用，反序列化时自动递归
- `type` 处理后端返回类型不一致的情况（如数字返回为字符串）

### 4.2 TypeBase 基类

```typescript
abstract class TypeBase {
  /**
   * 后端 JSON → 前端类型安全实例
   * 自动完成：snake_case → camelCase、默认值填充、嵌套类型递归、类型强转
   */
  static fromJSON<T extends TypeBase>(
    this: new () => T,
    data: Record<string, any>
  ): T

  /**
   * 前端实例 → 后端 JSON
   * 自动完成：camelCase → snake_case、嵌套对象递归序列化、过滤 undefined
   */
  toJSON(): Record<string, any>

  /**
   * 浅克隆，返回新实例
   */
  clone(): this

  /**
   * 合并部分字段，返回新实例
   */
  merge(partial: Partial<this>): this
}
```

**设计决策：**
- `toJSON()` 而不是 `getObjectSerializable()`，命名更简洁且符合 JS 惯例（JSON.stringify 会自动调用）
- `fromJSON` 是静态方法，通过 `this` 类型推断返回具体子类类型
- `clone` / `merge` 返回新实例，保持不可变风格
- 没有 `beforeSerialize` / `afterDeserialize` 钩子 — 不属于契约层职责

### 4.3 命名策略

```typescript
// 内置策略
type NamingStrategy = 'snakeCase' | 'camelCase' | 'pascalCase'

// 全局配置（可选，默认 snake ↔ camel）
configure({
  backendNaming: 'snakeCase',   // 后端字段风格
  frontendNaming: 'camelCase',  // 前端字段风格
})
```

**设计决策：**
- 默认 `snake_case ↔ camelCase`，覆盖绝大部分场景
- 全局配置一次，不需要每个字段单独指定
- 支持 `pascalCase` 应对 C# 后端等场景

### 4.4 类型强转

```typescript
// 后端返回 "123"，前端自动转为 number
@Column({ type: 'number' })
public price!: number

// 后端返回 timestamp 1715664000，前端自动转为 Date
@Column({ type: 'date' })
public createTime!: Date

// 后端返回 0/1，前端自动转为 boolean
@Column({ type: 'boolean' })
public isActive!: boolean
```

**设计决策：**
- 只支持四种目标类型：`number` `boolean` `string` `date`
- 不支持自定义转换函数 — 那是业务逻辑，不属于契约层
- 转换失败时赋默认值而不是抛异常（`NaN → 0`、无效日期 → `null`）

## 5. CLI 工具设计（二期）

### 5.1 配置文件

```json
// api-typist.config.json
{
  "source": {
    "type": "swagger",            // swagger | yapi | apifox
    "url": "https://api.xxx.com/v2/api-docs",
    "token": ""                   // YApi/Apifox 需要
  },
  "output": {
    "dir": "src/dto",             // 输出目录
    "fileNaming": "kebab-case"    // 文件命名风格
  }
}
```

### 5.2 命令

```bash
# 初始化配置文件
npx api-typist init

# 从接口文档生成 DTO
npx api-typist pull
npx api-typist pull --filter "Order*"     # 只生成匹配的模型

# 对比差异
npx api-typist diff
# 输出：
# ✓ OrderDTO          同步
# ⚠ UserDTO           后端新增字段: phone_number
# ✗ ProductDTO        后端删除字段: old_price
```

### 5.3 数据源适配器接口

```typescript
interface SourceAdapter {
  // 拉取所有 schema 定义
  fetchSchemas(): Promise<Map<string, SchemaDefinition>>
}

interface SchemaDefinition {
  name: string
  properties: Map<string, PropertyDefinition>
}

interface PropertyDefinition {
  name: string          // 后端字段名
  type: string          // string | number | boolean | object | array
  required: boolean
  ref?: string          // 引用其他 schema
  items?: PropertyDefinition  // 数组元素类型
}
```

## 6. 项目结构

```
api-typist/
├── packages/
│   ├── core/                        # 运行时核心
│   │   ├── src/
│   │   │   ├── index.ts             # 统一导出
│   │   │   ├── type-base.ts          # TypeBase 基类
│   │   │   ├── decorators/
│   │   │   │   └── column.ts        # @Column 装饰器 + 元数据
│   │   │   ├── naming/
│   │   │   │   ├── strategies.ts    # 命名转换函数
│   │   │   │   └── cache.ts         # 转换结果缓存
│   │   │   ├── coercion/
│   │   │   │   └── type-coercion.ts # 类型强转逻辑
│   │   │   └── config.ts            # 全局配置
│   │   ├── __tests__/
│   │   │   ├── type-base.test.ts
│   │   │   ├── column.test.ts
│   │   │   ├── naming.test.ts
│   │   │   └── coercion.test.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── cli/                         # CLI 工具（二期）
│       ├── src/
│       │   ├── index.ts             # CLI 入口
│       │   ├── commands/
│       │   │   ├── init.ts
│       │   │   ├── pull.ts
│       │   │   └── diff.ts
│       │   ├── adapters/
│       │   │   ├── swagger.ts
│       │   │   ├── yapi.ts
│       │   │   └── apifox.ts
│       │   └── generator/
│       │       └── dto-generator.ts
│       ├── __tests__/
│       ├── package.json
│       └── tsconfig.json
│
├── package.json                     # monorepo 根配置
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── README.md
```

## 7. 技术选型

| 依赖 | 用途 | 说明 |
|---|---|---|
| reflect-metadata | 装饰器元数据存储 | peerDependency，使用方自行安装 |
| tsup | 构建打包 | devDependency，零配置 CJS+ESM+DTS |
| vitest | 单元测试 | devDependency |
| commander | CLI 命令解析（二期） | cli 包 dependency |
| pnpm | monorepo 管理 | 管理 core + cli 两个包 |

## 8. 构建产物

```bash
# core 包
dist/
├── index.js          # CJS
├── index.mjs         # ESM
└── index.d.ts        # 类型声明

# 构建命令
tsup src/index.ts --format cjs,esm --dts --clean
```

### package.json 关键配置

```json
{
  "name": "@anthropic/api-typist",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.js",
      "types": "./dist/index.d.ts"
    }
  },
  "peerDependencies": {
    "reflect-metadata": "^0.1.13 || ^0.2.0"
  }
}
```

## 9. 完整使用示例

```typescript
import 'reflect-metadata'
import { TypeBase, Column } from 'api-typist'

// 定义嵌套类型
class Address extends TypeBase {
  @Column()
  public cityName!: string        // ← 自动映射 city_name

  @Column()
  public zipCode!: string         // ← 自动映射 zip_code
}

// 定义主 DTO
class OrderDetail extends TypeBase {
  @Column()
  public orderId!: string         // ← 自动映射 order_id

  @Column()
  public userName!: string        // ← 自动映射 user_name

  @Column({ type: 'number' })
  public totalPrice!: number      // ← 后端返回 "299.99" 自动转 number

  @Column({ type: 'date' })
  public createTime!: Date        // ← 后端返回 timestamp 自动转 Date

  @Column({ default: () => [] })
  public tags!: string[]          // ← 后端没传时默认空数组

  @Column({ childType: Address })
  public address!: Address        // ← 嵌套对象自动递归

  @Column({ childType: Address })
  public addressList!: Address[]  // ← 嵌套数组自动递归
}

// ===== 反序列化：后端 → 前端 =====
const apiResponse = {
  order_id: '12345',
  user_name: '张三',
  total_price: '299.99',
  create_time: 1715664000000,
  address: { city_name: '北京', zip_code: '100000' },
  address_list: [
    { city_name: '上海', zip_code: '200000' },
    { city_name: '深圳', zip_code: '518000' },
  ]
}

const order = OrderDetail.fromJSON(apiResponse)
// order.orderId       → '12345'
// order.userName      → '张三'
// order.totalPrice    → 299.99 (number)
// order.createTime    → Date 对象
// order.tags          → []
// order.address       → Address 实例，address.cityName → '北京'
// order.addressList   → [Address, Address]

// ===== 序列化：前端 → 后端 =====
const params = order.toJSON()
// {
//   order_id: '12345',
//   user_name: '张三',
//   total_price: 299.99,
//   create_time: 1715664000000,  // Date → timestamp
//   address: { city_name: '北京', zip_code: '100000' },
//   address_list: [...]
// }

// ===== 克隆与合并 =====
const updated = order.merge({ userName: '李四' })
// updated.userName → '李四'，order.userName → '张三'（原实例不变）
```

## 10. 分期计划

### 一期：运行时核心（~400 行源码 + ~300 行测试）

| 模块 | 代码量 | 内容 |
|---|---|---|
| @Column 装饰器 | ~50 行 | 元数据收集、ColumnOptions 定义 |
| 命名转换 | ~30 行 | camelToSnake / snakeToCamel + 缓存 |
| 类型强转 | ~80 行 | number / boolean / string / date 转换 |
| TypeBase | ~150 行 | fromJSON / toJSON / clone / merge |
| 全局配置 | ~30 行 | configure() + 默认配置 |
| 导出入口 | ~10 行 | index.ts 统一导出 |
| 单元测试 | ~300 行 | 覆盖各模块 + 边界情况 |
| 构建配置 | ~50 行 | tsconfig / package.json / tsup |

### 二期：CLI 工具（~700 行源码 + ~200 行测试）

| 模块 | 代码量 | 内容 |
|---|---|---|
| CLI 入口 + init | ~80 行 | commander 配置 + 初始化 config |
| pull 命令 | ~200 行 | 解析 schema → 生成 DTO class 文件 |
| diff 命令 | ~150 行 | 对比 DTO 和 schema 差异 |
| 数据源适配器 | ~150 行 | Swagger / YApi / Apifox |
| 代码生成模板 | ~100 行 | DTO class 文件模板 |
| 测试 | ~200 行 | 生成结果 + diff 结果校验 |

## 11. 与 class-transformer 的差异总结

| 维度 | class-transformer | api-typist |
|---|---|---|
| 定位 | 通用序列化框架 | API 契约运行时 |
| 装饰器 | 10+ 个 | 1 个 (@Column) |
| 命名转换 | 手动 @Transform | 自动，零配置 |
| 学习成本 | 读文档半小时 | 5 分钟 |
| 代码生成 | 无 | CLI pull（二期） |
| 契约检测 | 无 | CLI diff（二期） |
| 包大小 | ~50KB | 目标 <10KB |
