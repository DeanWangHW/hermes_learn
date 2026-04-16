# 时序建模 Agent 设计方案

> 设计时间: 2026-04-14
> 目标: 以模型构建为中心的时序Agent，支持数据分析、模型构建、部署、定时运维

---

## 一、架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                        时序建模 Agent                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────┐    ┌──────────┐    ┌───────────┐     │
│  │  对话   │───▶│  规划器  │───▶│  工具集   │     │
│  │   层    │    │  (Planner) │   │ (Tools)    │     │
│  └─────────┘    └──────────┘    └───────────┘     │
│                                      │                  │
│              ┌─────────────────────────────▼──────┐      │
│              │       数据处理流水线            │      │
│              │  ┌───┐    ┌─────┐    ┌─────┐│      │
│              │  │加载│───▶│预处理│───▶│质检 ││      │
│              │  └───┘    └─────┘    └─────┘│      │
│              └─────────────────────────────┘      │
│                                      │                  │
│              ┌─────────────────────────────▼──────┐      │
│              │       模型工厂模式             │      │
│              │  ┌─────┐ ┌─────┐ ┌─────┐ │      │
│              │  │ARIMA││Prophet││ LSTM │ │      │
│              │  └─────┘ └─────┘ └─────┘ │      │
│              │       ┌──────┐           │      │
│              │       │TFT...│           │      │
│              │       └──────┘           │      │
│              └─────────────────────────────┘      │
│                                      │                  │
│              ┌─────────────────────────────▼──────┐      │
│              │       评估与回测              │      │
│              │  ┌────────┐ ┌──────────┐│      │
│              │  │滚动回测││  模型对比 ││      │
│              │  └────────┘ └──────────┘│      │
│              └─────────────────────────────┘      │
│                                      │                  │
│              ┌─────────────────────────────▼──────┐      │
│              │       部署与运维              │      │
│              │  ┌─────┐ ┌─────┐ ┌─────┐│      │
│              │  │API服务││Docker││调度器││      │
│              │  └─────┘ └─────┘ └─────┘│      │
│              │       ┌──────────┐        │      │
│              │       │监控告警   │        │      │
│              │       └──────────┘        │      │
│              └─────────────────────────────┘      │
│                                      │                  │
│              ┌─────────────────────────────▼──────┐      │
│              │         知识库与上下文          │      │
│              │  ┌────────┐ ┌──────────┐│      │
│              │  │模型注册││  历史记录││      │
│              │  └────────┘ └──────────┘│      │
│              └─────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、模块分层设计

### 第 1 层：对话与规划层

| 组件 | 职责 | 关键输出 |
|------|------|----------|
| **对话管理器** | 维护对话历史、上下文窗口 | 消息序列 |
| **意图识别** | 理解用户需求类型 | 分析/训练/部署/监控 |
| **规划器** | 将目标分解为任务链 | 任务序列 |
| **执行器** | 按序调用工具 | 执行结果 |

### 第 2 层：数据处理层

| 组件 | 职责 | 输入/输出 |
|------|------|----------|
| **数据加载器** | 统一数据源接入 | CSV/DB/API → DataFrame |
| **特征工程** | 时序特征生成 | 滞动窗口/滞后项/日历特征 |
| **预处理器** | 数据标准化处理 | 缺失值填补/离群值处理/平稳化 |
| **质检器** | 数据质量验证 | 质量报告/异常检测 |

### 第 3 层：模型层

| 组件 | 职责 | 适用场景 |
|------|------|----------|
| **模型工厂** | 模型实例化管理 | 动态选择模型 |
| **统计模型模块** | ARIMA/ARIMAX/ETS | 短序列、强解释性 |
| **机器学习模块** | Prophet/XGBoost-Lag | 中等规模、需外生变量 |
| **深度学习模块** | LSTM/GRU/Transformer/TFT | 大规模、复杂模式 |
| **集成模块** | 多模型加权组合 | 提升稳定性 |

### 第 4 层：评估层

