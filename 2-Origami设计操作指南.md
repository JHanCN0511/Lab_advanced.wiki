
***

# 磁控软体机器人：折纸结构设计与仿真验证工作流指南

本指南旨在帮助课题组同学快速掌握折纸结构（Origami）的计算机辅助设计与三维运动学仿真验证流程。通过本工作流，我们可以高效地完成从二维折痕设计、三维折叠形态预测，到最终激光加工物理验证的全过程。
——By Jie, 2026.04.16

---
## 0. 折纸入门论文
* [Freeform Variations of Origami-Tomohiro Tachi-2010](https://www.tsg.ne.jp/TT/cg/TachiFreeformOrigami2010.pdf)

## 1. 概述与软件分工

本工作流的核心在于将复杂的几何设计与直观的物理变形解耦，主要依赖两款开源工具以及标准化的文件格式进行串联：

* **ORIPA (Origami Pattern Editor):** 
    * **定位：** 二维折痕设计与数学验证工具。
    * **分工：** 用于精确绘制折痕图（Crease Pattern），并利用其严格的几何算法检查设计的“平折性”（Flat-foldability）。它能帮我们在早期排除存在物理冲突的错误设计。
* **Origami Simulator:**
    * **定位：** 三维折叠可视化与运动学仿真平台。
    * **分工：** 接收二维设计文件，实时计算并动态演示其在三维空间中的折叠过程。用于验证多稳态、负泊松比等结构的运动学轨迹和应变集中区域。
* **交互枢纽 (SVG 格式):**
    * 两款软件之间，以及最终与激光切割机控制软件之间，均通过 **SVG (Scalable Vector Graphics)** 矢量图形文件进行数据交互，确保几何尺寸的绝对精确。
* **物理验证 (CO2 / UV 激光雕刻):**
    * 将经过仿真验证的 SVG 文件导入激光设备（如课题组的 UV 激光切割机）。在硬纸板或 PDMS 弹性体薄膜上，利用不同的激光功率区分“切割线”（切透边缘）与“折痕线”（表面烧蚀刻划，降低铰链刚度），完成物理样机的快速制造。

---

## 2. 软件简要介绍与参考资源

### 2.1 ORIPA
ORIPA 是一款基于 Java 开发的经典折纸图纸绘制软件。它的特点是规则严格，用户通过定义“山折线”（Mountain）、“谷折线”（Valley）和“剪切线”（Cut）来构建图形。
* **官方操作手册:（较为古早）** [点击访问](https://mitani.cs.tsukuba.ac.jp/oripa/)
* **GitHub 开源仓库:** [ORIPA on GitHub](https://github.com/oripa/oripa)
* **操作手册** [ Origami Pattern Editorv0.34](https://www.cs.upc.edu/~robert/teaching/origami/literatura/oripa-UserManual.pdf)
* **小红书/B站视频教程参考:** [视频链接](https://www.xiaohongshu.com/explore/66f151bd000000001902c3db?app_platform=ios&app_version=9.22&share_from_user_hidden=true&xsec_source=app_share&type=video&xsec_token=CBcyYhQhPGc2TVcCxRCdYyAbxHq3HjgHjdoVcCHChi5vA=&author_share=1&xhsshare=CopyLink&shareRedId=N0tIQzM7Njk2NzUyOTgwNjY0OTc0Rjg9&apptime=1776327021&share_id=7f98e951bb0648b28403773fd24c8175)

### 2.2 Origami Simulator
由 [Amanda Ghassaei](https://amandaghassaei.com/about/) 开发的基于 WebGL 的实时仿真工具。它不需要复杂的有限元（FEA）背景，即可通过浏览器快速预览非刚性折叠的动态过程。
* **官方在线仿真网页:** [Origami Simulator](https://origamisimulator.org/)
* **官网介绍与操作文档:** [Documentation](https://amandaghassaei.com/projects/origami_simulator/)
* **GitHub 开源仓库:** [Origami Simulator GitHub](https://github.com/amandaghassaei/OrigamiSimulator)


---

## 3. 详细操作步骤

### 第一步：在 ORIPA 中进行二维结构设计
1.  **环境准备：** 老版本需要确保电脑已安装 Java 运行环境（JRE），下载并运行 ORIPA 的.jar文件，Ver. 1.67版本后都提供了二进制的.exe文件，在release页面直接下载安装即可。
2.  **绘制折痕：**
    * 使用左侧工具栏，选择对应的线条属性（山折线通常为红色，谷折线为蓝色，边界/剪切线为黑色或绿色）。
    * 利用软件提供的点、线捕捉功能（如中点、角平分线）精确绘制 Miura-ori 或其他超材料图案的单元格。
3.  **平折检查：** 绘制完成后，点击上方的折叠预览按钮，软件会计算是否存在几何干涉。如果报错，需返回检查线条节点是否完全闭合。
4.  **导出文件：** 设计无误后，选择 `File -> Export`，将文件导出为 **SVG 格式**（部分版本也可直接保存为 `.opx` 或 `.fold` 格式供后续使用）。

![ORIPA操作界面截图](<images/2026-04-16_Oripa screenshot.jpg>)
*(图 1：ORIPA 二维折痕设计界面)*

### 第二步：在 Origami Simulator 中进行三维可视化仿真
1.  **导入文件：** 打开 Origami Simulator 网页端，点击左上角的 `File -> Import -> SVG`（或拖拽文件至浏览器窗口），导入上一步生成的图纸。
2.  **检查线条识别：** 确保软件正确识别了你的山谷折线（软件界面中红蓝线段应与设计一致）。
3.  **动态折叠模拟：**
    * 在右侧控制面板中，拖动 **"Fold Percent"** 滑块，观察结构从 0%（平展）到 100%（完全折叠）的动态变形过程。
    * 勾选 **"Strain"** 选项，可以可视化观察在折叠过程中哪些铰链区域承受了最大的应变，这为我们后续布置磁性颗粒或调整激光刻划深度提供了理论依据。
4.  **保存确认稿：** 仿真效果达到预期后，该 SVG 文件即为最终的加工图纸。

![Origami Simulator操作界面截图](<images/2026-04-16_Origami Simulator screenshot.jpg>)
*(图 2：Origami Simulator 三维折叠与应变分析界面)*

### 第三步：激光加工与物理打样验证
1.  将确认版的 SVG 文件导入激光切割机控制软件（如 xTool Creative Space）。
2.  **参数分层设置：**
    * **剪切外轮廓（Cut）：** 设置高功率、低速度，确保直接切断材料。
    * **内部折痕（Score/Engrave）：** 设置低功率、高速度，对纸张或弹性体表面进行微烧蚀，形成“弱化铰链”。
3.  加工完成后，手动测试物理样机的折叠运动学表现是否与 Simulator 中的三维仿真一致。

---

## 4. 核心设计逻辑与操作流程重申

为确保科研实验的高效性，请课题组同学务必遵循以下 **“闭环迭代”** 的设计逻辑：

1.  **构思与二维约束 (ORIPA)：** 在 2D 平面内完成严谨的几何设计，确保数学上的可行性（无节点悬空、无重叠干涉）。
2.  **三维运动学试错 (Origami Simulator)：** 在投入材料加工前，必须在虚拟环境中验证其 3D 运动轨迹是否符合机器人的自由度（DOF）需求，避免盲目试错。
3.  **标准化输出 (SVG)：** 依靠统一的矢量文件格式串联设计、仿真与制造端，保证尺寸的绝对一致。
4.  **快速物理原型 (Laser Cut)：** 先用低成本的纸张进行初步验证，确认结构无误后，再使用混入磁性粉末（如 NdFeB、Fe3O4）的软体材料进行高精度加工。

严格执行 **“设计 ➔ 仿真验证 ➔ 物理打样 ➔ 修正反馈”** 这一标准化工作流，将极大提高我们磁控软体结构的设计通量与成功率。