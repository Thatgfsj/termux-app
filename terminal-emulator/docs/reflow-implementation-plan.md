# Terminal Reflow — 实现计划

## 总体策略

采用**渐进式替换**：在 `TerminalBuffer` 中新增 `reflow()` 方法，旧 `resize()` 的全路径分支逐步迁移到新算法。快路径（仅行数变化）保持不变。

## 实施步骤

---

### 步骤 1: 新增 LogicalLine 数据结构
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐

新增内部辅助类，用于表示逻辑行和重排行。

```java
// 在 TerminalBuffer 类内部或作为包级可见类
static final class LogicalLine {
    final ArrayList<Integer> chars = new ArrayList<>();      // code points
    final ArrayList<Long> styles = new ArrayList<>();        // per-column styles
    final IntArrayList sourceRows = new IntArrayList();      // source row for each column (for cursor mapping)
    // sourceRows[i] = external row number that contributed column i
}
```

**验证**: 编译通过，单元测试通过。

---

### 步骤 2: 实现逻辑行扫描器 (LogicalLineScanner)
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐⭐

实现从环形缓冲区中提取逻辑行的算法。

核心方法：
```java
List<LogicalLine> extractLogicalLines(TerminalRow[] oldLines, 
    int oldScreenFirstRow, int oldActiveTranscriptRows, 
    int oldScreenRows, int oldTotalRows, int oldColumns)
```

算法：
1. 从 `oldScreenFirstRow - oldActiveTranscriptRows` 到 `oldScreenFirstRow + oldScreenRows` 遍历
2. 追踪 mLineWrap 标志构建逻辑行边界
3. 收集每列的字符 + 样式

**边界情况处理**：
- 空行（全空格）: 跳过连续空行
- 宽字符 (CJK): 使用 WcWidth 正确处理，宽字符占用 2 列
- 组合字符: 追加到前一列
- 代理对 (Surrogate pair): UTF-16 正确处理
- 环形缓冲区 wrap-around: 正确计算索引

**验证**: 
```java
// 测试: 简单换行文本的逻辑行提取
// 3列终端, 输入 "ABCDEF" → 物理行: ["ABC"(wrap), "DEF"(nowrap)]
// → 逻辑行: ["ABCDEF"]
```

---

### 步骤 3: 实现行分割器 (LineBreaker)
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐⭐

实现将逻辑行按新列宽分割为物理行。

核心方法：
```java
List<ReflowedRow> breakIntoLines(LogicalLine logicalLine, int newColumns, long defaultStyle)
```

算法：
1. 从逻辑行起始列开始
2. 每次取 `newColumns` 列（注意宽字符不能跨行截断）
3. 如果宽字符的起始位置恰好是最后一列，将该宽字符移到下一行
4. 复制对应的样式
5. 设置 mLineWrap：

**mLineWrap 的语义规则**:
```
如果逻辑行的最后一行的最后一个字符占用了最后一个列位置 
    AND 这个逻辑行不是缓冲区最后一行
    → 最后一行 mLineWrap = false (硬换行等效)
否则  
    → 逻辑行的最后一行 mLineWrap = false (段落结束)
    → 前面的行 mLineWrap = true
```

**宽字符保护**:
```java
if (column + width > newColumns) {
    // 宽字符不能跨列，移到下一行
    carryOverToNextRow = true;
    break;
}
```

**验证**:
```java
// 8列→5列: "Hello World" (两个逻辑行)
// "Hello Wo" → lineWrap=true  → "Hello"
// "rld"      → lineWrap=false → "World"
//                                        (稍等, 这取决于 old 的内容)
// 实际上 "Hello"→LF→"World" 在8列时是:
// 行0: "Hello Wo" mLineWrap=true  
// 行1: "rld     " mLineWrap=false
// 在5列时应该变成:
// 行0: "Hello" mLineWrap=true
// 行1: "World" mLineWrap=false
```

---

### 步骤 4: 实现缓冲区写入器 (ReflowBufferWriter)
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐⭐⭐

将重排后的行写入新的环形缓冲区，正确管理历史行和屏幕行边界。

核心方法：
```java
void writeReflowedLines(List<ReflowedRow> reflowedLines, 
    int newColumns, int newRows, 
    int[] cursor, long currentStyle)
```

分区策略：
```
总重排行数 = T
新屏幕行数 = newRows

if T <= newRows:
    // 内容不够填满屏幕 → 无历史行
    mActiveTranscriptRows = 0
    内容从屏幕顶部开始填充，底部留空
    T 行内容 + (newRows - T) 行空白
else:
    // 内容超出屏幕 → 有历史行
    mActiveTranscriptRows = T - newRows
    前 mActiveTranscriptRows 行 → 历史
    后 newRows 行 → 屏幕
```

光标位置映射：
```java
// 如果光标的原始逻辑行 + 列 可以在新布局中找到
// 通过 sourceRows 数组映射
if (cursor was placed) {
    // 计算光标在新的逻辑行中的位置偏移
    // 将该偏移映射到新的物理行和列
    cursor[0] = newCursorColumn;
    cursor[1] = newCursorRow;
} else {
    // 光标未放置 → 滚动到可见区域
    if (cursor[1] >= newRows) clamp to last visible row
}
```

