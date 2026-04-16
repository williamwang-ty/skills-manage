# Skill 组织规则

## 1. 目标

这套规则只解决四件事：

1. **实现只存一份**：所有 Skill 的真实实现统一放在 `~/.agent/skills`
2. **按需加载**：不同 Agent、不同项目只加载自己需要的 Skill
3. **避免全量污染**：不让所有 Agent 默认加载整套共享 Skills
4. **保持可维护性**：目录清晰，删除、改名、迁移都有固定规则

---

## 2. 已确认的原生支持

### Claude Code
- 用户级：`~/.claude/skills/<skill>/SKILL.md`
- 项目级：`<project>/.claude/skills/<skill>/SKILL.md`

### Opencode
- 用户级：`~/.config/opencode/skills/<skill>/SKILL.md`
- 项目级：
  - `<project>/.opencode/skills/<skill>/SKILL.md`
  - `<project>/.claude/skills/<skill>/SKILL.md`
  - `<project>/.agents/skills/<skill>/SKILL.md`

### Pi Coding Agent
- 用户级：`~/.pi/agent/skills/`
- 项目级：
  - `<project>/.pi/skills/`
  - `<project>/.agents/skills/`

结论：**三者都支持项目级 Skill。**

---

## 3. 推荐总方案

统一采用：**以多 Agent 通用为核心**。

### 3.1 三层结构

#### 共享实现仓库
```text
~/.agent/skills/
```

只放 Skill 的真实实现，不直接作为某个 Agent 的全量运行目录。

#### 用户级全局基线
```text
~/.claude/skills/
~/.config/opencode/skills/
~/.pi/agent/skills/
```

只放少量跨项目通用的 Skill。

#### 项目级主目录
```text
<project>/.agents/skills/
```

这是项目内唯一主入口。

### 3.2 Claude Code 兼容入口

项目内同时保留：

```text
<project>/.claude/skills
```

但它不单独维护业务选择，只作为 Claude Code 的兼容入口。

**首选做法：**

```text
<project>/.claude/skills -> ../.agents/skills
```

如果目录级 symlink 实测不稳定，再退回到逐个 Skill 映射。

---

## 4. 标准目录结构

### 4.1 共享实现

```text
~/.agent/skills/
  review/
  security-review/
  web-search/
  opencli-usage/
  skill-rules/
```

### 4.2 项目结构

```text
<project>/
  .agents/
    skills/
      review -> ~/.agent/skills/review
      opencli-usage -> ~/.agent/skills/opencli-usage
  .claude/
    skills -> ../.agents/skills
```

说明：

- `.agents/skills` 决定项目启用哪些 Skill
- `.claude/skills` 只做 Claude Code 兼容映射
- Skill 实现仍然只保留在 `~/.agent/skills`

---

## 5. 项目中如何创建目录和链接

### 5.1 创建目录

```bash
mkdir -p <project>/.agents/skills
mkdir -p <project>/.claude
```

### 5.2 把共享 Skill 映射到项目主目录

```bash
ln -s ~/.agent/skills/review <project>/.agents/skills/review
ln -s ~/.agent/skills/opencli-usage <project>/.agents/skills/opencli-usage
```

### 5.3 创建 Claude Code 兼容入口

```bash
ln -s ../.agents/skills <project>/.claude/skills
```

### 5.4 验证结果

```bash
ls -la <project>/.agents/skills
ls -la <project>/.claude
```

应该看到：

- `.agents/skills` 下是指向 `~/.agent/skills/...` 的 Skill 链接
- `.claude/skills` 是指向 `../.agents/skills` 的目录链接

---

## 6. 如果目录级映射不稳定

如果 Claude Code 对下面这种方式识别不稳定：

```text
<project>/.claude/skills -> ../.agents/skills
```

则改为逐个 Skill 映射：

```text
<project>/
  .agents/
    skills/
      review -> ~/.agent/skills/review
  .claude/
    skills/
      review -> ../../.agents/skills/review
```

命令示例：

```bash
rm <project>/.claude/skills
mkdir -p <project>/.claude/skills
ln -s ../../.agents/skills/review <project>/.claude/skills/review
```

规则不变：**`.agents/skills` 仍然是项目主目录。**

---

## 7. Skill 放哪一层

### 7.1 全局基线

适合放到用户级目录的 Skill：

- 跨项目高频使用
- 不依赖某个仓库结构
- 与具体业务无强绑定
- 在无关项目中出现也不会造成明显噪音
- 不容易误触发复杂工作流

