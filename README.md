# 你好，我是 Qh86

我专注于 Java 后端开发和软件测试，也用 Python 和 JavaScript 做日常工具。我习惯把用户最后拿到的文件也纳入测试。

## [Excel Smart Match · 表格匹配核对工具](https://github.com/Qh86/excel-smart-match)

报名表里有一位二班的陈晨，活动名单里却有两位陈晨。如果按姓名取第一条记录，就会把二班的陈晨分到读书组。

这个离线工具会列出两条候选记录，供你核对。加上班级后，二班的陈晨就能匹配到合唱组。找不到的人会单独列出，方便跟进。

**[下载离线版](https://github.com/Qh86/excel-smart-match/releases/latest/download/excel-smart-match.html)** · [用两张样表试一遍](https://github.com/Qh86/excel-smart-match#用两张样表试一次) · [查看测试](https://github.com/Qh86/excel-smart-match/tree/main/test)

[![用虚构样表按姓名匹配，陈晨有两条候选，苏青未匹配](https://raw.githubusercontent.com/Qh86/excel-smart-match/v1.0.0/docs/preview.png)](https://github.com/Qh86/excel-smart-match)

### 为什么还要把导出的 Excel 读回来？

一次测试中，页面已经选对了合唱组，导出的表格却多出一列「班级」。切换匹配方式时，页面禁用了班级选项，程序仍把它当成需要回填的列。

修复后，我在 Chrome 断网时导入两份 CSV，再读回导出的 Excel，确认「班级」只出现一次、分组正确、未匹配的人也没有遗漏。项目还包含 **102 项自动检查**，覆盖重名处理、筛选、回填和重复导出等场景。