**验证**: 
```java
// resize(cols, rows) 后
// assertLinesAre(...) 验证内容正确
// assertCursorAt(...) 验证光标位置
```

---

### 步骤 5: 集成到 TerminalBuffer.resize()
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐⭐

修改 `resize()` 方法，将全路径分支替换为新算法。

```java
public void resize(int newColumns, int newRows, int newTotalRows, 
                   int[] cursor, long currentStyle, boolean altScreen) {
    // 快路径 (仅行数变化, 列不变)
    if (newColumns == mColumns && newRows <= mTotalRows) {
        // ... 保持现有快路径 ...
    }
    // 新重排路径 (列数变化)
    else {
        // 1. 提取逻辑行
        List<LogicalLine> logicalLines = extractLogicalLines(
            oldLines, oldScreenFirstRow, oldActiveTranscriptRows,
            oldScreenRows, oldTotalRows, oldColumns);
        
        // 2. 分割为新的物理行
        List<ReflowedRow> reflowedLines = new ArrayList<>();
        for (LogicalLine line : logicalLines) {
            reflowedLines.addAll(breakIntoLines(line, newColumns, currentStyle));
        }
        
        // 3. 写入新缓冲区
        writeReflowedLines(reflowedLines, newColumns, newRows, 
            cursor, currentStyle);
    }
    
    // 光标越界处理 (保持现有)
    if (cursor[0] < 0 || cursor[1] < 0) cursor[0] = cursor[1] = 0;
}
```

**验证**: 全部现有 ResizeTest 通过

---

### 步骤 6: 光标位置精确恢复
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐⭐⭐

在提取逻辑行和写入新行时追踪光标位置。

策略：
1. 在 `extractLogicalLines()` 中记录光标所在的逻辑行索引和列偏移
2. 在 `breakIntoLines()` 中计算该列偏移在新布局中的 (物理行, 物理列)
3. 在 `writeReflowedLines()` 中设置 cursor 数组

特殊情况：
- 宽字符的光标在第二半 → 跳到前一列
- 组合字符的光标 → 附加到基字符列
- 光标在空逻辑行 → 保持在新布局对应位置

---

### 步骤 7: 增强测试套件
**文件**: `ResizeReflowTest.java` (新文件)
**复杂度**: ⭐⭐

编写全面的重排测试：

| 测试名称 | 场景 | 验证点 |
|---------|------|--------|
| `testReflowPreservesContent` | 80→40→80 往返 | 内容不变 |
| `testReflowPreservesHistory` | 80→40, 检查历史 | getTranscriptText() |
| `testReflowWithCJK` | 中文字符重排 | 字符完整 |
| `testReflowWithCombiningChars` | 组合字符重排 | 字符完整 |
| `testReflowPreservesStyles` | 颜色样式重排 | 样式正确 |
| `testReflowPreservesCursor` | 光标位置 | 正确 |
| `testReflowLargeScrollback` | 2000行历史 | < 100ms |
| `testReflowWithWrappedLongLines` | 长文本多行 wrap | 段落结构 |

---

### 步骤 8: 性能优化
**文件**: `TerminalBuffer.java`
**复杂度**: ⭐⭐⭐

- 使用原始类型数组 (`int[]`, `long[]`) 而非 ArrayList 减少装箱开销
- 预分配逻辑行数组大小
- 对空行/全空格行快速跳过
- 避免 `StringBuilder` 的扩容开销
- 对 ASCII 纯文本使用快速路径 (无样式变化)

---

### 步骤 9: Alt Buffer 兼容性强化
**文件**: `TerminalEmulator.java`, `TerminalBuffer.java`
**复杂度**: ⭐⭐

Alt buffer resize 的特殊处理：
1. Alt buffer 在 resize 时如果需要保持内容（非全屏应用），使用新的重排算法
2. 从 alt buffer 切回 main buffer 时，检查 main buffer 是否被 resize 过
3. 如果 main buffer 的尺寸与当前不同，在切换时进行重排

---

### 步骤 10: 代码审查和清理
**文件**: 全部修改文件
**复杂度**: ⭐

- 移除 resize() 中旧的废弃全路径代码
- 添加详细的 javadoc 注释
- 添加不变式断言
- 确认所有现有测试通过

## 依赖关系图

```
步骤 1 (数据结构)
  └→ 步骤 2 (Scanner)
       └→ 步骤 3 (Breaker)
            └→ 步骤 4 (Writer)
                 └→ 步骤 5 (集成)
                      ├→ 步骤 6 (光标)
                      ├→ 步骤 7 (测试)
                      └→ 步骤 9 (Alt)
                           └→ 步骤 8 (性能)
                                └→ 步骤 10 (清理)
```

## 文件修改清单

| 文件 | 修改类型 | 涉及步骤 |
|------|---------|---------|
| `TerminalBuffer.java` | 核心修改 | 1,2,3,4,5,6,8,10 |
| `TerminalEmulator.java` | 小幅修改 | 9 |
| `ResizeReflowTest.java` | 新建 | 7 |
| `docs/reflow-architecture-analysis.md` | 新建 | - |
| `docs/reflow-rfc-design.md` | 新建 | - |
