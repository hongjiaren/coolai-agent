# coolai-agent

### 1. 模型扩展
- 基础模型: Qwen 0.6B
- 目标规模: 1B参数

### 2. 增量预训练
- 通用文本数据
- 代码和API文档
- 工具使用相关数据

### 3. 监督微调(SFT)
- 工具调用对话数据
- 函数调用示例
- 多轮对话场景

### 4. 强化学习
- 基于工具调用成功率的奖励
- PPO算法优化
- 在线环境交互

## 核心能力

- 🛠️ **工具识别**: 准确理解用户意图并选择合适工具
- 📝 **参数提取**: 从用户输入中提取正确的函数参数  
- 🔄 **结果处理**: 处理工具返回并生成自然回复
- ⚡ **多轮对话**: 支持复杂的多步骤任务执行

## 快速开始

```bash
# 环境配置
conda create -n coolai-agent python=3.8
conda activate coolai-agent
pip install -r requirements.txt

# 训练流程
bash scripts/run_pretrain.sh    # 增量预训练
bash scripts/run_sft.sh         # 监督微调  
bash scripts/run_rl.sh          # 强化学习
```

## 项目结构