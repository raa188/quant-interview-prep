# 北美quant面试准备：考什么、练多久、各公司怎么筛人？算法心算概率分轨 + 备考工具怎么选

北美 quant / HFT / 做市商的校招面试，核心考的不是你背了多少公式，而是你怎么思考。面试内容覆盖三类：现场计算、逻辑题和 brain teasers，考察点是逻辑推理、计算速度、统计能力，以及压力下的表现。有辅导机构整理的面经样本称这些机构应届 package 经常可达 $300k~$500k+，这个口径比较模糊，但选拔门槛高、流程风格独特是各家面经里一致的说法。

准备时长的说法很乱：有的攻略说 3–6 个月，有的给 12 周计划，还有 7/14/30 天冲刺路线。这三个口径其实对应不同起点——零基础补概率统计要 3–4 个月打底，已有基础的人 12 周够了，30 天冲刺只适合本来就在状态的人。本文把这些拆开讲：各公司到底考什么、心算要练到什么水平、算法那一块用什么工具补。

> **选购速览**：北美 quant 面试准备要同时抓三块——算法编程、概率与心算、金融业务。**AlgoMonster（algo.monster）只覆盖其中算法编程一块**，按 pattern 教题而不是按题海刷，对 quant dev 方向的 OA 和电面有帮助。价格（2026 年 10 月官方价格页）：Free 版 $0，Pro 年付 **$99**，Pro 买断 **$189**，都标注五折，没有月付。已经熟悉核心算法 pattern、只缺心算和概率的人不用买。👉 [查看 AlgoMonster 当前套餐与价格](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster 套餐与真实价格

下表是官方价格页（algo.monster/subscribe）当前展示的全部套餐：

| 套餐 | 包含内容 | 价格 | 计费方式 | 购买入口 |
| --- | --- | --- | --- | --- |
| Free | 仅免费公开内容（如部分 flowchart） | $0 | 免费 | [先试免费版](https://algo.monster/subscribe?fpr=li69) |
| Pro – Yearly | 全部 Pro 内容：500+ 课程、3000+ 题解、6 门课、公司题库、AI 模拟面试、约 48 个代码模板、300 题精选题集、Discord 社区 | $99（页面标注五折） | 一年，无月付 | [用年付方案开通 Pro](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | 同上，另含内容免费更新 | $189（页面标注五折） | 一次性买断 | [查看 Pro 买断价](https://algo.monster/subscribe?fpr=li69) |

关于这套价格，有几件事比数字本身更重要：

**没有月付**。想用一个月试试再决定，做不到，付费门槛最低就是一整年 $99。

**五折大概率是常态而非促销**。价格页写着 "limited-time offer" 但没有标注结束日期；有第三方在 2026 年 3 月记录的行情里，年付在 $119–$299 区间浮动过，买断甚至报过 $459。同一品牌的博客页还把年付写成 $119，和价格页的 $99 对不上。结论：以你下单当天价格页显示的数字为准，别拿任何旧报价当预期。

**买断和年付差 $90，约等于不到两年的年付**。备考周期基本在一年内，多数人年付够用。如果你预期两年内还要再跳槽，或者习惯把资料留着慢慢回看，买断才划算。

**两个容易踩的坑**。第一，Pro 不包含一切：官方页面写明与外部伙伴合作的专项课（比如 Quant SWE Interview Prep）单独售卖，直播 bootcamp 会员只有折扣价。第二，计费条款是这套产品最弱的部分——条款页没有退款、取消和续费章节，官方论坛有用户反映取消只停止下一期扣费、不退已扣的款；有人发邮件到 support@algo.monster 要回了退款，也有人同样发过去没得到回复。买年付的话，在续费日前设个日历提醒。

## quant 面试考什么：三块能力，缺一不可

把它拆成三大支柱，备考时逐块检查自己缺什么：

**1. 算法与计算机底层（dev / quant dev 轨的主战场）**。LeetCode 类算法题只是入门，quant 公司会往底层追：为什么虚函数会导致 cache miss、什么是 false sharing、怎么用 `alignas(64)` 避免、`std::atomic` 的 acquire-release 和 seq_cst 在性能上差在哪。Akuna 的电面考 lock-free 队列和 cache line 对齐，Jump Trading 直接把 Modern C++（C++17/20）、RAII、无锁 atomic 和 cache 命中率写进考察重点。

**2. 概率、期望与心算（quant researcher / trader 轨的主战场）**。条件概率、贝叶斯、期望计算是每家都问的底座。心算是过滤器不是技能赛：Akuna 的 Mental Math OA 是 15 分钟四则运算（两位数乘除、五位数加减、带正负数）加 7 分钟数列规律，提前练两周口算就能明显过线。概率题要能推出封闭解——硬币正面概率为 p、扔 N 次求奇数次正面的概率是 (1-(1-2p)^N)/2，面试官会明确不接受“用 dp 就行”。

**3. 金融业务与市场微观结构**。Limit Order Book 的内存布局（`std::map` 还是固定长度数组加双向链表）、能手写撮合引擎的 Insert/Cancel/Match、做市商的 bid-ask spread 博弈。Trader 轨还要期权定价和 market making 逻辑。

时间分配上，一份系统化 SOP 的建议比例是数学 30–40%、编程 25–35%、金融 20–30%、智商题 10–15%，按目标岗位调整：HFT 加重低延迟和微观结构，buy-side 加重独立研究。

## 各公司考法差异：同一堵墙，不同的砖

同样是北美 quant 面试准备，投不同公司备考重点完全不同。整理 2025–2026 年的公开面经样本，各家差异大致是：

| 公司 | 方向侧重 | 高频考点 |
| --- | --- | --- |
| Akuna Capital | 期权做市商，C++ + 概率并重 | Memory pool 手写、模板与拷贝构造、概率封闭解、Mental Math OA |
| SIG | 概率与期望 | 几何概率、optimal stopping、骰子硬币游戏的期望止盈；SWE 轮考多线程与位运算 |
| IMC | 算法 + 交易模拟 | HackerRank 2 题 90 分钟（前缀和+二分、树遍历）；VO 考 Trading Game 与仓位对冲 |
| Jump Trading | 低延迟系统 | C++17/20、RAII、无锁 atomic、行情流去重与乱序重排 |
| Jane Street | 纸面算法与逻辑 | Rate limiting、滑动窗口异常检测、24 点变种；重函数式编程（OCaml） |
| Two Sigma | 系统设计 | 并查集图聚类；高并发异步事件总线、冷热分层持久化 |

一个共性值得注意：quant 公司的 OA 常考你在大厂题库之外的场景——Akuna 的 order book depth simulator、IMC 的多次 jump 寻址、Jump 的 jitter buffer。纯刷通用题库覆盖不到这些，这也是为什么建议把公司工程博客和技术分享当作备考材料读。

## 一个完整流程长什么样：Akuna Super Day

拿流程被拆得最细的 Akuna Capital 做例子，你可以对照感受信息密度。

线上三关：Mental Math OA（前面说过的 15+7 分钟）；Personality Measure（前半跟直觉答，后半的逻辑题有筛人功能，不能乱填）；HireVue 五分钟录完一道 behavioral 加三道 math，比如 10×10×10 正方体去掉表面一层剩多少（8³=512）、扔三次硬币已知至少一次正面求恰好一次的条件概率。海投基本都能拿到 OA，不会因为学校背景提前筛。

过线后是 Super Day，一天四轮、六到八小时：

1. **HR 轮**：纯 behavioral，STAR 框架准备 why Akuna、冲突处理这类标准题，主要确认你是个正常人。
2. **Technical 轮**：从头手写 memory pool class（malloc 分配、free 回收复用、支持泛型），然后约 1.5 小时实现 battle ship，只有苹果笔记本、没有 IDE、只有 vim 和谷歌，写完逐行 code review，每个设计决策都要能说出为什么。
3. **Algo Competition 轮**：十几人实时对打，自己写 client 连官方 server，1.5 小时，考的是限时写出能稳定运行的工程代码，策略先求稳再求优。
4. **白板轮**：实现一个 FSM 并优化，面试官追问 STL 底层、unordered_set 最坏情况、flat_set 和标准 set 的区别；另有一道系统设计题——交易所价格梯度表，怎么设计数据结构把最新价高效推给 trader。

Super Day 后 3–5 天出结果。Trader 方向的 Technical 编程比重更小，换成期权定价和 market making 逻辑。

## 12 周怎么排：先分轨，再定基准

一位自称拿了 3 家 offer 的 Reddit 帖给出的分周基准有参考价值（前提是已有概率统计基础和 2–3 个能讲 10 分钟的项目）：

- **Week 1–3**：绿皮书（《A Practical Guide to Quantitative Finance Interviews》）1–6 章逐题做，zetamac 每天 10–15 分钟，LeetCode easy 每天 3–5 题，Heard on The Street 每天 5–10 题。
- **Week 3 末基准**：zetamac 30+，LeetCode medium 30 分钟内。
- **Week 5**：zetamac 35–40。
- **Week 7**：zetamac 45+，绿皮书无提示会做 70%+；约 Week 6–7 开始每周 2–3 次 mock interview。
- **Week 10**：zetamac 50+，medium 20 分钟内。
- **Week 11–12**：收缩到每天 10 分钟心算、一次 mock、保证睡眠。

分轨的话：**dev / quant dev 轨**把算法和 C++ 底层当主菜，LeetCode blind 75 / neetcode 150 覆盖基础 pattern，再叠加 order book 这类领域题。**researcher 轨**加 ISL，练习不用 sklearn 从零实现模型。**trader 轨**算法比重最小，心算和概率期望是命门，zetamac 是非做不可的，项目反而可以少花时间。

这套计划里 algorithm 那一块，如果靠自己从零摸索，最耗时间的是“见到新题不知道往哪个 pattern 上套”。AlgoMonster 的做法是把题按 pattern 组织：flowchart 把任何新题指向对应解法模板，约 48 个模板配 300 道精选题，每道题只训练一个 pattern，另有 speedrun 快速检验是否真的记住了。注意它的公司题库更新的是 Google、Meta、Amazon 这类大厂题，quant 公司的 OA 不在其中——所以它的正确定位是帮你把通用算法那一块在一个月内拾起来，省下的时间去练心算、概率和金融业务。算法基础已经扎实的人，这个产品对你没有增量，钱留着买书和 mock。👉 [开通 Pro 年付，把算法这一块先补齐](https://algo.monster/subscribe?fpr=li69)

另外两件事比刷题本身更影响结果。**项目 > GPA**：backtesting engine、波动率预测类 ML 项目、C++ order book simulator，每个要能脱稿讲 10 分钟的技术决策；有面经作者亲眼看到 3.5 GPA 拿 offer 压过 4.0 的候选人。**mock interview 的价值约等于 solo 练习的十倍**，纸上做题和开口边讲边做是两种技能，多数人拖延到面试前一两周才第一次开口，是最常见的失误。

## 常见问题

**网上面经可信吗？** Princeton 就业中心的原话是：Quora、Reddit、Glassdoor 上的内容由用户生成，未必准确反映你实际面试的内容和条件。面经当参考可以，当押题表不行。反过来，官方渠道反而是金矿——很多公司把备考资料放在官网 Careers 区和 YouTube 上，针对性强得多。

**该只投 Jane Street 和 Citadel 吗？** 投稿是 rolling 的，坑位先到先得。职位描述里写 "top university preferred" 吓走了约一半申请者，这恰恰是你仍该投的理由。广撒网的名单包括 SIG、IMC、Optiver、Flow Traders、Akuna、DRW、Five Rings、Jump。

**AlgoMonster 能退款吗？** 没有明确承诺。条款页没有退款章节，官方论坛既有退款成功的案例也有发邮件无人回复的案例，联系邮箱是 support@algo.monster。把它当“可能要据理力争”来预期，而不是买了不合适随时能退。

**只有一个月时间怎么办？** 那你已经晚了，此时最优策略不是学新东西：心算每天 10 分钟保手感，把简历上每一项过到能被追问到底，找校友做 2–3 次 mock，然后早投。

## 下单前的最后确认

把选择规则收拢：**备考一年内、需要补算法 pattern → Pro 年付 $99；预期两年内还要找工作 → Pro 买断 $189；trader 轨或算法已过关 → 不买，把预算花在书和 mock 上**。下单前确认三件事：当天价格页的实际数字（报价随促销浮动）；日历里设好续费提醒（无月付、取消不退已扣款）；quant 专项合作课不包含在 Pro 内，别把它算进预期。确认完就可以👉 [打开 AlgoMonster 价格页下单](https://algo.monster/subscribe?fpr=li69)，然后把省下来的精力投到心算和概率上，那才是多数人真正的短板。
