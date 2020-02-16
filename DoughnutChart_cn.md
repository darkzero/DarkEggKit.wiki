# DarkEggKit/DoughnutChart

> 环形图（甜甜圈图）

## 安装和导入

### 安装

```ruby
pod 'DarkEggKit/DoughnutChart'
```

### 导入

```Swift
import DarkEggKit
```

---

## 使用方法

### 在Storyboard里放置UIView，然后把Class改成```DoughnutChart```

* 有~~两~~一个属性

> ~~inner: 内圈直径（设为0则变成饼图~~  
> ~~outer: 外圈直径~~  
> lineWidth: 线宽  
> 0.5.4之后饼图的尺寸由AutoLayout决定

```Swift
@IBOutlet var dountChart: DoughnutChart!
```

### 设置数据

```Swift
var data: DoughnutChartData = DoughnutChartData()
data.maxValue = 100.0
data.arcs.append(DoughnutChartArc(value: 45, color: .systemPink))
data.arcs.append(DoughnutChartArc(value: 35, color: .systemOrange))
data.arcs.append(DoughnutChartArc(value: 10, color: .systemGray))
self.dountChart.data = data
```

### 显示

```Swift
// 动画设着为false则立刻出现
self.dountChart.showChart(animated: true, duration: 1.0)
```

### 一些说明

> 若DoughnutChartData.arcs的value合计大于设定的maxValue，  
> 则```maxValue```会被设置为这个合计值，此时这个环形图（或饼图）一定会被填满  
> 若DoughnutChartData.arcs的value合计小于等于设定的maxValue，  
> 则```maxValue```会保持为初始设定的值，此时这个环形图（或饼图）会有一个缺口
