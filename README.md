## 🚀 电机性能测试系统 - 上位机配置驱动架构设计说明
> 核心理念：将"做什么"（配置）和"怎么做"（逻辑）彻底分离

### 1、架构设计思想
#### 1.1 核心设计理念：配置驱动开发（Configuration-Driven Development）
```
┌─────────────────────────────────────────────────────────────┐
│                     配置驱动架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  配置层（What）          处理层（How）         业务层（Use）  │
│  ─────────              ───────────           ───────────    │
│                                                               │
│  TestFieldsConfig  →    WidgetHelper    →    RWParams        │
│  定义字段结构           通用处理逻辑          调用通用方法     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**核心思想**：

- ***配置层**：声明式定义“做什么”（字段、规则、映射关系）
- **处理层**：通用化实现“怎么做”（创建、填充、保存、判定）
- **业务层**：最简化调用“用什么”（1行调用，0配置）


#### 1.2 四大设计原则

##### 1.2.1 DRY 原则（Don't Repeat Yourself）

```python
# 通用方法 + 配置驱动
def init_generic_widgets(test_name):
    config = get_config(test_name)
    create_widgets(config)
```

##### 1.2.2 单一职责原则（Single Responsibility Principle）
```python
# 配置文件：只定义字段结构
TEST_FIELDS_CONFIG = {
    'testA': {
        'param_config_fields': [...],
        # 不包含任何处理逻辑
    }
}

# 工具类：只负责通用操作
class WidgetHelper:
    @staticmethod
    def create_widgets(config): ...
    @staticmethod
    def fill_widgets(config): ...

# 业务类：只负责调用
class BusinessHandler:
    def init_widgets(self, test_name):
        WidgetHelper.create_widgets(test_name)
```

##### 1.2.3 开闭原则（Open-Closed Principle）
```python
# ✅ 对扩展开放：新增测试类型只需添加配置
TEST_FIELDS_CONFIG['newTest'] = {
    'param_config_fields': [...],
}

# ✅ 对修改关闭：无需改动通用逻辑或业务调用代码
````

##### 1.2.4 数据驱动原则（Data-Driven）

```python
config = get_config('testA')

# 控件由配置决定
for field in config['param_config_fields']:
    create_widget(field)

# 映射关系由配置决定
for field in config['param_config_fields']:
    map_data(field['name'], field['db_key'])

# 判定规则由配置决定
for rule in config['judgment_rules']:
    perform_check(rule)
```