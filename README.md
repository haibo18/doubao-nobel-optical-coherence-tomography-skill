# 光学相干断层扫描（OCT）：低相干干涉、微米级组织横截面成像与视网膜/心血管诊断

- 日期（Asia/Shanghai）：2026-12-05 17:08
- 学科：生理学或医学
- 状态：Open — formal statement, NOT proved（开放命题，尚未完成证明）
- 仓库类型：诺奖前沿候选课题梳理 + Lean 4 开放命题 stub（非原创科研成果）

## 1. 研究背景

光学相干断层扫描（optical coherence tomography, OCT）是一种基于低相干干涉测量的无创横截面成像技术：用宽谱（低相干）光源照射组织，参考臂与样品臂回波干涉，只有光程差落在相干长度内的反射才能产生干涉信号；通过扫描光束并沿深度测量反射回波的飞行时间（相干门控），获得轴向微米级分辨的 A 扫描，多条 A 扫描叠加为横截面 B 扫描图像。OCT 不依赖接触或组织切片，可在活体上反复成像，是眼科眼底与视网膜检查的标准手段，并已扩展到冠脉内成像、皮肤、脑与胃肠道等领域。

里程碑事实（均可追溯到下方 References）：

- 1991 年，David Huang、Eric A. Swanson、Charles P. Lin、Joel S. Schuman、William G. Stinson、Warren Chang、Michael R. Hee、Thomas Flotte、Kenton Gregory、Carmen A. Puliafito 与 James G. Fujimoto 在 *Science* 发表论文 “Optical Coherence Tomography”（*Science* 254(5035):1178–1181, 1991, DOI 10.1126/science.1957169），首次用低相干干涉法在生物体系中实现无创横截面成像，并提出 “optical coherence tomography” 这一术语；早期实验包括离体牛眼前段、离体视网膜与冠状动脉，并与组织学对照。
- 1993 年，Swanson 等发表首批活体视网膜 OCT 图像，把该技术从离体演示推进到活体临床成像。
- 关键研究者与机构（截至公开资料）：James G. Fujimoto，美国麻省理工学院（MIT）电子工程与计算机科学系 Elihu Thomson 讲席教授、电子学研究实验室（RLE）研究员；David Huang，论文完成时为 MIT 哈佛—MIT 健康科学与技术（HST）MD/PhD 学生，现任俄勒冈健康与科学大学（OHSU）Casey 眼科研究所眼科教授、眼科光学与激光中心（COOL Lab）主任；Eric A. Swanson，MIT RLE 研究 affiliate，早期在 MIT 林肯实验室从事光通信相关工作。
- 技术演进：早期为时域 OCT（机械扫描参考镜）；其后发展出傅里叶域检测，包括谱域（光谱仪）与扫频源 OCT，成像速度与灵敏度显著提高；进一步发展出 OCT 血管造影（OCTA），在无造影剂条件下对比血流；工程上把 OCT 集成到导管（冠脉内 OCT）、手术显微镜与手持探头等平台。
- 前哨认可：Fujimoto、Huang 与 Swanson 因发明 OCT 获 2017 年美国国家工程学院 Russ Prize；2022 年获美国国家技术与创新奖章（National Medal of Technology and Innovation）；2023 年获拉斯克—德贝基临床医学研究奖（Lasker-DeBakey Clinical Medical Research Award）；2025 年三人入选美国国家发明家名人堂；2026 年三人共同入选 Clarivate 引文桂冠奖（生理学或医学），理由为“开发光学相干断层扫描，一种用于医学、生物医学研究及其他应用的新型成像模态”。Huang 于 2023 年当选美国国家工程院院士、2024 年当选美国国家医学院院士。

与已获奖及已覆盖方向的区分：

- OCT 属于医学成像模态，与本仓库已覆盖的单细胞 RNA 测序、空间转录组学（分子图谱）、类器官（组织模型）、AAV 基因治疗与 CAR-T 细胞治疗（干预手段）分属不同问题层次；它提供的是结构与血流的光学影像，而非分子谱系或治疗方案。
- 2017 年诺贝尔化学奖授予冷冻电镜（结构生物学成像），对象是溶液中单颗粒分子结构解析；OCT 是在活体组织上的宏观—显微尺度光学断层成像，二者仪器原理、样品尺度与用途不同，本仓库不将二者混为一谈。
- 截至公开检索，未发现专门授予 OCT 发明的诺贝尔奖记录；本仓库仅将其列为高影响力候选方向，不作获奖归属表述。

## 2. 待解命题（开放目标）

本仓库的 Lean 4 文件仅提供一个开放命题 stub，不代表对下列科学与工程问题已有形式化证明：

