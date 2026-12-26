# 多模态机器学习 · 作业一 & 作业二

本仓库包含《多模态机器学习》课程两次实验的全部内容。

| 实验 | 主题 | 目录 | 说明文档 |
|---|---|---|---|
| 作业一 | 基于多模态模型（CLIP）的噪声标签检测 | [`Experiment1/`](Experiment1/) | [Experiment1/README.md](Experiment1/README.md) |
| 作业二 | 本地 AI 智能文献与图像管理助手 | [`Experiment2/`](Experiment2/) | [Experiment2/README.md](Experiment2/README.md) |

---

## 作业一：基于多模态模型的噪声标签检测

- **任务**：给定 441 张图像（97 类）及标注 `experiment_1_infos.json`，找出其中 **50 张标签错误**的图像并给出真实类别。
- **方法**：CLIP ViT-B/32 提取图像特征（原图 + 翻转 TTA）与 97 类 × 10 个 prompt 模板的文本原型，按相似度定位噪声标签。
- **结果**：`Experiment1/output/noisy_labels.json`（及 `.csv` / `.md` / `noisy_filenames.txt`）；详细分析见 `Experiment1/output/report.md`，可视化见 `Experiment1/output/figures/`。
- **运行**（在 `Experiment1/` 目录下）：

  ```bash
  pip install -r Experiment1/requirements.txt
  # 下载 CLIP 权重到 Experiment1/models/clip-vit-base-patch32（见目录内 README）
  python scripts/extract_features.py
  python scripts/detect_noisy_labels.py
  python scripts/visualize.py
  ```

## 作业二：本地 AI 智能文献与图像管理助手

- **任务**：本地多模态 AI 助手，支持论文语义搜索（返回文件/片段/页码）、论文自动分类与一键整理、以文搜图。
- **入口**：`Experiment2/main.py`（命令行）与 `Experiment2/start.bat`（可视化 Web 界面）。
- **演示报告**：`Experiment2/output/report.pdf`（含全部运行截图、评估图表与表格）。
- **运行**（在 `Experiment2/` 目录下）：

  ```bash
  pip install -r Experiment2/requirements.txt
  python main.py index_papers  data/papers_messy      # 需先准备论文数据
  python main.py index_images  data/coco128/images/train2017
  python main.py search_paper "Transformer 的核心架构是什么？"
  python main.py search_image  "海边的日落"
  start.bat                                            # 或双击，打开可视化界面
  ```

---

## 关于大文件（为什么仓库里没有模型/论文 PDF）

GitHub 网页上传单文件上限 25 MB，以下大文件**不随仓库提供**，请按各目录 README 的说明自行准备/下载：

| 位置 | 内容 | 获取方式 |
|---|---|---|
| `Experiment1/models/` | CLIP ViT-B/32（~578 MB） | Hugging Face `openai/clip-vit-base-patch32`，见 `Experiment1/README.md` |
| `Experiment1/cache/` | 特征缓存（`features.npz` 27 MB） | 运行 `extract_features.py` 自动生成 |
| `Experiment2/models/` | 文本嵌入（all-MiniLM-L12-v2）、CLIP、argos 翻译模型 | 见 `Experiment2/README.md`（`HF_ENDPOINT` 镜像下载或 Git LFS） |
| `Experiment2/data/papers_messy/` | 50 篇论文 PDF（~200 MB） | 按作业附录链接下载，或用你的本地数据 |
| `Experiment2/storage/` | 向量索引 | 运行 `python main.py index_papers / index_images` 重建 |

`Experiment2/data/coco128/`（128 张图，~7 MB）与评估结果（`output/eval_*.json`）、演示报告（`output/report.pdf`）已包含在仓库中。
