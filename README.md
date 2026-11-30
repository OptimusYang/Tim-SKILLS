# Tim-SKILLS

## Metaphor-First Naming

`metaphor-first-naming` 是一个 Codex 技能，适合为产品、系统、工具、平台或项目起中英文品牌名。它先梳理产品的输入、变化、人工判断和输出，再从编织、航海等真实过程里寻找行为相似的隐喻，并据此推导名称。中英文名称共享同一套隐喻，各自读起来也自然。适合使用中文谐音时，技能会说明每个同音或近音写法对应的产品行为或价值。对于需要兼顾口头传播和命令行使用的名称，也可以一起评估缩写和命令名。

## 安装到 Codex

1. 克隆仓库。

   ```bash
   git clone https://github.com/OptimusYang/Tim-SKILLS.git
   ```

2. 将仓库里的 `metaphor-first-naming` 整个目录复制到 `~/.agents/skills/`，使技能文件位于 `~/.agents/skills/metaphor-first-naming/SKILL.md`。Windows 上，`~` 指用户主目录。
3. 在 Codex 中输入 `$metaphor-first-naming` 并附上命名需求。如果技能还没出现在列表里，重启 Codex 后再试。

## 使用示例

```text
请用 $metaphor-first-naming 给这个产品取中英文品牌名。
它收集来自不同团队的事故记录，合并重复报告，保留每条记录的来源，
由负责人补充判断，最后生成可以回查证据的复盘报告。
受众是工程团队。中文希望简洁好记，英文希望方便口头交流。
请给出一份候选名单，说明每组名称和产品行为的对应关系，并推荐一组。
```

提供产品的输入、关键变化、人工决策、输出和目标用户，有助于技能找到贴合产品的隐喻。每组候选会附上中英文名称、隐喻映射和适用的谐音或缩写，并在有具体风险时点明。确定品牌后，可以继续请 Codex 推导命令名和包名。商标、域名、仓库名和包名的可用性需要另行查询。

[查看技能原文](metaphor-first-naming/SKILL.md)
