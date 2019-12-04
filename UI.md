# 设置AppIcon遇到的问题
1. appIcon背景是黑色：
   右击图片，查看图片简介，如果alpha（透明通道）为是，那么图标显示的时候背景是黑色了，需要设为不透明，于是～
2. 怎么设置为alpha channel为NO
   打开图片（mac自带预览），file->export, 选png（AppIcon似乎不能用PDF）,将下面的alpha取消勾选.
3. 只有一张图片，怎么改变大小？
   直接打开图片->tools->adjust size