| 组件 | 职责 | 指标 |
|------|------|------|
| **回测引擎** | 滚动窗口验证 | MAPE/RMSE/MASE |
| **交叉验证** | 时间序列交叉验证 | 稳健性评估 |
| **模型对比器** | 多模型横向对比 | 对比报告 |
| **漂移检测** | 预测偏差监控 | 漂移告警 |

### 第 5 层：部署与运维层

| 组件 | 职责 | 能力 |
|------|------|------|
| **模型仓库** | 模型版本管理 | 注册/追溯/回滚 |
| **API 服务** | 预测服务暴露 | 批量预测/健康检查 |
| **容器化** | Docker 打包 | 可移植部署 |
| **调度器** | 定时任务编排 | 重训练/重评估/监控 |
| **监控器** | 运行状态监控 | 性能指标/异常告警 |

### 第 6 层：知识层

| 组件 | 职责 |
|------|------|
| **上下文管理** | 会话级时序上下文 |
| **模型注册表** | 已训练模型元数据 |
| **经验库** | 历史建模决策记录 |
| **文档索引** | 技术文档库（RAG） |

---

## 三、核心工作流程

### 流程 A：新建时序模型

```
用户请求 → 意图识别（"训练模型"）
    ↓
规划器分解任务：
  1. 加载数据
  2. 数据探索与质检
  3. 特征工程
  4. 模型选择建议
  5. 训练模型
  6. 回测评估
  7. 模型保存
    ↓
执行器串行调用工具
    ↓
生成模型报告 + 部署建议
```

### 流程 B：模型对比与优化

```
用户请求 → 意图识别（"对比模型"）
    ↓
规划器分解任务：
  1. 加载历史数据
  2. 指定模型列表（或自动推荐）
  3. 并行训练多个模型
  4. 统一回测评估
  5. 生成对比报告
  6. 推荐/选择最优模型
    ↓
生成对比分析报告
```

### 流程 C：定期重训练与部署

```
定时触发（如每日凌晨）
    ↓
调度器执行：
  1. 获取最新数据
  2. 增量训练或全量重训练
  3. 回测验证性能
  4. 检测性能退化
  5. 如通过：替换生产模型
  6. 记录训练历史
  7. 发送告警/通知
```

### 流程 D：预测服务

```
API 接收预测请求
    ↓
模型仓库加载最新模型
    ↓
执行预测
    ↓
返回预测结果 + 置信区间
    ↓
监控命中日志用于模型漂移检测
```

---

## 四、数据结构设计

### 时序数据契约

```yaml
TimeSeriesData:
  id: str                    # 数据集唯一标识
  raw_df: DataFrame            # 原始数据
  processed_df: DataFrame      # 预处理后的数据
  target_col: str            # 目标列名
  time_col: str              # 时间列名
  frequency: str             # 频率 (D/H/W/M)
  metadata: dict             # 数据元信息
    - source: str
    - date_range: [start, end]
    - granularity: str
  quality_report: dict         # 质检报告
    - missing_rate: float
    - outlier_count: int
    - stationarity: bool
```

### 模型元数据

```yaml
ModelMetadata:
  model_id: str               # 模型唯一标识
  model_type: str             # 模型类型 (arima/lstm/...)
  data_id: str                # 训练数据集 ID
  training_time: datetime      # 训练时间
  parameters: dict            # 模型参数
  metrics: dict               # 评估指标
    - train: {...}
    - test: {...}
  backtest_results: dict      # 回测结果
  status: str                # active/staged/archived
  version: int               # 版本号
  parent_model_id: str       # 父模型 ID (增量训练)
```

### 训练历史记录

```yaml
TrainingHistory:
  run_id: str                # 运行唯一标识
  data_snapshot: dict         # 训练时数据版本
  model_trained: list         # 本次训练的模型
  experiments: list          # 实验记录记录
    - config: dict
    - metrics: dict
    - duration: float
  decisions: list            # 决策记录
    - step: str
    - action: str
    - reasoning: str
```

---

## 五、工具设计

