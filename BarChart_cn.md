# DarkEggKit/BarChart

> 条形图（条状图）

## 安装和导入

### 安装

```ruby
pod 'DarkEggKit/BarChart'
```

### 导入

```Swift
import DarkEggKit
```

---

## 使用方法

### 在Storyboard里放置UIView，然后把Class改成```BarChart```

* 有三个属性可在storyboard编辑器里设定

> direction: 方向(0: 水平, 1: 竖直)  
> padding: 各个数据条之间的间距  
> barWidth: 数据条宽度

* 动画Type

> animationType  
>> .sequence: 数据条显示动画按顺序开始(上 → 下 / 左 → 右)  
>> .meantime: 数据条显示动画同时开始  

```Swift
@IBOutlet var barChart: BarChart!
```

### 设置数据

```Swift
var data: BarChartData = BarChartData()
data.maxValue = 100.0
data.items.append(BarChartItem(value: 45.0, color: .systemPink))
data.items.append(BarChartItem(value: 35.0, color: .systemOrange))
data.items.append(BarChartItem(value: 10.0, color: .lightGray))
self.dountChart.data = data
```

### 显示

```Swift
// 动画Type
// .sequence: 数据条显示动画按顺序开始(上 → 下 / 左 → 右)
// .meantime: 数据条显示动画同时开始
self.barChart.animationType = .sequence
// 动画设着为false则立刻出现
self.barChart.showChart(animated: true, duration: 1.0)
```

### 一些说明

> 若BarChartData.items中的某个value大于设定的maxValue，
> 则```maxValue```会被设置为这个值，此时这个条状图的最长数据条必然占满整个view的宽度 or 高度

> 若BarChartData.items的某个value小于等于设定的maxValue，
> 则```maxValue```会保持为初始设定的值，此时这个条状图的最长条不一定会填满整个view的宽度
