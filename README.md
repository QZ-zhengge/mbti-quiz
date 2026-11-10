# MBTI 问卷网页工具

用题库和维度评分生成问卷结果及说明。

## 项目结构

| 入口 | 负责什么 |
| --- | --- |
| [main.py](main.py) | FastAPI 接口与 calculate_mbti |
| [questions.py](questions.py) | 题库和类型信息 |
| [static/app.js](static/app.js) | 答题与结果交互 |
| [static/index.html](static/index.html) | 页面入口 |

## 运行与验证

安装 requirements.txt，使用 uvicorn main:app 在本地运行。测试完整、缺项和重复题号等输入。
