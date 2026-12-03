# pairwise-image-upscale-batch

## 领域

应用开发

## 主题

图片超分批量处理与结果替换

## 说明

结果按任务标识、源图按引用持有、提交按去重合并。

## 目录

- `ai/__init__.py`
- `ai/upscalebatch.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_upscalebatch.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
