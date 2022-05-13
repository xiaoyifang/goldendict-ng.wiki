# use clang-format to format all the incoming commits

## guideline:
- only format the lines you changed
even if the original file is not well formated.


## clang-format style
.clang-format file was placed at the root of the directory .Usually the IDE will honor it,if not ,you can configure it with the following content.

https://github.com/xiaoyifang/goldendict/blob/staged/.clang-format

```
# Format Style Options - Created with Clang Power Tools
---
AllowShortFunctionsOnASingleLine: None
AllowShortIfStatementsOnASingleLine: true
BasedOnStyle: LLVM
BinPackArguments: false
BinPackParameters: false
BreakBeforeBraces: Allman
BreakConstructorInitializers: AfterColon
ColumnLimit: 160
ConstructorInitializerAllOnOneLineOrOnePerLine: true
ConstructorInitializerIndentWidth : 2
ContinuationIndentWidth: 2
MaxEmptyLinesToKeep: 2
PointerAlignment: Middle
SpacesInAngles: true
SpacesInParentheses: true
...

```