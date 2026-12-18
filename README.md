tela (`sm_75`) 

本项目提供基于 **GitHub Actions 自动云编译** 的 [`sfumato-ai/tela`](https://github.com/sfumato-ai/tela) **Turing (`sm_75` / Tesla T4 / RTX 20 系列)** Linux x86_64 预编译包，并配套 **Kaggle 免费 GPU T4 × 2** 一键部署 Notebook，通过 [`panxxpan/Tela-H3-Studio`](https://github.com/panxxpan/Tela-H3-Studio) 提供中文可视化创作界面。

> **为什么需要单独编译 `sm_75`？**  
> `sfumato-ai/tela` 官方 Release 默认只包含 Ampere (`sm_86`)、Ada (`sm_89`)、Blackwell (`sm_120`) 架构，不包含 Tesla T4 所属的 Turing (`sm_75`) 架构。通过本仓库的 GitHub Actions 在云端编译一次并发布到 Release，即可在 Kaggle 中 **3 秒下载直用**，避免每次开机耗时 30 分钟以上现场编译，且不消耗每周 30 小时的 Kaggle GPU 额度。

---

## 核心功能

* **原生音画同步生成（单主模型 FL2VA 全覆盖）**
  * **文生视频 (T2V)**：直接输入文本生成带声音的视频
  * **首帧生视频 (I2V)**：上传首帧图片锁定画面起点
  * **首尾帧生视频 (FL2V)**：上传首帧 + 尾帧实现平滑过渡
  * **原生 32 kHz 立体声音轨**：同步生成人物对白（精准口型同步）、动作音效 (SFX) 与背景音乐 (BGM)
* **Kaggle T4 × 2 双卡分工优化**
  * **GPU 0**：在 Tela-H3-Studio 界面中以 480p / 544p 快速抽卡出片
  * **GPU 1**：后台自动监听新生成的视频，使用内置 **RelayVSR** 进行 **2× 超清放大**（无损保留原音轨）
* **防空闲断连保活监控**
  * 每 30 秒输出双卡显存/利用率、主机内存、进程状态与新增日志，防止 Kaggle 控制台长时间无操作自动停止，`cloudflared` 隧道断线自动重连。

---

## 一、云端自动编译 `tela` (`sm_75`) 预编译包

1. 点击仓库顶部的 **Actions** → 左侧选择 **`Build tela (sm_75 / Tesla T4 / CUDA 13.0)`**。
2. 点击右侧 **Run workflow**（默认分支 `main`，公开仓库并行数 `3`），等待约 25–45 分钟。
3. 编译完成后，会自动发布/覆盖到本仓库 **Releases** 下的固定标签 **`sm75-latest`**，获得永久下载直链：
   ```text
   https://github.com/<你的用户名>/<你的仓库名>/releases/download/sm75-latest/tela_sm75_bin.tar.gz
   ```
   *(后续上游 `sfumato-ai/tela` 更新版本时，只需再点一次 **Run workflow** 即可自动更新该直链，无需修改 Notebook 链接。)*

---

## 二、Kaggle GPU T4 × 2 快速部署

1. 打开 [Kaggle](https://www.kaggle.com/) → **Code → New Notebook** → 顶部菜单 **File → Import Notebook**，导入 `tela_h3_studio_kaggle_t4x2.ipynb`。
2. 右侧 **Settings** 配置：
   * **Accelerator**：选择 **`GPU T4 x2`**
   * **Internet**：设为 **`On`**
3. 修改 **Cell 1** 中的预编译包直链：
   ```python
   PREBUILT_TELA_TARBALL = "https://github.com/<你的用户名>/<你的仓库名>/releases/download/sm75-latest/tela_sm75_bin.tar.gz"
   ```
4. 按顺序运行 **Cell 1 → Cell 8**：
   * **Cell 1–4**：环境检查、安装依赖、3 秒下载解压 `tela (sm_75)` 引擎
   * **Cell 5**：下载 MiniMax-H3 FL2VA INT8 核心模型与 8 步 Turbo LoRA（约 52 GB，存放于 `/tmp/tela_models`）
   * **Cell 6**：CLI 自检（生成一条 3 秒带中文对白、音效、BGM 的测试视频）
   * **Cell 7**：启动 `Tela-H3-Studio` 并打印 `cloudflared` 公网访问链接
   * **Cell 8**：启动**持续保活监控 + GPU 1 自动 RelayVSR 2× 超分**
   * **Cell 9**：随时停止 Cell 8 后运行，将原片与 `outputs/upscaled_2x/` 超清成品打包为 `/kaggle/working/tela_outputs.zip` 下载

---

## 三、首次打开 Tela-H3-Studio 推荐设置

1. 顶部栏进入 **模型管家 (Models)** → 模型目录填入 `/tmp/tela_models` → 点击 **Scan** 扫描识别（无需再点 Download Bundle）。
2. **Active GPU Device** 保持选择 **`GPU 0`**（将 `GPU 1` 留给后台 RelayVSR 2× 超分）。
3. **设置 (Settings)** 中建议配置：
   * VRAM 安全线：**Custom 13 GB**
   * RAM Budget：**22 GB**
   * Spill Dir：`/tmp/tela_spill`
4. 视频生成流水线推荐选择 **LightX2V 8-step**，分辨率先用 **0.4 MP / 0.5 MP（480×832 或 544×960）** 抽卡，生成后 GPU 1 会自动输出 2× 高清版。

---

## 四、口型同步、音效与 BGM 提示词技巧

* **人物对白**：使用 `(S1) says: <d>台词内容</d>` 格式；3 秒镜头建议控制在 **8–12 个汉字**，5 秒镜头建议 **15–22 个汉字**，语速最自然、口型最精准。
* **音效 (SFX)**：与画面中的具体动作绑定（如“雨滴敲打伞面”、“高跟鞋踩在石板路上”）。
* **背景音乐 (BGM)**：与对白共存时注明“轻柔、低音量背景音乐，不压过人声”；不需要音乐时写 `音乐：N/A`。

---

## 致谢与许可

* 底层推理引擎：[`sfumato-ai/tela`](https://github.com/sfumato-ai/tela)（遵循上游 `BUSL-1.1` 协议，个人/学术/小微非商业免费）
* Web 创作界面：[`panxxpan/Tela-H3-Studio`](https://github.com/panxxpan/Tela-H3-Studio)（开源免费，遵循上游社区协议，请勿用于任何倒卖行为）
* 模型权重：[`MiniMaxAI/MiniMax-H3`](https://huggingface.co/MiniMaxAI/MiniMax-H3)、[`Comfy-Org/MiniMax-H3`](https://huggingface.co/Comfy-Org/MiniMax-H3)、[`Comfy-Org/RelayVSR`](https://huggingface.co/Comfy-Org/RelayVSR)
