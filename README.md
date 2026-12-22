# chinese-anti-ai-slop · 中文去 AI 味

写中文推文时，我最常让 AI 删的，往往是它刚帮我加上去的第一段。

比如下面这条，假设素材就两件事。咖啡店今天有 18 单待发货，快递下午 3 点来收。

**改之前**

> 在这个快节奏的时代，如何高效管理订单，成为每一位咖啡店主必须面对的课题。今天我们就来聊聊订单管理。

**第一遍改稿**

> 快递下午 3 点来，店里还有 18 单咖啡豆没打包

等等，待发货的豆子可能早就打好包了。只知道这两件事，我会改成下面这样。

> 快递下午 3 点来收，店里还有 18 单待发货

去掉套话容易。改得像个人说的话，还得留意有没有顺手编出第三件事。

## 适合拿来做什么

这是给写作 Agent 用的中文编辑 Skill，主要用来起草、改写和审阅 X 推文、引用推和串文。也可以拿它过一遍长文里的某一段。

- [SKILL.md](SKILL.md) 写了改稿时怎么取舍、怎么对待作者原话和事实
- [共享词句表](references/lexicon.md) 按开场、转场、收尾、宣传用语等场景整理常见写法，也列了几个只查关键词发现不了的问题

整个仓库只有 Markdown 文件。不会自动发推，也不需要给这个 Skill 配 API Key。用哪个模型、怎么计费，取决于你使用的工具。

## 先试一条

不想装也可以。把 [SKILL.md](SKILL.md) 和 [词句表](references/lexicon.md) 一起交给能读文件的 AI，再贴上这段。

> 按这两份文件帮我改下面的推文，只交一版，保留原来的吐槽。别把「我觉得」改成肯定的结论。
>
> 我觉得这个后台设计得挺好，特别是订单页面。标题叫订单管理，下面又写着「在这里管理你的订单」。感谢提醒，差点以为能在这儿点外卖。

自己审稿也可以直接翻词句表。里面很多句子放在别处都没问题，要看它在这一段里多说了什么。

## 安装

下面的命令适用于装了 Git 的 macOS 或 Linux。按你用的工具选一种即可。已经装过的先看后面的更新方法。

### Codex

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/DbgKinggg/chinese-anti-ai-slop.git "$HOME/.agents/skills/chinese-anti-ai-slop"
```

在 Codex CLI 或 IDE 里输入 `$` 选择技能。也可以直接在对话里点名。

> 用 `$chinese-anti-ai-slop` 帮我改这条推文。第一句从数字开始，保留我原来的结尾。

如果列表里没出现，重启 Codex 再试。[Codex 的 Skill 目录和调用方式](https://developers.openai.com/codex/skills/)

### Claude Code

```sh
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/DbgKinggg/chinese-anti-ai-slop.git "$HOME/.claude/skills/chinese-anti-ai-slop"
```

在 Claude Code 里输入 `/chinese-anti-ai-slop`，后面接你的要求和原稿。[Claude Code 的 Skill 目录和调用方式](https://code.claude.com/docs/en/skills)

### 手动安装

也可以[下载 ZIP](https://github.com/DbgKinggg/chinese-anti-ai-slop/archive/refs/heads/main.zip)。解压后把最外层的文件夹改名为 `chinese-anti-ai-slop`，放进对应的 skills 目录。注意别多套一层文件夹。

```text
chinese-anti-ai-slop/
├── SKILL.md
├── README.md
└── references/
    └── lexicon.md
```

## 三种用法

### 从素材起草

> 用这个 Skill 写一条中文推文。素材是下面两张页面截图。第一句说清楚我为什么更喜欢第二版。没给出转化率，别猜。

### 保留自己的口气

> 只改开头两句。后半段的吐槽、技术名词和换行都留着。原文里引用别人的话别动。

### 先挑毛病

> 先别改稿。找出最像套话的三处，告诉我删掉会丢什么信息。如果有哪句话把猜测写成了事实，单独指出来。

## 让它学你的写法

可以给几条自己发过的推文，或者在写作项目里单独放 `voice.json`、个人偏好文档或 tweetskill 生成的 `*-skill.md`。不用固定格式，也不用把这些文件放进本仓库。

比如我会这样写自己的偏好。

> 中文短推尽量少用段末句号。问号照留。产品名保留英文。引用别人的原话不要替人润色。

再告诉 Agent 这份文件在哪里。它会优先听本次要求，然后看个人规则、作者样本，最后参考共享词表。样本只用来学口气，不能拿里面的经历写成新稿的事实。

## 更新和补充

用 Git 安装的，在技能目录里执行 `git pull --ff-only`。手动安装的，下载新版替换前先留好自己的修改。

想补词条，欢迎提 Issue 或 PR。最好附一段自己造的例子，讲清楚这句话在什么场景里显得多余，什么情况下应该保留。请别提交私聊、未公开的原稿或个人文风档案。

## 参考

整理时参考了 [blader/humanizer](https://github.com/blader/humanizer) 和 [syw2039/humanizer-zh](https://github.com/syw2039/humanizer-zh) 对写作痕迹的归类。这里的词句表和例子按中文推文的使用场景重新整理。
