# 音色搭配工具使用指南：Splice Create / CoSo 与 Synplant 2 Genopatch

两个工具解决的问题不同，可以配合使用：

- **Splice Create / CoSo**：给你现有的声音（比如钢琴 loop）**找**搭配的采样，快速搭出多层 stack —— 检索式配对。
- **Synplant 2 Genopatch**：把任意音频**反推成可编辑的合成器音色**（preset）—— 音频转 patch。

两者串起来就是一条接近「钢琴 → 搭配 pluck 音色」的工作流：用 Create 找到搭配的 pluck 采样，再用 Genopatch 把它变成可弹奏、可修改的合成器音色。

---

## 一、Splice Create / CoSo

### 是什么

Splice 的 AI 配对引擎（CoSo = Complementary Sounds）。它不看 key/BPM 标签，而是直接分析音频本身的声学特征，从 Splice 曲库中实时匹配「听起来搭」的采样，叠成最多 8 层的 stack（鼓、和弦、lead、bass、人声、FX 等）。

- 桌面/网页版：splice.com 的 **Create** 模式
- 移动端：**Splice Mobile App** 里的 Create / Stacks（CoSo 功能已并入）

### 怎么用（以「我有一个钢琴 loop，想找搭配的 pluck」为例）

1. **上传自己的 loop**：在 Create 里选 "Start with your loop"，把你的 1/2/4/8 小节音频 loop（最长 30 秒）从 DAW 或桌面拖进上传区。Splice 声明不会分享你的音频、也不会拿它训练模型，只用于匹配。
2. **确认分析结果**：引擎分析后会让你确认 loop 的乐器类型，并可选定风格（genre），或者选 "All Genres"。
3. **生成 Stack**：选 "Suggest layers for me" 让 AI 直接配一套，或选 "Add layers myself" 自己逐层挑。想要 pluck 就在添加图层时按乐器类型筛选 synth/pluck 类采样。
4. **调整**：最多 8 层，可以增删、替换（swap）任意一层，调音量、改 BPM、换风格，mute/solo 试听。
5. **保存导出**：点 Save 存入你的 Stacks 库。导出方式有三种（需付费订阅）：
   - **Ableton Live 工程**（.als，采样已按 stack 的调/速 warp 好）
   - **Studio One 工程**（.song，同上）
   - **Stems**：所有图层导出为单独的 .wav

### 注意

- 它给的是**曲库里现成的采样**，不是生成新音色；拿到的 pluck 是音频，不能直接改合成参数（这一步交给下面的 Genopatch）。
- 导出需要付费订阅；采样本身按 Splice 的 credits 计费体系获取。

---

## 二、Synplant 2 Genopatch（Sonic Charge）

### 是什么

Synplant 2 是 Sonic Charge 的合成器插件（VST/AU），其 **Genopatch** 功能用机器学习"听"一段音频，自动搜索合成器参数组合来逼近这个声音——即把音频样本反推成一个可弹奏、可编辑的合成器 patch。全部在本地运行，不需要联网。

### 怎么用

1. **喂音频**：把采样文件拖进 Genopatch 界面，或直接录一段音频进去。它会分析最长约 2 秒的音频。
2. **等它"生长"**：界面上会长出 4 条 strand（4 条独立的参数搜索路径），每条上陆续出现彩色圆点——每个点是一次迭代得到的候选 patch。
3. **试听挑选**：点任意圆点即可试听该候选 patch 与原始音频的对比，挑一个最接近（或最有味道）的。
4. **继续演化**：选中的 patch 可以放进 Synplant 的"种子/分枝"系统继续变异——拖动枝条长度、旋转基因盘（DNA/gene 编辑器）微调参数，衍生出一族相关音色。
5. **正常演奏**：结果就是一个普通的 Synplant 音色，可以用 MIDI 弹、保存、复用。

### 注意 / 技巧

- **短促、瞬态强的声音效果最好**：kick、pluck、短 bass、clap 这类的还原度高；长音、频谱复杂的声音（比如整段钢琴和弦）还原会差一些。→ 所以喂它**单音、短样本**效果最佳。
- 它做的是"复刻"而非"配对"：想要搭配音色，先用 Create（或你自己的判断）找到搭的**参照采样**，再用 Genopatch 转成 patch。
- 延伸：2026 年出现了第三方工具 **PhenoType**，可以用文字 prompt 直接生成 Synplant 2 的 patch（text-to-patch），也值得关注。

---

## 三、组合工作流：钢琴 → 搭配的 pluck 音色

1. 把钢琴部分 bounce 成 4 或 8 小节的 loop（≤30 秒）。
2. 上传到 Splice Create，让它推荐 stack，从中挑出搭配得好的 pluck/synth 采样，导出 stems。
3. 从导出的 pluck 采样里截取一个干净的**单音短样本**（1–2 秒内）。
4. 拖进 Synplant 2 Genopatch，生成候选 patch，挑选后用基因编辑器微调。
5. 现在你得到的是一个**与钢琴搭配、且完全可弹可改**的 pluck 合成器音色。

---

## 参考链接

### Splice Create / CoSo
- [What is Create? How do I use it? — Splice Help Center](https://support.splice.com/en/articles/8652645-what-is-create-how-do-i-use-it)
- [How do I create a new Stack using my own loop? — Splice Help Center](https://support.splice.com/en/articles/9326296-how-do-i-create-a-new-stack-using-my-own-loop)
- [Create Mode Now Supports Audio Uploads — Splice Blog](https://splice.com/blog/create-feature-update-june-24/)
- [How CoSo's breakthrough AI tech works — Splice Blog](https://splice.com/blog/coso-breakthrough-ai-tech/)
- [Splice Mobile: Create FAQ](https://support.splice.com/en/articles/9034571-splice-mobile-create-faq)

### Synplant 2 Genopatch
- [Synplant 2 官网 — Sonic Charge](https://soniccharge.com/synplant)
- [Synplant 2 官方用户手册（PDF）](https://soniccharge.com/public/Synplant%20User%20Guide.pdf)
- [Sound On Sound: Sonic Charge Synplant 2 评测](https://www.soundonsound.com/reviews/sonic-charge-synplant-2)
- [Synthtopia: Synplant 2 Lets You Create Synth Patches From Samples Using AI](https://www.synthtopia.com/content/2023/10/04/synplant-2-lets-you-create-synth-patches-from-samples-using-artificial-intelligence/)
- [PhenoType: Generate Synplant 2 Patches From Prompts — ANR](https://audionewsroom.net/2026/06/phenotype-generate-synplant-2-patches-from-prompts.html)
