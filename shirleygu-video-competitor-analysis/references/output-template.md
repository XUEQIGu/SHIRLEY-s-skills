# Output Template

Use this when the user wants a repeatable structured result.

For structured outputs:
- follow the exact field order from the main table schema
- do not reorder fields
- do not silently skip fields
- if a field cannot be confirmed, keep it and mark it as unconfirmed rather than dropping it

## Inline summary

```text
这条视频的核心打法是：
[1-2 sentence summary]

建议记录：
视频名：...
平台：...
视频类型：...
内容标签：...
前3秒吸引力：...
产品展示力：...
转化力：...
仿拍价值：...
综合评分：...
核心转化话术：...
最大优点：...
最大缺点：...
是否值得仿拍：...
锐评：...
```

## `脚本分析` block

```text
【脚本段落】
1. ...
2. ...
3. ...
4. ...

【核心卖点】
...

【核心转化话术】
...

【优化建议】
...
```

## Table row expectations

When writing into a table or workbook:
- one video should occupy one row
- keep `视频名` short and readable
- keep `最大优点` and `最大缺点` to one sentence each
- keep `核心转化话术` concise enough to scan quickly
- keep `锐评` to one direct sentence
- keep `脚本分析` structured and multiline

## Practical naming style

Use readable working titles such as:
- `QVR Small Kinky Curly Crochet Hair`
- `OQ Hair Glueless Wig In Car`
- `Brand X Quick Install Tutorial`

Avoid overlong auto-generated titles unless the user asks for exact original captions.
