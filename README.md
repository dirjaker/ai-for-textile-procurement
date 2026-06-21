<div align="center">

<img src="assets/banner.svg" width="100%" alt="纺织采购 AI 学习指南">

<br>

### 🏭 纺织采购 AI 学习指南

[![Stars](https://img.shields.io/github/stars/dirjaker/ai-for-textile-procurement?style=flat-square&label=Stars&color=FFD700)](https://github.com/dirjaker/ai-for-textile-procurement/stargazers)
[![Forks](https://img.shields.io/github/forks/dirjaker/ai-for-textile-procurement?style=flat-square&label=Forks&color=4A90D9)](https://github.com/dirjaker/ai-for-textile-procurement/network/members)
[![Contributors](https://img.shields.io/github/contributors/dirjaker/ai-for-textile-procurement?style=flat-square&label=Contributors&color=8B4513)](https://github.com/dirjaker/ai-for-textile-procurement/graphs/contributors)
[![License](https://img.shields.io/github/license/dirjaker/ai-for-textile-procurement?style=flat-square&label=License&color=20B2AA)](https://github.com/dirjaker/ai-for-textile-procurement/blob/master/LICENSE)

</div>

---

## ✨ 功能特性

| 功能 | 描述 |
|------|------|
| 🏭 **行业知识** | 棉料编织行业坯布采购全流程解析 |
| 🤖 **AI 应用** | AI 在纺织采购中的实际应用场景 |
| 📝 **面试题库** | 450+ 道面试题，覆盖 AI 知识、采购专业、情景模拟 |
| 📊 **实战案例** | 6 大真实采购场景的 AI 解决方案 |
| 📈 **学习路径** | 从零基础到能独立使用 AI 的 7 章完整路线图 |
| 💡 **Prompt 工程** | 50+ 个纺织行业 Prompt 模板，复制即用 |
| 🛠️ **实用工具** | AI 工具对比、快速入门清单 |


## 📖 在线文档

<div align="center">

**📚 [点击访问在线文档](https://dirjaker.github.io/ai-for-textile-procurement/)**

</div>

## 📂 项目结构

```
ai-for-textile-procurement/
├── docs/                    # VitePress 文档站源码
│   ├── guide/               # 入门指南（7 章）
│   ├── cases/               # 行业案例（6 个）
│   ├── tools/               # 实用工具
│   ├── interview/           # 面试题库（4 大板块）
│   └── .vitepress/          # VitePress 配置
├── interview/               # 面试题库（Markdown 源文件）
├── assets/                  # 静态资源（Banner 等）
├── requirements.txt         # Python 依赖
├── package.json             # Node.js 依赖
└── README.md
```

## 📖 内容总览

### 入门指南

| 章节 | 内容 | 适合人群 |
|------|------|---------|
| 第 1 章 | [什么是人工智能](https://dirjaker.github.io/ai-for-textile-procurement/guide/01) | 零基础 |
| 第 2 章 | [什么是大语言模型](https://dirjaker.github.io/ai-for-textile-procurement/guide/02) | 零基础 |
| 第 3 章 | [什么是 AI Agent](https://dirjaker.github.io/ai-for-textile-procurement/guide/03) | 零基础 |
| 第 4 章 | [AI 的能力边界](https://dirjaker.github.io/ai-for-textile-procurement/guide/04) | 零基础 |
| 第 5 章 | [Codex Desktop 教程](https://dirjaker.github.io/ai-for-textile-procurement/guide/05) | 实操 |
| 第 6 章 | [提问的艺术（Prompt）](https://dirjaker.github.io/ai-for-textile-procurement/guide/06) | 实操 |
| 第 7 章 | [采购经理的 AI 工具箱](https://dirjaker.github.io/ai-for-textile-procurement/guide/07) | 进阶 |

### 行业案例

| 案例 | 核心场景 |
|------|---------|
| [布料瑕疵检测](https://dirjaker.github.io/ai-for-textile-procurement/cases/defect-detection) | AI 视觉检测布料缺陷 |
| [原料价格预测](https://dirjaker.github.io/ai-for-textile-procurement/cases/price-prediction) | 预测棉花/坯布价格走势 |
| [供应商智能评估](https://dirjaker.github.io/ai-for-textile-procurement/cases/supplier-evaluation) | 多维度自动评估供应商 |
| [需求预测与库存](https://dirjaker.github.io/ai-for-textile-procurement/cases/demand-forecast) | 优化采购计划和库存管理 |
| [合同智能审查](https://dirjaker.github.io/ai-for-textile-procurement/cases/contract-review) | AI 审查采购合同条款 |
| [采购数据自动报表](https://dirjaker.github.io/ai-for-textile-procurement/cases/auto-report) | 自动生成月度/季度报表 |

### 面试题库

| 板块 | 题量 |
|------|------|
| [采购专业知识](https://dirjaker.github.io/ai-for-textile-procurement/interview/01) | 33 题 |
| [AI 知识面试题](https://dirjaker.github.io/ai-for-textile-procurement/interview/02) | 25+ 题 |
| [情景模拟题](https://dirjaker.github.io/ai-for-textile-procurement/interview/03) | 13 题 |
| [参考答案与面试技巧](https://dirjaker.github.io/ai-for-textile-procurement/interview/04) | — |


## 🚀 快速开始

```bash
# 克隆项目
git clone https://github.com/dirjaker/ai-for-textile-procurement.git
cd ai-for-textile-procurement

# 创建虚拟环境
conda create -n ai-for-textile-procurement python=3.12 -y
conda activate ai-for-textile-procurement

# 安装依赖
pip install -r requirements.txt
npm install

# 本地预览文档站
npm run dev
```

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| **文档引擎** | VitePress 1.6+ |
| **内容** | Markdown（中文） |
| **部署** | GitHub Pages |
| **搜索** | VitePress 内置本地搜索 |
| **CI/CD** | GitHub Actions |

## 📝 开发日志

- [x] 行业知识整理
- [x] AI 应用场景梳理
- [x] 面试题库编写（450+ 题）
- [x] 学习路径规划（7 章）
- [x] 6 大行业案例
- [x] Prompt 模板库
- [x] GitHub Pages 部署
- [ ] 互动练习模块
- [ ] 视频教程
- [ ] 社区讨论

## 📄 许可证

[MIT License](LICENSE)

---

<div align="center">

🔗 **GitHub**: [dirjaker/ai-for-textile-procurement](https://github.com/dirjaker/ai-for-textile-procurement)

⭐ 如果这个项目对你有帮助，请给一个 Star 支持一下！

</div>
