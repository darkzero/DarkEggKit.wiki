# DarkEggKit/Common

> **一些常用的小扩展**  
从颜色的Hex字符串直接生成UIColor  
生成渐变色图片  
等（会不断添加）

> **常用的小工具**  
在控制台输出Debug信息的 Logger  

## 安装和导入

### 安装

 ```Shell
 pod 'DarkEggKit/Common'
 ```

### 导入

```Swift
import DarkEggKit
```

## 使用方法

### UIColor的扩展

#### 从RGB三种颜色的数值 *（0 ~ 255）* 创建UIColor

```RGB(_ r:Int, _ g:Int, _ b:Int)```

  ```Swift
  RGB(0, 0, 0)
  RGB(255, 255, 255)
  ```

#### 从RGB三种颜色的数值 *（ 0 ~ 255 ）* 和透明度 *（ 0 ~ 1.0 ）* 创建UIColor

```RGBA(_ r:Int, _ g:Int, _ b:Int, _ a:CGFloat)```

  ```Swift
  RGB(0, 0, 0, 1.0)
  RGB(255, 255, 255, 0.6)
  ```

#### 从颜色的Hex字符串 *（ "000000" ~ "ffffff" ）* 创建UIColor

```RGB_HEX(_ hex:String, _ a:CGFloat)```

  ```Swift
  RGB_HEX("000000", 1.0)
  RGB_HEX("ff0000", 0.5)
  ```

### UIImage的扩展

#### 创建单色图片

```Swift
UIImage.imageWithColor( _ color:UIColor, size: CGSize)
UIImage.imageWithColor( _ color:UIColor)
```

#### 创建渐变色图片

```Swift
UIImage.imageWithGradient(colors: CGColor..., size: CGSize, direction: GradientDirection)
UIImage.imageWithGradient(colors: CGColor..., size: CGSize)
UIImage.imageWithGradient(colors: CGColor..., direction: GradientDirection)
UIImage.imageWithGradient(colors: CGColor...)
```

### 小工具Logger

> 输出控制台Log的小工具  
会标出文件名，函数名以及行号，方便查找位置

#### Debug

只会在编译开关 DEBUG 打开的时候输出

```Swift
Logger.debug("{message}")
```

#### Error

```Swift
Logger.error("{message}")
```