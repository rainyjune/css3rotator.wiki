* 判断用户的滑动方向，是向左还是向右？
* 如何让slider 随着手指滑动而移动？
* 如何让图片铺满 slider page？使用 background-image 方案。
* 记录当前 page 的 index。

slider page 基于 flexbox 排版布局，每个 page 中的图片以background-image 形式渲染。

如何处理横竖屏切换？

如何处理 slideWidth？

如何处理自动滑动？

页面滑动采用哪种方式？transform 还是 animation ？ 目前采用的是 transition 方案。

CSS3 Animation Support:
* IE 10+
* Firefox 5+
* Chrome 4+
* Safari 4+
* Opera 12.1+
* iOS 3.2+
* Android 2.1+

结论：主流平台均已支持。

CSS3 transform Support:
* IE 9+
* Firefox 3.5+
* Chrome 4+
* Safari 3.1+
* Opera 11.5+
* iOS 3.2+
* Android 2.1+
结论： 主流平台均已支持。

CSS3 3D Transforms Support:
* IE 10+
* Firefox 1+
* Chrome 12+
* Safari 4+
* Opera 15+
* iOS 3.2+
* Android 3+

结论：主流平台均已支持。注意在 Android 平台上3-不支持。