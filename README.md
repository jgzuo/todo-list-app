# 📋 Apple-Style Todo List App

<div align="center">

![Version](https://img.shields.io/badge/version-3.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-production--ready-brightgreen.svg)

**一个采用 Apple 设计语言打造的简约优雅的 Todo List 应用**

[功能特性](#-功能特性) • [快速开始](#-快速开始) • [键盘快捷键](#-键盘快捷键) • [在线演示](#-在线演示)

</div>

---

## ✨ 功能特性

### 🎨 Apple 风格设计
- ✅ **简洁干净** - 大量留白，减少视觉干扰
- ✅ **SF 字体** - 使用 Apple 系统字体
- ✅ **流畅动画** - 平滑的过渡效果
- ✅ **细腻阴影** - 多层次阴影营造深度感

### 🚀 核心功能

| 功能 | 描述 |
|------|------|
| ✅ **任务管理** | 添加、编辑、删除、完成任务 |
| 📅 **截止日期** | 智能日期显示（今天/明天/具体日期） |
| ⏰ **提醒功能** | 桌面通知 + Toast 弹窗提醒 |
| 🏷️ **标签系统** | 自由添加多个标签分类 |
| 🎯 **优先级** | 三级优先级（高/中/低） |
| 📊 **智能统计** | 4 个维度数据统计 |
| 🔍 **任务过滤** | 6 种过滤视图 |

### 🆕 Phase 1 新功能 (v3.0.0)

#### 1. 🌙 深色模式
- 完整的深色/浅色主题切换
- 自动检测系统偏好
- localStorage 持久化
- 快捷键: `⌘ + ⇧ + D`

#### 2. ⌨️ 键盘快捷键
14 个快捷键提升效率：

| 快捷键 | 功能 |
|--------|------|
| `N` | 新建任务 |
| `⌘ + K` | 搜索任务 |
| `⌘ + E` | 编辑选中任务 |
| `Delete` | 删除选中任务 |
| `Space` | 完成/取消完成 |
| `Esc` | 取消选择 |
| `1-6` | 切换过滤器 |
| `?` | 显示帮助 |

#### 3. 🔍 任务搜索
- 实时搜索（防抖 300ms）
- 搜索范围：任务文本 + 标签
- 黄色高亮显示匹配文本
- 搜索结果计数

#### 4. 🧠 自然语言解析
智能识别任务信息：
- **日期**: 今天、明天、后天、下周、3月15日
- **时间**: 下午3点、上午、9:00
- **标签**: @工作、@个人
- **优先级**: #高、#中、#低

**示例**: `明天下午3点开会 @工作 #高`

#### 5. 🎯 拖拽排序
- 直观的任务重排序
- 拖拽时半透明效果
- 虚线框提示放置位置
- 自动保存新顺序

---

## 🚀 快速开始

### 📦 在线使用

访问 **[GitHub Pages](https://jgzuo.github.io/todo-list-app/)** 直接使用

### 💻 本地运行

```bash
# 克隆仓库
git clone https://github.com/jgzuo/todo-list-app.git
cd todo-list-app

# 方式 1: 直接打开
open index.html

# 方式 2: 本地服务器
python3 -m http.server 8000
# 访问 http://localhost:8000
```

### 📱 使用示例

#### 自然语言输入
```
输入: 明天下午3点开会 @工作 #高

系统自动识别:
✓ 截止日期: 明天
✓ 提醒时间: 下午3点
✓ 标签: 工作
✓ 优先级: 高
```

#### 键盘快捷键流程
```
1. 按 ?     → 查看所有快捷键
2. 按 N     → 快速新建任务
3. 按 ⌘ + K → 搜索任务
4. 按 1-6   → 切换过滤视图
5. 点击任务 + Space → 标记完成
```

---

## 🎨 技术栈

- **HTML5** - 语义化标签
- **CSS3** - 现代样式（Variables、Flexbox、Grid、Animations）
- **Vanilla JavaScript** - ES6+ 语法
- **LocalStorage API** - 数据持久化
- **Notification API** - 浏览器通知
- **Drag & Drop API** - 拖拽排序

**零依赖、单文件、即开即用**

---

## 📊 版本对比

| 特性 | v1.0 | v2.0 | v3.0 |
|------|------|------|------|
| 基础 CRUD | ✅ | ✅ | ✅ |
| 截止日期 | ❌ | ✅ | ✅ |
| 提醒功能 | ❌ | ✅ | ✅ |
| 标签系统 | ❌ | ✅ | ✅ |
| **深色模式** | ❌ | ❌ | ✅ |
| **键盘快捷键** | ❌ | ❌ | ✅ |
| **任务搜索** | ❌ | ❌ | ✅ |
| **自然语言** | ❌ | ❌ | ✅ |
| **拖拽排序** | ❌ | ❌ | ✅ |

---

## 💾 数据结构

```javascript
{
  id: 1234567890,                    // 唯一标识
  text: "完成项目报告",               // 任务内容
  completed: false,                  // 完成状态
  dueDate: "2026-02-03",            // 截止日期
  reminder: "2026-02-03T09:00",     // 提醒时间
  priority: "high",                 // 优先级
  tags: ["工作", "重要"],            // 标签数组
  reminderShown: false,             // 提醒是否已显示
  createdAt: "2026-02-02T10:00:00Z" // 创建时间
}
```

---

## 🗺️ 开发路线图

### ✅ Phase 1 - 核心优化 (已完成)
- [x] 深色模式
- [x] 键盘快捷键
- [x] 任务搜索
- [x] 自然语言解析
- [x] 拖拽排序

### 📋 Phase 2 - 功能增强 (计划中)
- [ ] 批量操作（多选管理）
- [ ] 视图切换（列表/看板/日历）
- [ ] 重复任务（定期任务）
- [ ] 导入/导出（JSON/CSV/Markdown）
- [ ] 数据统计（可视化图表）

### 💡 Phase 3 - 高级功能 (未来)
- [ ] 子任务（任务层级）
- [ ] PWA 支持（离线使用）
- [ ] 任务归档（已完成任务管理）
- [ ] 手势操作（移动端优化）
- [ ] 番茄钟（专注计时）

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📝 更新日志

### [v3.0.0] - 2026-02-02
- ✨ 深色模式支持
- ⌨️ 14 个键盘快捷键
- 🔍 实时任务搜索
- 🧠 自然语言解析
- 🎯 拖拽排序

### [v2.0.0] - 2026-02-02
- ✅ 截止日期功能
- ⏰ 提醒通知系统
- 🏷️ 标签管理
- 🎯 优先级优化
- 📊 统计增强

---

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

---

## 🙏 致谢

设计灵感来自：
- [Apple Reminders](https://www.apple.com/ios/reminders/)
- [Apple Notes](https://www.apple.com/ios/notes/)
- [Apple Design Resources](https://developer.apple.com/design/)

---

<div align="center">

**Made with ❤️ in Apple Style**

[⬆ 返回顶部](#-apple-style-todo-list-app)

</div>
