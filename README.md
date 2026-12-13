# 冷冻电子断层成像（cryo-ET）与原位结构生物学：在完整细胞内看见分子机器（Cryo-Electron Tomography & In-Cell Structural Biology）

> **日期 / Date：** 2026-12-14 01:15（Asia/Shanghai）
> **学科 / Field：** 生理学或医学（Physiology or Medicine，诺贝尔生理学或医学奖轨道）
> **状态 / Status：** Open — formal statement, NOT proved（开放命题，仅形式陈述，未证明）
> **候选标签说明：** 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。

---

## 1. 研究背景（Background）

传统结构生物学（X 射线晶体学、核磁共振、单颗粒冷冻电镜）通常需要把蛋白质或大分子复合物从细胞中纯化出来、脱离原生环境后解析原子结构；由此得到的是「孤立状态」的结构，丢失了分子在细胞内与其他组分协同工作、所处空间位置与动态构象的信息。

**冷冻电子断层成像（cryo-electron tomography, cryo-ET）** 走另一条路：把完整细胞或组织薄片快速玻璃化速冻（plunge vitrification，接近活体状态、无冰晶损伤），在透射电镜下对同一对象从不同倾转角采集一系列低剂量二维投影（tilt series），经计算重构出三维断层（tomogram）；再用**亚断层平均（subtomogram averaging）**把细胞内多个相同拷贝对齐、叠加，把信噪比与分辨率提升到可分辨构象的水平，从而在**原位（in situ）**、保留天然环境的条件下观察分子机器的空间排布、动态与超分子组织。

核心人物 **Wolfgang Baumeister**（1946 年生，德国；明斯特大学与波恩大学学习生物、化学与物理，1973 年获杜塞尔多夫大学生物物理博士；1981–1982 年剑桥卡文迪许实验室 Heisenberg 研究员；1983 年加入马丁斯雷德马克斯·普朗克生物化学研究所（MPIB），1988 年起任结构生物学主任，现为荣休所长；2019 年起任上海科技大学 iHuman 研究所冷冻电子断层成像中心主任；2001 年当选德国国家科学院（Leopoldina）院士）。他系统性发展并应用 cryo-ET，把该方法从细胞超微形态学推进为可定量解析原位分子结构的学科。

## 2. 里程碑论文与事实（Milestones, verified）

- **方法学奠基（1980 年代起）：** Baumeister 团队从二维晶体的相关平均（correlation averaging，Saxton & Baumeister, 1982）出发，发展出把无序分布的相同颗粒对齐叠加以相干放大信号的统计思想，后推广到三维细胞内的亚断层平均；1990 年代发展自动化低剂量数据采集（Dierksen 1992/1993；Grimm 1997/1998）以在辐射损伤前获取可用投影。
- **冷冻聚焦离子束减薄（cryo-FIB lamella）：** 完整真核细胞厚于电镜可穿透范围（约 0.5–1 μm），冷冻切片易产生压缩伪影；Rigort 等（*Proc. Natl. Acad. Sci. USA* 2012, 109(12):4449–4454，《Focused ion beam micromachining of eukaryotic cells for cryoelectron tomography》）用聚焦离子束在电镜载网上将玻璃化细胞铣削成 200–500 nm、无畸变、电子透明的自支撑薄片（lamella），打开观察细胞任意内部区域的窗口。
- **原位 26S 蛋白酶体分子普查（标杆应用）：** Asano, S.; Fukuda, Y.; Beck, F.; Aufderheide, A.; Förster, F.; Danev, R.; Baumeister, W., *Science* 2015, 347(6220):439–442（DOI 10.1126/science.1261197，PMID 25613890）。借助 Volta 相位板提高衬度，在完整培养海马神经元中对 26S 蛋白酶体做纳米精度定位与构象普查：在无蛋白毒性应激条件下，仅约 **20%** 的 26S 蛋白酶体处于底物加工态，其余处于底物接纳基态；单盖（single-capped）与双盖（double-capped）形式均存在，且单盖 26S 是生理相关状态而非生化纯化假象。
- **其他原位对象：** 核孔复合体（NPC）的原位结构与周转、核糖体、突触、膜蛋白与细胞壁复合物、蛋白酶体储存颗粒（proteasome storage granules，与 Schulman 合作，2026-01 报道其类晶态无膜组装）。
- **认可（非诺贝尔奖）：** 2025 年邵逸夫生命科学与医学奖（Shaw Prize in Life Science and Medicine，2025-05-27 公布，120 万美元），表彰其对 cryo-ET 的开创性研发与应用；2026 年加拿大盖尔德纳国际奖（Canada Gairdner International Award，2026-03-31 公布，25 万加元），授词「For developing cryo-electron tomography, a method that visualizes molecular structures inside intact cells at near-native resolution, creating a new way to study cellular architecture and revealing the inner workings of life at the molecular level.」

## 3. 待解命题（Open Problem）

