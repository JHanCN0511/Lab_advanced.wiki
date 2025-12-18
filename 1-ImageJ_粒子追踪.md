# ImageJ/Fiji 粒子追踪 (TrackMate) 完整操作手册

**适用场景：** 高密度微小粒子群（如磁性微粒）、黑背景下的亮斑点（或反之）、需要提取速度/轨迹数据。
**软件环境：** Fiji (ImageJ)

---

## 第一阶段：图像导入与预处理 (Preprocessing)

**核心目的：** 将实验拍摄的原始图像转换为 TrackMate 算法能够精确识别的标准格式。

1.  **导入图像序列**
    * **路径：** `File` -> `Import` -> `Image Sequence...`
    * **操作：** 选中包含所有实验图片的文件夹，保持默认设置点击 `OK`。
    * **结果：** 图片以“堆栈 (Stack)”形式打开，窗口底部出现时间轴滑块。

2.  **黑白反转 (关键步骤)**
    * **原因：** 您的实验图像是“白背景、黑粒子”，而 TrackMate 的检测算法默认寻找“黑色背景上的亮斑点”。不反转会导致检测失败。
    * **路径：** `Process` -> `Invert`
    * **结果：** 图像背景变为黑色，粒子变为明亮的白色斑点。

3.  **格式确认**
    * **检查：** 确认窗口标题栏包含 "(8-bit)" 字样。
    * **修正：** 如果不是，点击 `Image` -> `Type` -> `8-bit` 进行转换。

4.  **设置物理比例 (Calibration - 可选)**
    * **目的：** 让导出的数据单位是物理单位（微米、秒），而非像素和帧。
    * **路径：** `Image` -> `Properties...`
    * **设置：**
        * `Pixel width`: 输入 1 个像素代表多少微米 (例如 0.5)。
        * `Frame interval`: 输入两帧之间的时间间隔 (秒)。

---

## 第二阶段：TrackMate 核心设置 (Wizard Settings)

**启动路径：** `Plugins` -> `Tracking` -> `TrackMate`

### 1. 检测器设置 (Detector)
* **Select a detector:** 选择 **`LoG detector`** (Laplacian of Gaussian)。
    * *注：这是最适合圆形/高斯分布状小斑点的算法。*
* **点击 Next 进入参数配置：**
    * **`Estimated blob diameter` (估计直径):** 输入粒子的平均直径（像素单位）。
        * *提示：可用 ImageJ 的直线工具在图上量一下，通常为 5-10 像素。*
    * **`Threshold` (阈值):** 点击 **Preview** 按钮。调整滑块，直到绿圈准确覆盖大部分真实粒子，且没有圈出太多背景噪点。
    * **`Sub-pixel localization`:** **勾选** (这能显著提高坐标精度)。

### 2. 初始过滤 (Initial Spot Filtering)
* **目的：** 去除明显的噪点。
* **操作：**
    1.  点击底部的 `+` 号添加过滤器。
    2.  选择 **`Quality`** (质量)，关系设为 `is above`。
    3.  点击 **`Auto`** 按钮自动设置阈值，或手动调整直到噪点（红圈）消失，只保留粒子（绿圈）。

### 3. 选择跟踪器 (Tracker)
* **Select a tracker:** 选择 **`LAP Tracker`** (或 Simple LAP Tracker)。
* **重要提示：** 您的场景为高密度粒子群，**切勿**使用 Nearest Neighbor（最近邻），必须使用 LAP 算法来处理拥挤和遮挡问题。

### 4. 跟踪器参数 (Tracker Configuration)
* **`Linking max distance` (帧间最大距离):**
    * 含义：粒子在相邻一帧内可能移动的最大像素距离。
    * *技巧：在高密度下，此值应尽可能设小（防止连错线），但要大于粒子的实际最大步长。*
* **`Gap-closing max distance` (补洞最大距离):**
    * 含义：允许粒子暂时消失（如跑焦）后再出现并被连上的最大距离。通常设为与 Linking distance 相同。
* **`Max frame gap` (最大帧间隙):**
    * 含义：允许粒子连续消失的帧数（例如设为 2，表示允许断片 2 帧）。

---

## 第三阶段：数据清洗与特征计算 (Analysis)

### 1. 轨迹过滤 (Set Filters on Tracks)
* **目的：** 剔除极其短暂的虚假轨迹（通常是闪烁的噪点）。
* **操作：**
    1.  点击 `+` 号。
    2.  选择 **`Track duration`** (轨迹时长)。
    3.  设置 `is above`，数值设为 **10** (或根据视频长度调整)。
    * *结果：只有持续时间超过 10 帧的轨迹才会被保留。*

### 2. 计算速度与位移 (关键步骤！)
* **注意：** TrackMate 默认不计算复杂特征，**必须手动触发**。
* **位置：** 在 "Analyze" 面板（导出面板的前一页）。
* **操作：**
    1.  点击 **`Compute features...`** 按钮。
    2.  **勾选以下关键项目：**
        * Spot features -> **`Velocity`** (瞬时速度)
        * Track features -> **`Track mean speed`** (平均速度)
        * Track features -> **`Track displacement`** (位移)
    3.  点击 OK 等待计算完成。

---

## 第四阶段：数据导出与视频生成 (Export)

### 1. 导出数据 (CSV)
在向导的最后一步 ("Select an action" 面板)，点击左下角的 **Back** 按钮回到 "Export" 面板。

* **导出详细点数据 (推荐用于分析):**
    * 点击 **`Export spots to CSV file`**。
    * 弹窗选择：`Spots in tracks only`。
    * *内容：包含每一帧、每个粒子的坐标 (X, Y) 和瞬时速度 (Velocity)。*
* **导出轨迹统计数据:**
    * 点击 **`Export tracks to CSV file`**。
    * *内容：包含每条轨迹的平均速度、总位移、总时长。*

### 2. 导出带轨迹的视频
在向导的最后一步 "Select an action" 面板：

1.  在列表中选择 **`Capture overlay`**。
2.  点击 **`Execute`**。
    * *此时会生成一个新的窗口，其中的图像已画上彩色轨迹。*
3.  点击选中该新窗口。
4.  在 ImageJ 主菜单栏选择：`File` -> `Save As...` -> **`AVI...`**
5.  设置帧率 (Frame Rate)，例如 10 fps，点击保存。

---

## 常见问题速查 (Troubleshooting)

* **检测不到粒子？** -> 检查是否忘记做 `Process` -> `Invert`（背景必须是黑的）。
* **轨迹乱飞？** -> `Linking max distance` 设置太大了，尝试减小该数值。
* **导出表格里没有 Velocity 列？** -> 忘记在 Analyze 步骤点击 `Compute features` 并勾选速度选项。