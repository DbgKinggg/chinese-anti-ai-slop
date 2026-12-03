# 中文反 AI 腔

这是一个用于起草和审校中文 X 推文的编辑 skill。它检查常见句式、重复表达和缺少具体信息的措辞，同时参考作者的文风。

- [SKILL.md](SKILL.md) 是给写作 agent 看的入口，支持起草、改稿和审阅
- [词句表](references/lexicon.md) 按表达用途整理常见句式和词语，审校时结合上下文参考

把整个目录交给能读取 `SKILL.md` 的 agent，或在安装后调用 `$chinese-anti-ai-slop`。可以只用共享词表，也可以加上个人规则和文风档案。比如下面这样调用。

> 用 `$chinese-anti-ai-slop` 改这条推文。参考 `author-skill.md` 里的 tweetskill 文风。我的规则是不用 emoji，技术名保留英文。

用几条原帖或一份 `voice.json` 也可以。个人规则和文风档案可以放在各自项目里，引用同一份共享词表。

整理时看过这些项目对写作痕迹的归类，本仓库的词句表和例子按中文推文重新整理。[blader/humanizer](https://github.com/blader/humanizer) · [syw2039/humanizer-zh](https://github.com/syw2039/humanizer-zh)