推荐把全局基线控制在：**3 到 8 个 Skill**。

### 7.2 项目级

默认应放项目级的 Skill：

- 只对某个项目或某类项目有意义
- 依赖项目目录结构、脚本、内部文档或接口约定
- 会引导模型进入某个特定工作流
- 在其他项目中加载会造成噪音或误导

项目级默认位置：

```text
<project>/.agents/skills/
```

### 7.3 Agent 专属

如果某个 Skill 明显依赖某个 Agent 的特性，可以只暴露给该 Agent。

例如：

- OpenCLI 平台交互类 Skill
- Pi 特定 prompt/system 相关 Skill
- Claude Code 特定工作流 Skill

### 7.4 默认判断规则

不确定放哪时：**先放项目级，不先放全局。**

---

## 8. 全局基线最小集合建议

更适合做全局基线的通常是这些类型：

- 通用 review 类
- 通用 security review 类
- 通用 search / research / fact-check 类
- 通用文档 / markdown / 结构化内容处理类

通常不建议直接放进全局基线的类型：

- 强平台绑定的 Skill
- 项目专属研发流程 Skill
- 强业务语义 Skill
- 强依赖某个仓库结构的 Skill
- 误触发成本高的 Skill

---

## 9. 删除 Skill 的规则

删除共享 Skill 时，不能直接删。

例如删除：

```text
~/.agent/skills/review
```

如果还有这些链接：

```text
~/.claude/skills/review -> ~/.agent/skills/review
<project>/.agents/skills/review -> ~/.agent/skills/review
```

它们会变成悬空软链接。

### 删除流程

1. **先查反向依赖**
   - `~/.claude/skills`
   - `~/.config/opencode/skills`
   - `~/.pi/agent/skills`
   - `<project>/.agents/skills`
   - `<project>/.claude/skills`
   - `<project>/.pi/skills`
2. **先移除引用**
3. **再删除 `~/.agent/skills/<skill>`**
4. **删除后审计 broken symlink**

### 额外规则

- 如果一个 Skill 仍被多个项目使用，优先先弃用，不直接删除
- 目录级映射项目里，应优先把 `.agents/skills` 视为真正依赖入口

---

## 10. 重命名与移动规则

Skill 重命名和移动都不是普通整理动作，而是一次迁移。

### 风险

- 软链接目标路径会失效
- Agent 可能不再发现 Skill
- 目录名、Skill 名称、文档描述可能不一致

### 推荐流程

1. 先检查所有引用位置
2. 再重命名或移动共享实现目录
3. 统一更新所有相关 symlink
4. 检查 `SKILL.md` 中是否仍有旧名称或旧路径
5. 审计 broken symlink
6. 在 Claude Code / Opencode / Pi 中验证发现结果

### 固定规则

- 不为纯美观做重命名或移动
- 改名和移动前必须先做依赖检查
- 完成后必须更新链接并验证

---

## 11. 后续扩展方向

当项目数量和 Skill 数量继续变多后，再考虑引入声明式配置，例如：

```text
<project>/.agent/skills.json
```

作用：

- 让项目声明“需要哪些 Skill”
- 再由脚本自动生成 `.agents/skills` 和 `.claude/skills` 映射
- 让“项目声明”和“本机路径”解耦

这不是当前必须项。当前阶段，**直接使用共享实现 + 项目级 symlink** 已经足够。

---

## 12. 最终规则摘要

1. `~/.agent/skills` 只保存真实 Skill 实现
2. 各 Agent 用户级目录只保留少量全局基线 Skill
3. 每个项目统一以 `<project>/.agents/skills` 作为主目录
4. `<project>/.claude/skills` 只作为 Claude Code 兼容入口
5. 优先使用 `.claude/skills -> ../.agents/skills`
6. 如目录级映射不稳定，再退回逐个 Skill 映射
7. 不确定时，Skill 默认先放项目级
8. 删除、改名、移动都必须先做依赖检查
9. 删除或迁移完成后，必须审计 broken symlink 并验证 Agent 发现结果

---

## 一句话总结

最合适的组织方式是：

- **共享目录负责保存实现**
- **用户级目录负责少量全局基线**
- **项目级以 `.agents/skills` 为主入口**
- **`.claude/skills` 作为 Claude Code 兼容入口**
- **通过软链接把共享实现映射到实际加载目录**

这样既能保留单一实现来源，也能避免所有项目和所有 Agent 被全量 Skill 污染。