### 数据工具组

| 工具 | 参数 | 功能 |
|------|------|------|
| `load_timeseries` | path/source | 加载时序数据 |
| `explore_data` | df, plot_type | 数据探索可视化 |
| `check_quality` | df | 生成质量报告 |
| `split_data` | df, ratio | 训练/测试分割 |
| `add_features` | df, features | 添加时序特征 |
| `preprocess` | df, operations | 预处理操作链 |

### 建模工具组

| 工具 | 参数 | 功能 |
|------|------|------|
| `create_model` | model_type, params | 创建模型实例 |
| `train_model` | model, df | 训练模型 |
| `predict` | model, steps | 预测未来值 |
| `save_model` | model, path | 保存模型到仓库 |
| `load_model` | model_id | 从仓库加载模型 |
| `compare` | models, df | 模型对比 |

### 评估工具组

| 工具 | 参数 | 功能 |
|------|------|------|
| `backtest` | model, df, window_size | 滚动回测 |
| `calculate_metrics` | y_true, y_pred | 计算评估指标 |
| `detect_drift` | predictions_history | 检测模型漂移 |
| `generate_report` | results | 生成评估报告 |

### 部署工具组

| 工具 | 参数 | 功能 |
|------|------|------|
| `deploy_model` | model_id, env | 部署到环境 |
| `rollback_model` | version | 回滚到旧版本 |
| `register_model` | metadata | 注册到模型仓库 |
| `health_check` | model_id | 模型健康检查 |

### 运维工具组

| 工具 | 参数 | 功能 |
|------|------|------|
| `schedule_training` | cron_expr | 设置定时训练 |
| `schedule_monitoring` | cron_expr | 设置定时监控 |
| `send_alert` | message, channel | 发送告警通知 |
| `check_resources` | - | 检查资源使用 |

---

## 六、技术选型建议

### LLM 选择

| 模型 | 推荐场景 |
|------|----------|
| GPT-4o | 复杂规划、代码生成 |
| Claude Sonnet 3.5 | 推理强、成本敏感 |
| DeepSeek-Coder | 中文友好、编程任务 |

### 核心库选择

