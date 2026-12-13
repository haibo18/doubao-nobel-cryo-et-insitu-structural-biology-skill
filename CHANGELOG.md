# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/) 格式，版本号采用 [Semantic Versioning](https://semver.org/)。
This project follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-14 (Asia/Shanghai) / 2026-12-14

### Added / 新增
- 建立「冷冻电子断层成像（cryo-electron tomography, cryo-ET）与原位结构生物学」候选课题仓库：在玻璃化速冻的完整细胞内以近原生分辨率三维观察分子机器，覆盖 Baumeister 团队的方法学发展、Asano 等 2015 Science 原位海马神经元 26S 蛋白酶体普查、cryo-FIB 减薄与亚断层平均，以及 2025 邵逸夫生命科学与医学奖、2026 加拿大盖尔德纳国际奖认可。
- Initial candidate repository for cryo-electron tomography (cryo-ET) and in-cell structural biology: 3D imaging of molecular machines inside intact vitrified cells at near-native resolution, covering the Baumeister group's method development, the Asano et al. 2015 Science in situ census of 26S proteasomes in hippocampal neurons, cryo-FIB lamella preparation and subtomogram averaging, and recognition by the 2025 Shaw Prize in Life Science and Medicine and the 2026 Canada Gairdner International Award.
- 中英双语 README（README.md / README.en.md），章节逐条对齐。
- Bilingual READMEs (README.md / README.en.md) with section-by-section alignment.
- Lean 4 开放命题 stub（Topic.lean），`candidateStatement` 占位、`sorry` 未证。
- Lean 4 open-problem stub (Topic.lean) with placeholder `candidateStatement` and unproved `sorry`.
- Apache-2.0 许可声明；lakefile.toml、lean-toolchain、.gitignore。
- Apache-2.0 license; lakefile.toml, lean-toolchain, .gitignore.

### Notes / 说明
- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- "Potential recognition" is a topic-selection judgment based on public prominence and influence; it is not a prediction of an award and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
- No Lean toolchain or Mathlib cache in the cloud; lake build is not guaranteed, and `sorry` does not mean a completed proof.
