# Что мы читали, пока строили агента, который работает сам

[English](README.md) · **Русский**

*Список чтения из работы над SMA (Self-Mending Automation), личным оркестратором для ИИ-агентов. Код закрыт. Каждая публикация в шести основных группах повлияла на какое-то наше решение. Если идея у нас не подтвердилась, мы так и пишем. Вторая часть перечисляет, что ещё мы читали, по строке на каждую. Все ссылки открыты 30 декабря 2026 года.*

> **Как пользоваться списком.** Не читайте его подряд. Дайте ссылку своему агенту, пусть он прочитает публикации, и обсудите их с ним. Потом выберите одну гипотезу, попробуйте её на своей работе и измерьте, как было и как стало. Большинство идей вам ничего не даст, и лучше узнать это быстро. Это не курс, здесь ничего не продаётся, и SMA мы вам не предлагаем.

**74 публикации: 38 что-то у нас изменили, они стоят в шести группах и в том порядке, в каком мы читали бы их сейчас. [Ещё 36](#что-ещё-мы-читали) идут по одной строке, вместе с инструментами, которые мы смотрели.** Пять отмечены **★ Начать отсюда**. Наши цифры получены у одного владельца и на одной системе. Это повод проверить у себя, а не доказательство.

---

## 1. Обвязка: всё, что вокруг модели

**1. [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents)** · Anthropic, 2024 · **★ Начать отсюда**
- **О чём:** начинайте с самого простого, что работает. Агент нужен только там, где не хватает заранее заданных шагов.
- **Что изменилось у нас:** отсюда форма нашей работы. Это цепочка шагов, между шагами стоит проверка, а там, где работа может остановиться, решает человек.

**2. [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)** · Anthropic, 2025 · **★ Начать отсюда**
- **О чём:** делать по одной функции за раз, оставлять записи для следующего сеанса и не давать агенту менять список, по которому его проверяют. Можно только отметить пункт как пройденный.
- **Что изменилось у нас:** три правила в устройстве задачи для работника. Обещание записано списком, который можно проверить. Тесты трогать нельзя. Старые тесты прогоняются до первой правки.

**3. [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)** · Lance Martin, блог Claude, 2026
- **О чём:** правила, которые помогали старой модели, могут мешать новой. А агент, который не видит времени, плохо понимает, сколько он уже работает.
- **Что изменилось у нас:** работник видит счётчик: сколько прошло времени, сколько сделано ходов и насколько заполнен контекст.

**4. [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538)** · Daniel Jaroslawicz, Brendan Whiting, Parth Shah, Karime Maamari, 2025
- **О чём:** когда указаний сразу 500, даже лучшие модели выполняют 68 % и охотнее слушаются тех, что стоят раньше.
- **Что изменилось у нас:** мы перебрали свои правила по одному. Из 102 просмотренных 80 может проверять код, без модели.

**5. [Omission Constraints Decay While Commission Constraints Persist in Long-Context LLM Agents](https://icml.cc/virtual/2026/67826)** · Yeran Gamage, семинар ICML 2026
- **О чём:** в длинном разговоре «всегда делай» держится, а «никогда не делай» забывается: с 73 % на 5-м ходу до 33 % на 16-м.
- **Что изменилось у нас:** ещё один довод ставить запрет сторожем перед командой, а не фразой в тексте.

**6. [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988)** · Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, Martin Vechev, 2026
- **О чём:** в целом такие файлы не повышают долю решённых задач, а работа дорожает больше чем на 20 %. Но сами указания агенты выполняют.
- **Что изменилось у нас:** мы проверили, какие из наших письменных правил правда работают. Простое правило на каждый день соблюдено в 948 коммитах из 950. Правило, которое ждёт редкого случая, за 32 дня не сработало ни разу. Сколько таких случаев было, мы точно не знаем.

**7. [Hooks reference](https://code.claude.com/docs/en/hooks)** · документация Claude Code, Anthropic, 2026
- **О чём:** как поставить свою проверку перед каждым действием агента и что будет, если сама проверка сломалась.
- **Что изменилось у нас:** начните с раздела о сбоях. По умолчанию проверка, которая не успела ответить, пропускает действие. Мы посчитали попытки сделать одну запрещённую вещь, и заметная часть прошла мимо сторожа. Теперь все сторожа живут в одном постоянно работающем процессе, а если он сломан, ответ «нет».

---

## 2. Контекст и память

**8. [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)** · Anthropic, 2025
- **О чём:** место в контексте ограничено. Подгружайте нужное тогда, когда оно нужно, а помощники пусть возвращают короткую выжимку.
- **Что изменилось у нас:** статья скорее подтвердила, чем изменила. Записи о работе лежат в файлах вне разговора, а помощник отдаёт итог, а не всю свою историю.

**9. [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)** · Anthropic, 2026 · **★ Начать отсюда**
- **О чём:** то, что загружается каждый раз, должно быть маленьким и указывать на остальное. Когда несколько агентов писали на одну общую страницу, уцелел 41 факт из 57. Когда у каждого была своя страница и он цитировал дословно, уцелели все 57.
- **Что изменилось у нас:** у памяти появился ночной проход по прошлым разговорам, и сохранять он может только то, что человек правда сказал. Ещё мы сравнили свои заметки с этим и похожими решениями и увидели: ни в одной из 361 не написано, когда её читать. В новых заметках такая строка есть.

**10. [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)** · Yichao 'Peak' Ji, Manus, 2025
- **О чём:** не вычищайте ошибки из контекста: модель должна видеть, что уже не сработало.
- **Что изменилось у нас:** когда один сеанс передаёт работу другому, он передаёт и то, что отвергнуто, вместе с причиной.

**11. [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618)** · Qizheng Zhang, Changran Hu, Shubhangi Upasani и др., 2025
- **О чём:** если модель каждый раз переписывает память целиком, детали пропадают. Менять её надо маленькими кусками.
- **Что изменилось у нас:** ни одна модель не может переписать нашу память за один раз. Она предлагает отдельные правки, а вносит их код.

**12. [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956)** · Preston Rasmussen, Pavlo Paliychuk, Travis Beauvais, Jack Ryan, Daniel Chalef, 2025
- **О чём:** факту нужны даты: когда он был верен и когда система о нём узнала.
- **Что изменилось у нас:** даты мы взяли, графовую базу нет. Заметки остались обычными файлами с историей версий.

**13. [Reliable Post-Retrieval Assembly for Agent Memory: Separating Evidence Extraction from Policy Execution](https://arxiv.org/abs/2606.01435)** · Vikas Reddy, Sumanth Reddy Challaram, 2026
- **О чём:** найти нужные факты мало. Пусть модель выберет свидетельства, а правило, по которому из них получается ответ, применит отдельный шаг.
- **Что изменилось у нас:** какая версия заметки действует, решает код, а не модель. По словам самих авторов, это меньшая часть выигрыша. Большую даёт отдельный отбор свидетельств.

**14. [Can LLM Agents Organize Their Own Memory?](https://arxiv.org/abs/2611.11929)** · Zichuan Fu, Junjia Qi, Wenlin Zhang и др., 2026
- **О чём:** агент может хранить память в обычных связанных документах, если каждая выжимка ведёт к исходной записи.
- **Что изменилось у нас:** две проверки при записи заметки. Её источник должен существовать, и пробный поиск должен её находить.

**15. [Knowledge-Centric Self-Improvement](https://arxiv.org/abs/2607.19592)** · Xuefei Julie Wang, Lauren Hyoseo Yoon, Chengrui Qu и др., 2026
- **О чём:** улучшать надо общие знания, а не агента. Сами агенты могут быть одинаковыми и одноразовыми.
- **Что изменилось у нас:** заметка может сказать «пробовали, не вышло», а другой сеанс может с заметкой согласиться или поспорить.

---

## 3. Поиск: как найти нужную заметку

**16. [From BM25 to Corrective RAG: Benchmarking Retrieval Strategies for Text-and-Table Documents](https://arxiv.org/abs/2604.01733)** · Meftun Akarsu, Recep Kaan Karaman, Christopher Mierbach, 2026 · **★ Начать отсюда**
- **О чём:** на финансовых документах обычный поиск по словам обошёл поиск по смыслу (векторный). А лучше всего сработали оба вместе плюс повторная сортировка найденного.
- **Что изменилось у нас:** первой половиной этого вывода мы оправдывали то, что векторов у нас нет совсем.
- **Не подтвердилось:** потом мы наконец измерили на своей учебной базе. Поиск по словам ставил нужную заметку в первую тройку в 80,5 % случаев при 300 заметках и в 68,5 % при 3000. Узкий векторный слой поднял это до 88,7 % и 80,3 %. Подробно в [нашей заметке о поиске в памяти](../2026-11-05-agent-memory-recall/README.ru.md).

**17. [M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation](https://arxiv.org/abs/2402.03216)** · Jianlv Chen, Shitao Xiao, Peitian Zhang, Kun Luo, Defu Lian, Zheng Liu, 2024
- **О чём:** одна открытая модель умеет искать на многих языках, и по смыслу, и по словам.
- **Что изменилось у нас:** на ней и держится тот самый векторный слой. Мы ищем ею только заметки, написанные на другом языке, чем вопрос.
- **Не подтвердилось:** как обычный дополнительный слой она находила больше, но приносила и устаревшие правила. Из 10 вопросов, на которые ответа нет, поиск перестал молчать на всех. Раньше он молчал на 6.

**18. [On the Theoretical Limitations of Embedding-Based Retrieval](https://arxiv.org/abs/2508.21038)** · Orion Weller, Michael Boratko, Iftekhar Naim, Jinhyuk Lee, 2025
- **О чём:** один вектор на документ не может передать все сочетания нужных документов, какой бы хорошей ни была модель.
- **Что изменилось у нас:** пока список заметок недлинный, маленькая модель читает его целиком и выбирает. На одни векторы мы не полагаемся.

**19. [PageIndex: Next-Generation Vectorless, Reasoning-based RAG](https://pageindex.ai/blog/pageindex-intro)** · PageIndex, 2025
- **О чём:** пусть модель читает оглавление и сама доходит до нужного раздела, как это делает человек.
- **Что изменилось у нас:** длинный документ участвует в поиске как дерево своих заголовков.
- **Не подтвердилось:** сам обход дерева мы убрали. Делать его на каждое сообщение слишком долго.

**20. [When Does Graph Expansion Help Personal-Corpus Retrieval?](https://tonydzi.github.io/papers/graph-rag-benchmark.pdf)** · Anton Dziatkovskii, 2026
- **О чём:** на заметках одного человека переход по ссылкам ухудшил 12 вопросов, улучшил 6 и ничего не изменил в 20.
- **Что изменилось у нас:** наш поиск идёт по ссылке на один шаг, не дальше. Поэтому мы так и оставили и новых связей не добавляем.

**21. [Learning to Retrieve from Agent Trajectories](https://arxiv.org/abs/2604.04949)** · Yuqi Zhou, Sunhao Dai, Changle Qu, Liang Pang, Jun Xu, Ji-Rong Wen, 2026
- **О чём:** что агент открыл, что пропустил и что пригодилось: на этом можно хорошо учить поиск.
- **Что изменилось у нас:** мы попробовали простую родственную идею, без обучения. Если сообщение похоже на прошлое, предложить документы, которые открывали тогда.
- **Не подтвердилось:** так нашлись 24 из 535 документов, которые наш поиск упустил, то есть 4,5 %. Планка была 10 %, и мы от идеи отказались.

---

## 4. Несколько агентов, проверка друг друга и учёба на ошибках

**22. [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)** · Anthropic, 2025
- **О чём:** если задача поставлена расплывчато, помощники повторяют работу друг друга и оставляют дыры.
- **Что изменилось у нас:** в нашем устройстве работы у каждого куска четыре поля: цель, вид результата, инструменты с границами и команда, которой он принимается.

**23. [Building a C compiler with parallel Claudes](https://www.anthropic.com/research/building-c-compiler)** · Nicholas Carlini, Anthropic, 2026
- **О чём:** агенты без присмотра решают ту задачу, за которую хвалит проверка. Поэтому проверка должна быть почти безупречной.
- **Что изменилось у нас:** в задаче записано и то, что обязано продолжать работать. Это проверяется вместе с новым.

**24. [Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents](https://arxiv.org/abs/2611.28244)** · Kelvin Kiu-Wai Tam, Newt Hue-Nam K. Nguyen, Tianshi Zheng и др., 2026
- **О чём:** отдельная запись о каждой прошлой попытке полезнее одной сводки, которую всё время переписывают.
- **Что изменилось у нас:** новая попытка видит короткую строку о каждой прежней и может открыть любую целиком. Раньше она видела только последнюю.

**25. [Counterfactual World Models: JEPAs That Reason About "What If"](https://arxiv.org/abs/2611.24778)** · Randall Balestriero, Yann LeCun, Kerda Varaku, 2026
- **О чём:** чтобы учиться на результате, надо отличать плохое решение от невезения.
- **Что изменилось у нас:** неудачная попытка передаёт урок дальше, только если причина никуда не денется. После обрыва сети работник просто пробует то же самое ещё раз.

**26. [Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)** · Yash Mehta, Chandan Singh, Weijia Xu и др., 2026
- **О чём:** описание можно проверить так: дать его свежему сеансу и попросить собрать вещь заново только по этому тексту.
- **Что изменилось у нас:** так мы проверяем записки о передаче дел. С запиской свежий сеанс набрал 14,5 из 15, без неё 2,5. Заодно нашлись две неверные ссылки и два пропущенных факта.

**27. [Self-Improvement Memory Enables Continual Recursive Self-Improvement](https://arxiv.org/abs/2611.18856)** · Xin Yu, Fei Xia, Jiaqi Pan и др., 2026
- **О чём:** про каждую правку обвязки записывайте, зачем она, чего ждали и что вышло.
- **Что изменилось у нас:** мы ведём такой журнал, и предсказание пишем до замера. Это отрезвляет: от одной правки памяти ждали, что дойдёт 45–65 % нужных заметок, а дошло 24 %.

**28. [GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance](https://arxiv.org/abs/2611.23476)** · Minghe Zhang, Xuetao Kang, Yifei Ming и др., 2026
- **О чём:** агент, который сам правит свои правила, часто делает себе хуже. Поэтому считайте отдельно то, что правка сломала, и то, что и раньше не работало.
- **Что изменилось у нас:** мы построили повтор записанных случаев для правок в правилах. Сама правка не может убрать старый случай или переписать его верный ответ.

**29. [Safe Personal RSI: Evaluating and Repairing Personal-Agent Updates](https://arxiv.org/abs/2611.23651)** · Jiapeng Pei, Yuhang Yao, Sitan Liu и др., 2026
- **О чём:** новую версию указаний проверяйте против нынешней. Если новая не прошла, остаётся старая. Проверка отклонила 20 из 21 попытки внести рискованную правку.
- **Что изменилось у нас:** мы так проверяем новую версию правил о том, что система решает без спроса. Одна серьёзная ошибка с деньгами, публикацией или секретами останавливает её, каким бы хорошим ни было среднее.

---

## 5. Безопасность

**30. [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813)** · Edoardo Debenedetti, Ilia Shumailov, Tianqi Fan и др., 2025
- **О чём:** не просите модель устоять перед вредным текстом. Устройте систему так, чтобы этот текст не мог ею управлять.
- **Что изменилось у нас:** что агенту можно, проверяется вне модели. Мы взяли сам принцип, а не всю их конструкцию.

**31. [Memory Poisoning Attack and Defense on Memory Based LLM-Agents](https://arxiv.org/abs/2601.05504)** · Balachandra Devarangadi Sunil, Isheeta Sinha, Piyush Maheshwari и др., 2026
- **О чём:** ложные воспоминания можно подсадить обычными вопросами. Если в памяти уже есть настоящие, сделать это намного труднее.
- **Что изменилось у нас:** учебные ловушки мы ставим в копию настоящей памяти, а не среди трёх выдуманных заметок. Оценка доверия, которую поставила модель, замком не считается.

**32. [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270)** · Ziqian Zhong, Aditi Raghunathan, Nicholas Carlini, 2025
- **О чём:** если тесты противоречат задаче, пройти их можно только обманом. Значит, обман можно измерить.
- **Что изменилось у нас:** правило в одну строку: кого судят, тот не пишет судью.

**33. [security-audit-skill](https://github.com/cloudflare/security-audit-skill)** · Cloudflare, на GitHub (даты на странице нет)
- **О чём:** один агент ищет дыры, а другой, со свежим взглядом, пытается опровергнуть каждую находку.
- **Что изменилось у нас:** мы один раз прогнали это на своём коде, и время потратили не зря. Обязательным шагом перед каждым выпуском это пока не стало, а должно.

---

## 6. Тесты и измерения

**34. [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)** · Anthropic, 2026 · **★ Начать отсюда**
- **О чём:** для начала хватит 20–50 простых задач из настоящих провалов. И часто лучше оценивать результат, а не путь к нему.
- **Что изменилось у нас:** мы начинаем с настоящих провалов, а не с придуманных вопросов. Экзамен для памяти собран из настоящих сообщений, и верные ответы размечены до того, как кто-то увидел, что ответила система.

**35. [Proposal: A Real Benchmark for Long-Term AI Memory Systems](https://penfieldlabs.substack.com/p/proposal-a-new-benchmark-for-long)** · Penfield, 2026
- **О чём:** в популярном тесте памяти 6,4 % верных ответов оказались неверными, а модель-судья приняла 63 % ответов, которые испортили нарочно.
- **Что изменилось у нас:** мы не выбираем систему памяти по её публичным баллам. Свои результаты даём с интервалом, а «не знаю» считаем отдельным классом.

**36. [Generalization in Adaptive Data Analysis and Holdout Reuse](https://arxiv.org/abs/1506.02629)** · Cynthia Dwork, Vitaly Feldman, Moritz Hardt и др., 2015
- **О чём:** если всё время сверяться с одним и тем же закрытым тестом, под него подстроишься, даже ни разу его не увидев.
- **Что изменилось у нас:** закрытый экзамен проводится один раз. Когда его ошибки узнали те, кто строит, он потрачен, и следующий собирают из новых сообщений.

**37. [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813)** · Di Wu, Hongwei Wang, Wenhao Yu, Yuwei Zhang, Kai-Wei Chang, Dong Yu, 2024
- **О чём:** память состоит из нескольких умений. Два из них: заметить, что факт изменился, и признать, что ответа нет.
- **Что изменилось у нас:** оба стали отдельными классами в наших тестах. Поиск, который всегда что-нибудь да выдаёт, не проходит.

**38. [Control-Plane Placement Shapes Forgetting: An Architectural Study of Agent Memory Across Thirteen System Configurations](https://arxiv.org/abs/2606.15903)** · Dongxu Yang, 2026
- **О чём:** умение забывать почти не проверяют, а правила без модели набрали 0 %, когда просьба забыть пришла на другом языке.
- **Что изменилось у нас:** мы проверяем и то, что прийти *не* должно: заменённые правила и заметки чужого проекта. И спрашиваем на одном языке о заметках, написанных на другом.

---

## Что ещё мы читали

Те же шесть тем, по строке на публикацию. Курсивом наш вывод на тот день, когда мы её читали. Нет курсива, значит, и вывода, который стоит повторять, нет.

### Обвязка

- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) · Zezi Zeng, Yuke Zhao, Muzhao Tian и др., 2026: короткое задание, командная строка и счётчик обошли обвязки самих производителей. *Своя проба короткого задания ещё впереди.*
- [Language Model Harnesses can be Compositional Generalizers](https://arxiv.org/abs/2611.28298) · Alex L. Zhang, Souradip Chakraborty, Omar Khattab, 2026: держать контекст снаружи и делить длинную задачу на куски, которые модель уже умеет решать. *Направление для главного сеанса, пока не построено.*
- [EfficientSkill: Learning Skills for Token-Efficient Multi-Turn Agents](https://arxiv.org/abs/2611.19823) · Deep Shah, Sanket Badhe, Nehal Kathrotia, Priyanka Tiwari, 2026: сначала добиться, чтобы навык работал, потом сократить его без потери точности. *Взяли правило: сокращение принять или откатить.*
- [LongCapHarness: Capability-Guided Auto-Harnessing for Long-Context Reasoning](https://arxiv.org/abs/2611.10463) · Tao Zhang, Yuhang He, 2026: обвязка, настроенная на учебном наборе, вместо дообучения помогает малым моделям с длинными текстами. *Пока отложили.*
- [The new rules of context engineering for Claude 5 generation models](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/) · Thariq Shihipar, блог Claude, 2026: почему из системного промпта Claude Code убрали больше 80 %. *Взяли мысль: правила стареют вместе с моделью.*
- [Loop engineering: Getting started with loops](https://claude.com/resources/articles/getting-started-with-loops) · Delba de Oliveira, Michael Segner, Anthropic, 2026: четыре вида циклов и как каждый понимает, что пора остановиться. *Подтвердила то, что мы уже делали.*
- [A field guide to Claude Fable 5: Finding your unknowns](https://claude.com/resources/articles/a-field-guide-to-claude-fable-finding-your-unknowns) · Thariq Shihipar, Anthropic, 2026: как попросить агента найти то, что вы забыли ему сказать. *Подтвердила привычку спрашивать до начала работы.*
- [Building always-on agents: agentic AI architecture](https://claude.com/resources/articles/building-always-on-agents) · William Hu, Anthropic, 2026: входящие, таймеры, память, права и исходящие. *Пока в нашем списке дел.*
- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) · Louis Claxton, Anthropic, 2026: как вести разработку с агентами, стадия за стадией. *Несколько проверок взяли в список дел.*
- [Getting started with Claude Code mods](https://claude.dev/blog/getting-started-with-claude-code-mods/) · Addy Osmani, блог Claude, 2026: маленькие модули, которые живут внутри сеанса Claude Code. *Годятся, чтобы показывать, а не чтобы охранять.*
- [MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · Anthropic, 2026: один сервер отдаёт и инструменты, и навыки, и долгие задачи. *Нам рано: это про масштаб.*
- [More ways to work with Claude: Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) · Anthropic, 2026: таблица или доска, которую человек и агент правят вместе. *Понравилось как способ общения, не построили.*
- [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) · документация Anthropic: готовая обвязка, которая работает в облаке производителя. *Мы остаёмся на своём компьютере.*

### Контекст и память

- [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · Arjun Kumar, Hatchery, 2026: автор доказывает, что поиск агента по своим же сырым записям обходит особые системы памяти. *Прошлые разговоры у нас тоже доступны поиску.*
- [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · Andrej Karpathy, 2026: модель собирает из исходников вики и следит за порядком в ней. *Похоже на наше, но хорошие ответы сами туда не попадают.*
- [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) · Alessio Devoto, Avinash Vem, Tara Safavi и др., 2026: одни модели сильно выигрывают, когда сами решают, что сжать, другие этим почти не пользуются. *Сжатие оставили обвязке.*
- [Cognitive Workspace: Active Memory Management for LLMs](https://arxiv.org/abs/2508.13171) · Tao An, 2025: рабочая память в несколько слоёв, как у человека. *Направление то же, на её цифры не опираемся.*
- [Verbalizable Representations Form a Global Workspace in Language Models](https://transformer-circuits.pub/2026/workspace) · Wes Gurnee, Nicholas Sofroniew, Adam Pearce и др., Anthropic, 2026: взгляд внутрь модели на те немногие мысли, которые она может удержать и назвать. *Очень интересно, но строить из этого нечего.*
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · документация Anthropic: почему от порядка частей в промпте зависит цена.

### Поиск

- [How We Built Our Knowledge Base](https://www.cerebras.ai/blog/how-we-built-our-knowledge-base) · Isaac Tai, Daniel Kim, Mike Gao, Cerebras, 2026: поиск на целую компанию, где одних векторов не хватило. *Для нашего тогдашнего размера слишком много.*
- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) · Diogo Almeida, TypeSafe AI, 2026: быстрая модель, которая только выбирает и к каждому выбору даёт вероятность. *Не взяли: закрытая, и текст уходит с компьютера.*

### Несколько агентов и учёба на ошибках

- [Recursive Harness Self-Improvement](https://arxiv.org/abs/2607.15524) · Hyunin Lee, Jinglue Xu, Jeffrey Seely и др., 2026: обвязку несколько раз переписывают, сравнивая её собственные прогоны. *Взяли осторожность: мнение модели только второе.*
- [CompoundingKernel: Self-Improving from Zero to First](https://arxiv.org/abs/2611.19230) · Qian Qu, Hongyang Wang, Wenbo Chen и др., 2026: больше тысячи агентов сразу, а упирается всё в надёжные замеры, не в их число. *Взяли: показывать решающую строку, а не ссылку.*
- [QDA: Closed-Loop LLM Quantization Design with Agents](https://arxiv.org/abs/2611.23388) · Xingyang Li, Tianlang Zhao, Song Han, Ligeng Zhu, 2026: агент подбирает рецепты, а оценивают его на данных, которых он не видит. *Взяли: скрипт, который вливает нашу работу, запускается из замороженной копии.*
- [Do LLM Agents Still Need to Be Told How to Self-Improve?](https://arxiv.org/abs/2611.23219) · Shobhita Sundaram, Cansu Sancaktar, Phillip Isola, 2026: если дать цель, бюджет и место для тренировки, сильная модель сама придумает, как учиться. *На потом, когда будет готова наша проверка.*
- [AutoRL: A Multi-Agent System towards Autonomous Reinforcement Learning](https://arxiv.org/abs/2611.17790) · Simon Tang, Wenjie Shi, Yongjing Yin и др., 2026: агенты следят за долгим обучением и вмешиваются, когда оно идёт не туда. *Взяли: назвать ожидаемый эффект, потом проверить.*
- [s³: Simple Scaling of Swarms via Cooperative Multi-agent RL](https://arxiv.org/abs/2611.08615) · Kunal Jha, Gonçalo Faria, Shuyue Stella Li и др., 2026: агенты сами учатся, когда работать в одиночку, а когда делиться. *Не наш масштаб.*
- [3 Years of Graph Engineering with LangGraph](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) · Sydney Runkle, Harrison Chase, LangChain, 2026: в настоящих графах агентов есть циклы: повторы, вопросы, исправления. *Помним предупреждение: не всё надо загонять в граф.*
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) · документация Anthropic: один координатор и его помощники внутри одного сеанса. *Задача другая: у нас много отдельных сеансов.*
- [Plan big, execute small](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/CMA_plan_big_execute_small.ipynb) · примеры Anthropic, на GitHub: сильная модель планирует, дешёвые читают, а разница измерена.
- [Advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) · документация Anthropic: модель подешевле посреди работы спрашивает совета у сильной. *Для нас новое; запомнили, не взяли.*

### Безопасность

- [Controllable Chains of Thought Can Reveal Less, Even Without Evasion Training](https://arxiv.org/abs/2611.21799) · Zheng-Xin Yong, Benjamin Arnav, Miles Wang и др., 2026: модель может не показать в рассуждениях, что решает ещё и скрытую задачу. *Наш проверяющий судит правку, а не объяснения.*
- [TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration](https://arxiv.org/abs/2611.32255) · Zizheng Guo, Yanqing Zhang, Nathaniel Pinckney и др., 2026: копия целой работающей среды, чтобы агент мог попробовать и вернуться назад. *Отложили: сначала способ подешевле.*

### Тесты и измерения

- [Holistic Evaluation and Failure Diagnosis of AI Agents](https://arxiv.org/abs/2605.14865) · Netta Madvil, Gilad Dym, Alon Mecilati и др., 2026: оценивать каждый шаг отдельно, чтобы найти место, где длинная работа сломалась. *Взяли мысль: у провалов есть названные виды.*
- [LifeVal: Evaluating AI Model Performance on Personalized Agentic Consumer Tasks](https://arxiv.org/abs/2611.06687) · Jenny Yang, Elizabeth Proehl, Anjan Bharadwaj и др., 2026: житейские задачи и правила их оценки, написанные теми, кто сам делал это в жизни. *Образец для проверки личного помощника, в списке дел.*
- [CI Playbooks](https://starsling.dev/ci-playbooks) · StarSling, 2026: как большие компании ускорили прогон тестов, со ссылками на сами правки. *Разбираем для своих тестов.*

### Инструменты и репозитории

Это не публикации, но мы на них учились. Большинство лежит на GitHub.

**Для агентов**

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) · Nous Research: агент, который ведёт заметки о вас и о своей работе. *Показал, как можно управлять агентом на ходу.*
- [bb](https://getbb.app/): открытая среда для агентов, которую дополняют обычной просьбой. *Понравилась отдельная копия кода на каждый разговор.*
- [Orca](https://github.com/stablyai/orca) · Stably AI: много агентов на своих подписках, на компьютере и в телефоне. *Образец для нашего окна, но не основа.*
- [Paperclip](https://github.com/paperclipai/paperclip): агенты, которыми управляют как фирмой. *Научил показывать, что работает прямо сейчас.*
- [Multica](https://github.com/multica-ai/multica): общая доска для людей и агентов. *Понравилось, что первая задача сама учит продукту.*
- [qm](https://github.com/yc-software/qm) · Y Combinator: обвязка агентов для целой команды. *Взяли испытание памяти и тихую пробу проверок.*
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) · DeepSeek: обвязка, где всё сделано плагинами. *Не как основа: это ещё предварительная версия.*
- [dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) · DeepSeek: опытный образец агента, который говорит с людьми и раздаёт работу. *Взяли тест: что модель получает на самом деле.*
- [Superpowers](https://github.com/obra/superpowers) · obra: навыки и порядок работы для агентов. *Взяли: писать, когда читать заметку, а не только о чём она.*
- [gstack](https://github.com/garrytan/gstack) · Garry Tan: проверка кода, тесты и сторож опасных команд. *Взяли общий счётчик номеров версий.*
- [claude-mem](https://github.com/thedotmack/claude-mem) · thedotmack: память между сеансами. *Взяли: сначала короткий указатель, подробности по запросу.*
- [MemPalace](https://github.com/MemPalace/mempalace): открытая система памяти. *Показала, что даёт поиск по смыслу.*
- [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) · KnowifyLab: превращает код в карту, которой можно задавать вопросы. *Взяли: отделять факты от толкования.*
- [Graphify](https://github.com/Graphify-Labs/graphify) · Graphify Labs: карта кода, документов и схем.
- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills): один короткий файл правил по замечаниям Карпаты. *Близко к правилам, которые у нас уже были.*
- [ponytail](https://github.com/DietrichGebert/ponytail) · Dietrich Gebert: лучший код тот, который не пришлось писать. *Взяли первый вопрос: нужно ли это вообще?*
- [caveman](https://github.com/JuliusBrussee/caveman) · Julius Brussee: короче ответы, меньше токенов. *Только для ответов, не для заметок и отчётов.*
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) · Panniantong: даёт агенту читать много сайтов и сетей. *Не наше дело, но понравилась его самопроверка.*
- [cua](https://github.com/trycua/cua) · trycua: агенты работают за настоящим компьютером в песочнице. *Понравилось: задачу судят по конечному состоянию.*
- [Puppeteer](https://github.com/puppeteer/puppeteer): браузер, которым управляет скрипт. *Взяли принцип: проверку в браузере можно повторить.*
- [Mosaic](https://mosaic.inc): сеансы работы всей команды в одном месте. *Сделали свой способ, как сеансам спрашивать друг друга.*
- [Neo4j](https://neo4j.com): графовая база данных. *Пока нет: наши заметки живут в файлах.*
- [Obsidian](https://obsidian.md/help): заметки как обычные связанные файлы. *Наши заметки в нём открываются.*

**Для дизайна**

- [affectUI](https://www.affectui.com/): готовые экраны для работы с агентами: очереди, одобрения, следы работы. *Постоянный источник для нашего дизайнера.*
- [Skills](https://github.com/MengTo/Skills) · Meng To: большой набор навыков дизайна для агентов. *Выбрали около десяти, чтобы переделать под себя.*
- [dream-loop](https://github.com/achimala/dream-loop) · achimala: картинка-образец, 3D-сцена и отдельный критик. *Взяли сам цикл, не код.*
- [blender-skills](https://github.com/EL4CTEO/blender-skills) · EL4CTEO: работа в Blender для агентов. *Выбрали 6 из 28, чтобы переделать под себя.*
- [Astryx](https://github.com/meta/astryx) · Meta: дизайн-система, рассчитанная и на агентов. *Ждём версию 1.0.*
- Движение: [Anime.js](https://animejs.com), [GSAP](https://gsap.com), [Rive](https://rive.app), [LottieFiles](https://lottiefiles.com), [Shader Gradient](https://shadergradient.co).
- Значки, шрифты и цвет: [Iconoir](https://iconoir.com), [Fontshare](https://www.fontshare.com), [Typescale](https://typescale.com), [Realtime Colors](https://www.realtimecolors.com).
- Галереи, чтобы смотреть: [Footer](https://www.footer.design/), [Dark Mode Design](https://www.darkmodedesign.com), [Cosmos](https://www.cosmos.so/), [DesignBookmark](https://designbookmark.com), [Slidshift](https://slidshift.com).
- [Higgsfield Miracle](https://higgsfield.ai/miracle) · Higgsfield: правка видео прямо во время просмотра. *Объявлено, но ещё не открыто.*

---

## Если у вас один вечер

Прочитайте номера 2 и 34. Потом выпишите десять последних случаев, когда агент вас подвёл, и сделайте из них десять маленьких тестов. Этот список научит вас большему, чем наш.

**Вопрос к вам.** Какая публикация правда изменила вашу работу, а какая казалась верной и провалилась на ваших данных?

---

*Автор: Матвей. Текст: [CC BY 4.0](../LICENSE). Публикации принадлежат их авторам.*
