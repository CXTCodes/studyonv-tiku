# 题了个题（StudyOnTV）远程题库 · 小学一到四年级语数英

12 份符合 StudyOnTV `version 2` 规范的 JSON 题库，每份 300 题（单选 / 多选 / 判断各 100 题），共 3600 题。
一份 JSON 就是一个题库源：把这个仓库里任意文件的原数据直链（raw）填进电视后台的「题库 → 题库源」，即可订阅、随仓库更新自动拉取。

## 订阅地址

raw 直链（GitHub 原生）：

```
https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/<文件名>
```

CDN 直链（国内更快，jsDelivr 镜像 GitHub）：

```
https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/<文件名>
```

| 题库（电视端题组名） | 文件名 | 题量 | raw 直链 | CDN 直链 |
|---|---|---|---|---|
| 一年级-语文 | grade1-chinese.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade1-chinese.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade1-chinese.json) |
| 一年级-数学 | grade1-math.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade1-math.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade1-math.json) |
| 一年级-英语 | grade1-english.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade1-english.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade1-english.json) |
| 二年级-语文 | grade2-chinese.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade2-chinese.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade2-chinese.json) |
| 二年级-数学 | grade2-math.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade2-math.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade2-math.json) |
| 二年级-英语 | grade2-english.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade2-english.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade2-english.json) |
| 三年级-语文 | grade3-chinese.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade3-chinese.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade3-chinese.json) |
| 三年级-数学 | grade3-math.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade3-math.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade3-math.json) |
| 三年级-英语 | grade3-english.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade3-english.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade3-english.json) |
| 四年级-语文 | grade4-chinese.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade4-chinese.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade4-chinese.json) |
| 四年级-数学 | grade4-math.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade4-math.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade4-math.json) |
| 四年级-英语 | grade4-english.json | 300 | [raw](https://raw.githubusercontent.com/CXTCodes/studyonv-tiku/main/banks/grade4-english.json) | [cdn](https://cdn.jsdelivr.net/gh/CXTCodes/studyonv-tiku@main/banks/grade4-english.json) |

## 在电视上订阅

1. 操作设备与电视连同一 WiFi。
2. 浏览器打开 `http://电视IP:8099/admin`，输入家长密码。
3. 进入 **题库 → 题库源**（部分版本叫「远程题库与自动补题」）。
4. 粘贴上面任一 **raw 或 CDN 直链**，点「添加源」，立即同步；把「定时拉取」打开。
5. 回到 **题库** 启用该题组，并在学习规则里把答题范围绑定到它。

建议先只加 1 条源，在电视上做几题确认题干、选项、判分和解析都正常，再批量加其余 11 条。

## 注意事项

- **远程同步是追加模式，不会自动去重。** 同一份题库重复同步会在本机推两遍；更新题库后若发现重复，先在后台清空该题组再同步。
- 如果本机已有以前手动导入的同内容题组，建议先删除那个旧题组，只保留远程源，否则两组会同时出现相同题目。
- 电视端按 `level` / `subject` / `bank` 三个字段自动分组，本仓库每个文件的这三个字段各自统一，不会串组。
- 想按学期细分布置，可以按 `bank` 分组启用，例如只启用「四年级-数学」，其它题组在规则里不绑定即可。

## 题库格式

外层是对象，不是纯数组：

```json
{
  "version": 2,
  "name": "四年级-数学",
  "license": "CC BY 4.0",
  "items": [
    {
      "type": "single",
      "q": "25 × 4 = ？",
      "a": ["90", "100", "104", "110"],
      "k": 1,
      "difficulty": 1,
      "tip": "25×4 正好凑成 100。",
      "subject": "数学",
      "level": "四年级",
      "bank": "四年级-数学"
    }
  ]
}
```

- 题型：`single` 单选、`multiple` 多选、`boolean` 判断（选项固定「正确 / 错误」，`k` 为 0/1）。
- 选项不带 A. / B. 前缀，字母由 App 渲染；`k` 与 `correctIndices` 下标从 0 开始。
- `difficulty` 为 1–5 星，影响星级奖励时长。
- 文件全部 UTF-8 无 BOM，结构标点为半角，末项无多余逗号。

官方格式说明：<https://github.com/chadyi/StudyOnTV/blob/main/docs/question-format.md>

## 校验记录

12 个文件已用官方解析器 `run.mjs` 逐库校验，均为「总 300 / 可用 300 / 问题 0」。

## 许可

题库内容为自制，采用 CC BY 4.0 许可。题了个题（StudyOnTV）本体版权归其作者所有。
