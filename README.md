# 🚀 未来时间线 | Future Timeline

一个可无限缩放的交互式时间线，展示从公元前3000年到公元2500年的人类历史与未来科技预测。

An infinitely zoomable interactive timeline showcasing human history from 3000 BC to 2500 AD and future technology predictions.

![Preview](https://img.shields.io/badge/Status-Live-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue)

## ✨ 特性 | Features

### 🔍 无限缩放
- **四级语义缩放**：缩小显示世纪总结，放大显示详细描述
- **平滑动画**：丝滑的缩放和拖拽体验
- **触屏支持**：双指缩放、单指拖拽

### 🌐 双语支持
- 一键切换中/英文界面
- 所有科技名称、描述、分类标签均支持双语

### 📊 19个分类
| 分类 | 颜色 | 内容 |
|------|------|------|
| 量子技术 | 青色 | 量子计算、量子通信、量子传感 |
| 人工智能 | 粉红 | AGI、机器学习、神经形态计算 |
| 生物技术 | 绿色 | 基因编辑、合成生物学、器官打印 |
| 纳米材料 | 橙黄 | 石墨烯、超材料、可编程物质 |
| 能源推进 | 橙色 | 核聚变、氢能、反物质引擎 |
| 空间航天 | 紫色 | 太空电梯、戴森球、虫洞生成 |
| 脑机接口 | 青绿 | 神经假体、记忆上传、数字永生 |
| 虚拟现实 | 粉色 | 全息投影、神经VR、平行现实 |
| 计算范式 | 紫罗兰 | 光子计算、DNA存储、四维处理器 |
| 极端制造 | 金黄 | 分子组装机、时空工程 |
| 电子通信 | 翠绿 | 6G、太赫兹技术 |
| 健康医疗 | 红色 | 精准医疗、抗衰老药物 |
| 机器人 | 靛蓝 | 服务机器人、纳米机器人 |
| 农业科技 | 黄绿 | 垂直农业、合成生物学农业 |
| 海洋环境 | 天蓝 | 蓝碳工程、深海开发 |
| 地缘冲突 | 红色 | 国际秩序、货币权力转移 |
| 疫情疾病 | 淡紫 | 新病毒、疫苗技术革命 |
| 自然灾害 | 橙色 | 气候危机、海平面上升 |
| 历史 | 金色 | 从古埃及到现代的重大事件 |

### 📜 数据规模
- **300+ 数据点**
- **5000年跨度**（公元前3000年 - 公元2500年）
- **中英双语**完整翻译

## 🎮 操作方式 | Controls

| 操作 | 方式 |
|------|------|
| 缩放 | 鼠标滚轮 / 触屏双指缩放 / 键盘 +/- |
| 平移 | 鼠标拖拽 / 触屏单指滑动 / 键盘方向键 |
| 重置 | 键盘 Home 键 |
| 语言切换 | 点击右上角 EN/中文 按钮 |
| 分类筛选 | 点击分类标签 |

## 🚀 快速开始 | Quick Start

### 方式一：直接打开
双击 `index.html` 文件即可在浏览器中运行

### 方式二：本地服务器
```bash
# 使用 Python
python -m http.server 8080

# 或使用 Node.js
npx serve .

# 然后访问 http://localhost:8080
```

### 方式三：GitHub Pages
1. Fork 本仓库
2. 进入 Settings → Pages
3. 选择 main 分支，保存
4. 访问 `https://your-username.github.io/future-timeline`

## 📁 项目结构 | Structure

```
future-timeline/
├── index.html      # 单文件应用，包含所有代码
├── README.md       # 说明文档
├── 项目说明.txt     # 原始项目需求
└── 资料.txt         # 原始科技数据
```

## 🔬 数据来源 | Data Sources

科技预测数据综合参考：
- 《麻省理工科技评论》年度突破性技术
- 世界经济论坛新兴技术报告
- 各领域专家预测与趋势分析
- 大六壬卦象推演（2026-2036年核心趋势）

历史数据涵盖：
- 中国历史重大事件
- 世界历史重大事件
- 科技发展里程碑

## 🛠️ 技术栈 | Tech Stack

- **纯原生开发**：HTML5 + CSS3 + JavaScript
- **Canvas 渲染**：高性能绑定绘制
- **响应式设计**：适配桌面和移动设备
- **零依赖**：无需任何第三方库

## 📝 开发说明 | Development

本项目采用单文件架构，所有代码集中在 `index.html` 中：

```javascript
// 数据结构
const CATS = [['id', '中文名', 'English Name', '#color'], ...];
const T = [[year, '名称CN', 'NameEN', '描述CN', 'DescEN', category], ...];

// 核心渲染循环
function render() {
  // 缩放缓动
  S.cx += (S.tcx - S.cx) * 0.12;
  S.scale += (S.tscale - S.scale) * 0.12;
  // 绘制各层
  drawBg();
  drawTimeline();
  drawMarkers();
  drawTechs();
  // ...
  requestAnimationFrame(render);
}
```

## 🤝 贡献 | Contributing

欢迎提交 Issue 和 Pull Request！

数据贡献指南：
1. 新增科技项目请提供：年份、中英文名称、描述、分类
2. 历史事件请确保准确性
3. 未来预测请注明参考来源

## 📄 许可证 | License

MIT License - 自由使用、修改和分发

---

⭐ 如果这个项目对你有帮助，请给一个 Star！
