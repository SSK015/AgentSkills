# 从实际改稿中学习的例子

这些例子记录语言选择和协作边界。它们不是必须复用的句型，不要求其他段落包含同样的系统或技术观点。

## 1. 最新确认的 Related Work 段落

> **Hybrid fault tolerance.** Existing KV storage systems combine Rep and EC for fault tolerance. Cocytus replicates keys and metadata and erasure-codes values. Epiphron replicates hot KV pairs for performance and erasure-codes cold ones for memory efficiency. Aceso replicates metadata, checkpoints indexes, and erasure-codes KV pairs. These systems tailor protection to the data structures and access patterns of KV stores. Starfish targets general applications using far memory rather than KV stores. It uses application semantics and runtime object information to determine protection methods and granularities.

这段的写作意图（审阅说明，不进入论文）：承认混合保护已有先例；通过分别介绍这些系统如何保护 KV 数据，让读者逐步形成“这些设计与 KV 的结构和访问特点有关”的认识，再自然引出 Starfish 面向通用应用的区别。

作者有目的地选择了各系统如何分配保护方式这一比较角度，不是罗列全部技术。最后的 “These systems tailor protection ...” 确认前面的具体事实已经指向的共同点，不在开头急着宣告结论。这个例子说明连接和段内逻辑如何共同服务于意图；不意味着每段都必须使用同样的铺垫或总结句。

值得学习的选择：

- 类别引入只用一句概括，不在第一句塞满论文动机。
- 每个系统用具体的主语、动词和保护对象展开，比较维度直接可见。
- “data structures and access patterns”同时容纳按组件与按热度的不同方法，比把三者统称为固定组件保护更准确。
- 用适用场景完成承接，再说明自身方法，不贬低前人，也不强称自己首创动态选择。
- 最后删去 “based on object behavior”，因为前面的 “runtime object information”已经承担了这层含义。
- 用户最后没有选择加入“是否需要新增保护”的额外一句。复用这份确认稿时，不把助手以前建议的句子补回来；不能据此推断用户在所有段落中都不想讨论该机制。

三种系统机制的来源锚点，用于需要进一步核实时定位，而不是要求每次润色都重读：

- Cocytus: https://ipads.se.sjtu.edu.cn/_media/publications/cocytus_tos17.pdf ，混合保护见 §3。
- Aceso: https://doi.org/10.1145/3694715.3695951 ，元数据/索引/KV 数据的保护划分见 §3.1 与 Figure 2。
- Epiphron: https://doi.org/10.1109/TKDE.2026.3669983 ，冷热对象划分见 §IV-A；不是只复制 key。其按访问频率调整 Rep/EC 的机制意味着不能把“动态利用对象信息”泛称为 Starfish 的独有特点。

## 2. 语法修正不等于概念改写

原表达：

> Existing storage systems has hybridizing Rep and EC for fault tolerance.

修正：

> Existing storage systems combine Rep and EC for fault tolerance.

改正动词和搭配即可。不需要换成“synergistically orchestrate heterogeneous redundancy paradigms”之类包装性表达。

## 3. 承接句要具体且覆盖真实差异

原表达：

> These systems optimize by KV-store related optimization.

确认的表达：

> These systems tailor protection to the data structures and access patterns of KV stores.

不是把笼统措辞换得更华丽，而是补清楚优化依据。只有被比较工作确实支持这两个维度时才使用这句。

## 4. 术语和因果缺口不能互相掩盖

“This limits object-level FT decisions”在上下文未解释这些 decisions 时不清楚。应根据已知机制写明：限制使用哪些信息、进行什么保护或数据移动，以及因此多做了什么。不要发明一个标签来代替解释，也不要仅把下一句开头改成 Therefore。

例如，当真正观察到的是传输扩大时，可以直接写：

> Fetching or evicting one object can trigger coarse-grained data transfers, which involve other objects in the same unit.

这是语句层面的示例，不是 Starfish Intro 必须采用的根因。作者后来调整了根因叙事；不要因为例句存在就把粗粒度论点重新写回正文。

## 5. 已有命名优先，目标和实现思路不互相替换

如果正文已经使用 object-first view，不要为了“更深刻”自动换成 recovery invariant 或另一套新标题。应分别交代要达到的目标和采用的视角。是否需要新术语、在哪一段展开机制，由当前上下文和作者选择决定。

## 6. 常见请求的授权边界

- “我觉得可以删一些文字来 fit in”：讨论删减策略，不立即删正文，也不自行选择删哪一段。
- “你根据刚才的讨论写一下，我来审阅”：给回复中的草稿，不改文件。
- “只润色这一句”：改这一句，不扩写未请求的目标、机制、实验或贡献。
- “写入文件，放在某段后面”：写入最新确认稿、添加必要引用与标记并验证；不默认推送。
- “从上段搬过来”：迁移指定内容，消除该处重复；不是授权压缩整个章节。
