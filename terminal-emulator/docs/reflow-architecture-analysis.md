# Termux Terminal Reflow — 架构分析

## 1. 核心组件架构

### 1.1 三层架构
```
TerminalView (Android View 层)
  └─  onSizeChanged → updateSize() → mTermSession.updateSize()
TerminalSession (会话层)
  └─  updateSize() → JNI.setPtyWindowSize() + mEmulator.resize()
TerminalEmulator (终端仿真核心)
  └─  resize() → mScreen.resize()  [TerminalBuffer 是环形缓冲区]
```

### 1.2 TerminalBuffer 环形缓冲区设计
```
mTotalRows (总容量, 例 10000)
┌──────────────────────────────────────────────┐
│  [历史区]  mActiveTranscriptRows 行           │  ← mScreenFirstRow 之前
│  [屏幕区]  mScreenRows 行 (可见视口)          │  ← mScreenFirstRow 开始
└──────────────────────────────────────────────┘
```
- `mLines`: `TerminalRow[]` 环形数组
- `mScreenFirstRow`: 屏幕第一行在环形数组中的索引
- `mActiveTranscriptRows`: 历史行数 (最大 mTotalRows - mScreenRows)
- `externalToInternalRow()`: 外部坐标 ↔ 内部环形索引映射

### 1.3 TerminalRow 每行结构
- `mText`: `char[]` — 字符数据 (变长，支持组合字符)
- `mStyle`: `long[]` — 每列样式（前景色/背景色/效果）
- `mLineWrap`: `boolean` — 是否因为自动换行而续行
- `mSpaceUsed`: `short` — mText 中使用的字符数
- `mHasNonOneWidthOrSurrogateChars`: 优化标志

### 1.4 行追踪机制
- `mAboutToAutoWrap`: `TerminalEmulator` 中的标志，标记光标是否在最后一列等待自动换行
- `setLineWrap(row)` / `getLineWrap(row)` / `clearLineWrap(row)`: 控制行首的 wrap 状态
- `DECSET_BIT_AUTOWRAP`: VT100 自动换行模式开关

## 2. 当前 resize() 实现分析

### 2.1 快路径 (仅行数变化，列数不变)
```java
if (newColumns == mColumns && newRows <= mTotalRows) {
    // 仅调整 mScreenFirstRow 指针偏移量
    // 更新 mActiveTranscriptRows
    // 修正光标位置
}
```
**优点**: O(1) 时间复杂度，无数据拷贝  
**缺点**: 不能处理列宽变化

### 2.2 全路径 (列数变化)
```java
else {
    // 创建全新的 mLines 数组
    mLines = new TerminalRow[newTotalRows];
    // 重置历史
    mActiveTranscriptRows = mScreenFirstRow = 0;
    // 逐字符遍历旧缓冲区，重新排版
    for (int externalOldRow = -oldActiveTranscriptRows; externalOldRow < oldScreenRows; externalOldRow++) {
        // ... 读旧行字符 → 计算宽度 → 写入新行
        // 在新宽度边界处设置 mLineWrap
    }
}
```

## 3. 当前实现的严重问题

### P0: 历史数据在列宽变化时丢失
```java
mActiveTranscriptRows = mScreenFirstRow = 0;  // 历史全丢！
```
当终端从宽变窄再变宽时，历史回滚内容全部消失。

### P1: 无正确的"段落级"重排
当前实现逐行扫描，只跟踪 `mLineWrap` 作为续行标志。它没有构建"逻辑行"的概念——即由多个被自动换行分割的物理行组成的段落。这导致：

```
旧宽度(10):  "Hello wor" ← mLineWrap=true
            "ld how ar" ← mLineWrap=true  
            "e you?   "

新宽度(8):  "Hello wo" ← mLineWrap=true
            "rld how " ← mLineWrap=true
            "are you?" ← 正确但只是巧合
```

如果文本中有多个段落（由硬换行分隔），当前实现无法正确处理段落边界。

### P2: 连续空行的跳过逻辑有缺陷
```java
if (oldLine == null || ... && oldLine.isBlank()) {
    skippedBlankLines++;
    continue;
}
```
在历史行和屏幕行之间有空白行时，跳过逻辑可能导致不可预测的行为。

### P3: Alt 缓冲区 resize 处理不充分
Alt 缓冲区（全屏应用如 vim/htop 使用）的 `mTotalRows == mScreenRows`（无历史）。resize 时会完全重建。但是对于使用 alt 屏幕的应用（如 htop），内容完全由应用在 resize 后重新绘制——这是终端协议行为，但当前实现没有正确恢复主缓冲区状态。

### P4: 性能问题
全路径逐字符遍历使用 `WcWidth.width()` 为每个字符计算显示宽度。对于 2000 行 × 80 列 = 160,000 字符，每次 resize 都要重新计算。在 Android 低端设备上可能丢帧。

### P5: 行 wrap 标志在恢复时不正确
当从窄变宽时，原本由自动换行创建的多行应该合并为较少行。当前的 `mLineWrap` 重新计算可能产生错误标志。

## 4. 与专业终端模拟器的差距

| 特性 | iTerm2/Kitty/WezTerm | Termux 当前 |
|------|---------------------|-------------|
| 列宽变化时保留历史 | ✅ | ❌ 重置为 0 |
| 段落级智能重排 | ✅ | ❌ 逐行暴力处理 |
| Unicode 组合字符正确重排 | ✅ | ✅ 部分支持 |
| 性能优化 (增量重排) | ✅ | ❌ 全量重建 |
| 宽字符 (CJK) 正确处理 | ✅ | ✅ 基本支持 |
| 光标位置精确恢复 | ✅ | ⚠️ 可能偏差 |
| 边距区域 (margin) 保留 | ✅ | ❌ 重置 |
