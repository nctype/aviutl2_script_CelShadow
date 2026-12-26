# CelShadow

https://github.com/user-attachments/assets/3f98f499-37af-427b-b7b2-3f9cf1dc7f6a

<details open>
<summary><strong>日本語　▲ 🌐 Switch Language</strong></summary>

## 概要

**CelShadow** は、アニメのセルルックのように、立ち絵の明るい部分と影をくっきり塗り分ける AviUtl2 用のスクリプトです。

立ち絵の外周や色の境界、線画から凹凸を推定します。光源を動かすと、髪や顔、服の形に沿って影の位置が変わります。

基本は **「光源」と「影設定」** の2か所を調整するだけで使えます。影の境界が細かくギザギザになるときは、**「形状」→「平滑化」** の値を少し上げてみてください。影は **1段階と2段階** から選べます。

## インストール方法

1. `CelShadow\_v1.0.0.au2pkg.zip` を解凍せず、AviUtl2 のプレビュー画面にドラッグ＆ドロップします。
2. 表示された内容を確認してインストールします。
3. 立ち絵に **フィルタ効果** を追加し、**「装飾」** から `CelShadow` を選択します。

日本語が標準です。パッケージには簡体字中国語と英語の言語ファイルも含まれており、AviUtl2 の言語設定に合わせて表示が切り替わります。

## 基本操作

### 光源

プレビューの丸いハンドルをドラッグするか、**X / Y** で光源を移動します。**照射半径** を `0`（自動）にすると、素材の短辺に合わせて半径が決まります。光の届く範囲を示す点線の内側でも、光源に背を向けた部分には影が残ります。

**照射形状** は円・四角形・三角形から選べます。**縦横比** をプラスにすると縦長に、マイナスにすると横長になります。**中心X / 中心Y** で光源からの回転中心のずれを指定し、**回転** でその点を軸に照射範囲を回します。

立ち絵が光の中を通り抜ける演出には、光源の **X** に移動を設定し、立ち絵の左側から右側まで動かしてみてください。

### 影設定

**影の範囲** を上げると影が広がります。**影の濃さ** と **影色** で仕上がりを調整し、明暗の境界を柔らかくしたいときは **影のぼかし** を上げます。

濃い影をもう一段加えるには、**2影を有効化** にチェックを入れます。まずは **影の範囲** を `35`、**2影の範囲** を `0` にして、2影色と濃さを調整してみてください。2影は1影の内側に入り、重なった部分には2影の色と濃さが使われます。

**合成方法** は、元の色に影色を掛ける **乗算** と、指定した影色を直接重ねる **通常** から選べます。

### 形状・輪郭検出

目元や髪の線に細かい影がつきすぎるときは、**形状 → 細部の強さ** を下げます。シルエットだけを使いたいときは、**輪郭検出 → 外周のみ** を有効にします。

**平滑化** は、影の形を決める凹凸をならします。輪郭の細かなギザつきを抑えながら、セル画らしい明暗の境界を残したいときに便利です。

### 確認用

**表示モード** を **影のみ** にすると、光の当たる部分は黒、1影はグレー、2影は白で表示されます。**輪郭** では外周を赤、内部の色境界や線画を緑で確認できます。調整後は **通常** に戻してください。

## 注意事項

* 背景が透明な立ち絵をおすすめします。背景まで不透明な画像では、人物のシルエットを透明度から判別できません。
* 画像の長辺が 4096 px を超える場合は、縮小した画像で陰影を計算し、元の解像度で合成します。細い髪の毛などでは影が簡略化されることがあります。

</details>

<details>
<summary><strong>简体中文</strong></summary>

## 概要

**CelShadow** 是一款用于 AviUtl2 的动画风（赛璐璐风）二分阴影脚本，能把立绘的亮部和暗部清晰地分开。阴影可以选 **一层或两层**。

平时只要调整 **「光源」和「阴影设置」**（日文界面的「影設定」）就能用。如果阴影边缘看起来毛毛的，把 **「形状」里的「平滑度」**（日文「平滑化」）稍微调高一点就行。

脚本会根据立绘的外轮廓、色块边界和线稿推算表面起伏。移动光源时，头发、脸和衣服上的明暗分界会跟着变化。

## 安装方法

1. 将 `CelShadow\_v1.0.0.au2pkg.zip` 直接拖到 AviUtl2 的预览窗口，无需解压。
2. 核对窗口中列出的文件，确认安装。
3. 给立绘添加 **滤镜效果（フィルタ効果）**，在 **「样式」（装飾）** 分类下选择 `CelShadow`。

脚本默认使用日语。安装包内含简体中文和英语语言文件，面板会跟随 AviUtl2 的语言设置切换。

## 基本操作

### 光源

拖动预览里的圆形手柄，或调整 **X / Y** 来移动光源。**照射半径** 设为 `0`（自动）时，脚本会根据素材短边确定半径。虚线标出光能照到的最远范围，范围内的背光面仍会保留阴影。

**照射形状** 可选圆形、四边形或三角形。**纵横比** 为正时，光区变窄、呈竖长形；为负时，光区变扁、呈横长形。**中心 X / 中心 Y** 用来设置旋转支点相对光源的偏移，调节 **旋转** 就能让照射范围绕支点转动。

