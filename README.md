# 你好，我是 eastyou

把重复劳动交给命令行，用 Python 标准库写零依赖的小工具。

所有项目均以 [MIT](https://opensource.org/licenses/MIT) 协议开源，欢迎 Issue 与 PR。

## 项目一览

| 项目 | 一句话说明 | 技术点 |
| --- | --- | --- |
| [zh-text-stats](https://github.com/eastyou/zh-text-stats) | 中文文本统计：字数、标点、段落、阅读时长、高频词 | 正则、Unicode、argparse |
| [md-link-check](https://github.com/eastyou/md-link-check) | Markdown 死链检查：本地路径、标题锚点、外部链接 | 并发请求、锚点解析 |
| [srt-tool](https://github.com/eastyou/srt-tool) | SRT 字幕体检、平移、变速、转 WebVTT | 时间轴运算、边界处理 |
| [portpeek](https://github.com/eastyou/portpeek) | 跨平台端口占用查询，看清哪个进程占了端口 | 子进程、多平台适配 |
| [jsonl-csv](https://github.com/eastyou/jsonl-csv) | JSONL 与 CSV 双向流式转换，适合大文件 | 流式 IO、CSV 转义 |
| [miniredis](https://github.com/eastyou/miniredis) | 用 asyncio 从零实现的迷你 Redis | RESP2、TTL、AOF |
| [pure-raytracer](https://github.com/eastyou/pure-raytracer) | 纯 Python 光线追踪渲染器 | 路径追踪、手写 PNG |
| [minihttpd](https://github.com/eastyou/minihttpd) | asyncio 版 HTTP/1.1 框架与服务器 | 路由、中间件、keep-alive |
| [cronit](https://github.com/eastyou/cronit) | cron 表达式校验与下次执行时间 | 解析器、时间搜索 |
| [classseat](https://github.com/eastyou/classseat) | 班级座位表：前排优先、固定座位、需分开，输出可打印 A4 | 约束满足、多轮随机重试 |
| [classpick](https://github.com/eastyou/classpick) | 课堂随机点名与分组，一轮不重复、可排除请假 | 随机抽样、状态持久化 |
| [gradekit](https://github.com/eastyou/gradekit) | 成绩分析：各科平均分、及格率与分数段分布 | CSV 校验、统计、SVG 图表 |
| [chemviz](https://github.com/eastyou/chemviz) | 初中化学可视化：元素周期表、原子结构、分子模型与方程式配平 | SVG 绘图、分数高斯消元 |
| [physicsviz](https://github.com/eastyou/physicsviz) | 初中物理可视化：凸透镜光路、串并联电路、运动图像 | 成像公式、电路计算、SVG |
| [mathviz](https://github.com/eastyou/mathviz) | 初中数学可视化：函数图像、勾股定理、频数分布直方图 | 函数特征、SVG 坐标、统计 |
| [paperkit](https://github.com/eastyou/paperkit) | 试卷生成器：题库 CSV 生成可打印试卷与答案页 | CSV 校验、选项重排、打印排版 |
| [wordcard](https://github.com/eastyou/wordcard) | 英语单词默写纸：单词表 CSV 生成 A4 默写卡 | 模式切换、随机排序、打印排版 |
| [classtimer](https://github.com/eastyou/classtimer) | 课堂倒计时：预设时间、全屏显示、结束提示音 | 单文件 HTML、原生 JS、无依赖 |
| [timetable](https://github.com/eastyou/timetable) | 课程表生成器：课程 CSV 生成可打印课程表，自动检测冲突 | 时间区间、周次交集、A4 横向布局 |
| [geoviz](https://github.com/eastyou/geoviz) | 世界时区换算：终端查时差，生成 24 小时带对照图 | 固定偏移、跨日计算、表格对齐 |
| [mindmap](https://github.com/eastyou/mindmap) | 缩进大纲转 SVG 思维导图，可投屏可打印 | 树布局、贝塞尔曲线、文字宽度估算 |
| [mathdrill](https://github.com/eastyou/mathdrill) | 口算题生成器：四则运算自由组合，自动去重，生成 A4 练习纸 | 随机生成、题目指纹、打印排版 |
| [labbook](https://github.com/eastyou/labbook) | 实验记录单：实验清单 CSV 生成可打印 A4 记录单 | CSV 校验、分隔符解析、打印排版 |
| [dutyrota](https://github.com/eastyou/dutyrota) | 值日轮值表：名单均衡轮转，自动标注日期并打印 | 均衡分配、同日去重、日期计算 |
| [tianzige](https://github.com/eastyou/tianzige) | 田字格练字帖：生字表生成 A4 字帖，支持描红与米字格 | 分页排版、CSS 格线、打印 |
| [clockdrill](https://github.com/eastyou/clockdrill) | 钟表练习纸：看钟面写时间、看时间画指针 | SVG 钟面、角度计算、答案页 |
| [wordsearch](https://github.com/eastyou/wordsearch) | 英语单词找词游戏：单词表生成字母网格与答案 | 网格放置、交叉校验、答案高亮 |
| [graphpaper](https://github.com/eastyou/graphpaper) | 方格纸 / 点阵纸 / 坐标纸生成器，A4 精确排版可直接打印 | SVG 网格、坐标刻度、毫米排版 |
| [nametag](https://github.com/eastyou/nametag) | 姓名桌牌：名单 CSV 生成 A4 折叠桌牌，前后两面镜像 | CSV 校验、旋转镜像、自适应字号 |
| [maze](https://github.com/eastyou/maze) | 迷宫生成器：完美迷宫配入口出口，可选答案页 | DFS 生成、BFS 求解、SVG 绘制 |
| [sudoku](https://github.com/eastyou/sudoku) | 数独生成器：唯一解、三档难度、可选答案页 | 位掩码回溯、MRV、唯一解校验 |
| [certkit](https://github.com/eastyou/certkit) | 奖状生成器：名单 CSV 生成 A4 横向可打印奖状 | CSV 编码识别、自适应字号、SVG 排版 |
| [readinglog](https://github.com/eastyou/readinglog) | 阅读记录表：书目 CSV 生成 A4 可打印表格 | CSV 校验、分页、打印排版 |
| [bingo](https://github.com/eastyou/bingo) | 课堂宾果卡：词表生成 A4 卡片与叫号单 | 随机分卡、去重校验、打印排版 |
| [flashcard](https://github.com/eastyou/flashcard) | 双向记忆卡：术语释义 CSV 生成正反面卡片 | 双面镜像、字号自适应、打印排版 |
| [attendance](https://github.com/eastyou/attendance) | 班级考勤表：名单生成整月 A4 横向表格 | 月份校验、周末标色、自动分页 |
| [answersheet](https://github.com/eastyou/answersheet) | 选择题答题卡：按题量生成 A4 涂卡答题卡 | 分栏分页、选项字母、打印排版 |
| [lessonplan](https://github.com/eastyou/lessonplan) | 教案模板：分节文本生成 A4 教案 | 文本解析、编码识别、文档排版 |
| [weeklyplan](https://github.com/eastyou/weeklyplan) | 学生周计划表：任务 CSV 生成一周计划 | 星期归一化、日期计算、打印排版 |
| [rubric](https://github.com/eastyou/rubric) | 评分量规：维度与等级 CSV 生成 A4 评价表 | CSV 校验、等级扩展、打印排版 |
| [syllabus](https://github.com/eastyou/syllabus) | 教学进度表：周次 CSV 生成学期进度表 | 周次校验、分页、打印排版 |
| [booklabel](https://github.com/eastyou/booklabel) | 图书标签：书名编号 CSV 生成标签纸 | 自动编号、行列布局、打印排版 |
| [homeworklog](https://github.com/eastyou/homeworklog) | 作业收缴表：学生名单与作业项目生成 A4 登记表 | 任务解析、连续编号、自动分页 |
| [parentlog](https://github.com/eastyou/parentlog) | 家校沟通记录：CSV 生成记录表，支持学生筛选与方式汇总 | 日期校验、精确筛选、统计分页 |
| [errorbook](https://github.com/eastyou/errorbook) | 错题整理册：错题 CSV 生成 A4 卡片与复习打卡页 | 科目筛选、卡片分页、打印排版 |
| [tangram](https://github.com/eastyou/tangram) | 七巧板活动包：精确裁剪图与拼搭挑战卡 | 多边形几何、面积守恒、SVG 排版 |
| [spirodraw](https://github.com/eastyou/spirodraw) | 万花尺描摹画册：参数方程生成内摆线画册 | 闭合周期、视觉去重、SVG 曲线 |
| [storydice](https://github.com/eastyou/storydice) | 故事骰子：四类故事要素的可打印折叠骰子 | 立方展开图、可复现随机、打印折叠 |
| [fractionkit](https://github.com/eastyou/fractionkit) | 分数条教具：精确等分的分数、小数、百分数对照条 | 分数运算、自适应字级、打印裁剪 |
| [numberline](https://github.com/eastyou/numberline) | 数轴练习纸：可配置范围、步长与留空标签 | 整数刻度、毫米排版、SVG |
| [geoboard](https://github.com/eastyou/geoboard) | 几何钉板：可打印点阵钉板与面积周长挑战卡 | 点阵坐标、题库、分页 |
| [metronome](https://github.com/eastyou/metronome) | 课堂节拍器：离线单文件，重拍高亮与倒计时 | Web Audio、状态机、响应式 |
| [morsecode](https://github.com/eastyou/morsecode) | 摩尔斯电码：命令行编解码与可打印练习卡 | 编码表、双向转换、打印排版 |
| [exitticket](https://github.com/eastyou/exitticket) | 课堂出门条：五种模板的 A4 四联反馈卡 | 模板注册表、裁切线、分页 |
| [starwheel](https://github.com/eastyou/starwheel) | 旋转星图：按纬度生成可裁剪组装的 A4 星图 | 极射投影、亮星星表、打印组装 |
| [moonphase](https://github.com/eastyou/moonphase) | 月相日历：月龄、月相图标与四相时刻 | 朔望周期、SVG 月相、日历排版 |
| [sundial](https://github.com/eastyou/sundial) | 日晷制作卡：按纬度计算时刻线的模板 | 日晷公式、半球镜像、模板排版 |
| [unitcircle](https://github.com/eastyou/unitcircle) | 单位圆转盘：三角函数值盘与对照表 | 弧度换算、三角函数、可剪指针 |
| [pixelgrid](https://github.com/eastyou/pixelgrid) | 像素画网格：坐标编号与按坐标涂色 | 行列坐标、图案缩放、颜色图例 |
| [storyboard](https://github.com/eastyou/storyboard) | 分镜纸：定格动画与短片分镜模板 | 分镜分页、画幅比例、通栏布局 |
| [cipherwheel](https://github.com/eastyou/cipherwheel) | 凯撒密码转盘：可打印同心圆盘、命令行编解码与解码练习卡 | 字母环旋转、SVG 同心圆、打印排版 |
| [logicgrid](https://github.com/eastyou/logicgrid) | 逻辑推理题生成器：4×4 逻辑网格，唯一解校验 | 排列枚举、线索贪心、唯一解 |
| [timeline](https://github.com/eastyou/timeline) | 历史事件时间轴：CSV 生成可打印的 A4 时间轴 | CSV 校验、比例定位、自动分页 |
| [mapgrid](https://github.com/eastyou/mapgrid) | 经纬网练习纸：可配置经纬范围、坐标题与答案页 | 等距投影、SVG 刻度、半球判断 |
| [quizbowl](https://github.com/eastyou/quizbowl) | 课堂抢答计分板：离线单文件、多队计分与倒计时 | 单文件 HTML、原生 JS、Web Audio |
| [patternblocks](https://github.com/eastyou/patternblocks) | 图案积木裁剪片：统一边长的几何积木与挑战卡 | 多边形几何、鞋带公式、页面布局 |
| [crossword](https://github.com/eastyou/crossword) | 填字游戏生成器：词条 CSV 自动交叉排版 | 交叉放置、网格编号、线索分类 |
| [nonogram](https://github.com/eastyou/nonogram) | 数织谜题：唯一解校验与行列提示 | 回溯求解、唯一性判定、网格分隔 |
| [poemcard](https://github.com/eastyou/poemcard) | 古诗竖排卡片：逐字排版的展示卡与书写稿纸 | 竖排布局、SVG 定位、自适应字号 |
| [cursive](https://github.com/eastyou/cursive) | 英文连笔字帖：四线三格描摹与空白练习行 | 四线格、按词换行、打印排版 |
| [slidingpuzzle](https://github.com/eastyou/slidingpuzzle) | 数字华容道：可解性判定、可打印棋盘与可玩版 | 逆序数、曼哈顿距离、单文件 HTML |
| [chessboard](https://github.com/eastyou/chessboard) | 国际象棋棋盘：FEN 局面、棋子裁剪片与练习卡 | FEN 解析、SVG 棋盘、Unicode 棋子 |
| [abacus](https://github.com/eastyou/abacus) | 算盘读数练习纸：数字画成上二下五的算盘 | 珠算模型、SVG 珠子、打印排版 |
| [spellingbee](https://github.com/eastyou/spellingbee) | 拼词蜂巢：7 字母谜题判词、计分与卡片 | 词表筛选、蜂巢几何、计分规则 |
| [truthtable](https://github.com/eastyou/truthtable) | 真值表工具：布尔表达式解析与练习纸 | 递归下降、运算符优先级、真值枚举 |
| [romannum](https://github.com/eastyou/romannum) | 罗马数字转换、标准写法校验与练习纸 | 减法记数、规范校验、题目生成 |
| [braille](https://github.com/eastyou/braille) | 英文盲文：Grade 1 编码解码与点字卡 | 六点单元、Unicode 盲文、点阵 SVG |
| [typingdrill](https://github.com/eastyou/typingdrill) | 离线英文打字练习：单文件 HTML | 实时高亮、WPM 统计、零依赖前端 |
| [numberbase](https://github.com/eastyou/numberbase) | 进制转换练习纸：2~36 进制互转与 A4 答案页 | 进制解析、随机出题、打印排版 |
| [cryptarithm](https://github.com/eastyou/cryptarithm) | 字母算式谜：求解与可打印练习纸 | 按列回溯、进位剪枝、唯一性校验 |
| [wordroots](https://github.com/eastyou/wordroots) | 英语词根词缀卡片与词义小测 | 词缀数据、干扰项生成、卡片排版 |
| [solarscale](https://github.com/eastyou/solarscale) | 太阳系比例海报：真实比例的天体与距离 | 比例换算、SVG 圆、A4 海报 |
| [staffnotes](https://github.com/eastyou/staffnotes) | 五线谱识谱卡：音名、频率与加线 | 谱表坐标、十二平均律、SVG 谱线 |
| [sentencemix](https://github.com/eastyou/sentencemix) | 句子重排练习纸：中英词卡打乱 | 分词、确定性打乱、打印排版 |
| [unitconv](https://github.com/eastyou/unitconv) | 单位换算练习纸：长度、质量、时间、容积 | 单位表、精确换算、打印排版 |
| [primefactor](https://github.com/eastyou/primefactor) | 质因数分解与因数树练习纸 | 试除分解、树布局、SVG 绘制 |
| [fractionops](https://github.com/eastyou/fractionops) | 分数四则运算练习纸与答案页 | Fraction、带分数解析、随机出题 |
| [noteduration](https://github.com/eastyou/noteduration) | 音符时值与小节补全练习 | 拍号换算、附点音符、SVG 符头 |
| [nets](https://github.com/eastyou/nets) | 长方体展开图：表面积、体积与折叠图 | 六面布局、尺寸校验、SVG 排版 |
| [symmetry](https://github.com/eastyou/symmetry) | 轴对称图形补全练习：四种对称轴 | 网格镜像、对称轴判定、打印排版 |
| [solarterms](https://github.com/eastyou/solarterms) | 二十四节气：太阳黄经推算日期、季节查询与年历练习纸 | 天文算法、日期推算、打印排版 |
| [idiomchain](https://github.com/eastyou/idiomchain) | 成语接龙：词库查询、接龙生成与练习纸 | 图搜索、回溯、打印排版 |
| [colorwheel](https://github.com/eastyou/colorwheel) | 色相环：互补、邻近、三角配色与练习纸 | HSL 换算、SVG 扇形、打印排版 |
| [rulerread](https://github.com/eastyou/rulerread) | 厘米尺读数：零刻度与非零起点练习纸 | SVG 刻度、长度换算、打印排版 |
| [change](https://github.com/eastyou/change) | 购物找零：总价、付款、找零与硬币图 | 整数分运算、贪心拆分、SVG |
| [venn](https://github.com/eastyou/venn) | 韦恩图：二/三集合交并差与练习纸 | 集合运算、区域枚举、SVG 三圆 |
| [protractor](https://github.com/eastyou/protractor) | 量角器：0–180° 内外圈读数与读角画角练习 | SVG 圆弧、角度分类、打印排版 |
| [thermometer](https://github.com/eastyou/thermometer) | 温度计：-30–50°C 读数与温差练习 | 刻度映射、零上零下、SVG |
| [numberbond](https://github.com/eastyou/numberbond) | 数的分合：十格阵与求部分求总数练习 | 分合模型、十格阵、打印排版 |
| [placevalue](https://github.com/eastyou/placevalue) | 位值积木：千/百/十/个读数与组数 | 数位拆解、积木绘制、打印排版 |
| [coordinate](https://github.com/eastyou/coordinate) | 四象限坐标：读点、连点成图与答案页 | 象限判定、坐标映射、SVG 网格 |
| [decimalgrid](https://github.com/eastyou/decimalgrid) | 小数方格图：涂色读数与小数百分数互化 | 百分位模型、约分、SVG 方格 |
| [multtable](https://github.com/eastyou/multtable) | 乘法口诀表：可打印口诀表、填空练习纸与口诀查询 | 口诀生成、题目去重、SVG |
| [columnmath](https://github.com/eastyou/columnmath) | 竖式计算练习纸：加减乘的竖式排版与答案页 | 数位对齐、部分积、A4 排版 |
| [pinyinpad](https://github.com/eastyou/pinyinpad) | 汉语拼音：声母韵母总表、声调标注与练习纸 | 标调规则、音节拆分、打印排版 |
| [watercycle](https://github.com/eastyou/watercycle) | 水循环：可打印示意图、环节查询与练习纸 | SVG 示意图、环节数据、练习题生成 |
| [plantcell](https://github.com/eastyou/plantcell) | 细胞结构：标注挂图、结构查询与练习纸 | SVG 标注、动植物差异、练习题 |
| [wordfamily](https://github.com/eastyou/wordfamily) | 英语词族：卡片、单词查询与补全练习纸 | 词族数据、押韵判断、打印排版 |
| [hundredchart](https://github.com/eastyou/hundredchart) | 百数表：完整表、挖空表与位置/相邻数/跳数练习 | SVG 网格、边界处理、打印排版 |
| [rounding](https://github.com/eastyou/rounding) | 四舍五入：整十/整百/整千取整与数轴示意 | 整数取整、刻度区间、SVG |
| [plurals](https://github.com/eastyou/plurals) | 名词复数：六类规则与单复数互转 | 规则表、反向还原、练习生成 |
| [contractions](https://github.com/eastyou/contractions) | 缩略形式：49 组双向转换与练习纸 | 对照表、大小写归一、打印排版 |
| [foodchain](https://github.com/eastyou/foodchain) | 食物链：草原/海洋/森林的链条与角色 | 图查询、生产者判定、练习生成 |
| [constellation](https://github.com/eastyou/constellation) | 星座：五个星座连线图与星名归属题 | 坐标映射、SVG 连线、题库 |
| [timecalc](https://github.com/eastyou/timecalc) | 时间计算：时刻加减、跨日时长与课表 | 24 小时循环、12 小时制、SVG 时间轴 |
| [areaperimeter](https://github.com/eastyou/areaperimeter) | 面积与周长：六种图形与组合图形 | 参数校验、SVG 标注、练习单 |
| [punctuation](https://github.com/eastyou/punctuation) | 中文标点：规则、配对检查与练习 | 16 个标点、配对检查、题库 |
| [synonyms](https://github.com/eastyou/synonyms) | 近义词反义词：查询与两类练习 | 双向查询、连线题、选择题 |
| [weatherchart](https://github.com/eastyou/weatherchart) | 天气记录：CSV 统计与图表报告 | 数据校验、柱状图、折线图 |
| [provincecapitals](https://github.com/eastyou/provincecapitals) | 省级行政区与省会配对练习 | 34 个行政区、别名补全、题库 |
| [calendarquiz](https://github.com/eastyou/calendarquiz) | 日历推理：月历生成、星期推算与日期差练习 | 日期算法、月历网格、确定性出题 |
| [verbtense](https://github.com/eastyou/verbtense) | 动词时态：规则与不规则变位、可打印练习页 | 词形变化、不规则词表、种子出题 |
| [wordladder](https://github.com/eastyou/wordladder) | 英语单词梯：BFS 最短路径与可打印练习卡 | BFS、词库校验、确定性出题 |
| [anglepairs](https://github.com/eastyou/anglepairs) | 角的分类与计算：余补角、钟面夹角、度分秒 | 角度边界、浮点容差、SVG 图示 |
| [tallychart](https://github.com/eastyou/tallychart) | 计数符号与统计图：频数表、柱状图、读图题 | CSV 校验、SVG 柱状图、统计 |
| [labtools](https://github.com/eastyou/labtools) | 实验器材：别名查询、分类浏览与用途配对 | 词表校验、别名解析、确定性配对 |
| [measureword](https://github.com/eastyou/measureword) | 中文量词：常见名词搭配查询、填空与选择题 | 词表校验、可接受量词、种子出题 |
| [radicals](https://github.com/eastyou/radicals) | 汉字偏旁：名称含义、字→偏旁与配对练习 | 44 个偏旁、269 字映射、题库 |
| [prepositions](https://github.com/eastyou/prepositions) | 英语方位介词：场景图、例句与四选一练习 | SVG 场景、介词搭配、种子出题 |
| [functionmachine](https://github.com/eastyou/functionmachine) | 函数机器：输入输出找规律与规则推断 | 规则解析、简单推断、SVG 图示 |
| [probability](https://github.com/eastyou/probability) | 简单概率：硬币、骰子、摸球与转盘实验 | 分数概率、期望值、SVG 图表 |
| [recycling](https://github.com/eastyou/recycling) | 垃圾分类：四分类查询、判断与配对练习 | 60 种物品、别名解析、题库 |
| [bodysystems](https://github.com/eastyou/bodysystems) | 人体八大系统：器官归属、功能查询与练习页 | 55 个器官、别名解析、种子出题 |
| [worldcapitals](https://github.com/eastyou/worldcapitals) | 世界国家首都：中英查询、大洲分组与练习 | 65 国、同洲干扰项、种子出题 |
| [homophones](https://github.com/eastyou/homophones) | 英语同音词：同音组、词义辨析与选词填空 | 66 组、答案唯一校验、题库 |
| [numberpatterns](https://github.com/eastyou/numberpatterns) | 数列规律：七类规律识别与下一项预测 | 优先级识别、二阶差分、练习页 |
| [firstaid](https://github.com/eastyou/firstaid) | 急救步骤卡：处理步骤、禁忌与判断练习 | 12 个场景、步骤排序、A4 卡片 |
| [simplemachines](https://github.com/eastyou/simplemachines) | 简单机械：杠杆、滑轮、斜面与轮轴计算 | 力矩平衡、机械效益、SVG 图示 |
| [animalclassification](https://github.com/eastyou/animalclassification) | 动物分类：脊椎五类与无脊椎类群查询练习 | 87 种动物、分类树、种子出题 |
| [rocks](https://github.com/eastyou/rocks) | 岩石分类：三大类岩石查询、鉴别与循环图 | 33 种岩石、矿物推断、SVG 循环 |
| [magnets](https://github.com/eastyou/magnets) | 磁铁与磁场：磁极作用、材料磁性判断 | 40 种材料、磁场线 SVG、题库 |
| [dynasties](https://github.com/eastyou/dynasties) | 中国朝代：年代、都城与时间轴排序练习 | 19 个朝代、年代比例、排序题 |
| [buoyancy](https://github.com/eastyou/buoyancy) | 浮力：阿基米德原理与浮沉判断 | 浮力计算、密度比较、SVG 示意 |
| [phonics](https://github.com/eastyou/phonics) | 自然拼读：字母组合发音规则与练习页 | 56 条规则、280 词、最长匹配 |
| [lightlab](https://github.com/eastyou/lightlab) | 光现象：反射、平面镜成像、折射与全反射计算 | 斯涅尔定律、临界角、SVG 光路 |
| [soundwave](https://github.com/eastyou/soundwave) | 声音三要素：音调、响度分贝与音色谐波 | 十二平均律、对数分贝、波形采样 |
| [inventions](https://github.com/eastyou/inventions) | 重要发明年表：查询统计、时间轴与配对练习 | 31 条数据、年代比例、种子出题 |
| [earthlayers](https://github.com/eastyou/earthlayers) | 地球圈层：深度定位、厚度比例与剖面图 | 分层数据、边界判定、SVG 同心圆 |
| [chartread](https://github.com/eastyou/chartread) | 统计图读图：柱状/折线/扇形与自动出题 | SVG 图表、占比计算、答案生成 |
| [wordproblems](https://github.com/eastyou/wordproblems) | 小学应用题：一步/两步题与 A4 练习纸 | 可复现随机、整除约束、安全表达式 |
| [circuitlab](https://github.com/eastyou/circuitlab) | 电路计算：串并联、欧姆定律、电功率与电路图 | 数值校验、SVG 电路图、种子出题 |
| [periodic](https://github.com/eastyou/periodic) | 元素查询：符号/序号/周期族检索与猜谜题 | 30+ 元素数据、分类过滤、种子出题 |
| [sentencecraft](https://github.com/eastyou/sentencecraft) | 语文句式：把被互转、陈述反问、扩缩句与关联词 | 规则改写、词库匹配、练习纸 |
| [statstools](https://github.com/eastyou/statstools) | 统计量：平均数/中位数/众数/极差/方差与出题 | 总体与样本方差、众数集合、种子出题 |
| [foodlabel](https://github.com/eastyou/foodlabel) | 营养成分表：每份换算、NRV 占比与能量分级 | 单位换算、占比计算、标签对比 |
| [rivers](https://github.com/eastyou/rivers) | 中国河流：长度/发源地/注入海域/流经省份查询 | 15 条数据、排序对比、SVG 条形图 |
| [phases](https://github.com/eastyou/phases) | 物态变化：六种变化方向、吸放热与晶体熔化曲线 | 状态判定、SVG 折线、种子出题 |
| [contour](https://github.com/eastyou/contour) | 等高线地形图：网格绘制、地形部位与坡度判读 | marching squares、坡度计算、SVG |
| [poemform](https://github.com/eastyou/poemform) | 古诗词格律：平仄标注、押韵识别与诗体判断 | 声调映射、韵部归并、模板生成 |
| [unitprice](https://github.com/eastyou/unitprice) | 单价与折扣：三量互算、打折满减与最优购买方案 | 整数分运算、方案比较、种子出题 |
| [datatable](https://github.com/eastyou/datatable) | 数据表统计：行/列合计、占比、排序与条件筛选 | CSV 解析、统计与筛选、打印排版 |
| [pressure](https://github.com/eastyou/pressure) | 压强：固体与液体压强、大气压估算与比较 | p=F/S、p=ρgh、教学近似公式 |
| [heat](https://github.com/eastyou/heat) | 热量：吸放热、燃料热值、热效率与混合终温 | Q=cmΔt、Q=mq、种子出题 |
| [solution](https://github.com/eastyou/solution) | 溶液：溶质质量分数、稀释加水与溶解度查询 | 质量分数、溶解度表、打印排版 |
| [bloodtype](https://github.com/eastyou/bloodtype) | ABO 血型遗传：基因型推导、亲子概率与方阵表 | 等概率组合、概率归一、表格对齐 |
| [microscope](https://github.com/eastyou/microscope) | 显微镜：放大倍数、视野直径与细胞计数 | 反比换算、平方关系、教学近似 |
| [mapscale](https://github.com/eastyou/mapscale) | 比例尺：图上距离换算、反求比例尺与线段比例尺 | 单位换算、SVG 比例尺、种子出题 |
| [combinatorics](https://github.com/eastyou/combinatorics) | 排列组合：计数、枚举、反求 n 与练习纸 | 阶乘计数、笛卡尔枚举、反求搜索 |
| [velocity](https://github.com/eastyou/velocity) | 速度：速度路程时间互算、平均速度与相遇问题 | v=s/t、单位换算、种子出题 |
| [molecalc](https://github.com/eastyou/molecalc) | 物质的量：相对分子质量、质量与摩尔换算 | 化学式解析、原子量、质量分数 |
| [cellcycle](https://github.com/eastyou/cellcycle) | 细胞分裂：细胞数倍增、周期各期与染色体表 | 2^n 倍增、周期拆分、SVG 环形图 |
| [seismic](https://github.com/eastyou/seismic) | 地震：P/S 波时差求震中距、走时与能量倍数 | 波速差定位、走时计算、震级能量 |
| [popstats](https://github.com/eastyou/popstats) | 人口统计：人口密度、三率与人口推算 | 出生死亡率、自然增长、迁移率 |
| [solidvolume](https://github.com/eastyou/solidvolume) | 立体图形：五种图形体积与表面积 | π 公式、母线勾股、种子出题 |
| [resistorcode](https://github.com/eastyou/resistorcode) | 电阻色环：四环五环识读与阻值反查 | 颜色表、倍率误差、SVG 练习纸 |
| [gcdlcm](https://github.com/eastyou/gcdlcm) | 最大公因数与最小公倍数：短除步骤与应用题 | 欧几里得、质因数分解、种子出题 |
| [inequality](https://github.com/eastyou/inequality) | 一元一次不等式：解题步骤、区间与数轴 | 移项变号、区间表示、SVG 数轴 |
| [eraconvert](https://github.com/eastyou/eraconvert) | 公元纪年：世纪年代换算与距今年数 | 世纪公式、年代尺、跨公元计算 |
| [bmihealth](https://github.com/eastyou/bmihealth) | 健康指数：BMI、基础代谢与每日饮水量 | BMI 分级、Mifflin-St Jeor、TDEE |
| [rhetoric](https://github.com/eastyou/rhetoric) | 语文修辞：八种修辞卡片与判断练习 | 例句库、四选一、打印卡片 |
| [similarity](https://github.com/eastyou/similarity) | 相似三角形：对应边求解、相似比缩放与判定 | 比例式、AA/SAS/SSS、SVG 标注 |
| [tides](https://github.com/eastyou/tides) | 潮汐：月龄判月相与潮汐类型、半日潮时刻推算 | 潮时累计、潮差分级、SVG 示意 |
| [clouds](https://github.com/eastyou/clouds) | 云的分类：十属云卡片、高度层归类与测验 | 云形图标、四选一、打印卡片 |
| [climate](https://github.com/eastyou/climate) | 气候类型：月气温降水判类型与典型图表 | 分级判定、SVG 双轴图、练习纸 |
| [xiehouyu](https://github.com/eastyou/xiehouyu) | 歇后语：内置题库查询、四选一测验与配对 | 题库校验、候选提示、连线配对 |
| [votecount](https://github.com/eastyou/votecount) | 投票计票：多数制、两轮制、即时决选与波达计分 | CSV 校验、轮次明细、方法对比 |
| [daylength](https://github.com/eastyou/daylength) | 昼夜长短：日出日落、昼长夜长与极昼极夜判定 | 太阳赤纬、时角计算、全年曲线 |
| [fivezones](https://github.com/eastyou/fivezones) | 地球五带：纬度判带、特征查询与分布示意图 | 五带划分、边界归属、SVG 剖面 |
| [pictograph](https://github.com/eastyou/pictograph) | 象形字：24 个字的字源卡片与猜字测验 | 甲骨文金文、四选一、打印字卡 |
| [phonetics](https://github.com/eastyou/phonetics) | 国际音标：44 个音标要领、例词与音标卡 | 音标表、口腔示意、四选一 |
| [circlekit](https://github.com/eastyou/circlekit) | 圆与扇形：周长、面积、弧长与圆环计算 | 公式换算、保留小数、练习纸 |
| [valence](https://github.com/eastyou/valence) | 化合价：价态查询、交叉法写化学式与读名 | 化合价表、最简约分、公式解析 |
| [microbe](https://github.com/eastyou/microbe) | 微生物：细菌真菌病毒特征卡与判类 | 三类对比、规则匹配、四选一 |
| [polyphone](https://github.com/eastyou/polyphone) | 多音字：30 个常用字的读音词例卡片 | 读音标注、词例释义、四选一 |
| [polygon](https://github.com/eastyou/polygon) | 多边形：内角和、正多边形内角外角 | 公式换算、边数反推、对角线数 |
| [planets](https://github.com/eastyou/planets) | 八大行星：特征卡、排行、对比与练习 | 行星数据、排序字段、四选一 |
| [silkroad](https://github.com/eastyou/silkroad) | 丝绸之路：路线、城市、商品与人物 | 路线节点、城市史实、双向交流 |
| [oceancurrent](https://github.com/eastyou/oceancurrent) | 洋流：16 条洋流性质、气候影响与渔场 | 暖寒流、渔场关联、SVG 分布图 |
| [tectonics](https://github.com/eastyou/tectonics) | 板块构造：六大板块、边界类型与典型地点 | 板块数据、边界判断、SVG 示意 |
| [air](https://github.com/eastyou/air) | 空气成分：占比、气体用途、质量与压缩计算 | 成分总和、气体性质、比例色条 |
| [boiling](https://github.com/eastyou/boiling) | 沸腾与蒸发：对比表、沸点随海拔估算 | 蒸发因素、沸点近似、分子示意 |
| [friction](https://github.com/eastyou/friction) | 摩擦力：三种摩擦类型、滑动摩擦计算 | 场景库、模糊匹配、SVG 示意 |
| [teeth](https://github.com/eastyou/teeth) | 牙齿：乳牙恒牙、类型结构、龋齿预防 | 牙期判断、成因链、刷牙要点 |
| [classical](https://github.com/eastyou/classical) | 文言虚词：10 个高频虚词用法与例句 | 一词多义、例句出处、四选一 |
| [photogrowth](https://github.com/eastyou/photogrowth) | 光合与呼吸作用：对比表、方程式与影响因素 | 场所条件、能量变化、SVG 循环 |
| [fossils](https://github.com/eastyou/fossils) | 化石与地质年代：形成步骤、类型与 13 个年代 | 年代排序、生物配对、时间轴 |
| [earthmotion](https://github.com/eastyou/earthmotion) | 地球自转与公转：昼夜交替、四季与昼夜长短 | 半球规律、节气对应、SVG 示意图 |
| [chickenrabbit](https://github.com/eastyou/chickenrabbit) | 鸡兔同笼：假设法求解、验算与应用题 | 整数解校验、步骤展示、SVG 图解 |
| [keju](https://github.com/eastyou/keju) | 科举制度：沿革、四级考试、人物与影响 | 层级称号、前三甲、影响双面 |
| [minerals](https://github.com/eastyou/minerals) | 矿物：莫氏硬度十级与 12 种矿物鉴别 | 硬度鉴定、光泽条痕、阶梯图 |
| [eclipse](https://github.com/eastyou/eclipse) | 日食与月食：类型、成因、条件与观测安全 | 三球位置、影子原理、SVG 示意 |
| [typhoon](https://github.com/eastyou/typhoon) | 台风：结构、形成条件、风力分级与防御 | 风眼云墙、分级判读、名称查询 |
| [energy](https://github.com/eastyou/energy) | 能源：可再生与不可再生分类、来源与用途 | 能源数据、环境影响、分类树 |
| [greenhouse](https://github.com/eastyou/greenhouse) | 温室效应与低碳生活：成因链、气体与建议 | 成因步骤、低碳分类、SVG 示意 |
| [proverb](https://github.com/eastyou/proverb) | 谚语俗语：45 条分类、释义与模糊查询 | 类别归类、情境选择、模糊匹配 |
| [volcano](https://github.com/eastyou/volcano) | 火山：结构、著名火山、喷发物与利弊 | 火山带、活休眠死、剖面示意 |
| [workenergy](https://github.com/eastyou/workenergy) | 功与机械能：功功率计算、能量形式与转化 | 公式换算、动能势能、场景分析 |
| [desert](https://github.com/eastyou/desert) | 沙漠：成因、地貌、著名沙漠与防治 | 沙丘绿洲、荒漠化、防治措施 |
| [glacier](https://github.com/eastyou/glacier) | 冰川：山岳大陆冰川、作用地貌与退缩 | 冰斗U形谷、侵蚀搬运堆积、SVG |
| [flower](https://github.com/eastyou/flower) | 花果实种子：花结构、传粉受精与种子 | 部位功能、传播方式、剖面示意 |
| [classicalword](https://github.com/eastyou/classicalword) | 文言实词：28 个古今异义与例句出处 | 词义变化、例句配对、四选一 |
| [conversion](https://github.com/eastyou/conversion) | 词性转换：34 组转换对与后缀规则 | 后缀规则、转换查询、四选一 |

---

## zh-text-stats

[![CI](https://github.com/eastyou/zh-text-stats/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/zh-text-stats/actions/workflows/ci.yml)

`wc -m` 对中文并不友好。这个工具把汉字、英文单词、数字、标点、段落分别统计，估算阅读时长，并提炼高频词，支持 JSON 输出。

```bash
zhstats article.txt --top 5
cat article.txt | zhstats --stdin --json
```

## md-link-check

[![CI](https://github.com/eastyou/md-link-check/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/md-link-check/actions/workflows/ci.yml)

文档一多就容易留下死链。扫描所有 Markdown，跳过代码块，检查本地路径、`#锚点` 和外部链接，发现问题时退出码为 1，可直接接入 CI。

```bash
mdlink docs --offline
mdlink . --json --concurrency 16
```

## srt-tool

[![CI](https://github.com/eastyou/srt-tool/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/srt-tool/actions/workflows/ci.yml)

字幕整体快了或慢了，不必打开图形软件。支持体检、整体平移、按倍速缩放、转 WebVTT，越界的字幕会自动裁剪或丢弃并给出统计。

```bash
srttool check ep01.srt
srttool shift ep01.srt -s -1.5 -o ep01.fixed.srt
srttool speed ep01.srt -r 1.25 -i
```

## portpeek

[![CI](https://github.com/eastyou/portpeek/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/portpeek/actions/workflows/ci.yml)

`Address already in use` 的排查工具。macOS 用 `lsof`，Linux 优先 `ss`，Windows 用 `netstat` + `tasklist`，统一成一张表；`--check` 用退出码告诉脚本端口是否空闲。

```bash
portpeek 3000 8080
portpeek --check 3000
```

## jsonl-csv

[![CI](https://github.com/eastyou/jsonl-csv/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/jsonl-csv/actions/workflows/ci.yml)

日志和模型输出常是 JSONL，Excel 和数据库更喜欢 CSV。边读边写，内存占用与文件大小无关；错误信息带行号，表头不一致会明确报错。

```bash
jsonlcsv to-csv -i events.jsonl > events.csv
jsonlcsv to-jsonl -i events.csv --infer-types
```

## miniredis

[![CI](https://github.com/eastyou/miniredis/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/miniredis/actions/workflows/ci.yml)

用 asyncio 从零写的 Redis：RESP2 线协议、增量解析、四种数据结构、键过期、AOF 持久化。兼容官方 `redis-cli`，79 个测试覆盖协议分片、命令语义与真实 socket。

```bash
miniredis-server --port 6399 --aof data.aof
miniredis-cli SET greeting hello
```

## pure-raytracer

[![CI](https://github.com/eastyou/pure-raytracer/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/pure-raytracer/actions/workflows/ci.yml)

纯 Python 光线追踪渲染器：漫反射、金属、玻璃折射、软阴影、景深，并用 `zlib` + `struct` 手写 PNG 编码，零第三方依赖。

![渲染示例](https://raw.githubusercontent.com/eastyou/pure-raytracer/main/examples/demo.png)

```bash
raytrace -o render.png -W 800 -H 450 -s 32
```

## minihttpd

[![CI](https://github.com/eastyou/minihttpd/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/minihttpd/actions/workflows/ci.yml)

基于 asyncio 的迷你 HTTP/1.1 框架：`{param}` 路由、中间件、JSON 请求体、静态文件、HEAD、405 自动协商、keep-alive 与流水线，附带 57 个测试。

```python
from minihttpd.app import App
from minihttpd.response import Response

app = App()

@app.get("/hello/{name}")
async def hello(request, name: str) -> Response:
    return Response.json({"hello": name})
```

## cronit

[![CI](https://github.com/eastyou/cronit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/cronit/actions/workflows/ci.yml)

cron 表达式工具：校验写法、翻译成中文、算出未来 N 次执行时间。支持范围、步长、逗号列表、英文缩写与 `@daily` 别名，能正确处理闰年 2 月 29 日。

```bash
cronit next "0 9 * * MON-FRI" -n 3
cronit explain "*/15 * * * *"
```

## classseat

[![CI](https://github.com/eastyou/classseat/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/classseat/actions/workflows/ci.yml)

给老师用的座位表生成器。近视的同学优先前排、个别同学固定座位、指定的两人不相邻，这些要求写进名单后一次生成 A4 横向座位表，可直接打印。

```bash
classseat -i 名单.csv --rows 6 --columns 7 --front-rows 2 -o 座位表.html
```

## classpick

[![CI](https://github.com/eastyou/classpick/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/classpick/actions/workflows/ci.yml)

课堂随机点名与分组。真正的随机抽样，可一次点多人；用状态文件保证一轮内不重复，点完自动开启新一轮；临时请假的同学可以排除。

```bash
classpick pick -i 名单.txt --state .classpick.json
classpick group -i 名单.txt -g 3
```

## gradekit

[![CI](https://github.com/eastyou/gradekit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/gradekit/actions/workflows/ci.yml)

把 Excel 成绩表另存为 CSV，一条命令得到各科平均分、中位数、及格率、优秀率和分数段分布，并生成一页 A4 打印报告。缺考自动跳过，报告只含汇总数据，不出现个人排名。

```bash
gradekit -i 成绩.csv -o 报告.html --csv 统计.csv
```

## chemviz

[![CI](https://github.com/eastyou/chemviz/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/chemviz/actions/workflows/ci.yml)

初中化学可视化：前 20 号元素周期表、原子结构示意图、9 种常见分子模型，一页 A4 横向打印。命令行还能算相对分子质量，并用线性代数自动配平化学方程式。

```bash
chemviz html -o 化学可视化.html
chemviz mass "Ca(OH)2"
chemviz balance "Fe + O2 = Fe3O4"
```

## physicsviz

[![CI](https://github.com/eastyou/physicsviz/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/physicsviz/actions/workflows/ci.yml)

初中物理可视化：输入物距和焦距就画出凸透镜成像光路，输入电阻和电压就算串并联电路，输入速度和时间就画 s-t、v-t 图像，结果可汇总成打印页。

```bash
physicsviz lens -u 30 -f 10
physicsviz circuit -t series -r 10,20 -v 6
physicsviz motion -v 5 -t 10
physicsviz html -o 物理可视化.html
```

## mathviz

[![CI](https://github.com/eastyou/mathviz/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/mathviz/actions/workflows/ci.yml)

初中数学可视化：一次函数、二次函数、反比例函数的图像与关键点，勾股定理的三正方形面积图，以及带平均数和中位数的频数分布直方图。

```bash
mathviz linear -k 2 -b 1
mathviz quadratic -a 1 -b -2 -c -3
mathviz pythagoras -a 3 -b 4
mathviz html -o 数学可视化.html
```

## paperkit

[![CI](https://github.com/eastyou/paperkit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/paperkit/actions/workflows/ci.yml)

试卷生成器：用 Excel 维护题库 CSV，一条命令生成可打印的 A4 试卷与答案页。支持选择题、填空题、打乱题目和选项，答案字母随选项同步重排。

```bash
paperkit -i 题库.csv -o 试卷.html --shuffle-questions --shuffle-options
```

## wordcard

[![CI](https://github.com/eastyou/wordcard/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/wordcard/actions/workflows/ci.yml)

英语单词默写纸：读单词表 CSV，生成看英文写中文、看中文写英文或英中交替的 A4 默写卡，可打乱顺序、切换 1~3 列，附答案页。

```bash
wordcard -i 单词.csv -o 默写纸.html --mode mixed --columns 2
```

## classtimer

[![CI](https://github.com/eastyou/classtimer/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/classtimer/actions/workflows/ci.yml)

课堂倒计时：生成单文件 HTML，双击即可全屏使用。预设 1/3/5/10 分钟，支持开始、暂停、重置、键盘快捷键和结束提示音，断网也能用。

```bash
classtimer -o 课堂计时.html --presets 1,3,5,10
```

## timetable

[![CI](https://github.com/eastyou/timetable/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/timetable/actions/workflows/ci.yml)

课程表生成器：用 Excel 维护课程 CSV，一条命令生成一页 A4 横向课程表。课块按真实时间比例绘制，同一天时间重叠且周次相交的课会被列出并用红框标出。

```bash
timetable -i 课程.csv -o 课程表.html --title "初二(3)班课程表"
```

## geoviz

[![CI](https://github.com/eastyou/geoviz/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/geoviz/actions/workflows/ci.yml)

世界时区换算：在终端一次查询多个城市，自动标注「前一天 / 次日」；也能生成一页 24 小时昼夜色带对照图，适合地理课讲时区和日界线。

```bash
geoviz convert --at "2026-11-21 12:00" --from 北京 --to 纽约,伦敦,东京
geoviz html --at "2026-11-21 12:00" --from 北京 -o 时区对照.html
```

## mindmap

[![CI](https://github.com/eastyou/mindmap/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/mindmap/actions/workflows/ci.yml)

把缩进大纲转换成 SVG 思维导图：空格或 Tab 表示层级，自动完成树形布局，输出单文件 HTML，可投屏、可打印。

```bash
mindmap -i 复习提纲.txt -o 思维导图.html --title "初中物理复习"
```

## mathdrill

[![CI](https://github.com/eastyou/mathdrill/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/mathdrill/actions/workflows/ci.yml)

口算题生成器：加、减、乘、除自由组合，数值范围和题目数量可调。减法不出负数，除法保证整除，加法和乘法会把 `3+5` 与 `5+3` 视为同一题去重。输出一页 A4 练习纸，附参考答案。

```bash
mathdrill --ops add,sub --max 20 --count 40 -o 口算练习.html
mathdrill --ops add,sub,mul,div --count 50 --seed 2026 -o 综合练习.html
```

## labbook

[![CI](https://github.com/eastyou/labbook/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/labbook/actions/workflows/ci.yml)

实验记录单生成器：用 Excel 维护实验清单 CSV，一条命令生成带目的、器材、步骤、安全提示和手写记录区的 A4 记录单。表头缺失、名称为空会指出具体行号。

```bash
labbook -i 实验清单.csv -o 实验记录单.html --rows 6
```

## dutyrota

[![CI](https://github.com/eastyou/dutyrota/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/dutyrota/actions/workflows/ci.yml)

值日轮值表生成器：名单交给它，指定周数、每周天数和每天人数，自动均衡轮转。任意两人值日次数最多相差 1 次，同一天不会重复，给出起始日期还能标出每周的具体日期。

```bash
dutyrota -i 名单.txt -o 值日表.html --weeks 4 --per-day 2 --start 2026-11-23
```

## tianzige

[![CI](https://github.com/eastyou/tianzige/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/tianzige/actions/workflows/ci.yml)

田字格练字帖生成器：输入生字，自动排成多页 A4 字帖。支持田字格、米字格和方格，每行前几个格子浅色描红，其余留白，自动分页并标注页码。

```bash
tianzige -i examples/zitie.txt -o 练字帖.html --rows-per-char 2
tianzige --text "永和九年" --grid mi --repeat 10 --trace 3 -o 米字格.html
```

## clockdrill

[![CI](https://github.com/eastyou/clockdrill/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/clockdrill/actions/workflows/ci.yml)

钟表练习纸生成器：看钟面写时间、看时间画指针，或两者混合。钟面用 SVG 绘制，时针按分钟偏移，符合真实钟表；时间按 1/5/10/15/30 分钟间隔生成并自动去重。

```bash
clockdrill --mode mix --count 12 --granularity 15 -o 钟表练习.html
```

## wordsearch

[![CI](https://github.com/eastyou/wordsearch/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/wordsearch/actions/workflows/ci.yml)

英语单词找词游戏生成器：把单词表放进字母网格，横竖斜八个方向随机藏词，单词可交叉共用字母。输出可打印的游戏页和彩色高亮答案页，附起始行列与方向箭头。

```bash
wordsearch -i examples/words.txt -o 找词游戏.html --size 12
```

## graphpaper

[![CI](https://github.com/eastyou/graphpaper/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/graphpaper/actions/workflows/ci.yml)

方格纸、点阵纸、坐标纸生成器：选好类型和 2~20 毫米的间距，一条命令输出可直接打印的 A4 页面。坐标纸带居中的 x/y 轴、箭头、每格刻度和整厘米数字；每 10 毫米一条加深辅助线，数格子不费眼。

```bash
graphpaper --type coordinate --spacing 5 --title "函数图像练习" -o 坐标纸.html
graphpaper --type dot --spacing 10 --pages 2 -o 点阵纸.html
```

## nametag

[![CI](https://github.com/eastyou/nametag/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/nametag/actions/workflows/ci.yml)

姓名桌牌生成器：名单 CSV 两列「姓名,班级」，自动识别 UTF-8 与 GBK，生成 A4 折叠桌牌。上半张旋转 180°，沿虚线对折后前后两面都是正的；字号按姓名长度自适应，同班重名会列出所在行。

```bash
nametag -i examples/students.csv -o 姓名桌牌.html --columns 2 --rows 2
nametag -i 名单.csv --strict -o 桌牌.html
```

## maze

[![CI](https://github.com/eastyou/maze/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/maze/actions/workflows/ci.yml)

迷宫生成器：DFS 挖出没有环的完美迷宫，左上角入口、右下角出口，格子自动缩放到 A4 可用区域。加 `--solution` 追加答案页，用 BFS 求出最短通路并标注步数。

```bash
maze --width 15 --height 22 --seed 2026 --solution -o 迷宫.html
```

## sudoku

[![CI](https://github.com/eastyou/sudoku/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/sudoku/actions/workflows/ci.yml)

数独生成器：先生成完整解，再逐格挖洞，每挖一格都用回溯计数确认解仍然唯一。简单 40 个提示数、中等 33 个、困难 28 个，`--solution` 追加答案页，填入的数字用蓝色标出。

```bash
sudoku --difficulty medium --seed 2026 --solution -o 数独.html
```

## certkit

[![CI](https://github.com/eastyou/certkit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/certkit/actions/workflows/ci.yml)

奖状生成器：用 Excel 维护一份「姓名,奖项,说明」名单，一条命令生成整套 A4 横向奖状。双线红框、红色「奖」印章、中文落款日期都是现成的，姓名过长自动缩小字号，正文自动折行。

```bash
certkit -i 获奖名单.csv --issuer 星海中学 --date 2026-11-21 -o 奖状.html
```

## readinglog

[![CI](https://github.com/eastyou/readinglog/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/readinglog/actions/workflows/ci.yml)

阅读记录表：把书单整理成「书名,作者,页数」，生成带序号、书名、作者、页数和开始/完成/签字栏的 A4 表格。按 `--rows` 自动分页，末页补空行，页脚统计总本数与总页数；不传书单则生成空白表。

```bash
readinglog -i 阅读书单.csv --rows 6 -o 阅读记录.html
```

## bingo

[![CI](https://github.com/eastyou/bingo/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/bingo/actions/workflows/ci.yml)

课堂宾果卡生成器：词表每行一个词，生成 A4 2×2 排版的卡片和末页三列叫号单。卡片互不重复，奇数尺寸中心留「★」自由格，支持 3×3、4×4、5×5 三种尺寸，`--seed` 固定后可以补印同一批。

```bash
bingo -i 单词表.csv --size 5 --count 8 --seed 2026 -o 宾果.html
bingo -i 单词表.csv --size 3 --count 30 --no-call-sheet -o 低年级宾果.html
```

## flashcard

[![CI](https://github.com/eastyou/flashcard/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/flashcard/actions/workflows/ci.yml)

双向记忆卡：读「术语,释义」CSV，每 4 张一组，先印正面再印同组背面。`--flip long` 长边翻页让背面左右镜像，`--flip short` 保持原序；释义自动折行并选择最大可用字号，`--no-back` 只印正面。

```bash
flashcard -i 记忆卡.csv -o 记忆卡.html
flashcard -i 记忆卡.csv --flip short --no-back -o 正面卡.html
```

## attendance

[![CI](https://github.com/eastyou/attendance/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/attendance/actions/workflows/ci.yml)

班级考勤表：名单生成整月 A4 横向表格，日列 1 到月末自动铺满，周末浅灰底、红色表头。超过每页行数自动分页并重复表头，日列按 267mm 可用宽度压缩，右侧留出勤、请假、迟到统计列。

```bash
attendance -i 名单.csv --month 2026-11 --rows 30 -o 考勤表.html
attendance -i 名单.csv --month 2026-11 --rows 15 --group 初二3班 -o 考勤表.html
```

## answersheet

[![CI](https://github.com/eastyou/answersheet/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/answersheet/actions/workflows/ci.yml)

选择题答题卡：给定题量与选项数，生成 A4 可打印答题卡。默认两栏、每栏 30 题，题目多了自动分页；选项圆圈从 A 到 F 自动编号，顶部留姓名、班级、学号、日期填写栏。

```bash
answersheet -q 50 --options 4 --columns 2 --subject 语文 -o 答题卡.html
answersheet -q 70 --options 2 --columns 1 -o 判断题答题卡.html
```

## lessonplan

[![CI](https://github.com/eastyou/lessonplan/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/lessonplan/actions/workflows/ci.yml)

教案排版工具：按「小节：」写纯文本，生成干净可打印的 A4 教案。科目、班级、课时自动排到页首，教学过程里的「导入：」不会误判成小节，`--teacher`、`--date` 可补执教与日期。

```bash
lessonplan -i 教案.txt --teacher 王老师 --date 2026-11-21 -o 教案.html
```

## weeklyplan

[![CI](https://github.com/eastyou/weeklyplan/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/weeklyplan/actions/workflows/ci.yml)

学生周计划表：读「星期,任务」CSV，生成一周七列、带勾选框的 A4 周计划。指定本周周一后，表头自动标出每一天的日期；不传任务文件就生成空白表，直接打印手写。

```bash
weeklyplan -i 任务.csv --start 2026-11-23 -o 周计划.html
weeklyplan --rows 6 -o 空白周计划.html
```

## rubric

[![CI](https://github.com/eastyou/rubric/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/rubric/actions/workflows/ci.yml)

评分量规：维度做行、等级做列，CSV 表头写等级名，一键生成 A4 横向评价表。支持 1~12 个维度、2~6 个等级，描述自动换行，学生自评、互评、教师评分都能直接在上面打勾。

```bash
rubric -i 作文量规.csv --task 写人作文 -o 评分量规.html
```

## syllabus

[![CI](https://github.com/eastyou/syllabus/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/syllabus/actions/workflows/ci.yml)

学期教学进度表：读「周次,日期,教学内容,作业」CSV，生成 A4 纵向进度表。周次自动校验、超出每页行数自动分页并重复表头，学期、学科、班级可组合成副标题。

```bash
syllabus -i 进度.csv --term 2026秋季学期 --subject 数学 --group 高一3班 -o 教学进度.html
```

## booklabel

[![CI](https://github.com/eastyou/booklabel/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/booklabel/actions/workflows/ci.yml)

班级图书角标签：读「书名,编号」CSV，生成 A4 标签纸。默认 3×8 共 24 个，虚线边框便于裁剪，书名按长度自动缩放，编号留空时自动补 `001`，底部可印归属文字。

```bash
booklabel -i 图书.csv --owner 三班图书角 -o 图书标签.html
booklabel -i 图书.csv --columns 2 --rows 6 -o 小标签.html
```

## homeworklog

[![CI](https://github.com/eastyou/homeworklog/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/homeworklog/actions/workflows/ci.yml)

班级作业收缴表：读单列学生名单，用 `--tasks` 指定要检查的作业，生成 A4 横向登记表。每页 20 人、序号跨页连续，预留手写作业格和备注栏，适合课前快速勾选。

```bash
homeworklog -i 学生.csv --tasks 语文练习册,数学口算,英语朗读 --date 2026-11-21 -o 作业收缴表.html
```

## parentlog

[![CI](https://github.com/eastyou/parentlog/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/parentlog/actions/workflows/ci.yml)

家校沟通记录表：读「日期,学生,方式,事项,后续」CSV，汇总沟通方式次数并生成 A4 记录表。支持按学生精确筛选，每页 12 条，长事项自动换行。

```bash
parentlog -i 沟通记录.csv --student 张三 -o 家校沟通记录.html
```

## errorbook

[![CI](https://github.com/eastyou/errorbook/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/errorbook/actions/workflows/ci.yml)

学生错题整理册：读「科目,题目,错因,正解,复习日期」CSV，生成两题一页的 A4 卡片。每题附三次复习打卡区，可按科目筛选，打印后就能装订使用。

```bash
errorbook -i 错题.csv --subject 数学 -o 数学错题册.html
```

## tangram

[![CI](https://github.com/eastyou/tangram/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/tangram/actions/workflows/ci.yml)

七巧板活动包：输出按真实毫米尺寸绘制的裁剪页与文字挑战卡。七块图块面积严格等于拼好的正方形，虚线裁剪、实线轮廓，每块标注名称和面积占比；挑战卡只给题目与提示，不泄露答案。

```bash
tangram --size 120 --copies 4 --challenges 4 -o 七巧板活动包.html
```

## spirodraw

[![CI](https://github.com/eastyou/spirodraw/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/spirodraw/actions/workflows/ci.yml)

万花尺描摹画册：用内摆线参数方程生成曲线，自动计算闭合圈数并挑选形状差异明显的参数组合。每条曲线附 R/r/d 参数表，最后一页说明如何用真实万花尺复现。

```bash
spirodraw --curves 6 --seed 42 -o 万花尺画册.html
```

## storydice

[![CI](https://github.com/eastyou/storydice/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/storydice/actions/workflows/ci.yml)

故事骰子：从内置角色、地点、冲突、转折四类词库生成可打印的十字展开图，带裁剪线、折线和粘贴边。剪下折好即可投掷，四颗骰子组合成一个故事开头，同一种子结果可复现。

```bash
storydice --sets 2 --seed 42 -o 故事骰子.html
```

## fractionkit

[![CI](https://github.com/eastyou/fractionkit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/fractionkit/actions/workflows/ci.yml)

分数条教具：把 1 整条按分母 2~16 精确等分，每段同时标注分数、小数和百分数。用 `Fraction` 计算段宽，不产生浮点累积误差，虚线裁剪后可用于比大小、找等值分数。

```bash
fractionkit --max-denominator 12 --copies 2 -o 分数条教具.html
```

## numberline

[![CI](https://github.com/eastyou/numberline/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/numberline/actions/workflows/ci.yml)

数轴练习纸：设置起止范围、步长和留空规则，生成毫米级精度的 A4 数轴。零刻度加粗，被隐藏的数字只保留刻度线，适合读数、描点和不等式练习。

```bash
numberline --start -10 --end 10 --step 1 --blank-every 2 -o 数轴练习纸.html
```

## geoboard

[![CI](https://github.com/eastyou/geoboard/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/geoboard/actions/workflows/ci.yml)

几何钉板：输出 N×N 点阵钉板与面积、周长挑战卡。钉点坐标可测试，挑战题库 16 题，按种子洗牌，同一种子结果可复现。

```bash
geoboard --size 5 --boards 2 --challenges 4 -o 几何钉板.html
```

## metronome

[![CI](https://github.com/eastyou/metronome/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/metronome/actions/workflows/ci.yml)

课堂节拍器：单个离线 HTML，用 Web Audio 合成节拍声，重拍高亮，支持空格键启停、±5 BPM 调整、点击测速和练习倒计时，适合投影使用。

```bash
metronome --bpm 90 --beats 4 --accent 1 --minutes 5 -o 节拍器.html
```

## morsecode

[![CI](https://github.com/eastyou/morsecode/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/morsecode/actions/workflows/ci.yml)

摩尔斯电码工具：命令行双向编解码，支持字母、数字和常用标点；也能生成 A4 练习卡，正面写单词和书写线，答案单独成页。

```bash
morsecode --text "SOS 2026"
morsecode --decode "... --- ... / -.-"
morsecode --card --count 12 --seed 42 -o 摩尔斯练习卡.html
```

## exitticket

[![CI](https://github.com/eastyou/exitticket/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/exitticket/actions/workflows/ci.yml)

课堂出门条：内置 321 回顾、一句话总结、最困惑的地方、自评量表、快速检测五种模板。A4 每页 4 张，虚线裁剪，编号连续。

```bash
exitticket --template 321 --copies 4 -o 课堂出门条.html
```

## starwheel

[![CI](https://github.com/eastyou/starwheel/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/starwheel/actions/workflows/ci.yml)

旋转星图：内置 68 颗亮星，用极射赤面投影绘制星盘，再按纬度生成遮罩页。剪下两页、中心对齐、按月份和时刻转动，就能看到当夜星空；另附当夜可见亮星表。

```bash
starwheel --latitude 31.2 --month 3 --hour 21 -o 旋转星图.html
```

## moonphase

[![CI](https://github.com/eastyou/moonphase/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/moonphase/actions/workflows/ci.yml)

月相日历：计算整月每天月龄，用双圆遮挡绘制月相图标，标注新月与满月，并列出四个主要月相时刻（UTC）。适合天文课和自然观察记录。

```bash
moonphase --year 2026 --month 11 -o 月相日历.html
```

## sundial

[![CI](https://github.com/eastyou/sundial/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/sundial/actions/workflows/ci.yml)

日晷制作卡：按所在地纬度计算水平日晷的时刻线，输出晷面盘、晷针模板和校准说明三页。南纬会自动镜像，附各时刻线角度表。

```bash
sundial --latitude 31.2 -o 日晷制作卡.html
```

## unitcircle

[![CI](https://github.com/eastyou/unitcircle/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/unitcircle/actions/workflows/ci.yml)

单位圆转盘：把指定角度画在单位圆上，标注坐标、角度与弧度，附可剪指针、角度条和三角函数值表。90°与 270° 的 tan 显示「不存在」。

```bash
unitcircle --angles 0,30,45,60,90,120,135,150,180,210,225,240,270,300,315,330 -o 单位圆转盘.html
```

## pixelgrid

[![CI](https://github.com/eastyou/pixelgrid/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/pixelgrid/actions/workflows/ci.yml)

像素画网格：生成带 A~Z、AA… 列标与行号的坐标网格，附颜色编号示例和图例。学生按坐标涂色，同时练习坐标定位与颜色编码。

```bash
pixelgrid --width 16 --height 16 --pattern heart -o 像素画网格.html
```

## storyboard

[![CI](https://github.com/eastyou/storyboard/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/storyboard/actions/workflows/ci.yml)

分镜纸：为定格动画和短片准备的分镜模板，每格含 4:3 或 16:9 画面框、画面说明、台词音效和时长。奇数格时最后一格通栏，画面与填写区并排。

```bash
storyboard --frames 6 --per-page 3 --ratio 4:3 -o 分镜纸.html
```

## cipherwheel

[![CI](https://github.com/eastyou/cipherwheel/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/cipherwheel/actions/workflows/ci.yml)

凯撒密码转盘：一页 A4 打印出内外两圈字母，剪下内盘用图钉固定，旋转就能编解码。配套命令行编解码、26 种位移穷举，以及带答案页的解码练习卡。

```bash
cipherwheel disk -s 3 -o 转盘.html
cipherwheel encode "HELLO WORLD" -s 3
cipherwheel practice -n 10 -s 3 --answers -o 练习卡.html
```

## logicgrid

[![CI](https://github.com/eastyou/logicgrid/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/logicgrid/actions/workflows/ci.yml)

4×4 逻辑推理题生成器：4 个人、4 种颜色、4 种宠物、4 个地点，随机出题后穷举 13824 种组合校验唯一解，输出 A4 题面（打勾网格 + 线索列表）与答案页。

```bash
logicgrid --seed 7 --count 2 -o 推理题.html
```

## timeline

[![CI](https://github.com/eastyou/timeline/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/timeline/actions/workflows/ci.yml)

事件 CSV 一行一件事，表头为 `year,title,description,category`。按年份排序、按比例在年代尺上定位、自动分页，并可按分类与年份区间筛选，输出可打印的时间轴。

```bash
timeline demo -o events.csv
timeline -i events.csv --start 1900 --end 2000 --category 科技 -o 时间轴.html
```

## mapgrid

[![CI](https://github.com/eastyou/mapgrid/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/mapgrid/actions/workflows/ci.yml)

经纬网练习纸：可配置经纬范围与刻度间隔，生成四边带刻度的 SVG 网格，自动配「给坐标找位置」和「看图写坐标」两类题，附答案页与半球判断。

```bash
mapgrid -o 经纬网.html --lat-min -60 --lat-max 60 --step 15 --questions 8
```

## quizbowl

[![CI](https://github.com/eastyou/quizbowl/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/quizbowl/actions/workflows/ci.yml)

课堂抢答计分板：生成一个不引用任何网络资源的单文件 HTML，双击即用。每队一张卡片，键盘 A/S/D/F 给对应队伍加分，空格键控制倒计时，Z 撤销，R 重置，可全屏投影。

```bash
quizbowl -o 计分板.html --teams "红队,蓝队,黄队,绿队" --seconds 60
```

## patternblocks

[![CI](https://github.com/eastyou/patternblocks/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/patternblocks/actions/workflows/ci.yml)

图案积木裁剪片：等边三角形、菱形、梯形、正六边形、正方形统一使用 30mm 边长，三角形族面积比严格为 1:2:3:6。输出多页 A4 裁剪图、面积对照表与拼图挑战卡。

```bash
patternblocks -o 积木.html --side 30 --each 6
```

## crossword

[![CI](https://github.com/eastyou/crossword/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/crossword/actions/workflows/ci.yml)

读入「词条,线索」CSV，自动寻找共享字符把词语交叉排进网格，生成带编号的 A4 填字题、横向与纵向线索列表，并附答案页。

```bash
crossword demo -o words.csv
crossword -i words.csv --size 13 --seed 3 -o 填字.html
```

## nonogram

[![CI](https://github.com/eastyou/nonogram/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/nonogram/actions/workflows/ci.yml)

随机生成黑白格图案，计算行列提示数，并用回溯求解器校验唯一解，输出 A4 数织题面与答案页。

```bash
nonogram --size 10 --seed 5 -o 数织.html
```

## poemcard

[![CI](https://github.com/eastyou/poemcard/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/poemcard/actions/workflows/ci.yml)

内置 12 首公版古诗，把诗句逐字排成竖排（自上而下、自右向左）的 A4 展示卡，逐字 SVG 定位，不依赖 CSS 竖排特性，另可输出稿纸格与临写页。

```bash
poemcard --all -o 古诗卡.html
poemcard --poem 静夜思 --grid -o 稿纸.html
```

## cursive

[![CI](https://github.com/eastyou/cursive/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/cursive/actions/workflows/ci.yml)

把单词或句子排成标准四线三格：上伸线、虚线中线、基线、下伸线；支持全描摹、两行描摹其余留白、全空白三种模式。

```bash
cursive --text "The quick brown fox jumps over the lazy dog." --style fade -o 字帖.html
cursive --alphabet -o 字母.html
```

## slidingpuzzle

[![CI](https://github.com/eastyou/slidingpuzzle/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/slidingpuzzle/actions/workflows/ci.yml)

3×3 / 4×4 数字华容道：用逆序数判定可解性，洗牌保证一定可还原；可打印棋盘与编号方块，也能生成离线可玩的单文件 HTML。

```bash
slidingpuzzle --size 3 --seed 9 -o 华容道.html --playable
```

## chessboard

[![CI](https://github.com/eastyou/chessboard/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/chessboard/actions/workflows/ci.yml)

把 FEN 局面渲染成 A4 棋盘，带 a-h / 1-8 坐标与棋子字形；另附 24 枚棋子裁剪片和走法练习卡。

```bash
chessboard -o 棋盘.html
chessboard --fen "8/8/8/4k3/8/8/4K3/8 w - - 0 1" -o 残局.html
```

## abacus

[![CI](https://github.com/eastyou/abacus/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/abacus/actions/workflows/ci.yml)

上二下五的中式算盘：每根档位 2 颗上珠、5 颗下珠，靠梁计数。把任意数字画成算盘，或一次生成整页读数练习，答案页可选。

```bash
abacus svg 3806 --rods 4 --digits -o 3806.svg
abacus sheet -o 练习.html --count 12 --digits 4 --seed 2026 --answers
```

## spellingbee

[![CI](https://github.com/eastyou/spellingbee/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/spellingbee/actions/workflows/ci.yml)

七字母拼词蜂巢：中心字母必须使用，单词至少 4 个字母。从词表一次求出全部合法词并按规则计分，全字母词额外加 7 分；卡片带蜂巢、书写行与答案页。

```bash
spellingbee solve --letters abcdefg --center a --words words.txt
spellingbee card --letters abcdefg --center a --words words.txt --answers -o 卡片.html
```

## truthtable

[![CI](https://github.com/eastyou/truthtable/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/truthtable/actions/workflows/ci.yml)

布尔表达式递归下降解析，支持 `not` / `and` / `or` / `xor` / `->` / `<->` 及常见符号写法。枚举真值表、判断重言式与矛盾式，并生成留空待填的 A4 练习纸。

```bash
truthtable eval "A and (B or not C)"
truthtable info "A or not A"
truthtable sheet examples/expressions.txt --answers -o 练习.html
```

## romannum

[![CI](https://github.com/eastyou/romannum/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/romannum/actions/workflows/ci.yml)

1~3999 双向转换，并严格校验标准写法：`IIII`、`VX`、`IL` 等会被拒绝。练习纸支持「数字→罗马数字」「罗马数字→数字」与混合模式，附常用对照表。

```bash
romannum to 1997
romannum from mcmxcvii
romannum sheet --max 1000 --mode to-roman --answers -o 练习.html
```

## braille

[![CI](https://github.com/eastyou/braille/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/braille/actions/workflows/ci.yml)

英文一级盲文：26 个字母、数字号、大写号与常用标点双向转换；点阵 SVG 可打印，支持「读盲文写单词」与「看单词点写盲文」两种卡片，另附字母对照表。

```bash
braille encode "Hello"
braille decode "⠓⠑⠇⠇⠕"
braille card words.txt --mode read --answers -o 点字卡.html
braille chart -o 字母表.html
```

## typingdrill

[![CI](https://github.com/eastyou/typingdrill/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/typingdrill/actions/workflows/ci.yml)

六套内置课程（基准键、上排键、下排键、数字、句子、代码），也支持自定义文本。生成单文件 HTML，逐字符高亮、实时 WPM 与正确率、限时结算，完全离线。

```bash
typingdrill lessons
typingdrill build --lesson home --minutes 3 -o 打字练习.html
typingdrill build --text examples/custom.txt -o 自定义.html
```

## numberbase

[![CI](https://github.com/eastyou/numberbase/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/numberbase/actions/workflows/ci.yml)

二进制、八进制、十进制、十六进制之间的互转练习：支持 2~36 任意进制，同页题目不重复，`--answers` 生成独立答案页。解析会指出具体是哪个字符不合法。

```bash
numberbase convert 255 --to 16
numberbase convert ff --from 16 --to 2
numberbase sheet --count 20 --from 10 --to 2 --seed 7 --answers -o worksheet.html
```

## cryptarithm

[![CI](https://github.com/eastyou/cryptarithm/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/cryptarithm/actions/workflows/ci.yml)

字母算式谜：相同字母代表相同数字，不同字母代表不同数字。按列从右向左回溯并剪掉不可能的进位，常见题目毫秒级出解；内置 6 道经典题，可生成练习纸与答案页。

```bash
cryptarithm solve "SEND + MORE = MONEY"
cryptarithm solve "TWO + TWO = FOUR" --all
cryptarithm sheet --count 4 --seed 3 --answers -o puzzles.html
```

## wordroots

[![CI](https://github.com/eastyou/wordroots/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/wordroots/actions/workflows/ci.yml)

36 条常用前缀、词根与后缀，支持按词条、释义、例词搜索；可生成两栏 A4 卡片，或带干扰项的词义小测。干扰项优先取自同一类型，答案页单独分页。

```bash
wordroots list --kind prefix
wordroots find tele
wordroots cards --count 12 --seed 3 -o cards.html
wordroots quiz --count 10 --seed 3 --answers -o quiz.html
```

## solarscale

[![CI](https://github.com/eastyou/solarscale/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/solarscale/actions/workflows/ci.yml)

太阳与八大行星按真实比例画成圆，同时换算「如果距离也按同一比例摆放，需要多长的纸」。按 1 毫米 = 8000 千米，太阳能装进 A4，而海王星要放到 560 米外。

```bash
solarscale poster --km-per-mm 8000 -o poster.html
solarscale poster --fit Sun --width 180 -o sun.html
solarscale table --km-per-mm 8000
solarscale info Earth
```

## staffnotes

[![CI](https://github.com/eastyou/staffnotes/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/staffnotes/actions/workflows/ci.yml)

随机抽取音名画成五线谱，生成 A4 识谱卡。支持高低音谱号、自定义音域、加线计算与十二平均律频率，答案可单独打印。

```bash
staffnotes sheet --count 8 --clef treble --seed 3 --answers -o sheet.html
staffnotes list --clef bass
staffnotes note C4
```

## sentencemix

[![CI](https://github.com/eastyou/sentencemix/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/sentencemix/actions/workflows/ci.yml)

把英文单词或中文汉字打乱成词卡，生成语序练习纸。打乱结果一定与原句不同，同一个种子可复现；支持文本文件一行一句，自动跳过空行与注释。

```bash
sentencemix sheet --count 6 --seed 3 --answers -o sheet.html
sentencemix sheet -i sentences.txt --answers
sentencemix mix "The cat sleeps on the sofa." --seed 1
```

## unitconv

[![CI](https://github.com/eastyou/unitconv/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/unitconv/actions/workflows/ci.yml)

长度、质量、时间、容积四类单位的换算工具，既能查单个数值，也能一次生成整页 A4 换算练习。答案带单位，种子固定时题目可复现。

```bash
unitconv convert 3.5 --from km --to m
unitconv units --category mass
unitconv sheet --category length --count 20 --seed 7 --answers -o sheet.html
```

## primefactor

[![CI](https://github.com/eastyou/primefactor/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/primefactor/actions/workflows/ci.yml)

质数判定、质因数分解、全部因数与因数树一步到位。练习纸随机抽题，答案页把分解过程画成树，适合讲“短除法”与“分解质因数”。

```bash
primefactor factorize 360
primefactor divisors 360
primefactor sheet --count 8 --seed 5 --answers -o sheet.html
```

## fractionops

[![CI](https://github.com/eastyou/fractionops/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/fractionops/actions/workflows/ci.yml)

用标准库 `fractions.Fraction` 做分数四则运算，支持 `3/4`、`1 1/2`、`-1 1/2` 等写法。可只出加减或四则混合，答案自动约分并转成带分数。

```bash
fractionops calc "1 1/2" + "3/4"
fractionops sheet --count 20 --ops +,- --seed 5 --answers -o sheet.html
fractionops sheet --count 12 --ops +,-,*,/ --negative -o mixed.html
```

## noteduration

[![CI](https://github.com/eastyou/noteduration/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/noteduration/actions/workflows/ci.yml)

从全音符到十六分音符，附点自动乘 1.5，拍号统一换算成四分音符拍数。题目给出不完整小节，问“还差几拍”，答案支持整数与分数。

```bash
noteduration notes
noteduration note "dotted half"
noteduration sheet --signature 6/8 --count 8 --seed 3 --answers -o sheet.html
```

## nets

[![CI](https://github.com/eastyou/nets/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/nets/actions/workflows/ci.yml)

把长方体和正方体画成标准十字展开图，每个面标注名称与边长，沿实线裁剪、沿相邻边折叠即可成型。同时给出表面积、体积与展开图尺寸。

```bash
nets net 5 4 3 -o cuboid.html
nets info 5 4 3
nets sheet --count 8 --seed 3 --answers -o sheet.html
```

## symmetry

[![CI](https://github.com/eastyou/symmetry/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/symmetry/actions/workflows/ci.yml)

在方格纸上补全轴对称图形。支持竖直、水平、主对角线、副对角线四种对称轴，答案用浅黄色标出需要补的格子，也可以直接查询任意格点图形的对称轴。

```bash
symmetry axes "0,0 0,2 1,1" --size 3
symmetry complete "0,0" --size 4 --axis vertical
symmetry sheet --count 8 --seed 3 --answers -o sheet.html
```

## solarterms

[![CI](https://github.com/eastyou/solarterms/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/solarterms/actions/workflows/ci.yml)

按太阳视黄经每 15° 推算二十四节气日期，支持 1900–2100 年。可查询季节、下一个节气与两个节气之间的天数，并生成四季节气年历和带答案的练习纸。

```bash
solarterms year 2026
solarterms term 2026 立春 --to 春分
solarterms calendar --year 2026 -o calendar.html
solarterms sheet --count 12 --seed 3 --answers -o sheet.html
```

## idiomchain

[![CI](https://github.com/eastyou/idiomchain/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/idiomchain/actions/workflows/ci.yml)

内置 224 条常用成语与释义，按首尾字接龙。可从任意成语随机生成 2–8 个成语的接龙，校验首尾相接与重复，按首字查词，并生成带答案的 A4 练习纸。

```bash
idiomchain chain 一心一意 --length 5 --seed 7
idiomchain info 一心一意
idiomchain find 一 --limit 10
idiomchain sheet --count 12 --seed 3 --answers -o sheet.html
```

## colorwheel

[![CI](https://github.com/eastyou/colorwheel/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/colorwheel/actions/workflows/ci.yml)

12 色与 24 色两套色相环，红色在正上方顺时针排列。自动计算互补色、邻近色与三角配色，生成含 SVG 色环与配色关系表的页面，以及认色、互补、邻近、三角四类练习纸。

```bash
colorwheel wheel --size 24 -o wheel.html
colorwheel color 红
colorwheel sheet --count 12 --seed 3 --answers -o sheet.html
```

## rulerread

[![CI](https://github.com/eastyou/rulerread/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/rulerread/actions/workflows/ci.yml)

按真实比例画出 0–10 厘米刻度尺，用色块标出物体，练习零刻度与非零起点两种读数。答案统一换算成毫米比较，支持厘米、毫米、厘米 + 毫米多种写法。

```bash
rulerread length 2.5 7.5
rulerread length 2 9 --svg
rulerread sheet --count 12 --seed 3 --answers -o sheet.html
```

## change

[![CI](https://github.com/eastyou/change/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/change/actions/workflows/ci.yml)

20 件文具商品的购物找零题，金额以整数分存储。付款从 5/10/20/50/100 元中选取，找零自动拆成纸币与硬币，答案页附 SVG 示意图。

```bash
change change 12.5 20
change catalog
change sheet --count 12 --seed 3 --answers -o sheet.html
```

## venn

[![CI](https://github.com/eastyou/venn/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/venn/actions/workflows/ci.yml)

全集 1–30，内置倍数、大小比较、个位数字等 8 条集合规则。支持 2 圆与 3 圆韦恩图，生成只在集合中、交集、并集、差集四类题目，答案按集合比较且顺序无关。

```bash
venn rules
venn sheet --count 12 --size 3 --seed 3 --answers -o sheet.html
venn sheet --count 10 --size 2 --kinds union,difference -o two-sets.html
```

## protractor

[![CI](https://github.com/eastyou/protractor/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/protractor/actions/workflows/ci.yml)

半圆量角器 SVG，1°/5°/10° 三级刻度与内外双圈读数。读角题自动画出角终边，画角题只给空白量角器，支持锐角、直角、钝角分类与随机种子复现。

```bash
protractor sheet --count 8 --answers -o sheet.html
protractor sheet --kinds read --min 30 --max 150 -o read.html
protractor classify 120
```

## thermometer

[![CI](https://github.com/eastyou/thermometer/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/thermometer/actions/workflows/ci.yml)

-30–50°C 竖直温度计，水银柱随温度升降。读数题看温度计写数，温差题计算从零下到零上的变化，自动判断上升或下降。

```bash
thermometer sheet --count 8 --answers -o sheet.html
thermometer show 15 -o temp.svg
thermometer diff -4 6
```

## numberbond

[![CI](https://github.com/eastyou/numberbond/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/numberbond/actions/workflows/ci.yml)

三圆分合图加 2×5 十格阵，空缺位置可选总数、左边或右边。总数不超过 10 时自动附上圆点图，帮助理解整体与部分的关系。

```bash
numberbond sheet --count 8 --answers -o sheet.html
numberbond sheet --missing left,right --min 5 --max 10 -o part.html
numberbond bond 10 --left 3 --missing whole -o bond.svg
```

## placevalue

[![CI](https://github.com/eastyou/placevalue/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/placevalue/actions/workflows/ci.yml)

把四位数画成千位立方体、百位 10×10 平板、十位长条和个位小方块。看积木写数、按数说积木两种题型，另附数位拆解与合成命令。

```bash
placevalue sheet --count 8 --answers -o sheet.html
placevalue blocks 3205 -o blocks.svg
placevalue split 3205
```

## coordinate

[![CI](https://github.com/eastyou/coordinate/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/coordinate/actions/workflows/ci.yml)

-10–10 四象限坐标系，1 格 1 单位。读点题自动标注字母，连点题给出坐标清单，内置房子、小鱼、五角星三种图形，答案页附连线结果。

```bash
coordinate sheet --count 8 --answers -o sheet.html
coordinate grid -o grid.svg
coordinate where -3 4
```

## decimalgrid

[![CI](https://github.com/eastyou/decimalgrid/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/decimalgrid/actions/workflows/ci.yml)

10×10 方格图当作“1”，涂色格数就是百分位。支持涂色读数、按小数涂色、小数与百分数和最简分数互化，百分数转分数自动约分。

```bash
decimalgrid sheet --count 8 --answers -o sheet.html
decimalgrid grid 37 -o grid.svg
decimalgrid convert 0.75
```

## multtable

[![CI](https://github.com/eastyou/multtable/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/multtable/actions/workflows/ci.yml)

1–9 乘法口诀表，可输出完整表格 SVG、口诀卡片和三种填空练习。口诀自动生成“三四十二”“二五一十”“二三得六”，题目去重，答案单独成页。

```bash
multtable table -o table.svg
multtable sheet --count 12 --answers -o sheet.html
multtable rhyme 3 4
```

## columnmath

[![CI](https://github.com/eastyou/columnmath/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/columnmath/actions/workflows/ci.yml)

把加法、减法、乘法写成规范竖式：数位右对齐、自动画分隔线，两位数乘法自动展开部分积。减法保证结果非负，A4 练习纸附答案页。

```bash
columnmath sheet --count 8 --answers -o sheet.html
columnmath sheet --count 12 --ops + --max 99 -o add.html
columnmath show 45 27
```

## pinyinpad

[![CI](https://github.com/eastyou/pinyinpad/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/pinyinpad/actions/workflows/ci.yml)

汉语拼音挂图与声调练习：23 个声母、24 个韵母四声表、16 个整体认读音节。实现“有 a 不放过，没 a 找 o、e”的标调规则，支持 ü 系列韵母与音节拆分。

```bash
pinyinpad chart -o chart.html
pinyinpad tone ma 3
pinyinpad split zhāng
```

## watercycle

[![CI](https://github.com/eastyou/watercycle/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/watercycle/actions/workflows/ci.yml)

水循环示意图：太阳、海洋、云、雨、山脉与循环箭头，蒸发、蒸腾、凝结、降水、径流、汇集六个环节统一编号。配套句子挖空、看描述写名称、看序号说环节三类练习。

```bash
watercycle poster -o poster.html
watercycle list
watercycle sheet --count 6 --answers -o sheet.html
```

## plantcell

[![CI](https://github.com/eastyou/plantcell/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/plantcell/actions/workflows/ci.yml)

植物细胞标注图：细胞壁、细胞膜、细胞质、细胞核、叶绿体、液泡、线粒体七个结构统一编号，自动区分植物细胞特有与动植物共有，支持只练植物特有结构的练习纸。

```bash
plantcell poster -o poster.html
plantcell compare
plantcell sheet --count 6 --plant-only --answers -o sheet.html
```

## wordfamily

[![CI](https://github.com/eastyou/wordfamily/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/wordfamily/actions/workflows/ci.yml)

12 个常见英语词族、76 个单词。支持词族卡片、押韵判断，以及补词首（`____at`）和补词尾（`c____`）两种练习题型，可按词族筛选。

```bash
wordfamily cards -o cards.html
wordfamily words -at
wordfamily sheet --count 10 --answers -o sheet.html
```

## hundredchart

[![CI](https://github.com/eastyou/hundredchart/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/hundredchart/actions/workflows/ci.yml)

10×10 百数表：完整表 SVG、指定数字留空、行列位置与上下左右相邻数查询、2–10 步长的跳数序列。练习纸支持三种题型混合出题，相邻数自动处理边界，答案单独一页。

```bash
hundredchart chart --holes 3,17,58 -o blank.svg
hundredchart position 47
hundredchart sheet --count 10 --answers -o sheet.html
```

## rounding

[![CI](https://github.com/eastyou/rounding/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/rounding/actions/workflows/ci.yml)

四舍五入练习：整十、整百、整千三种数位，自动给出相邻刻度，帮助判断该看哪一位。数轴 SVG 标出原数与两端刻度，恰好一半的数字按进位处理。

```bash
rounding calc 149 --place hundred
rounding line 149 --place hundred -o line.svg
rounding sheet --count 12 --answers -o sheet.html
```

## plurals

[![CI](https://github.com/eastyou/plurals/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/plurals/actions/workflows/ci.yml)

英语名词复数：加 s、加 es、变 y 为 i、变 f/fe 为 v、不规则、单复数同形六类规则，57 个常用词。支持单数查复数、复数还原单数，以及按规则筛选的练习纸。

```bash
plurals plural baby
plurals singular mice
plurals sheet --count 10 --rules irregular -o sheet.html
```

## contractions

[![CI](https://github.com/eastyou/contractions/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/contractions/actions/workflows/ci.yml)

英语缩略形式：49 组 be / have / will / would 与否定句缩写，完整形式与缩略形式双向转换，忽略大小写、多余空格与弯引号。练习纸支持两个方向的题型。

```bash
contractions contract "I am"
contractions expand "won't"
contractions sheet --count 10 --kinds expand -o sheet.html
```

## foodchain

[![CI](https://github.com/eastyou/foodchain/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/foodchain/actions/workflows/ci.yml)

食物链：草原、海洋、森林三个生态系统共 7 条食物链、20 种生物。自动识别生产者与消费者，支持天敌、食物查询和链条顺序校验，练习纸覆盖天敌、食物、角色三类题。

```bash
foodchain chains
foodchain role 草
foodchain sheet --count 10 --ecosystem 森林 -o sheet.html
```

## constellation

[![CI](https://github.com/eastyou/constellation/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/constellation/actions/workflows/ci.yml)

星座认星：北斗七星、猎户座、仙后座、天鹅座、天琴座共 29 颗有名星，内置坐标与连线，输出单星座 SVG 或整页海报。练习覆盖星数、观测季节与星名归属。

```bash
constellation chart 猎户座 -o orion.svg
constellation poster -o poster.html
constellation sheet --count 10 --kinds star -o sheet.html
```

## timecalc

[![CI](https://github.com/eastyou/timecalc/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/timecalc/actions/workflows/ci.yml)

时间计算工具：严格解析 `HH:MM`，支持时刻加减、跨零点时长、口语化 12 小时制和连续排课，输出带 SVG 时间轴的打印课表。输入越界、格式错误都会给出中文提示。

```bash
timecalc add 07:30 45
timecalc diff 23:30 00:30
timecalc sheet 08:00 40 10 40 -o sheet.html
```

## areaperimeter

[![CI](https://github.com/eastyou/areaperimeter/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/areaperimeter/actions/workflows/ci.yml)

面积与周长：长方形、正方形、三角形、平行四边形、梯形、圆和组合图形，参数校验覆盖零、负数、非数字，生成带尺寸标注的 SVG 与含答案的练习单。

```bash
areaperimeter rect 8 5
areaperimeter trap 4 10 6 5 5
areaperimeter sheet -o sheet.html
```

## punctuation

[![CI](https://github.com/eastyou/punctuation/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/punctuation/actions/workflows/ci.yml)

中文标点学习工具：收录 16 个标点的名称、用法和例句，检查引号/括号/书名号是否成对，统计标点数量，并用 18 道题库生成可打印练习。

```bash
punctuation info 。
punctuation check "他说：“走吧。”"
punctuation quiz --count 8 --seed 7 -o sheet.html
```

## synonyms

[![CI](https://github.com/eastyou/synonyms/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/synonyms/actions/workflows/ci.yml)

近义词与反义词：24 组近义词、24 组反义词，支持双向查询、关系判断、连线题和四选一选择题，题目与选项均可通过随机种子复现。

```bash
synonyms info 简单
synonyms matching --count 8 -o matching.html
synonyms quiz --count 6 -o quiz.html
```

## weatherchart

[![CI](https://github.com/eastyou/weatherchart/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/weatherchart/actions/workflows/ci.yml)

天气记录统计：校验日期、天气类型与温度范围，读取 UTF-8 CSV 并精确到行号报错，输出天气分布、气温极值、纯 SVG 柱状图与折线图报告。

```bash
weatherchart stats data.csv
weatherchart sample -o sample.csv
weatherchart demo -o report.html
```

## provincecapitals

[![CI](https://github.com/eastyou/provincecapitals/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/provincecapitals/actions/workflows/ci.yml)

中国 34 个省级行政区与省会：支持简称补全、分区浏览、正反向查询，并生成省份—省会连线题和两种方向的选择题，附答案页。

```bash
provincecapitals capital 广东
provincecapitals regions
provincecapitals matching --count 8 -o sheet.html
```

## calendarquiz

[![CI](https://github.com/eastyou/calendarquiz/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/calendarquiz/actions/workflows/ci.yml)

日历与日期推理：严格解析 `YYYY-MM-DD`，覆盖闰年判断、每月天数、周一开头的月历网格、星期推算、第 n 个星期几、日期差与日期加减，并生成四选一练习页和答案页。

```bash
calendarquiz month 2024 5 -o examples/month.html
calendarquiz weekday 2024-05-13
calendarquiz nth 2024 5 0 2
calendarquiz quiz --count 10 --seed 7 -o quiz.html
```

## verbtense

[![CI](https://github.com/eastyou/verbtense/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/verbtense/actions/workflows/ci.yml)

英语动词变位：内置 60 个常用不规则动词，规则变化覆盖 `-s`/`-es`、辅音 + y、去 e、双写辅音和 `ie → ying`，支持时态查询与可复现的四选一练习页。

```bash
verbtense info go
verbtense conj study third
verbtense quiz --count 8 --seed 3 -o sheet.html
```

## wordladder

[![CI](https://github.com/eastyou/wordladder/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/wordladder/actions/workflows/ci.yml)

英语单词梯：内置 607 个四字母常用词，用 BFS 求最短换词路径，支持自定义词库、按种子确定性出题，并生成可打印的单词梯卡片与练习页。

```bash
wordladder ladder cold warm
wordladder demo --seed 2 -o ladder.html
wordladder sheet --count 5 --seed 4 -o sheet.html
```

## anglepairs

[![CI](https://github.com/eastyou/anglepairs/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/anglepairs/actions/workflows/ci.yml)

角的分类与计算：判断零角、锐角、直角、钝角、平角、优角和周角，求余角与补角、补全三角形内角、计算钟面最小夹角，并支持度分秒互转与 SVG 图示。

```bash
anglepairs classify 90
anglepairs complement 30
anglepairs clock 3 0
anglepairs quiz --count 10 --seed 5 -o angles.html
```

## tallychart

[![CI](https://github.com/eastyou/tallychart/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/tallychart/actions/workflows/ci.yml)

计数符号与统计图：把数量写成五笔一组「||||/」，严格解析计数符号，从 CSV 生成频数表、SVG 柱状图和可打印读图练习。

```bash
tallychart marks 7
tallychart count "||||/||"
tallychart table data.csv
tallychart demo -o tally.html
```

## labtools

[![CI](https://github.com/eastyou/labtools/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/labtools/actions/workflows/ci.yml)

实验器材识别：收录 36 件初中实验室常见器材，覆盖测量、加热、分离、观察、安全、其他六类，支持中英文别名查询、分类浏览，并生成器材—用途连线题和四选一选择题，附答案页。

```bash
labtools info 酒精灯
labtools list --category 测量
labtools match --count 8 --seed 4 -o sheet.html
```

## measureword

[![CI](https://github.com/eastyou/measureword/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/measureword/actions/workflows/ci.yml)

中文量词：收录 60 个常用名词及其首选、可接受量词，支持搭配判断、分类浏览，并生成四选一和填空两种可打印 A4 练习页。

```bash
measureword info 书
measureword check 书 本
measureword quiz --count 10 --seed 3 -o sheet.html
```

## radicals

[![CI](https://github.com/eastyou/radicals/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/radicals/actions/workflows/ci.yml)

汉字偏旁：44 个常用偏旁与 269 个常用字映射，支持按字符或名称查询、字→偏旁判断、按分类浏览，并生成选择题与配对题。

```bash
radicals info 氵
radicals char 河
radicals match --count 8 --seed 3 -o sheet.html
```

## prepositions

[![CI](https://github.com/eastyou/prepositions/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/prepositions/actions/workflows/ci.yml)

英语方位介词：12 个常用介词与 8 个球盒场景，支持用法查询、SVG 场景图、四选一练习和答案页。

```bash
prepositions info on
prepositions scene under -o scene.html
prepositions quiz --count 8 --seed 3 -o sheet.html
```

## functionmachine

[![CI](https://github.com/eastyou/functionmachine/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/functionmachine/actions/workflows/ci.yml)

函数机器：解析加、减、乘、除四类规则，支持规则套用、输入输出表、根据数据推断简单规则，并生成三类四选一练习。

```bash
functionmachine apply "+3" 5
functionmachine table "*3" 1 2 3
functionmachine infer 1 4 2 5
```

## probability

[![CI](https://github.com/eastyou/probability/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/probability/actions/workflows/ci.yml)

简单概率：硬币、单骰、双骰点数和、摸球、转盘与期望值，概率以分数和百分比显示，并生成 SVG 转盘、柱状图与练习页。

```bash
probability coin 正面
probability dice 7
probability bag "红:3,蓝:1" 红
probability quiz --count 10 --seed 5 -o sheet.html
```

## recycling

[![CI](https://github.com/eastyou/recycling/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/recycling/actions/workflows/ci.yml)

垃圾分类：60 种常见垃圾按可回收物、有害垃圾、厨余垃圾、其他垃圾四类整理，支持别名查询、分类判断、选择题和配对题。

```bash
recycling info 香蕉皮
recycling classify 塑料瓶
recycling match --count 8 --seed 3 -o sheet.html
```

## bodysystems

[![CI](https://github.com/eastyou/bodysystems/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/bodysystems/actions/workflows/ci.yml)

人体八大系统：消化、呼吸、循环、神经、骨骼、肌肉、泌尿、免疫，共 55 个器官条目，支持系统与器官双向查询、别名匹配，并生成器官归属选择题和系统—功能配对题。

```bash
bodysystems info 消化系统
bodysystems organs 呼吸系统
bodysystems quiz --count 10 --seed 5 -o sheet.html
```

## worldcapitals

[![CI](https://github.com/eastyou/worldcapitals/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/worldcapitals/actions/workflows/ci.yml)

65 个国家的国家与首都中英对照，按六大洲分组，支持正反向查询与别名归一，并生成同洲干扰项的四选一练习和国家—首都配对页。

```bash
worldcapitals capital 日本
worldcapitals list 亚洲
worldcapitals quiz --count 10 --seed 5 -o sheet.html
```

## homophones

[![CI](https://github.com/eastyou/homophones/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/homophones/actions/workflows/ci.yml)

66 组英语同音词，每组给出中文释义与挖空例句，支持同音组查询、词义速查，并生成答案唯一的选词填空和词义配对练习。

```bash
homophones find see
homophones meaning sea
homophones quiz --count 10 --seed 5 -o sheet.html
```

## numberpatterns

[![CI](https://github.com/eastyou/numberpatterns/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/numberpatterns/actions/workflows/ci.yml)

数列规律：识别常数、等差、等比、平方、斐波那契、交替与二阶差分七类规律，按从简到繁的优先级给出下一项，并列出所有可能规律供课堂讨论。

```bash
numberpatterns next 2 4 6 8
numberpatterns rule 1 4 9 16
numberpatterns quiz --count 10 --seed 5 --level hard -o sheet.html
```

## firstaid

[![CI](https://github.com/eastyou/firstaid/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/firstaid/actions/workflows/ci.yml)

12 个常见意外场景的急救步骤：有序步骤、禁忌、呼叫 120 的时机与免责声明，支持步骤查询、判断与选择练习、排序题和 A4 步骤卡。

```bash
firstaid info 烫伤
firstaid card 异物卡喉 -o choking.html
firstaid quiz --count 10 --seed 5 -o sheet.html
```

## simplemachines

[![CI](https://github.com/eastyou/simplemachines/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/simplemachines/actions/workflows/ci.yml)

简单机械：杠杆力矩平衡与三类杠杆判定、定/动滑轮组省力比、斜面与轮轴机械效益，附 SVG 示意图与可打印计算练习页。

```bash
simplemachines lever --effort 20 --effort-arm 2 --load-arm 1
simplemachines pulley --load 300 --movable 2
simplemachines incline --load 600 --length 5 --height 1
```

## animalclassification

[![CI](https://github.com/eastyou/animalclassification/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/animalclassification/actions/workflows/ci.yml)

动物分类：脊椎动物鱼类、两栖类、爬行类、鸟类、哺乳类五类，加上昆虫、蛛形、甲壳、软体、环节、棘皮六个无脊椎类群，共 87 种动物，支持按类别浏览与名称别名查询，并生成类别归属选择题和配对题。

```bash
animalclassification info 鲸
animalclassification list 鸟类
animalclassification quiz --count 10 --seed 5 -o sheet.html
```

## rocks

[![CI](https://github.com/eastyou/rocks/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/rocks/actions/workflows/ci.yml)

33 种岩石按岩浆岩、沉积岩、变质岩三大类整理，记录形成方式、主要矿物、典型特征与用途，附岩石循环 SVG 图，并生成分类题与「看矿物特征猜岩石」鉴别题。

```bash
rocks info 花岗岩
rocks list 沉积岩
rocks identify --count 8 --seed 3 -o sheet.html
```

## magnets

[![CI](https://github.com/eastyou/magnets/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/magnets/actions/workflows/ci.yml)

磁铁与磁场：同极排斥、异极吸引的磁极判断，40 种材料按铁磁性、顺磁性、抗磁性分类，六种常见磁铁的用途，配条形磁铁磁感线 SVG 与可打印练习页。

```bash
magnets poles N S
magnets material 铜
magnets quiz --count 10 --seed 5 -o sheet.html
```

## dynasties

[![CI](https://github.com/eastyou/dynasties/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/dynasties/actions/workflows/ci.yml)

中国 19 个朝代与时期：起止年代、都城、开国君主与代表成就，支持按年份反查朝代，按真实年代比例绘制时间轴，并生成年代、都城选择题与朝代排序题。

```bash
dynasties info 唐
dynasties year 1000
dynasties ordering --count 8 --seed 3 -o sheet.html
```

## buoyancy

[![CI](https://github.com/eastyou/buoyancy/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/buoyancy/actions/workflows/ci.yml)

浮力：按阿基米德原理计算浮力与视重，比较物体与液体密度判断上浮、悬浮、下沉，内置 8 种液体与 12 种常见物体的密度数据，附浮沉示意图与计算练习页。

```bash
buoyancy force --volume 0.002 --liquid 水
buoyancy predict --object 木块 --liquid 水
buoyancy quiz --count 10 --seed 5 -o sheet.html
```

## phonics

[![CI](https://github.com/eastyou/phonics/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/phonics/actions/workflows/ci.yml)

自然拼读：56 条字母组合规则覆盖短元音、magic e 长元音、元音组合、辅音组合、辅音连缀与 r 控制元音，280 个单词按最长匹配归组，生成规则表、大字卡片与选词练习页。

```bash
phonics word cake
phonics words sh
phonics quiz --count 10 --seed 5 -o sheet.html
```

## lightlab

[![CI](https://github.com/eastyou/lightlab/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/lightlab/actions/workflows/ci.yml)

光现象：用斯涅尔定律计算反射角与折射角，判断临界角与全反射，核对平面镜成像的像距与像高，生成 SVG 光路图和十题一份的练习纸，答案折叠在页面末尾。

```bash
lightlab reflect --angle 30
lightlab refract --angle 40 --n1 1.0 --n2 1.5
lightlab svg --kind reflect --angle 35 --out light.svg
lightlab worksheet --count 10 --seed 5 --out sheet.html
```

## soundwave

[![CI](https://github.com/eastyou/soundwave/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/soundwave/actions/workflows/ci.yml)

声音三要素：频率换算音名与音程，振幅比与分贝互转，解析谐波组成并计算基频能量占比，采样绘制两周期波形 SVG，配套填空与判断题。

```bash
soundwave pitch --freq 440
soundwave loudness --ratio 10
soundwave timbre --harmonics "1:1,2:0.5,3:0.25" --out wave.svg
soundwave worksheet --count 8 --seed 5 --out sheet.html
```

## inventions

[![CI](https://github.com/eastyou/inventions/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/inventions/actions/workflows/ci.yml)

重要发明年表：内置 31 条发明数据，支持按领域、年份区间筛选与关键词搜索，按世纪和领域统计，生成按年代比例排布的 SVG 时间轴，并随机出配对、排序与世纪填空题。

```bash
inventions list --field 通信
inventions search 电话
inventions timeline --from 1700 --to 2000 --out timeline.svg
inventions quiz --count 8 --seed 5 --out quiz.html
```

## earthlayers

[![CI](https://github.com/eastyou/earthlayers/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/earthlayers/actions/workflows/ci.yml)

地球圈层：地壳、上地幔、下地幔、外核、内核五层数据，输入深度即可定位圈层，计算厚度、占半径比例与相邻层倍数，生成同心圆剖面 SVG 和判层、比厚度、算占比练习纸。

```bash
earthlayers info
earthlayers at --depth 3000
earthlayers thickness --layer 外核
earthlayers svg --out layers.svg
```

## chartread

[![CI](https://github.com/eastyou/chartread/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/chartread/actions/workflows/ci.yml)

统计图读图：把「语文:88,数学:95,英语:79」这样的数据画成柱状、折线或扇形 SVG，自动算出总和、平均、极差与占比，并随机出最值、差值、百分比、趋势等读图题，答案附计算式。

```bash
chartread chart --type bar --data "语文:88,数学:95,英语:79" --out chart.svg
chartread quiz --type pie --data "语文:88,数学:95,英语:79" --count 8 --seed 5 --out quiz.html
chartread summary --data "语文:88,数学:95,英语:79"
```

## wordproblems

[![CI](https://github.com/eastyou/wordproblems/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/wordproblems/actions/workflows/ci.yml)

小学应用题：可从加减乘除模板生成一步题，也能组合成两步题，保证结果非负、除法整除，同页题干不重复；可输出 A4 练习纸与独立答案页，并安全校验算式答案。

```bash
wordproblems gen --count 10 --seed 42 --steps mixed
wordproblems sheet --count 12 --seed 7 --out problems.html
wordproblems check --expr "3*4+2" --answer 14
```

## circuitlab

[![CI](https://github.com/eastyou/circuitlab/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/circuitlab/actions/workflows/ci.yml)

初中物理电路计算：串联与并联等效电阻、欧姆定律、电功率与电能，给出电压时还能算出各路电流与分压；可绘制串联/并联电路 SVG，并生成带答案的练习纸。

```bash
circuitlab series --resistors 10,20,30 --voltage 12
circuitlab ohm --voltage 12 --resistance 6
circuitlab worksheet --count 8 --seed 2026 --out circuit.html
```

## periodic

[![CI](https://github.com/eastyou/periodic/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/periodic/actions/workflows/ci.yml)

内置 30 多个常见元素，支持按符号、原子序数或中文名查询，也能按类别、周期、族组合过滤；猜谜题覆盖“符号猜名称”“名称猜符号”“序号猜元素”，同一 seed 可复现。

```bash
periodic element --symbol Fe
periodic search --category 金属 --period 4
periodic quiz --count 5 --seed 2026
```

## sentencecraft

[![CI](https://github.com/eastyou/sentencecraft/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/sentencecraft/actions/workflows/ci.yml)

语文句式规则化改写：把字句与被字句互转、陈述句与反问句互转、扩句缩句、关联词填空（因果/转折/条件/递进/并列），规则限制在 README 中写明，避免过度承诺。

```bash
sentencecraft convert --type bei --text "我把作业写完了。"
sentencecraft fill --text "___下雨，___比赛取消。"
sentencecraft worksheet --count 8 --seed 2026 --out sentences.html
```

## statstools

[![CI](https://github.com/eastyou/statstools/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/statstools/actions/workflows/ci.yml)

一次算出个数、总和、平均数、中位数、众数（可能多个）、极差，以及总体与样本两种方差、标准差；可从数据和文件两种来源读入，出题覆盖五类统计量。

```bash
statstools describe --data "85,90,78,92,88"
statstools quiz --count 5 --seed 2026
statstools worksheet --count 10 --seed 2026 --out stats.html
```

## foodlabel

[![CI](https://github.com/eastyou/foodlabel/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/foodlabel/actions/workflows/ci.yml)

把营养成分表的“每 100 g”换算成“每份”，同时给出 kJ 与 kcal、五项 NRV 占比与能量密度分级；支持两张标签逐项对比，NRV 参考值明确标注为教学简化数据。

```bash
foodlabel read --energy 1050 --protein 8 --fat 12 --carbs 45 --sodium 400 --serving 25
foodlabel compare --a "面包:1050:8:12:45:400" --b "牛奶:270:3:3:5:50"
foodlabel worksheet --count 8 --seed 2026 --out label.html
```

## rivers

[![CI](https://github.com/eastyou/rivers/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/rivers/actions/workflows/ci.yml)

内置 15 条中国主要河流，可查长度、流域面积、发源地、注入海域与流经省份，按长度排名、多条对比长度差，并绘制横向条形 SVG 比较图。

```bash
rivers info --name 长江
rivers compare --names 长江,黄河
rivers svg --names 长江,黄河,珠江 --out rivers.svg
```

## phases

[![CI](https://github.com/eastyou/phases/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/phases/actions/workflows/ci.yml)

查清熔化、凝固、汽化、液化、升华、凝华六种物态变化的方向与吸放热，判断名称或「固→液」写法，生成晶体熔化曲线 SVG、可复现的判断题与 A4 练习纸。

```bash
phases list
phases check "固→液"
phases curve --melting-point 0 --start -20 --end 20 -o curve.svg
phases sheet --count 10 --seed 1 -o sheet.html --answers
```

## contour

[![CI](https://github.com/eastyou/contour/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/contour/actions/workflows/ci.yml)

读取高程网格 CSV，用 marching squares 绘制带海拔标注的等高线 SVG，判读山顶、鞍部、山脊、山谷与坡度分级，并生成读图练习纸。

```bash
contour grid -o grid.csv --size 11 --seed 7
contour draw grid.csv -o contour.svg --interval 20 --labels
contour feature grid.csv --x 3 --y 4
contour sheet -o sheet.html --count 6 --answers
```

## poemform

[![CI](https://github.com/eastyou/poemform/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/poemform/actions/workflows/ci.yml)

按现代普通话做教学简化的平仄标注，判断五言与七言、识别句末押韵、输出标准平仄模板，内置八首公有领域古诗并可生成练习纸。

```bash
poemform check "床前明月光"
poemform rhyme 光 霜 乡
poemform template 七言绝句
poemform sheet --count 8 --seed 2 -o sheet.html --answers
```

## unitprice

[![CI](https://github.com/eastyou/unitprice/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/unitprice/actions/workflows/ci.yml)

在总价、单价、数量中任给两项求第三项，计算打折与满减后的实付金额，比较多种包装的单位价格找出最省方案，并生成应用题练习纸。

```bash
unitprice calc --total 24 --price 3.5
unitprice discount --price 200 --rate 8.5 --threshold 150 --minus 20
unitprice best --qty 12 --offer "小包:6:3" --offer "大包:20:10"
unitprice sheet --count 10 --seed 1 -o sheet.html --answers
```

## datatable

[![CI](https://github.com/eastyou/datatable/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/datatable/actions/workflows/ci.yml)

读取 CSV 数据表，计算每列合计、均值、最大最小与每行合计、占比，支持按列排序和六种条件筛选，非数值单元格可跳过或严格报错。

```bash
datatable stats data.csv
datatable sort data.csv --by 数量 --desc
datatable filter data.csv --where "数量>=10"
datatable sheet --count 6 --seed 1 -o sheet.html --answers
```

## pressure

[![CI](https://github.com/eastyou/pressure/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/pressure/actions/workflows/ci.yml)

计算固体压强 p=F/S 与液体压强 p=ρgh，支持面积单位换算与质量求力，估算海拔对应的大气压和沸点，并比较多组压强大小。

```bash
pressure solid --force 100 --area 0.5
pressure liquid --density 1000 --depth 2
pressure air --altitude 1000
pressure compare --item "砖块:20:0.02" --item "木块:10:0.05"
```

## heat

[![CI](https://github.com/eastyou/heat/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/heat/actions/workflows/ci.yml)

计算物质吸放热的 Q=cmΔt、燃料燃烧放热的 Q=mq、热效率与同种物质混合后的终温，并把四类题型组合成可打印练习纸。

```bash
heat q --mass 2 --specific 4200 --delta 10
heat fuel --mass 0.5 --value 46000000
heat efficiency --useful 84000 --total 100000
heat mix --m1 1 --t1 80 --m2 2 --t2 20
heat sheet --count 10 --seed 1 -o sheet.html --answers
```

## solution

[![CI](https://github.com/eastyou/solution/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/solution/actions/workflows/ci.yml)

在溶质、溶剂与溶液质量之间换算质量分数，由目标浓度求需要补充的水量，并按温度查询四种常见物质的溶解度与最多溶解量。

```bash
solution mass-fraction --solute 20 --solvent 80
solution solute --fraction 20 --solution 100
solution dilute --mass 100 --fraction 20 --target 10
solution solubility --substance 氯化钠 --temp 20
solution sheet --count 8 --seed 1 -o sheet.html --answers
```

## bloodtype

[![CI](https://github.com/eastyou/bloodtype/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/bloodtype/actions/workflows/ci.yml)

用 AA、AO、BB、BO、AB、OO 六种简化基因型推导 ABO 血型表现型，按等概率计算子女基因型与表现型比例，判断亲子组合是否可能并输出 2×2 方阵表。

```bash
bloodtype genotype --type A
bloodtype cross --father A --mother B
bloodtype check --father A --mother O --child B
bloodtype punnett --father AO --mother BO
bloodtype sheet --count 8 --seed 1 -o sheet.html --answers
```

## microscope

[![CI](https://github.com/eastyou/microscope/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/microscope/actions/workflows/ci.yml)

由物镜与目镜倍数求总放大倍数，按放大倍数与视野直径成反比换算换镜后的视野，按面积关系估算高倍视野中的细胞数，并把像长还原为实际长度。

```bash
microscope mag --objective 40 --eyepiece 10
microscope field --low-mag 10 --low-field 1.8 --high-mag 40
microscope count --low-mag 10 --low-count 64 --high-mag 40
microscope length --magnification 400 --image 20
microscope sheet --count 8 --seed 1 -o sheet.html --answers
```

## mapscale

[![CI](https://github.com/eastyou/mapscale/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/mapscale/actions/workflows/ci.yml)

在图上距离、实际距离与比例尺三者之间互算，把 cm、m、km 的换算统一到比例尺下，并生成带刻度与公里标注的线段比例尺 SVG。

```bash
mapscale calc --map 3.5 --scale 100000
mapscale scale --map 3.5 --real 3.5
mapscale bar --scale 50000 --length 4
mapscale convert --value 2 --from cm --to km --scale 50000
mapscale sheet --count 8 --seed 1 -o sheet.html --answers
```

## combinatorics

[![CI](https://github.com/eastyou/combinatorics/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/combinatorics/actions/workflows/ci.yml)

计算排列数 P(n,k) 与组合数 C(n,k)，用字母元素枚举全部取法，按已知结果反求 n，并生成计数、枚举与反求三类练习纸。

```bash
combinatorics perm --n 5 --k 2
combinatorics comb --n 5 --k 2
combinatorics list --n 3 --k 2 --mode perm
combinatorics solve --total 66 --k 2 --mode comb
combinatorics sheet --count 8 --seed 1 -o sheet.html --answers
```

## velocity

[![CI](https://github.com/eastyou/velocity/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/velocity/actions/workflows/ci.yml)

已知路程、时间、速度中的任意两个求第三个，按多段「路程:时间」求平均速度，在 m/s 与 km/h 之间换算，并处理相向而行的相遇问题。

```bash
velocity speed --distance 100 --time 8
velocity average --segments 100:10,300:20
velocity convert --value 36 --from km/h --to m/s
velocity meeting --v1 60 --v2 40 --distance 200
velocity sheet --count 8 --seed 1 -o sheet.html --answers
```

## molecalc

[![CI](https://github.com/eastyou/molecalc/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/molecalc/actions/workflows/ci.yml)

解析化学式并查内置相对原子质量表，求相对分子质量、由物质的量求质量、由质量求物质的量，以及某元素的质量分数；化学式解析严格校验元素符号与下标。

```bash
molecalc mr --formula H2O
molecalc mass --formula CO2 --moles 2
molecalc moles --formula CO2 --mass 44
molecalc percent --formula H2O --element O
molecalc sheet --count 8 --seed 1 -o sheet.html --answers
```

## cellcycle

[![CI](https://github.com/eastyou/cellcycle/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/cellcycle/actions/workflows/ci.yml)

按有丝分裂的 2^n 关系计算细胞总数，拆解细胞周期中 G1、S、G2、M 各期时长与占比，并列出各时期每个细胞的染色体、染色单体与 DNA 数目。

```bash
cellcycle count --start 1 --divisions 5
cellcycle time --cycle 20 --divisions 4
cellcycle stages --cycle 1200 --g1 600 --s 300 --g2 240
cellcycle chromosomes --diploid 46
cellcycle sheet --count 8 --seed 1 -o sheet.html --answers
```

## seismic

[![CI](https://github.com/eastyou/seismic/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/seismic/actions/workflows/ci.yml)

用 P 波与 S 波的速度差，由到时差反推震中距，或由震中距求到时差与单波走时，并按震级差换算能量倍数。

```bash
seismic distance --lag 5
seismic lag --distance 70
seismic travel --distance 100 --wave p
seismic energy --m1 5 --m2 7
seismic sheet --count 8 --seed 1 -o sheet.html --answers
```

## popstats

[![CI](https://github.com/eastyou/popstats/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/popstats/actions/workflows/ci.yml)

计算人口密度、出生率、死亡率、自然增长率与迁移率，并按自然增长率逐年推算未来人口。

```bash
popstats density --population 1200000 --area 400
popstats rate --births 120 --deaths 60 --population 10000
popstats growth --population 10000 --birth-rate 12 --death-rate 6 --years 5
popstats migration --population 10000 --in 300 --out 200
popstats sheet --count 8 --seed 1 -o sheet.html --answers
```

## solidvolume

[![CI](https://github.com/eastyou/solidvolume/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/solidvolume/actions/workflows/ci.yml)

计算长方体、正方体、圆柱、圆锥与球的体积和表面积，圆锥表面积用勾股定理求母线，结果统一保留两位小数。

```bash
solidvolume box --length 3 --width 4 --height 5
solidvolume cylinder --radius 2 --height 5
solidvolume cone --radius 2 --height 6
solidvolume sphere --radius 3
solidvolume sheet --count 8 --seed 1 -o sheet.html --answers
```

## resistorcode

[![CI](https://github.com/eastyou/resistorcode/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/resistorcode/actions/workflows/ci.yml)

四环与五环电阻的色环识读，颜色表内置，支持由阻值反推色环与误差环；可生成带 SVG 电阻的 A4 练习纸和一张色环对照表。

```bash
resistorcode value --bands red,violet,red,gold
resistorcode bands --ohms 4700 --tolerance 5 --digits 4
resistorcode sheet --count 8 --seed 1 -o sheet.html --answers
```

## gcdlcm

[![CI](https://github.com/eastyou/gcdlcm/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/gcdlcm/actions/workflows/ci.yml)

求一组数的最大公因数与最小公倍数，给出质因数分解和短除步骤，附带彩带裁剪、地砖铺贴等应用题与可打印练习纸。

```bash
gcdlcm gcd --numbers 12,18,24
gcdlcm solve --a 12 --b 18
gcdlcm word --type gcd --a 12 --b 18
```

## inequality

[![CI](https://github.com/eastyou/inequality/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/inequality/actions/workflows/ci.yml)

解 `ax + b` 与 `c` 比较的一元一次不等式，输出移项与系数化 1 的步骤；系数为负时说明变号，解集同时给出区间表示与 SVG 数轴。

```bash
inequality solve --a 2 --b 3 --op gt --c 7
inequality check --a 2 --b 3 --op gt --c 7 --value 3
inequality sheet --count 8 --seed 1 -o sheet.html --answers
```

## eraconvert

[![CI](https://github.com/eastyou/eraconvert/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/eraconvert/actions/workflows/ci.yml)

公元纪年换算：年份转世纪年代、世纪年代反推年份范围、计算距今年数，并绘制年代尺。公元前年份用负数表示，换算规则在项目 README 中写明。

```bash
eraconvert century --year 1997
eraconvert century --year -221
eraconvert range --century 3 --decade 20 --bc
eraconvert ago --year -221
```

## bmihealth

[![CI](https://github.com/eastyou/bmihealth/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/bmihealth/actions/workflows/ci.yml)

按成人标准计算 BMI 与分级，用 Mifflin-St Jeor 公式估算基础代谢，结合活动系数得到每日能量需求，并按体重估算饮水量。

```bash
bmihealth bmi --weight 65 --height 170
bmihealth bmr --weight 65 --height 170 --age 30 --sex m
bmihealth tdee --weight 65 --height 170 --age 30 --sex m --activity moderate
```

## rhetoric

[![CI](https://github.com/eastyou/rhetoric/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/rhetoric/actions/workflows/ci.yml)

内置比喻、拟人、排比等八种修辞的定义、判断要点与例句，支持四选一练习、正反面卡片与 A4 练习纸。判题只针对内置例句库。

```bash
rhetoric list
rhetoric show --type metaphor
rhetoric quiz --count 10 --seed 1
rhetoric sheet --count 8 --seed 1 -o sheet.html --answers
```

## similarity

[![CI](https://github.com/eastyou/similarity/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/similarity/actions/workflows/ci.yml)

初中数学相似三角形工具：按比例式求对应边，按相似比缩放三边，支持 AA、SAS、SSS 三种判定并输出判定依据，附带周长比、面积比、体积比查询。练习纸用 SVG 标注三边与角。

```bash
similarity missing --a 3 --b 4 --a2 6
similarity judge --sides 3,4,5 --sides2 6,8,10 --mode sss
similarity sheet --count 8 --seed 1 -o sheet.html --answers
```

## tides

[![CI](https://github.com/eastyou/tides/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/tides/actions/workflows/ci.yml)

潮汐教学简化模型（不是航海潮汐表）：按月龄判断月相与潮汐类型（大潮、小潮、平日），按半日潮间隔 6 小时 12.5 分推算连续时刻并正确跨日回绕，计算潮差并分级。附潮汐时刻表、A4 练习纸与日地月位置示意图。

```bash
tides phase --moon-age 0
tides times --start 06:00 --count 4
tides table --moon-age 0 -o table.html
tides sheet --count 8 --seed 1 -o sheet.html --answers
```

## clouds

[![CI](https://github.com/eastyou/clouds/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/clouds/actions/workflows/ci.yml)

十属云分类工具：按高度层（高云、中云、低云、直展云）分组列出，每个云属含拉丁名、高度范围、外形特征、天气指示与识别要点。每个云属配一个确定性 SVG 云形图标，支持四选一测验、正反面卡片与 A4 练习纸。

```bash
clouds list
clouds show --name 积云
clouds quiz --count 10 --seed 1
clouds sheet --count 8 --seed 1 -o sheet.html --answers
```

## climate

[![CI](https://github.com/eastyou/climate/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/climate/actions/workflows/ci.yml)

初中地理气候类型判断：输入 12 个月气温与降水，按温度带、降水型与季节分配逐条命中内置 9 种气候类型，输出判断依据。可为每种气候生成双轴气温曲线与降水柱状图，也可让练习纸自带留空坐标图。

```bash
climate classify --temps 25,25,26,27,28,28,28,28,28,27,26,25 --precip 260,240,280,300,320,300,260,240,220,200,180,200
climate describe --type 地中海气候
climate chart --type 地中海气候 -o chart.html
climate sheet --count 8 --seed 1 -o sheet.html --answers
```

## xiehouyu

[![CI](https://github.com/eastyou/xiehouyu/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/xiehouyu/actions/workflows/ci.yml)

小学语文歇后语工具：内置 50 余条题库（前语、后语、释义、例句），支持按关键字筛选、按前语/完整写法/后语查询并给出相近候选，四选一测验、补全后语、连线配对与选择释义的 A4 练习纸、正反面卡片。只做内置题库的查询与练习。

```bash
xiehouyu list --keyword 泥
xiehouyu show --front "泥菩萨过江"
xiehouyu quiz --count 10 --seed 1
xiehouyu sheet --count 8 --seed 1 -o sheet.html --answers
```

## votecount

[![CI](https://github.com/eastyou/votecount/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/votecount/actions/workflows/ci.yml)

数学与公民：投票计票工具。读取排序选票 CSV，分别用简单多数、两轮制、即时决选与波达计分计票，输出每轮明细与胜者，`compare` 汇总四种规则的结果，方便课堂讨论不同计票规则可能产生不同结果。附 A4 练习纸与计票方法对比演示页。

```bash
votecount plurality --ballots b.csv
votecount irv --ballots b.csv
votecount compare --ballots b.csv
votecount sheet --count 8 --seed 1 -o sheet.html --answers
```

## daylength

[![CI](https://github.com/eastyou/daylength/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/daylength/actions/workflows/ci.yml)

初中地理昼夜长短工具：输入日期与纬度，用简化天文模型（太阳赤纬余弦近似）计算日出日落、昼长夜长，正确判定极昼极夜。支持四节气对照、多日期对比、全年昼长变化曲线（SVG）与 A4 练习纸。README 已注明这是教学简化模型。

```bash
daylength calc --date 2026-06-21 --latitude 39.9
daylength season --latitude 39.9
daylength daynight --latitude 39.9 -o chart.html
daylength sheet --count 8 --seed 1 -o sheet.html --answers
```

## fivezones

[![CI](https://github.com/eastyou/fivezones/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/fivezones/actions/workflows/ci.yml)

初中地理地球五带工具：按纬度判定热带、南北温带、南北寒带，边界值归属（回归线归温带、极圈归寒带、赤道归热带）规则写清。支持五带特征查询、多纬度对比、五线五带的分布示意图（SVG 剖面）与 A4 练习纸。

```bash
fivezones zone --latitude 30.5 --hemisphere n
fivezones describe --name 热带
fivezones compare --latitudes 0,23.5,40,66.5,80
fivezones map -o map.html
```

## pictograph

[![CI](https://github.com/eastyou/pictograph/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/pictograph/actions/workflows/ci.yml)

小学语文象形字工具：内置 24 个常见象形字，每字含甲骨文、金文描述、构造解说、今义、组词与字源小故事。支持按字源描述猜字的四选一测验、正反面字卡、字与今义连线、造字法判断与 A4 练习纸，演示页含字形演变示意。

```bash
pictograph show --char 日
pictograph guess --count 10 --seed 1
pictograph cards -o cards.html
pictograph sheet --count 8 --seed 1 -o sheet.html --answers
```

## phonetics

[![CI](https://github.com/eastyou/phonetics/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/phonetics/actions/workflows/ci.yml)

英语国际音标工具：内置 44 个音标（单元音 12、双元音 8、辅音 24），每个含中文发音要领与至少 3 个英式音标例词。支持按类型列出、查单个音标、给音标选例词与给例词选音标的四选一测验、音标卡与 A4 练习纸，演示页含口腔发音部位与舌位梯形图。

```bash
phonetics show --symbol ɪ
phonetics list --type 元音
phonetics quiz --count 10 --seed 1
phonetics cards -o cards.html
```

## circlekit

[![CI](https://github.com/eastyou/circlekit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/circlekit/actions/workflows/ci.yml)

初中数学圆与扇形工具：按公式计算圆周长、圆面积、弧长、扇形面积、扇形周长与圆环面积，支持由弧长反推圆心角、由面积反推半径校验。结果保留 2 位小数并带单位，A4 练习纸混合四类题型，演示页含公式卡片与示意图。

```bash
circlekit circle --radius 5
circlekit sector --radius 5 --angle 60
circlekit ring --outer 5 --inner 3
circlekit sheet --count 8 --seed 1 -o sheet.html --answers
```

## valence

[![CI](https://github.com/eastyou/valence/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/valence/actions/workflows/ci.yml)

初中化学化合价工具：内置 19 个元素与 6 个原子团的化合价表，支持价态查询、交叉法写化学式（自动约分到最简整数比，支持多原子根括号）、化学式读中文名称（大小写敏感与括号配对校验）。含四选一测验与 A4 练习纸。

```bash
valence query --symbol O
valence formula --cation Al --anion SO4
valence name --formula CaCO3
valence sheet --count 8 --seed 1 -o sheet.html --answers
```

## microbe

[![CI](https://github.com/eastyou/microbe/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/microbe/actions/workflows/ci.yml)

初中生物微生物工具：内置 26 条细菌、真菌、病毒三类数据（结构要点、营养方式、繁殖方式、利弊与常见例子），支持按特征描述做关键词规则判类（并注明仅供参考），三类对比、四选一测验、正反面卡片与 A4 练习纸。

```bash
microbe list --type 真菌
microbe show --name 大肠杆菌
microbe classify --desc "没有成形的细胞核，靠分裂繁殖"
microbe sheet --count 8 --seed 1 -o sheet.html --answers
```

## polyphone

[![CI](https://github.com/eastyou/polyphone/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/polyphone/actions/workflows/ci.yml)

小学语文多音字工具：内置 30 个常用多音字、68 个读音，每个读音含拼音、词例、释义与造句。支持查字读音、句子选音四选一测验、正反面字卡与 A4 练习纸（选读音、看字写读音组词、词与读音配对、造句填空）。

```bash
polyphone show --char 好
polyphone show --char 长
polyphone quiz --count 10 --seed 1
polyphone sheet --count 8 --seed 1 -o sheet.html --answers
```

## polygon

[![CI](https://github.com/eastyou/polygon/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/polygon/actions/workflows/ci.yml)

初中数学多边形工具：按公式计算 n 边形内角和 (n-2)×180°、外角和 360°、对角线数 n(n-3)/2，求正多边形单个内角与外角，由单个内角或外角反推边数并回代校验。含边数-内角匹配校验与 A4 练习纸。

```bash
polygon sum --sides 5
polygon interior --sides 6
polygon sides --interior 108
polygon diagonal --sides 8
```

## planets

[![CI](https://github.com/eastyou/planets/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/planets/actions/workflows/ci.yml)

小学科学八大行星工具：按距太阳顺序内置八颗行星的距离、公转周期、自转周期、直径、质量比、卫星数、平均温度、大气成分与特征。支持按距离/直径/温度/公转周期排行、多颗对比、四选一测验与 A4 练习纸。

```bash
planets list
planets show --name 木星
planets rank --field 直径
planets compare --names 地球,火星,木星
```

## silkroad

[![CI](https://github.com/eastyou/silkroad/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/silkroad/actions/workflows/ci.yml)

初中历史丝绸之路工具：陆上丝路主干路线七站（长安到罗马）及各段走向，10 个关键城市、12 种往来商品、5 位历史人物。支持路线、城市、商品、人物查询，四选一测验、混合卡片与 A4 练习纸（路线排序、城市填空、商品流向连线、人物匹配）。

```bash
silkroad route
silkroad city --name 敦煌
silkroad goods --name 丝绸
silkroad person --name 张骞
```

## oceancurrent

[![CI](https://github.com/eastyou/oceancurrent/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/oceancurrent/actions/workflows/ci.yml)

初中地理洋流工具：内置 16 条主要洋流的性质（暖流/寒流）、所在大洋、流向、经过地区、对气候的影响与关联渔场。支持按大洋筛选、单条查询、影响说明、两条对比、四选一测验与 A4 练习纸，演示页含 SVG 简化分布图。

```bash
oceancurrent list --ocean 太平洋
oceancurrent show --name 日本暖流
oceancurrent impact --name 北大西洋暖流
oceancurrent compare --names 日本暖流,千岛寒流
```

## tectonics

[![CI](https://github.com/eastyou/tectonics/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/tectonics/actions/workflows/ci.yml)

初中地理板块构造工具：内置六大板块、生长与消亡两种边界类型，以及 10 个典型地点的所在板块与成因。支持板块查询、边界类型说明、地点成因查询、四选一测验与 A4 练习纸，演示页含板块与边界示意 SVG。

```bash
tectonics list
tectonics show --name 亚欧板块
tectonics boundary --type 生长边界
tectonics place --name 喜马拉雅山
```

## air

[![CI](https://github.com/eastyou/air/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/air/actions/workflows/ci.yml)

小学科学空气成分工具：按体积占比列出氮气、氧气、氩气、二氧化碳等成分（总和恰为 100%）与用途，支持气体性质查询、空气质量计算（体积×密度）、气体可压缩计算（体积与压力成反比）与 A4 练习纸。

```bash
air composition
air gas --name 氧气
air mass --volume 1.2 --density 1.29
air compress --volume 1.0 --pressure 2
```

## boiling

[![CI](https://github.com/eastyou/boiling/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/boiling/actions/workflows/ci.yml)

初中物理沸腾与蒸发工具：六维度对比表、按海拔估算水的沸点（教学近似）、按温度/表面积/风三因素判断蒸发快慢。附四选一测验、知识卡与 A4 练习纸。

```bash
boiling compare
boiling boiling-point --altitude 1500
boiling evaporate --temperature 25 --surface 2 --wind on
boiling sheet --count 8 --seed 1 -o sheet.html --answers
```

## friction

[![CI](https://github.com/eastyou/friction/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/friction/actions/workflows/ci.yml)

初中物理摩擦力工具：静摩擦、滑动摩擦、滚动摩擦三种类型对比，滑动摩擦力计算（f=μN，教学简化），内置增大与减小摩擦场景库并支持模糊匹配建议。附四选一测验与 A4 练习纸。

```bash
friction types
friction calc --force 50 --mu 0.3
friction increase --scenario 防滑链
friction reduce --scenario 推箱子费力
```

## teeth

[![CI](https://github.com/eastyou/teeth/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/teeth/actions/workflows/ci.yml)

小学科学牙齿工具：牙齿类型与结构、按年龄判断牙期（乳牙期/换牙期/恒牙期，教学简化）、龋齿成因链（细菌+糖+时间）与预防、巴氏刷牙法要点。附四选一测验与 A4 练习纸。

```bash
teeth types
teeth count --age 7
teeth decay --cause 细菌
teeth brush
```

## classical

[![CI](https://github.com/eastyou/classical/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/classical/actions/workflows/ci.yml)

初中语文文言虚词工具：内置 10 个高频虚词（之、其、而、以、于、为、则、乃、若、且）共 51 种用法，例句取自常见课文并标注出处。支持用法查询、例句判断练习、四选一测验与 A4 练习纸。

```bash
classical list
classical show --word 之
classical sentence --word 之
classical quiz --count 10 --seed 1
```

## photogrowth

[![CI](https://github.com/eastyou/photogrowth/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/photogrowth/actions/workflows/ci.yml)

初中生物光合作用与呼吸作用工具：八维度对比表、化学方程式与场所条件、外界影响因素（光合：光照/二氧化碳/温度；呼吸：温度/氧气/水分）。附四选一测验、知识卡与 A4 练习纸，演示页含昼夜物质循环示意图。

```bash
photogrowth compare
photogrowth equation --type 光合作用
photogrowth factors --type 呼吸作用
photogrowth sheet --count 8 --seed 1 -o sheet.html --answers
```

## fossils

[![CI](https://github.com/eastyou/fossils/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/fossils/actions/workflows/ci.yml)

小学科学化石与地质年代工具：化石形成五步、实体/遗迹/模铸/琥珀四种类型，13 个地质年代（前寒武纪到第四纪）含距今范围、主要生物与典型地层。支持年代时间先后排序、四选一测验与 A4 练习纸。

```bash
fossils formation
fossils type --name 琥珀化石
fossils era --name 侏罗纪
fossils order --names 寒武纪,侏罗纪,第四纪
```

## earthmotion

[![CI](https://github.com/eastyou/earthmotion/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/earthmotion/actions/workflows/ci.yml)

初中地理地球自转与公转工具：自转（昼夜交替、东升西落）与公转（四季更替、地轴倾斜约 23.5°）知识卡与六维度对比，按日期纬度判断昼夜长短（北半球规律、南半球相反），半球季节与节气对应表。附测验与 A4 练习纸。

```bash
earthmotion rotate
earthmotion compare
earthmotion day --latitude 39.9 --date 2026-06-21
earthmotion seasons --hemisphere n
```

## chickenrabbit

[![CI](https://github.com/eastyou/chickenrabbit/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/chickenrabbit/actions/workflows/ci.yml)

小学数学鸡兔同笼工具：假设法分步求解（假设全鸡→算脚差→除以 2 得兔数），支持参数校验（整数解保证）与验算、编题成应用题。练习纸混合求解、步骤填空与验算判断三类题，演示页含补脚 SVG 图解。

```bash
chickenrabbit solve --heads 35 --feet 94
chickenrabbit verify --heads 35 --feet 94 --chickens 23 --rabbits 12
chickenrabbit story --heads 8 --feet 22
chickenrabbit sheet --count 8 --seed 1 -o sheet.html --answers
```

## keju

[![CI](https://github.com/eastyou/keju/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/keju/actions/workflows/ci.yml)

初中历史科举制度工具：七段沿革时间线（隋创立到 1905 废除）、童试到殿试四级考试与称号（秀才/举人/贡士/进士）、前三甲状元榜眼探花、5 位科举人物、三个时期的积极与消极影响。附测验与 A4 练习纸。

```bash
keju history
keju level --name 乡试
keju person --name 苏轼
keju honors --top 3
```

## minerals

[![CI](https://github.com/eastyou/minerals/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/minerals/actions/workflows/ci.yml)

小学科学矿物工具：莫氏硬度十级（滑石到金刚石）含鉴定说明，12 种常见矿物的硬度、颜色、光泽（金属/玻璃/珍珠/土状）、条痕与用途。支持矿物查询与多矿物对比、四选一测验与 A4 练习纸。与 rocks（岩石分类）互补。

```bash
minerals scale
minerals show --name 石英
minerals hardness --name 金刚石
minerals compare --names 石英,磁铁矿,云母
```

## eclipse

[![CI](https://github.com/eastyou/eclipse/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/eclipse/actions/workflows/ci.yml)

小学科学日食与月食工具：日全食/日环食/日偏食与月全食/月偏食类型表，成因（三球位置与影子原理）、发生条件（新月/满月前后成直线）、观测注意事项（README 开头即强调日食绝不可直视太阳）。附四选一测验与 A4 练习纸。

```bash
eclipse types
eclipse cause --type 日食
eclipse condition --type 月食
eclipse observe --type 日食
```

## typhoon

[![CI](https://github.com/eastyou/typhoon/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/typhoon/actions/workflows/ci.yml)

初中地理台风工具：台风结构（风眼/眼壁/螺旋雨带）、形成条件、按风力级数 8–17 判级（热带风暴到超强台风）、12 个台风名称查询、危害与防御。附四选一测验、知识卡与 A4 练习纸。

```bash
typhoon structure
typhoon grade --wind 14
typhoon name --name 海燕
typhoon defense
```

## energy

[![CI](https://github.com/eastyou/energy/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/energy/actions/workflows/ci.yml)

小学科学能源工具：12 种能源（太阳能、风能、水能、地热能、煤、石油、天然气、核能等）的可再生分类、来源、特点与用途，可再生判断与替代建议、开发利用的环境影响与缓解措施。附测验与 A4 练习纸。

```bash
energy types
energy show --name 风能
energy renew --name 煤
energy impact --name 煤
```

## greenhouse

[![CI](https://github.com/eastyou/greenhouse/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/greenhouse/actions/workflows/ci.yml)

小学科学温室效应与低碳生活工具：五步成因链（太阳辐射→地表升温→红外辐射→气体吸收→热量滞留）、四种温室气体、全球变暖影响、按类别（出行/用电/饮食/购物）的低碳建议。附测验与 A4 练习纸，注明温室效应本身是自然现象。

```bash
greenhouse cause
greenhouse gas --name 二氧化碳
greenhouse impact
greenhouse action --category 出行
```

## proverb

[![CI](https://github.com/eastyou/proverb/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/proverb/actions/workflows/ci.yml)

小学语文谚语俗语工具：内置 45 条谚语（9 个类别：时间/学习/勤奋/团结/节俭等），含释义与适用场景，支持按类别筛选、模糊包含查询（命中多条全部列出）、情境选择与释义四选一测验、A4 练习纸。

```bash
proverb list --category 时间
proverb show --text 光阴
proverb quiz --count 10 --seed 1
proverb sheet --count 8 --seed 1 -o sheet.html --answers
```

## volcano

[![CI](https://github.com/eastyou/volcano/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/volcano/actions/workflows/ci.yml)

初中地理火山工具：火山结构（岩浆房/通道/火山锥/火山口）、9 座著名火山的类型与特征、四种喷发物、环太平洋与地中海-喜马拉雅两条火山带、火山给人类带来的好处。附测验与 A4 练习纸，剖面示意 SVG。

```bash
volcano structure
volcano type --name 富士山
volcano erupt --material 火山灰
volcano belt --name 环太平洋
```

## workenergy

[![CI](https://github.com/eastyou/workenergy/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/workenergy/actions/workflows/ci.yml)

初中物理功与机械能工具：功 W=Fs 与功率 P=W/t 计算（保留 2 位小数带单位），动能、重力势能、弹性势能、机械能四种能量形式，6 个动能势能转化场景。附四选一测验、知识卡与 A4 练习纸。

```bash
workenergy work --force 50 --distance 2
workenergy power --work 100 --time 5
workenergy energy --kind 动能
workenergy convert --scenario 自由下落
```

## desert

[![CI](https://github.com/eastyou/desert/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/desert/actions/workflows/ci.yml)

初中地理沙漠工具：沙漠成因与分布规律、沙丘/砾漠/绿洲等地貌、10 座著名沙漠（位置/面积/气候/特征）、荒漠化人为与自然成因及 8 种防治措施。附四选一测验与 A4 练习纸。

```bash
desert cause
desert landform --name 沙丘
desert show --name 撒哈拉沙漠
desert prevent --measure 植树造林
```

## glacier

[![CI](https://github.com/eastyou/glacier/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/glacier/actions/workflows/ci.yml)

初中地理冰川工具：山岳冰川与大陆冰川对比、冰川三种作用（侵蚀/搬运/堆积）及形成的地貌（冰斗/U形谷/角峰/冰碛垄/冰蚀湖）、冰川退缩现状原因与影响。附四选一测验与 A4 练习纸。

```bash
glacier types
glacier action --name 侵蚀
glacier landform --name 冰斗
glacier retreat
```

## flower

[![CI](https://github.com/eastyou/flower/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/flower/actions/workflows/ci.yml)

初中生物花果实种子工具：花的结构（花萼/花冠/雄蕊/雌蕊等 10 部位）、传粉与受精过程、种子结构（种皮/胚/胚芽/胚轴/胚根/子叶）、果实与种子的四种传播方式。附四选一测验与 A4 练习纸，演示页含花剖面与种子萌发 SVG。

```bash
flower structure
flower process --name 传粉
flower seed --name 胚
flower fruit
```

## classicalword

[![CI](https://github.com/eastyou/classicalword/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/classicalword/actions/workflows/ci.yml)

初中语文文言实词工具：内置 28 个高频实词（走、亡、汤、池、兵、妻子、卑鄙、交通等）的古今异义、词性变化与例句出处。支持单个查询、多词对比、四选一测验与 A4 练习纸。

```bash
classicalword list
classicalword show --word 走
classicalword compare --words 走,亡,汤
classicalword quiz --count 10 --seed 1
```

## conversion

[![CI](https://github.com/eastyou/conversion/actions/workflows/ci.yml/badge.svg)](https://github.com/eastyou/conversion/actions/workflows/ci.yml)

小学英语词性转换工具：内置 34 组转换对（动词→名词、名词→形容词、形容词→副词及不规则转换）与 12 条后缀规则。支持规则表、查询某个词的全部常见转换、转换规则说明与四选一测验。

```bash
conversion rules
conversion find --word act
conversion transform --word beauty
conversion quiz --count 10 --seed 1
```

---

## 开发约定

- 只依赖 Python 标准库，`pip install` 即可用
- 关键逻辑全部有单元测试，CI 覆盖 Python 3.9 ~ 3.13
- 输入校验与错误提示优先：文件不存在、编码错误、参数越界都会给出中文提示和明确退出码
- 提交信息遵循 Conventional Commits
