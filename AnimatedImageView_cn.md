# DarkEggKit/AnimatedImageView

> **网络动画图片显示**  
> 支持GIF和APNG

## 安装和导入

### 安装

 ```Shell
 pod 'DarkEggKit/AnimatedImageView'
 ```

### 导入

```Swift
import DarkEggKit
```

---

## 使用方法

### 在Storyboard里放置AnimatedImageView

```Swift
@IBOutlet weak var aniImgView: AnimatedImageView!
```

### 从动画图片Url创建AnimatedImage

```Swift
let aniImg = AnimationImage(url: {url of the image})
```

### 将AnimatedImage赋予AnimatedImageView，并设置重复模式和delegate

```Swift
aniImgView.aImage = aniImg
aniImgView.repeatMode = .infinite
aniImgView.delegate = self
```

### 补充说明

#### AnimatedImageViewDelegate

```Swift
// 在动画每一次循环结束时调用
// 非必须
func animatedImageView(_ imageView: AnimatedImageView, didPlayAnimationLoops count: UInt)
// 在所有重复次数播放完成的最后调用一次（如果是无限循环 .infinite，则不会被调用
// 非必须
func animatedImageView(_ imageView: AnimatedImageView, didFinishAnimating: Void)
```

#### RepeatMode

> 枚举

```Swift
// 播放一次动画后，停止在最后一帧（一般用在App启动时的Logo等
case once
// 有限次循环，例如 .finite(3) 就是循环三次，然后停止在最后一帧
// PS: 在 == 判断时，.finite(1)被认为与.once相同
case finite(_ count: UInt)
// 无限循环
case infinite
```