| 功能 | 库选择 |
|------|--------|
| 时序统计 | statsmodels, pmdarima |
| 时序 ML | Prophet, sktime |
| 深度学习 | PyTorch, pytorch-forecasting |
| 数据处理 | pandas, numpy |
| 可视化 | matplotlib, plotly |
| API 服务 | FastAPI |
| 调度 | APScheduler |
| 容器化` | Docker, Docker Compose |
| 监控 | Prometheus, Grafana |

---

## 七、部署方案

### 开发环境

```
本地 Python 环境 + Jupyter IDE
- 数据探索
- 模型实验
- 结果可视化
```

### 生产环境

```
Docker 容器集群
┌────────────────────────────────┐
│  Docker Compose / K8s      │
├────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐│
│  │ API 服务 │  │ 调度器  ││
│  └─────────┘  └─────────┘│
│  ┌─────────┐  ┌─────────┐│
│  │ 模型仓库│  │ 监控    ││
│  └─────────┘  └─────────┘│
└────────────────────────────────┘
```

### 监控体系

```
┌──────────────────────────────────┐
│         监控告警              │
├──────────────────────────────────┤
│                               │
│  ┌────────┐    ┌────────┐ │
│  │ 模型   │    │  服务   │ │
│  │ 漂移   │    │  健康   │ │
│  │ 检测   │    │  指标   │ │
│  └────────┘    └────────┘ │
│                               │
│  ┌──────────────────────┐      │
│  │ 通知渠道          │      │
│  │ Email/Slack/飞书   │      │
│  └──────────────────────┘      │
└──────────────────────────────────┘
```

---

## 八、扩展性设计

### 模型插件化

```
模型接口统一 → 新增模型只需实现基类
- ARIMAPlugin
- ProphetPlugin
- LSTMPlugin
- TFTPlugin
- 自定义模型 Plugin
```

### 数据源插件化

```
数据加载器统一接口
- CSVPlugin
- DatabasePlugin (MySQL/Postgres)
- APIClientPlugin (REST API)
- KafkaPlugin (实时流)
```

### 评估指标可配置

```
指标注册表 → 支持自定义指标
- 内置: MAPE, RMSE, MAE, MASE
- 自定义: 业务特定指标
```

---

## 九、项目结构

```
timeseries-agent/
├── core/
│   ├── agent.py              # 核心 Agent 循环
│   ├── llm_client.py         # LLM 客户端
│   ├── tool_registry.py       # 工具注册中心
│   └── context.py            # 时序上下文管理
│
├── data/
│   ├── loader.py            # 数据加载（CSV/DB/API）
│   ├── preprocessor.py      # 时序预处理（平稳化、分解、特征工程）
│   └── validator.py         # 数据质量检查（缺失值、异常值、频率）
│
├── models/
│   ├── base.py              # 模型基类
│   ├── arima.py             # ARIMA/ SARIMAX
│   ├── prophet.py           # Facebook Prophet
│   ├── lstm.py              # LSTM/ GRU 时序模型
│   ├── transformer.py        # Transformer/ TFT
│   └── ensemble.py          # 集成模型
│
├── evaluation/
│   ├── metrics.py           # 时序评估指标（MAPE, RMSE, MASE）
│   ├── backtest.py          # 回测框架（滚动窗口）
│   └── comparison.py        # 模型对比分析
│
├── deployment/
│   ├── api.py               # FastAPI 服务
│   ├── docker.py            # Docker 化
│   ├── registry.py          # 模型仓库
│   └── monitoring.py        # 模型监控（漂移检测）
│
├── scheduling/
│   ├── scheduler.py         # 定时调度器（APScheduler）
│   ├── jobs/
│   │   ├── training_job.py    # 定时重训练任务
│   │   ├── monitoring_job.py # 定时监控任务
│   │   └── evaluation_job.py # 定时评估任务
│   └── alerts.py            # 告警通知
│
├── tools/
│   ├── data_tools.py        # 数据相关工具
│   ├── modeling_tools.py    # 建模相关工具
│   ├── eval_tools.py       # 评估相关工具
│   ├── deploy_tools.py      # 部署相关工具
│   └── ops_tools.py        # 运维相关工具
│
├── config/
│   ├── default.yaml         # 默认配置
│   └── models.yaml          # 模型模板配置
│
├── models_storage/           # 模型文件存储
├── logs/                  # 日志目录
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── pyproject.toml           # 现代 Python 项目配置
│
└── main.py                 # 入口
```

---

## 十、下一步行动

### 阶段 1：核心框架搭建（Week 1）
- [ ] 创建项目结构
- [ ] 实现 LLM 客户端（支持 OpenAI/Anthropic）
- [ ] 实现工具注册系统
- [ ] 实现基础 Agent 循环
- [ ] 配置系统加载

### 阶段 2：数据处理模块（Week 2）
- [ ] 实现数据加载器（CSV/JSON）
- [ ] 实现时序预处理（差分、日志变换）
- [ ] 实现数据质检器
- [ ] 实现特征工程（滞后项、滚动窗口）

### 阶段 3：模型模块（Week 3-4）
- [ ] 实现模型基类和工厂
- [ ] 实现 ARIMA 模型
- [ ] 实现 Prophet 模型
- [ ] 实现 LSTM 模型（可选）
- [ ] 实现模型回测

### 阶段 4：工具实现（Week 5）
- [ ] 数据工具组
- [ ] 建模工具组
- [ ] 评估工具组
- [ ] 部署工具组
- [ ] 运维工具组

### 阶段 5：部署与运维（Week 6）
- [ ] 实现 FastAPI 服务
- [ ] 实现模型仓库
- [ ] 实现调度器
- [ ] 实现 Docker 化
- [ ] 实现监控告警

---

*本文档为时序建模 Agent 的完整设计方案，可作为开发蓝图参考*
