# RFC: Terminal Reflow System for Termux

## 1. 问题陈述

当用户调整终端窗口大小时（包括 Android 分屏、悬浮窗口、旋转屏幕等场景），
终端内容需要在新的列宽/行数下保持视觉正确性和语义完整性。

## 2. 设计目标

1. **历史完整性**: 列宽变化时保留全部滚动历史，重新排版
2. **段落感知重排**: 以"逻辑行"(被硬换行分割的文本块)为单位进行重排
3. **光标精确性**: resize 后光标位置在视觉上等同于原位置
4. **性能**: 在 Android 中低端设备上 50ms 内完成重排
5. **应用兼容**: Vim/Nano/htop 在使用 alt 屏幕时不受影响
6. **样式保留**: 所有颜色/样式在重排后正确对应

## 3. 核心算法设计

### 3.1 逻辑行 (Logical Line) 概念

```
物理行 (TerminalRow 视角):
  行0: "Hello wor" → mLineWrap=true   ┐
  行1: "ld, how a" → mLineWrap=true    ├─ 逻辑行 = "Hello world, how are you?"
  行2: "re you?  " → mLineWrap=false   ┘
  ---
  行3: "Second p" → mLineWrap=true     ┐
  行4: "aragraph" → mLineWrap=false    ┘─ 逻辑行 = "Second paragraph"
```

每个逻辑行：
- 起始于：`mLineWrap == false` 的物理行（或第一条历史行）
- 终止于：`mLineWrap == false` 的物理行（该物理行不属于此逻辑行）
- 内容：所有中间物理行的字符连接，合并换行边界

### 3.2 重排算法

**Phase 1 — 逻辑行提取 (LogicalLineScanner)**

```
输入: mLines[oldTotalRows], mLineWrap[], oldColumns
输出: List<LogicalLine>

for each physical row in [history_start, screen_end]:
    if first row OR previous_row.mLineWrap == false:
        start new LogicalLine
    append row's text (trimmed wrap gap) to current LogicalLine
    if row.mLineWrap == false:
        close current LogicalLine and add to list
```

**Phase 2 — 行分割 (LineBreaker)**

```
输入: LogicalLine (text + styles + positions), newColumns
输出: List<ReflowedRow>

for each LogicalLine:
    totalChars = logicalLine.length()
    for offset = 0; offset < totalChars; offset += newColumns:
        end = min(offset + newColumns, totalChars)
        create ReflowedRow from logicalLine.text[offset:end]
        copy corresponding styles from logicalLine.styles[offset:end]
        set mLineWrap = (end < totalChars)
    // 如果逻辑行正好填满最后一行的整行，不应该设置 wrap
    // 但如果下一行是硬换行，最后一行也不应该设置 wrap
```

**Phase 3 — 缓冲区写入 (BufferWriter)**

```
输入: List<ReflowedRow>, newColumns, newScreenRows
输出: 填充新的 mLines 环形缓冲区

1. 计算需要的新历史行数和屏幕行数
2. 按序写入 ReflowedRow
   - 从缓冲区底部（最大的行号）开始分配
   - 前 N 行作为历史 (ActiveTranscriptRows)
   - 后 newScreenRows 行作为屏幕
3. 更新 mScreenFirstRow 和 mActiveTranscriptRows
4. 定位光标位置
```

### 3.3 数据结构设计

```java
/**
 * 逻辑行：一个"自然段落"，由零个或多个被自动换行的物理行组成，
 * 以硬换行 (\\n) 或缓冲区结尾终止。
 */
class LogicalLine {
    /** 此逻辑行的字符内容，不含换行边界空格 */
    StringBuilder text;
    /** 每列的样式数组，与 text 中的列位置对应 */
    ArrayList<Long> columnStyles;
    /** 此逻辑行的起始物理行号(-based, external) */
    int startExternalRow;
    /** 
     * 用于存储各原始列的来源信息，
     * 供光标位置映射使用
     */
    int sourceColumnOf(int targetColumn);
}

/**
 * 重排后的一行数据
 */
class ReflowedRow {
    char[] text;           // 该行的字符数据
    long[] styles;         // 该行每列的样式
    boolean lineWrap;      // 是否为续行
}
```

## 4. 增量实现策略

### Phase 1 (核心): TerminalBuffer.resize() 重构
实现纯 Java 级别的段落感知重排算法，替换当前的全路径实现。

### Phase 2 (优化): 光标位置恢复
在重排后精确定位光标，考虑组合字符和宽字符的影响。

### Phase 3 (强化): Alt Buffer 兼容
确保 alt 屏幕切换和 resize 的交互正确，特别是在退出 alt 屏幕时恢复内容。

### Phase 4 (性能): 增量重排
对小幅 resize（如 ±5 列）使用增量算法，避免全量扫描。

## 5. 性能预算

| 场景 | 数据量 | 允许时间 | 目标实现 |
|------|--------|---------|---------|
| 80列→40列, 2000行历史 | ~160K chars | < 100ms | Phase 1 纯算法 |
| 80列→79列, 2000行历史 | ~160K chars | < 30ms | Phase 4 增量 |
| 80列→80列, 仅行数变化 | 0 chars | < 1ms | 已有快路径 |
| Alt buffer 切换 | ~5K chars | < 10ms | Phase 3 |

## 6. 不变式断言 (运行时检查)

每次 resize 后验证：
1. 所有行的列数 == newColumns
2. 连续两个 mLineWrap=false 的行之间没有不可见文本
3. 历史行数 + 屏幕行数 <= mTotalRows
4. 所有 `mStyle[]` 的长度 == newColumns
5. 没有字符在物理行边界处被截断（宽字符完整性）
6. 光标位置在 [0, newColumns-1] × [0, newScreenRows-1] 范围内

## 7. 与外部系统交互

### 7.1 PTY 窗口大小
```java
// TerminalSession.updateSize()
JNI.setPtyWindowSize(fd, rows, columns, cellWidthPixels, cellHeightPixels)
```
PTY resize 在 emulator resize **之前** 发送，确保子进程（如 readline）看到新尺寸。

### 7.2 SIGWINCH
子进程通过 SIGWINCH 信号感知终端尺寸变化。这由内核在 `ioctl(TIOCSWINSZ)` 后自动触发。

### 7.3 渲染层无变化
`TerminalRenderer` 和 `TerminalView` 只需要读取 `mScreenRows` 和每行的 `mText`/`mStyle`，重排对他们透明。

## 8. 测试策略

### 单元测试 (JUnit)
```
ResizeReflowTest.java:
  - testNarrowWideRoundTrip()       窄→宽→窄 内容不变
  - testWideNarrowRoundTrip()       宽→窄→宽 内容不变  
  - testReflowPreservesHistory()    列宽变化后历史依然可访问
  - testReflowWithCJK()             中文字符重排正确
  - testReflowWithCombiningChars()  组合字符重排正确
  - testReflowPreservesStyles()     颜色样式在重排后正确
  - testCursorPositionAfterReflow() 光标位置精确
  - testAltBufferReflow()           Alt 屏幕 resize
  - testReflowWithMargins()         边距区域重排
  - testPerformance()               性能基准测试
```

### 集成测试
```
  - Vim 中 resize 后文本正常
  - htop 中 resize 后布局正确
  - Nano 中 resize 后编辑正常  
  - 分屏模式下两个终端独立 resize
```
