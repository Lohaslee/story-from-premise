# 一念成片

手里只有一句点子，可以先问：谁急着做成什么事？最省力的办法为什么行不通？如果他选了另一个办法，会把谁也卷进来？

「一念成片」是一个 Codex 创作 Skill。它可以把一句设定推成短篇、大纲或短剧分场，也可以接手卡在中途的稿子。你可以只让它试几个走向，也可以直接要一集成稿。

写到中段觉得太顺时，试着抽掉一个转折。如果角色下一场还能照原计划做，这场戏就值得重想。可以让角色的办法先奏效一半，再让这个小小的成功引出他没料到的后果。

几次改稿还在同一个地方卡住，可以直接说「这几版都太牵强，找出一直没变的原因，再重写」。例如人物明明只看见一个背影，下一场却已经知道该找谁算账，这时先补他的判断依据，或让他先去求证。

## 安装

先下载整个仓库。可以用 GitHub 页面上的 **Code → Download ZIP**，也可以运行：

```bash
git clone https://github.com/Lohaslee/story-from-premise.git
```

解压后把文件夹改名为 `story-from-premise`。按下表把整个文件夹放到对应目录。以点开头的目录位于项目根目录，`~` 代表你的用户主目录。

| 客户端 | 个人安装 | 随项目安装 |
| --- | --- | --- |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| VS Code + GitHub Copilot | `~/.copilot/skills/` | `.github/skills/` |

例如 Claude Code 的个人安装，最后应能找到 `~/.claude/skills/story-from-premise/SKILL.md`。短剧编审流程在同一文件夹的 `references/serial-drama.md`，复制时一起带上。

**Codex 也可以直接在对话里安装。** 发送「用 `$skill-installer` 安装 `https://github.com/Lohaslee/story-from-premise` 根目录的 Skill」，然后在下一轮用 `$story-from-premise` 调用。

其他支持 Agent Skills 的客户端，可以在客户端文档里找 Skills 的导入入口或扫描目录。装好后，新开对话试一句「用一念成片把这个点子写成两个故事大纲」。

## 可以这样用

- **只有一句设定**
  > 用 $story-from-premise 把我的设定发展成两个短篇大纲。给主角不同的选择，让它们通往不同的高潮。
- **中段太顺**
  > 用 $story-from-premise 重做这份大纲的中段。保留开头和结尾，让主角第一次解决问题的办法，在下一场带来一个更难收拾的后果。
- **想写成短剧**
  > 用 $story-from-premise 写三分钟的第一集。先用一个看得见的动作把观众带进故事，结尾揭开一条会改变人物下一步行动的信息。直接给分场和对白。

[查看 SKILL.md](SKILL.md)

## 想做成可以追的短剧

> 用 $story-from-premise 做一次短剧编审。先试三条路线，选一条推演前三集，再写一集三分钟的分场剧本。给我一个备选开场，以及试拍后可以问观众的三个问题。

首集先兑现一个问题，集尾再让人物有一件非做不可的事。手里有同类作品或试拍数据，也可以一起拿来判断该改哪一场。

## 从分集写到分镜

可以从手头已有的稿件接着做：

- 「用 $story-from-premise 把这个大纲分成六集。每集标出当集兑现和下一集开场的行动。」
- 「把第二集写成分场剧本，保留已有的揭晓时机，用动作和对白交代信息。」
- 「把第 03 场拆成文字分镜，标出观众在哪一镜误认、在哪一镜看清真相。」

[分集与分场](references/episode-script.md) · [镜头与剪辑](references/shot-editing.md)

## 开一次创作讨论会

> 用 $story-from-premise 开一次创作讨论会，把这一集的结尾改得更有劲。让分集编审查下一集怎么接，剪辑师查揭晓前给了观众哪些线索。把取舍写进同一版分场稿。

每次写稿和改稿都会先找最值得动的一处，再把对白、动作和画面过一遍。

也可以只请人物编剧看一段对白，或请导演和剪辑师一起拆一场戏。[查看创作讨论会的角色分工](references/story-discussion.md)