想做出角色走进光里、再没入阴影的演出，可以给光源的 **X** 设置关键帧，让光源从立绘左侧扫到右侧。

### 阴影设置

调高 **阴影范围** 会扩大暗部。用 **阴影浓度** 和 **阴影颜色** 调整深浅与色调。想让明暗交界柔和一些，就调高 **阴影柔和度**。

需要再加一层深影时，勾选 **启用二段阴影**。可以先把 **阴影范围** 设为 `35`，**二段阴影范围** 设为 `0`，再调二段阴影的颜色和浓度。二段阴影落在第一层阴影内部，重叠处只采用第二层的颜色和浓度。

**混合模式** 可选 **正片叠底** 或 **正常**。前者把阴影颜色与原图颜色相乘，后者按设定的浓度直接叠加阴影颜色。

### 形状与轮廓检测

如果眼线、嘴部或发丝附近出现太多碎影，先调低 **形状 → 细节强度**。想只用立绘剪影计算明暗，可以勾选 **轮廓检测 → 仅外轮廓**。

**平滑度** 会抚平用来计算阴影的表面起伏。想去掉边缘的小毛刺，同时保留清晰的赛璐璐分界，可以先调这个参数。

### 预览

把 **显示模式** 切到 **仅阴影**，黑色表示受光区，灰色表示第一层阴影，白色表示二段阴影。切到 **轮廓** 时，红色表示外轮廓，绿色表示内部色块边界和线稿。调好后记得切回 **正常**。

## 注意事项

* 建议使用透明背景的立绘。背景完全不透明时，脚本无法通过透明度识别人物剪影。
* 素材长边超过 4096 像素时，脚本会用缩小的中间图计算阴影，再按原分辨率合成。细发丝等部位的阴影可能会略有简化。

</details>

<details>
<summary><strong>English</strong></summary>

## Overview

**CelShadow** is an AviUtl2 script for anime-style cel shading. It separates light and shadow into distinct areas and lets you choose **one or two shadow bands**.

For most illustrations, you only need to adjust **Light Source** and **Shadow Settings**. If the shadow edges look ragged, increase **Shape → Smoothing** a little.

CelShadow estimates the surface of your illustration from its silhouette, color boundaries, and line art. As you move the light, the shadows shift across the hair, face, and clothing.

## Installation

1. Drag `CelShadow\_v1.0.0.au2pkg.zip` directly onto the AviUtl2 preview window. Leave the ZIP file intact.
2. Review the listed files and confirm the installation.
3. Add an **Filter Effect（フィルタ効果）** to the illustration and select `CelShadow` under **Decoration** (装飾).

The script defaults to Japanese. The package includes English and Simplified Chinese language files. The controls follow your AviUtl2 language setting.

## Basic Usage

### Light Source

Drag the circular handle in the preview or adjust **X / Y** to move the light. Set **Light Radius** to `0` (Auto) to size the light according to the shorter side of the image. The dashed guide shows the light’s maximum reach. Surfaces facing away from the light can still fall into shadow inside the guide.

Choose **Circle**, **Rectangle**, or **Triangle** under **Light Shape**. Positive **Aspect Ratio** values narrow the shape horizontally, while negative values flatten it vertically. **Center X / Center Y** offset the rotation pivot from the light source. **Rotation** turns the light shape around that pivot.

To show a character entering and leaving a pool of light, animate the light’s **X** position from one side of the illustration to the other.

### Shadow Settings

Raise **Shadow Range** to cover more of the illustration in shadow. Adjust **Shadow Opacity** and **Shadow Color** to set the strength and tint. Increase **Shadow Softness** for a gentler transition between light and shadow.

For a deeper band, turn on **Enable Second Shadow**. Start with **Shadow Range** at `35` and **Second Shadow Range** at `0`, then adjust the second color and opacity. The second shadow sits inside the first and replaces its color and opacity where they overlap.

Under **Blend Mode**, **Multiply** multiplies the artwork’s colors by the shadow color. **Normal** blends the shadow color directly over the artwork at the selected opacity.

### Shape and Edge Detection

If small shadows crowd the eyes, mouth, or individual strands of hair, lower **Shape → Detail Strength**. To shade the character using only the silhouette, enable **Edge Detection → Outer Contour Only**.

**Smoothing** evens out the surface used to calculate the shadows. Try it first when you want to remove small bumps along a shadow edge while keeping a crisp cel-shaded boundary.

### Preview

Set **Display Mode** to **Shadows Only** to see lit areas in black, the first shadow in gray, and the second in white. **Edges** shows the silhouette in red and internal color boundaries and line art in green. Switch back to **Normal** when you finish adjusting the effect.

## Notes

* Use an illustration with a transparent background for best results. A fully opaque background prevents CelShadow from identifying the character’s silhouette from the alpha channel.
* For images larger than 4096 pixels on either axis, CelShadow calculates shadows at a reduced resolution and composites them at the original size. Shadows on fine details such as hair strands may look simpler.

</details>

