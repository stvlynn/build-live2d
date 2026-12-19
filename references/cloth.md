# 布料实验

先把肩肘腕轨迹、镜头、帧率、光向和画幅锁定。分别导出轮廓、平涂、褶皱、阴影和完整合成。若平涂仍像橡皮筋先修几何。若加入阴影才出现跳动，检查贴片切换、透明度叠加和光向。以下为研究启发的二维近似，不能宣称已经复现论文算法。

[Example-Based Wrinkle Synthesis for Clothing Animation，图 6g、6h](https://graphics.berkeley.edu/papers/Wang-EBW-2010-07/Wang-EBW-2010-07.pdf#page=5) 比较了衬衫肘关节内外两侧。弯曲角度对内侧的影响更明显，因为褶皱多聚集在肘窝（Wang et al. 2010）。示例模型把肘窝短褶单独分层，随弯曲角度与前臂投影方向变化，外侧保留连续轮廓。

[Animation Wrinkling](https://imagecomputing.net/old_storage/old_website2/publications/2010_siggraph_asia_wrinkles/index.html) 根据粗网格的局部伸缩决定褶皱的位置（Rohmer et al. 2010）。示例模型用肘角近似局部挤压，未求解布面应变。这个简化在手臂朝向镜头时仍会损失部分体积信息。

[Manipulating Patterns of Dynamic Deformation Elicits the Impression of Cloth with Varying Stiffness](https://doi.org/10.1167/19.5.18) 把三维布面简化成运动的点，仅改变各处位移的一致程度，就能改变观察者对布料软硬的判断（Bi et al. 2019）。示例模型去掉了袖身的周期起伏和停手后的弹簧回摆，布边只按重力方向略微偏移。论文并未测试该角色。

[A Simple, Accurate Texture Model for Woven Cotton Cloth](https://www.graphics.cornell.edu/pubs/2006/IM06.pdf) 区分近景中可辨识的纱线纹理和远景中整片织物的反射（Irawan and Marschner 2006）。在当前镜头尺寸下，我选择用白色棉府绸作视觉参考，保留大块浅色阴影，省去细密织纹。

[2D Shading for Cel Animation](https://doi.org/10.1145/3229147.3229148) 研究如何由二维笔画与光照方向生成阴影（Hudon et al. 2018）。示例模型单独绘制两侧的阴影层，随前臂朝向改变权重。这里使用的是简化的绘制方法，没有测量真实布料的反射。

用从肩指向肘、从肘指向腕的单位向量点积求夹角（限制到 −1 至 1 后取反余弦）。伸直为零。以角色自己的半弯、深弯姿势标定压褶权重。沿肘窝内侧加短斜褶，外肘维持平顺张力，袖口固定一条长牵引折。接近伸直时让短褶先消退，避免内侧方向不稳定时瞬间换边。将袖身、局部压褶和朝向阴影分开，避免等距波纹和停手后自动反弹。宽松袖、硬甲和针织物分别参考对应材质。

复盘例：一版衬衫把几组袖褶按前臂投影长度整片切换，静帧细致，连续播放像伸缩管。换成连续底图与局部压褶后，在肘腕对齐、排除手与袖口、逐动作逐臂取样条件下，1,326 对相邻帧的袖身亮度平均绝对差由 1.249 降到 0.596（0 至 255）。降低对比度也能减小此值，不能据此声称自然度提高 52%。检查褶皱是否随布料移动、是否仍能辨识衣料厚度，留意过度平滑造成的塑料感。
