# /think — Claude Code 深度思考工具

第一性原理 + 苏格拉底提问法。帮你拆解问题本质，挑战隐含假设，找到最优路径。

## 效果

输入一个问题，Claude 会：

1. **直接回应** — 先给你简洁的分析
2. **深度追问** — 从六个维度挑战你的假设（澄清本质 / 挑战假设 / 检验证据 / 切换视角 / 推演后果 / XY问题检测）
3. **迭代深挖** — 你回答后继续追问，直到你自己得出结论

如果是简单执行类问题，不会强行追问，直接给方案。

## 用法

```
/think 我应该先做独立站还是先铺亚马逊？
/think 这个功能要不要现在做？
/think 团队要不要从3人扩到5人？
```

## 安装

把 `.claude/commands/think.md` 复制到你自己项目的 `.claude/commands/` 目录下：

```bash
# 在你的项目根目录执行
mkdir -p .claude/commands
curl -o .claude/commands/think.md https://raw.githubusercontent.com/jinjian8701/claude-think/main/.claude/commands/think.md
```

或者手动下载 `think.md` 放到 `.claude/commands/` 下。

重启 Claude Code 后输入 `/think` 即可使用。

## License

MIT
