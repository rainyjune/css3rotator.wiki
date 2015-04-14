* 判断用户的滑动方向，是向左还是向右？基于 zepto.touch.js ，同时需要实现 swipeHorizontalCancel 自定义事件，当水平方向滑动距离非常小时触发。需要增加自定义的 touchmoveMy 事件，支持返回需要页面 translateX 的距离。
* 如何让slider 随着手指滑动而移动？ 滑动开始时禁用 transiton-duration ,手指移动时动态更改 translatex 值。
* 如何让图片铺满 slider page？使用 background-image 方案。
* 记录当前 page 的 index。目前分为两个值， 变量 pageIndex 标识原始索引，变量 slidePageIndex 用以标识当前显示的是第几个页面，这个数值和 pageIndex 不同。

slider page 基于 flexbox 排版布局，每个 page 中的图片以background-image 形式渲染。

* 如何处理横竖屏切换？
目前的办法是监听 orientationchange 事件，触发后先禁用 transition 。然后500毫秒后设置当前 page 铺满屏幕，再重新启用 transition 。

* 如何处理 slideWidth？ 这是一个配置参数，用户可以传递此值作为每次滑动的步长，默认值是容器的宽度。

* 如何处理自动滑动？增加配置参数，若开启则自动开始播放。

* 页面滑动采用哪种方式？transition 还是 animation ？ 目前采用的是 transition+transform 方案。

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

若基于 flexbox 实现 slider 排版，需要注意 flexbox 在各个浏览器的支持情况：
* iOS 3.2+
* Android 2.1+
* IE 10+
* Firefox 2+
* Chrome 4+
* Safari 3.1+
* Opera 12.1+ 

结论：目前在移动端浏览器中均已支持 flexbox 渲染。

## Why flexbox ?
基于 px 和 float 的方式也可以实现排版效果，但无法实现自适应布局。例如当在移动设备浏览器上横竖屏切换时无法实现自适应宽度