能否建立一套定量、可预测的关系，把电子剂量、倾转角方案、薄片厚度、对齐精度、参与平均的拷贝数量，系统映射到可达到的原位分辨率与构象分类能力，从而在不牺牲细胞天然环境的前提下，把 cryo-ET 从「可观察」推进到可定量预测、可标准化的原位结构测定平台？核心难点在于：低剂量成像的低信噪比与辐射损伤上限、厚样品缺失楔（missing wedge）造成的各向异性、动态组分构象异质性的分类，以及把原位密度与高分辨率纯化结构（拟合/整合建模）可靠对接。

本仓 `Topic.lean` 中 `candidateStatement : Prop := True` 为**占位 stub**，并未把上述成像方法学命题形式化为可证定理；`sorry` 表示开放目标、未完成证明。

## 4. 预期贡献（Expected Contribution）

- 在不破坏细胞原生环境的条件下，给出分子机器的原位空间排布、拷贝计数与构象分布，补充纯化结构缺失的「细胞语境」；
- 为蛋白质量控制（蛋白酶体）、核质运输（核孔）、神经突触、膜蛋白与病原复合物等提供原位结构证据；
- 推动「体外解析 → 原位观察」的结构生物学范式转变，为疾病（蛋白聚集、神经退行、感染）机制提供新工具。

## 5. 应用场景与生产工艺（Applications & Process）

- **应用：** 细胞内分子机器原位结构与动态、蛋白质量控制与应激、核孔运输、突触与细胞连接、膜蛋白复合物、病毒/病原在宿主细胞内的组装、药物作用下的原位构象变化。
- **工艺要点（样品—成像—计算链条）：** 细胞/组织在载网上培养或固定，乙烷/丙烷混合液快速玻璃化速冻（Vitrobot plunge-freeze，避免冰晶）；必要时以 cryo-FIB 铣削成 200–500 nm 电子透明 lamella；在透射电镜（含直接电子探测器、Volta 相位板）上以低剂量、自动化 tilt series（约 −60° 至 +60° 步进）采集；fiducial 金颗粒或无标记配准重构三维 tomogram；模板匹配/模式识别定位目标复合物，提取亚断层并做对齐、分类与亚断层平均，再与高分辨率结构做整合建模。

## 6. 局限与风险（Limitations & Risks）

- 「有望获奖」为公开热度与影响力选题判断，不预测获奖、非原创成果；Baumeister 迄今未获诺贝尔生理学或医学奖，本方向无 Clarivate 引文桂冠背书，获奖属学界讨论而非官方信号。
- cryo-ET 分辨率仍多在亚纳米至纳米级，低于单颗粒冷冻电镜的近原子分辨率；厚样品缺失楔、辐射损伤、动态异质性与样品可及厚度限制了通用原子级原位解析。
- 该方向为多实验室共同发展的方法学领域，非单一发明人贡献，诺奖归属难以预判；且与 2017 年诺贝尔化学奖单颗粒冷冻电镜（Dubochet/Frank/Henderson）相邻，评审可能视为同一电镜大家族。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 7. 关键资料 References（可追溯来源）

1. Gairdner Foundation 2026 官方获奖者页（授词与生平）：https://www.gairdner.org/winner/wolfgang-baumeister
2. 邵逸夫奖 2025 生命科学与医学奖官方贡献页（cryo-ET 表彰）：https://www.shawprize.org/sc/prizes-laureates/life-science-and-medicine/year-of-laureates/2025-life-science-and-medicine/contribution
3. Asano 等, *Science* 2015, 347, 439–442（DOI 10.1126/science.1261197），原位海马神经元 26S 蛋白酶体普查：https://www.science.org/doi/10.1126/science.1261197 ；PubMed 25613890：https://pubmed.ncbi.nlm.nih.gov/25613890/
4. Rigort 等, *PNAS* 2012, 109(12):4449–4454，cryo-FIB 真核细胞减薄：https://www.pnas.org/content/pnas/109/12/4449.full.pdf
5. 马普生物化学研究所 Baumeister 新闻主页（方法与研究对象）：https://www.biochem.mpg.de/en/baumeister-press
6. 上海科技大学 2026-04-10 新闻（2026 Gairdner、iHuman cryo-ET 中心）：https://www.shanghaitech.edu.cn/2026/0410/c1001a1120621/page.htm
7. 德国国家科学院 Leopoldina 2025 Shaw Prize 公告：https://www.leopoldina.org/en/newsroom/detail?tx_news_pi1%5Baction%5D=detail&tx_news_pi1%5Bcontroller%5D=News&tx_news_pi1%5Bnews%5D=1248
8. 诺贝尔生理学或医学奖名录（核验已授奖项、避免重复）：https://www.nobelprize.org/prizes/medicine/

## 8. 仓库结构（Repository Layout）

```
doubao-nobel-cryo-et-insitu-structural-biology-skill/
├── README.md            # 本中文摘要
├── README.en.md        # 对齐的英文版
├── Topic.lean          # Lean 4 开放命题 stub（sorry 未证）
├── lakefile.toml       # Lake 构建配置（NobelDaily 库）
├── lean-toolchain      # leanprover/lean4:v4.37.0-rc1
├── .gitignore          # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md         # 0.1.0 初始条目（中英双语）
```

## 9. 许可（License）

Apache-2.0 License。本仓库仅记录公开学术信息与开放命题 stub，不代表原创研究成果。

---

**诚实边界（必读）：** 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。
