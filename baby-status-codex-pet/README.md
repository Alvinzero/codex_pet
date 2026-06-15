# Baby Status Codex Pet

一个用于 Codex 的自定义任务状态桌宠。

## 预览

![Baby Status preview](preview.gif)

## 状态映射

| Codex 状态 | 表现 | 使用场景 |
| --- | --- | --- |
| `idle` | 呆呆盯着、轻微呼吸 | 空闲、刚接到任务、正在理解需求 |
| `running-right` | 跑动、身体晃动 | Codex 正在执行任务 |
| `running-left` | 反方向跑动 | Codex 正在来回处理任务 |
| `waving` | 歪头得意晃动 | 小阶段完成、有进展 |
| `jumping` | 弹跳、开心 | 任务完成、生成成功、测试通过 |
| `failed` | 震惊、左右抖动 | 报错、测试失败、权限不足 |
| `waiting` | 迷糊思考、慢慢晃 | 命令运行中、安装依赖、读取项目 |
| `running` | 工作中弹跳跑动 | 正在写代码、修改文件、执行多步任务 |
| `review` | 认真看、轻微观察 | 读上下文、检查结果、review |

## 安装

1. 打开 Codex 的自定义宠物目录：

   ```text
   C:\Users\<你的用户名>\.codex\pets
   ```

2. 新建文件夹：

   ```text
   baby-status
   ```

3. 把本仓库里的 `pet.json` 和 `spritesheet.png` 放进去：

   ```text
   C:\Users\<你的用户名>\.codex\pets\baby-status\pet.json
   C:\Users\<你的用户名>\.codex\pets\baby-status\spritesheet.png
   ```

4. 在 Codex 的 `Settings > Pets` 里刷新，然后选择 `Baby Status`。

## 文件说明

- `pet.json`: Codex 自定义宠物配置
- `spritesheet.png`: Codex 读取的 8x9 帧表，尺寸为 `1536x1872`
- `preview.gif`: 动作预览
- `spritesheet-preview.png`: 帧表预览图