- 低相干干涉的相干门控如何在给定光源谱宽、组织散射与轴向分辨之间定量权衡；
- 傅里叶域（谱域/扫频源）检测下，灵敏度衰减、采样密度与成像速度如何影响可穿透深度与可诊断结构；
- OCT 血管造影的血流信号提取与运动伪影校正如何在不同组织条件下保持可重复性；
- 影像信号（层厚、反射率、血流灌注）与疾病状态之间的定量判读标准如何建立与跨设备统一。

## 3. 预期贡献与应用场景

- 眼科诊疗：OCT 是青光眼、黄斑变性、糖尿病视网膜病变等视网膜与视神经疾病早期发现、分层与疗效随访的标准影像手段，可在无创条件下反复测量视网膜各层厚度与结构。
- 心血管介入：冠脉内 OCT 导管可在介入过程中显示管壁斑块形态、脂质与纤维成分、支架贴壁与覆盖情况，辅助判断斑块风险与术后效果。
- 新兴应用：OCT 血管造影用于无造影剂视网膜血流评估；探头化与显微镜集成平台向皮肤科、神经外科、胃肠道与术中导航等方向扩展；高分辨与功能型 OCT 是影像工程持续迭代的方向。
- 基础生物医学：为组织结构、发育与病理改变提供可重复的活体光学读数，支撑与分子测序、组织模型等其他层次研究相互对照。

## 4. 局限与风险

- 本仓库是公开资料的领域梳理，“有望获奖”是基于公开研究热度、影响力与既有前哨奖项的选题判断，不构成获奖预测，也不代表原创科研结论；优先权与并行发表不做排名或裁决。
- OCT 的组织穿透深度受散射与吸收限制，对深部结构与血流定量仍有边界；不同设备、扫描协议与判读标准之间存在差异，部分临床结论依赖大样本与多中心验证。
- 本仓库不把任何在世学者列为确定获奖者；未检索到专门授予 OCT 方向的诺贝尔奖记录，因此不作获奖归属表述。
- 云端环境没有 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
- 不臆测未核实的机构归属、年份或数据；参考文献以 References 所列原始论文与官方来源为准。

## 5. 关键资料 References

- Huang D, Swanson EA, Lin CP, Schuman JS, Stinson WG, Chang W, Hee MR, Flotte T, Gregory K, Puliafito CA, Fujimoto JG. Optical Coherence Tomography. *Science* 254(5035):1178–1181 (1991). DOI: 10.1126/science.1957169. https://www.science.org/doi/10.1126/science.1957169
- Lasker Foundation. The 2023 Lasker-DeBakey Clinical Medical Research Award: James G. Fujimoto, David Huang, Eric A. Swanson — OCT for rapid detection of diseases of the retina. https://laskerfoundation.org/winners/optical-coherence-tomography/
- MIT Institute for Medical Engineering & Science. James Fujimoto, Eric Swanson, and David Huang win Lasker Award. https://imes.mit.edu/news-events/james-fujimoto-eric-swanson-and-david-huang-win-lasker-award
- OHSU News. David Huang, M.D., Ph.D., receives Lasker Award for transformative imaging technology (2023-09-21). https://news.ohsu.edu/2023/09/21/david-huang-m-d-ph-d-receives-lasker-award-for-transformative-imaging-technology
- PMC review. Optical coherence tomography: when a picture is worth a million words. https://pmc.ncbi.nlm.nih.gov/articles/PMC10702586/
- Clarivate. Clarivate Reveals Citation Laureates 2026 Recognizing Transformative Scientific Breakthroughs (Physiology or Medicine: Fujimoto, Huang, Swanson, OCT). https://ir.clarivate.com/news-events/press-releases/news-details/2026/Clarivate-Reveals-Citation-Laureates-2026-Recognizing-Transformative-Scientific-Breakthroughs/default.aspx
- MIT Alumni Association. Inventor Recalls Eye Imaging Breakthrough. https://alum.mit.edu/slice/inventor-recalls-eye-imaging-breakthrough

## 6. 仓库结构

- `README.md`：本中文摘要。
- `README.en.md`：与中文章节逐条对齐的英文版。
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`，定理以 `sorry` 结束）。
- `lakefile.toml`：Lake 配置，默认目标与 lean_lib 名为 `NobelDaily`。
- `lean-toolchain`：固定工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`、`/.lakebuild`。
- `CHANGELOG.md`：0.1.0 初始条目（中英双语）。

## 7. 许可

本仓库内容按 Apache-2.0 许可提供；Lean stub 与文档为形式化整理骨架，引用他人研究时以 References 所列原始论文为准。
