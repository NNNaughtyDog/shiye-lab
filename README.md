# 拾页工坊 · Shiye Lab

[打开工具箱](https://nnnaughtydog.github.io/shiye-lab/)　无需注册，在浏览器本地处理文件。推荐新版桌面 Chrome 或 Edge。

- **[默拍](https://nnnaughtydog.github.io/shiye-lab/pulse/)**　节拍器响几小节，再静音几小节。点屏幕或敲空格，看看回拍是早是晚。可下载带静音段的 WAV。

- **[库存对表](https://nnnaughtydog.github.io/shiye-lab/stock/)**　粘贴账面和实盘两张表，按货号或库位对齐。合并同组行，查盘亏、盘盈和漏行，导出复点单。

- **[分糊秤](https://nnnaughtydog.github.io/shiye-lab/batter/)**　换模具时按底面积换算整份配方。填面糊净重，看每模分几克。多倒或少倒后，自动重算剩下的份量。

- **[按号找片](https://nnnaughtydog.github.io/shiye-lab/selects/)**　粘贴片号或 JPG 文件名，在本机找出原片。重号看目录或预览再选，下载 RAW 原片包和缺片清单。

- **[夹几品](https://nnnaughtydog.github.io/shiye-lab/capo/)**　输入原调和弦，按熟悉的指法推荐变调夹位置。对照实际响音和手上按法，试听或下载练习卡。

- **[省料尺](https://nnnaughtydog.github.io/shiye-lab/strips/)**　填零件长度、数量、锯缝和已有余料，估算新料根数。照着分段图逐件勾选，留下可供下次使用的余料单。

- **[轮场表](https://nnnaughtydog.github.io/shiye-lab/courts/)**　双打球局按人数分配上场和轮休，尽量换搭档。点昵称查个人赛程，下载当轮对阵图发给球友。

- **[跟读带](https://nnnaughtydog.github.io/shiye-lab/listen/)**　把录音按停顿分段，挑出想练的句子。每遍后自动留出复述时间，下载带留白的 WAV 练习带。

- **[拼印](https://nnnaughtydog.github.io/shiye-lab/prints/)**　把不同照片排成圆贴或小卡，按毫米定尺寸，逐张调份数和取景。导出带 50 mm 校准线的打印 PDF。

- **[同休历](https://nnnaughtydog.github.io/shiye-lab/together/)**　填两个人的循环班表，找共同休息日或能一起吃饭的晚上。支持跨夜、临时调班和 ICS 导出。

- **[拣货簿](https://nnnaughtydog.github.io/shiye-lab/picklist/)**　粘贴待发货订单，按商品、规格和货位汇总件数。拣齐后按订单核对装包，可打印或导出 CSV。

- **[对轴](https://nnnaughtydog.github.io/shiye-lab/captions/)**　字幕慢了半秒？合并两份中英字幕、调整 SRT 时间轴，还能配本地视频预览。

- **[拾页](https://nnnaughtydog.github.io/codex-session-shelf/)**　从电脑里留存的 Codex 记录里找原话，整理成 Markdown，或摘一段接着聊。

- **[会话备份核对](https://nnnaughtydog.github.io/codex-session-shelf/check/)**　对照两个目录，找出漏拷的文件和大小相同、内容却不同的 Codex 会话。

- **[Codex 年度回顾](https://nnnaughtydog.github.io/codex-session-shelf/year/)**　把电脑上的提问记录画成热力图。导出的海报里不包含对话和项目名。

## 节拍器停一小节，再响时能对上吗？

打开[默拍](https://nnnaughtydog.github.io/shiye-lab/pulse/)，点「开始练习」。默认 90 BPM，每小节 4 拍。跟着响声数一小节，再在心里数一小节。重复 3 轮，最后补一声回拍。每拍点一下跟拍区或敲空格，练完看静音时和节拍恢复时各早了或晚了多少毫秒。也可以手持乐器跟练，只听声音。

速度 40 至 208 BPM，每小节 2 至 7 拍。每轮有声 1 至 4 小节、静音 1 至 8 小节，可练 1 至 6 轮。连点「敲击测速」至少 3 次可设速度。静音时画面也不打拍。导出 WAV 可带走练习，CSV 列出目标和实际敲击时间。无需录音或上传。[下载离线版](https://nnnaughtydog.github.io/shiye-lab/pulse/index.html) 后可断网练习。

想和乐队练同一段？点「练习链接」复制设置，例如[每小节 3 拍，响 2 小节、静 2 小节](https://nnnaughtydog.github.io/shiye-lab/pulse/#zh/100/3/2/2/4/1)。链接不带敲击记录。

跟拍按最近拍点估算，同一拍只留最接近的一次。负值为早，正值为晚。错开整拍可能仍接近零，请同时看漏拍和多敲次数。设备延迟也会影响结果。操作区有标明虚构数据的复盘示例。

## 账面和实盘都是 100 件，哪里少了 8 件？

打开[库存对表](https://nnnaughtydog.github.io/shiye-lab/stock/)，用虚构示例试试。先点「货号」，三种货号总数都对。再点「货号＋库位」，NB-01 在 A1 从 40 件变为 32 件，在 B2 从 20 件变为 28 件。点开 A1 看到账面两行 30 和 10 是如何相加的。先复点两处，再判断差异原因。

从两个工作表复制含表头的数据，或读取 UTF-8 CSV、TSV、TXT。分别指定货号、数量和可选的库位列。同组行全部相加，单边缺行单独标出。每表最多 12,000 行数据、80 列、3 MiB，数量非负且最多三位小数。货号区分大小写，保留前导零。请使用一致的计量单位。

筛选差异、勾选复点进度，打印或导出当前筛选的所有页。CSV 包含原行号，导入表格时把货号和库位列设为文本。不会修改源文件。刷新会清空数据，也能[下载离线单页](https://nnnaughtydog.github.io/shiye-lab/stock/index.html)。

## 一个八英寸的配方，换成六英寸和四英寸各一模

打开[分糊秤](https://nnnaughtydog.github.io/shiye-lab/batter/)，用虚构示例试试。原来 8 英寸圆模用 800 克面糊。想让 6 英寸和 4 英寸两只圆模的入模厚度保持不变，配方乘以 0.8125，预计用 650 克，分别倒 450 克和 200 克。

点「逐模称重」，假设拌好后实称净重 637 克，第一模目标变成 441 克。如果实际倒入 443 克，第二模就分 194 克。可撤销上一步，下载含实称记录的 TXT 或打印。只想分装现有面糊时，选「已有面糊」直接填整克净重。

按直壁模具内侧的底面积比例估算，支持圆模、方模和中空圆模。每组可用英寸或厘米，最多 6 组目标尺寸、共 24 个目标模具。每行一项原料，支持克与千克，最多 36 项。只计算同一种面糊，模具容量和膨胀空间请另行核对，不推算时间、温度或成品高度。刷新清空数据，可[下载独立 HTML](https://nnnaughtydog.github.io/shiye-lab/batter/index.html) 离线使用。

## 客户回了一串片号，怎样取出对应的 RAW 原片？

打开[按号找片](https://nnnaughtydog.github.io/shiye-lab/selects/)，先用 6 张虚构示例图试试。清单里的 42 对应 IMG_0042.JPG。两张照片都以 0107 结尾，点「选一张」对照文件名和预览。选好后可导出 4 张原片，305 留在缺片清单，0042 与第一项重复，只取一次。

使用自己的选片单时，先选照片或文件夹，再粘贴片号或文件名。想从 JPG 名单里找 RAW，就选「只找 RAW」。IMG_0042.jpg 可以匹配 IMG_0042.CR3。只填数字会匹配文件名末尾整段编号，42 不会选中 IMG_0142。多机重号要手动确认。文件名含空格时勾选每行一个。RAW 按文件名核对，不提供解码预览。

每次最多 12,000 个文件和 2,000 条报号。可下载选中文件名、缺片清单、核对单或已选原片 ZIP。每包最多 500 张、200 MiB。原片保留拍摄信息，核对单含相对路径，分享前请检查。刷新清空，原文件不变。[下载离线版](https://nnnaughtydog.github.io/shiye-lab/selects/index.html) 可断网使用。

## 换一套熟悉的和弦，变调夹夹几品？

打开[夹几品](https://nnnaughtydog.github.io/shiye-lab/capo/)，用原创练习 `Bb F Gm Eb` 试试。保持原调，点 3 品，手上按 `G D Em C`，上排响音不变。想唱高两个半音，整首移调按两次加号，改夹 5 品，手上还是这四个指法，实际响音变成 `C G Am F`。

按实际响音输入无夹和弦，空格或竖线分隔，最多 64 个。展开「我会的指法与升降号」修改熟悉的指法。匹配次数相同时优先推荐低品位。点卡片可单听，试听使用合成音，每个和弦两拍。可保存 PNG、TXT 或打印练习卡。适用于标准调弦与全夹变调夹。刷新后清空，也能[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/capo/index.html) 离线使用。

## 有两段余料，还要买几根新料？

打开[省料尺](https://nnnaughtydog.github.io/shiye-lab/strips/)，试试 10 个虚构零件。每根新料 2400 毫米，每刀锯缝 3 毫米。原本需要 3 根新料，加入 805 和 610 毫米两段旧料后，只需 2 根。点图下的零件可勾选进度。打印或下载排料单，再将余料单粘贴到下次的「已有余料」栏。

每行填写长度、数量和可选名称，例如 `780 x 4 竖条`。零件与余料各最多 240 件，均按同一单位、同一截面和可用净长计算。可填毫米或英寸，切换单位不换算数值。每根横条按自己的长度缩放。末件恰好用完时免计最后一刀，其余情况计入完整锯缝。未达到长度下限的方案可能还有优化空间。

只规划直条分段，不计算板材拼排或斜接。刷新后清空输入和勾选，也可[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/strips/index.html) 后离线使用。

## 球友多，场地少，下一轮谁上场？

打开[轮场表](https://nnnaughtydog.github.io/shiye-lab/courts/)，先试试 10 位虚构球友、2 片场地、5 轮的安排。每人打 4 场、休 1 轮。点昵称看每轮的搭档和场地，点轮次切换对阵图。可以下载本轮 PNG、全程 TXT，或打印整份安排。

点「改名单和场次」，填入 4 至 32 个不同的昵称。每片场地每轮上 4 人，优先让上场少、等待久的人打，尽量减少重复搭档。每轮结束时累计场次最多相差 1 场。如果再加几轮就能让大家场次相同，设置页会给出 30 轮以内的最近方案和结束时间。重新抽签会重排所有轮次。时长要算上换场，(+1) 表示次日。

名单在浏览器内处理，刷新页面会清空。导出文件包含昵称，分享前请核对。[离线 HTML](https://nnnaughtydog.github.io/shiye-lab/courts/index.html) 只带虚构示例。

## 听一句，停一下，自己说一遍

打开[跟读带](https://nnnaughtydog.github.io/shiye-lab/listen/)，点播放试试四段合成琴音。换成自己的外语录音后，选择要练的段落，设置播放次数和留白。比如每段播两遍，留白三秒，就会听见第一句、停三秒、再听第一句、再停三秒，之后才轮到下一句。点「下载练习带 WAV」保存整套练习，最后一次跟读也会保留。

分段只看声音大小和停顿。背景音乐和连读可能影响结果。点一行可以单独试听、修改起止秒数、调整切点或合并下一段。合并会带回中间的原始停顿。输入支持浏览器能解码的 MP3、WAV 等，最多 5 分钟、30 MB。一次可导出最多 200 段、15 分钟的单声道 24 kHz、16 位 PCM WAV，片段两端有短淡入淡出。

录音在本机处理，无需麦克风。刷新后清空，请先下载练习带。也可以[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/listen/index.html) 断网使用。

## 把圆贴和照片按毫米拼到一页

打开[拼印](https://nnnaughtydog.github.io/shiye-lab/prints/)试试 5 款原创图案。A4 纸、直径 58 mm、间隔 3 mm、最小边距 10 mm 时，一页可放 3 列 4 行。点缩略图或纸上的图案，单独调整份数、放大和取景。铺满会裁边，选「全图留白」可以保留四角。照片模式可输入宽高。

首次选图会替换示例。每批最多 20 张 JPG、PNG 或 WebP 静态图片、240 份、12 页。单张不超过 15 MB 和 5500 万像素。透明背景合成白色，PDF 内图片以 JPEG 存储。蓝框和空位虚线不会印出。用 PDF 阅读器选择对应纸张和实际大小 100%，先试印一页，检查底部两端刻度中心是否相距 50 mm。工艺包边要自行计入尺寸。工具适合手工裁切，不提供预切纸套版。

刷新页面会清空图片。[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/prints/index.html) 后也可以断网排版。

## 找两个人都有空的日子

在[同休历](https://nnnaughtydog.github.io/shiye-lab/together/)分别为 A、B 选择周期，填入各自周期第一天的日期，检查白班、中班和夜班时间。也可以直接输入「白白夜夜休休休休」这样的排班顺序。点某一天可调班，其他日期仍按原周期计算。

例如周五晚八点上夜班，周六早八点下班。周六就算没有新班，也不算整天同休。想约晚饭就选晚餐时段，工具会核对那段时间两人有没有上班。两份班表按同一当地时间比较，节假日和临时变更要自己标明。

「复制日期」只列出匹配的时间。「导出日历」可下载共同空闲时段或单人的工作班次，支持 1、3、6、12 个月。ICS 文件按日历当地时间解释，导入后不会自动更新，建议先在独立日历试用。刷新前用「保存与载入」下载设置。可[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/together/index.html) 断网使用。

## 把待发订单变成拣货单

打开[拣货簿](https://nnnaughtydog.github.io/shiye-lab/picklist/)即可试用 6 笔虚构订单。先在店铺筛出确定要发货的明细，移除顾客姓名、联系方式和地址。从表格复制带表头的区域，或选 UTF-8 的 CSV、TSV、TXT 文件。每行填写订单号、正整数数量、商品名或 SKU。请核对规格、尺码和货位的映射。相同订单号会合为一单。

点「生成拣货单」，按货位取货，展开行可看分配。切到「按单装」逐单核对。两种进度分别计算。打印或导出会包含当前筛选的全部页面。请将订单号和 SKU 按文本导入表格软件，以保留前导零。

每批最多 2 MB、3,000 行明细和 160 列。工具不会与店铺同步，也无法判断订单能否发货。刷新后数据和进度清空。可先[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/picklist/index.html) 断网使用。

## 给字幕对时

点「用中英示例试试」查看两份虚构字幕。字幕出现得太晚，点「提前 0.5 秒」。字幕出现得太早，点「延后 0.5 秒」。可以打开一段本地视频，点字幕跳到相应位置，最后导出 SRT 或 VTT。工具也可[下载单个 HTML](https://nnnaughtydog.github.io/shiye-lab/captions/index.html) 并断网使用。

支持 UTF-8 的基础 SRT 和 WebVTT。按顺序对齐双语字幕，每段起止时间差均须在 100 毫秒内。不能自动翻译、重建错位分段或保留复杂样式。导出后请用目标播放器试播。

## 反馈

欢迎在 Issues 附上系统、浏览器版本与最小复现步骤。请用虚构样本，不要公开真实名单、班表、订单、顾客资料、个人日志、真实视频、私人对话、账号或激活码。

## English

[Silent Bars](https://nnnaughtydog.github.io/shiye-lab/pulse/#en) is a gap metronome. Keep playing while the clicks and visual cues drop out, then check the next downbeat. Tap the pad or Space to estimate how early or late you land. Compare audible, silent and returning beats. Device latency and whole-beat slips can affect the result. Download a WAV drill or a CSV of your taps. No microphone or upload.

[Stock Check](https://nnnaughtydog.github.io/shiye-lab/stock/#en) compares two inventory sheets by SKU or by SKU and location. Duplicate keys add up. Missing rows are flagged even if the other side lists zero. Inspect source lines, tick off recounts, then print or export the filtered list as CSV. Paste a spreadsheet range with its header or open a UTF-8 text file. Up to 12,000 rows per sheet, processed on your device.

[Batter Split](https://nnnaughtydog.github.io/shiye-lab/batter/#en) scales cake ingredients by pan area and divides batter between up to 24 pans. Mix round, rectangular and ring pans in inches or centimetres. Enter the measured net weight and record each pour to adjust the remaining portions. Designed for straight sides and equal batter depth. Check capacity separately. Print or save the plan and actual weights as text.

[Proof Picker](https://nnnaughtydog.github.io/shiye-lab/selects/#en) matches client picks against local photos. Paste trailing file numbers or JPEG names and filter for RAW originals. Choose between cameras with the same numbers, export missing picks or save the matched files as ZIPs. One batch holds up to 500 files and 200 MiB. The originals retain their metadata. No upload or sign-in.

[Capo Match](https://nnnaughtydog.github.io/shiye-lab/capo/#en) compares the chords you hear with guitar shapes you can play. Enter up to 64 sounding chords, list your familiar shapes, then try different capo positions. Play G, D, Em and C with a capo at fret 3 to sound Bb, F, Gm and Eb. For a song two semitones higher, keep the shapes and move to fret 5. Preview with synthesized tones or download a practice card.

[Cut Planner](https://nnnaughtydog.github.io/shiye-lab/strips/#en) estimates how many new lengths to buy for a linear cut list. Include existing offcuts and the width lost to each cut. Use one unit and cross section throughout. Inch fractions such as `18 1/2 x 2 Rail` work too. Compare the layout with the length lower bound. Check off individual parts, print the plan or reuse the offcut list on your next job.

[Court Rotation](https://nnnaughtydog.github.io/shiye-lab/courts/#en) plans doubles for 4 to 32 players. Enter aliases, courts, rounds and timing. Players with fewer games go first. The planner tries to avoid repeat partners. Tap a name for their schedule or export a round as a PNG. The entire draw is available as text or in print. Downloads include player names. The offline app starts with fictional examples.

[Echo Tape](https://nnnaughtydog.github.io/shiye-lab/listen/#en) turns a local recording into a listen-and-repeat track. Review cuts based on pauses, adjust boundaries and choose which parts to repeat. Leave an equal, longer or fixed pause after each play. Export the checked parts as one mono WAV, including the final pause. Up to 5 minutes or 30 MB of source audio and 15 minutes of output. No microphone or upload.

[Print Sheet](https://nnnaughtydog.github.io/shiye-lab/prints/#en) arranges photos or round stickers on A4, A5, Letter or 4 × 6 inch paper. Enter the cut size in millimetres, choose copies and framing per photo, then download a PDF. Print at actual size, with scaling disabled. Check the 50 mm test line before cutting. For hand trimming, without alignment to pre-cut sheets.

[Together](https://nnnaughtydog.github.io/shiye-lab/together/#en) compares two rotating schedules in the same local time. Set the first day of each pattern, adjust individual dates, then look for full days off or a shared time window. Overnight shifts carry into the next morning. Copy just the matching dates or export an ICS file. Save settings to a local file before reloading.

[Picklist](https://nnnaughtydog.github.io/shiye-lab/picklist/#en) turns ready-to-ship rows into a consolidated pick list and per-order packing checklist. Paste a table or choose a CSV or TSV. Include a header and an order number on every row. Check variants, sizes and bin locations before picking. Print or export filtered results before reloading. The sample uses six fictional orders.

[Subtitle Sync](https://nnnaughtydog.github.io/shiye-lab/captions/) shifts SRT or plain WebVTT cues, pairs two aligned subtitle files and previews them over a local video. The interface is in Simplified Chinese. No upload or sign-in required. It does not translate captions.

独立开发并使用 AI 辅助制作。与 OpenAI 及各视频平台无隶属关系。
