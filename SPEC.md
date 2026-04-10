# 荒诞人格测试 - SBTI/MBTI 混合测试

## Concept & Vision

一款极致荒诞的性格测试网页，融合SBTI（某种荒诞分类法）和MBTI的框架，但问题全部是莫名其妙、荒诞不经的日常奇葩情境。测试结果统一显示为"水机"，但结果页面要极度花哨、炫酷、让人眼花缭乱。整体风格：神经质+赛博朋克+表情包文化。

## Design Language

- **Aesthetic**: 赛博朋克 + 表情包崩坏风 + 90年代网页复古回潮
- **Color Palette**:
  - Primary: #FF6B6B (珊瑚红)
  - Secondary: #4ECDC4 (薄荷绿)
  - Accent: #FFE66D (柠檬黄)
  - Background: #1A1A2E (深夜蓝黑)
  - Text: #EAEAEA (烟雾白)
  - Gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%)
- **Typography**: "ZCOOL KuaiLe" (站酷快乐体) for headers, system sans-serif for body
- **Motion**:
  - 问题切换：slide + fade，300ms ease-out
  - 选项hover：scale(1.05) + glow效果
  - 结果页面：地震摇晃 + 彩虹渐变 + emoji爆炸
- **Visual Assets**: 大量emoji表情，闪烁星星背景

## Layout & Structure

### 页面1：问题页面
- 全屏居中卡片式设计
- 顶部：进度条 + 当前题号
- 中间：荒诞问题文字（大号字体）
- 下方：4个选项按钮
- 背景：缓慢移动的星空/荧光粒子

### 页面2：结果页面
- 超大花哨标题："你是传说中的XXX水机！"
- 彩虹渐变文字 + 3D效果
- 不停闪烁/旋转的emoji装饰
- 无限循环的彩色粒子/星星爆炸效果
- 性格描述（荒诞文案）
- 重新测试按钮

## Features & Interactions

### 10个荒诞问题
1. 如果你的影子突然开口说话，它最可能说什么？
2. 你在刷牙时突然穿越到古代，你会？
3. 你的手机突然有了人格，它会嫌弃你什么？
4. 如果你变成一种蔬菜，你希望是？
5. 早上醒来发现自己是透明的，你第一反应是？
6. 你的枕头突然告诉你它做了噩梦，你会？
7. 如果冰箱会发朋友圈，它最可能发什么？
8. 你在做白日梦时突然被外星人绑架，你会？
9. 你的左脚和右脚吵架，你会帮谁？
10. 如果地球是方的，你认为哪个角最倒霉？

### 结果机制
- 所有答案最终随机分配一个"水机"称号
- 水机类型：摸鱼水机、躺平水机、社恐水机、社牛水机、摆烂水机等
- 完全随机，不看答案

## Component Inventory

### QuestionCard
- 状态：显示问题 / 切换动画中
- 包含题号badge，进度条

### OptionButton
- 状态：default / hover (发光+放大) / selected (颜色变化)
- 4个选项横向排列（移动端2x2网格）

### ResultDisplay
- 状态：加载中（转圈）/ 显示结果
- 包含：称号、emoji阵列、描述文字、装饰动画

### ProgressBar
- 显示1-10进度，渐变填充

## Technical Approach

- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS + inline styles for animations
- **State**: React useState for question tracking
- **Deployment**: Vercel (static export)
- **No Database**: 所有逻辑client-side完成
