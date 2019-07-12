# DarkEggKit/PopupMessage

> **简易的弹出消息**  
> 使用KVO，只要调用show方法将消息压入序列中，即会自动按顺序显示  
> *UIViewController+PopupMessage.swift* 中  
> 用 ```DarkEggPopupMessageProtocol``` 接口定义了三个默认的显示方法  
> 只要UIViewController继承这个方法，即可直接调用下面三个方法

  ```Swift
  func showPopupInfo(_ message: String, callback: (()->Void)?)
  func showPopupWarning(_ message: String, callback: (()->Void)?)
  func showPopupError(_ message: String, callback: (()->Void)?)
  ```

  > 来显示需要的消息

## 安装和导入

### 安装

 ```Shell
 pod 'DarkEggKit/PopupMessage'
 ```

### 导入

```Swift
import DarkEggKit
```

## 使用方法

### **显示消息**

```Swift
// theme, type, display 参数都可以忽略
// 默认为
//  theme   = DZPopupMessage.Theme.light
//  type    = DZPopupMessage.MessageType.info
//  display = DZPopupMessage.DisplayType.bubbleTop
DZPopupMessage.show({msg text}, theme: {theme}?, type: {type}?, display: {display}?, callback: {
    // do some thing here.
})
```

### **枚举参数说明**

#### Theme

  ```Swift
  DZPopupMessage.Theme.light  // Light模式
  DZPopupMessage.Theme.dark   // 还未完成
  ```

#### Type

  ```Swift
  DZPopupMessage.MessageType.info     // 消息
  DZPopupMessage.MessageType.warning  // 警告
  DZPopupMessage.MessageType.error    // 错误
  ```

#### Display

  ```Swift
  DZPopupMessage.DisplayType.rise         // 从屏幕底部升起，在中间停顿，向屏幕上端移动并消失
  DZPopupMessage.DisplayType.drop         // 从屏幕顶部落下，在中间停顿，向下移动并消失
  DZPopupMessage.DisplayType.bubbleTop    // 从屏幕顶部弹出，停顿后消失
  DZPopupMessage.DisplayType.bubbleBottom // 从屏幕底部弹出，停顿后消失
  ```

### **一些示例**

```Swift
DZPopupMessage.show("测试消息")
DZPopupMessage.show("警告：XXXX", theme: .light, type: .warning);
DZPopupMessage.show("错误：XXXX", theme: .light, type: .error, display: .bubbleTop)
```

## 接口 DarkEggPopupMessageProtocol

### 使用方法

#### 1. 在UIViewController中继承接口 DarkEggPopupMessageProtocol

  ```Swift
  class MyViewController: UIViewController, DarkEggPopupMessageProtocol {

  }
  ```

#### 2. 调用三个默认的方法来显示 Info，Warning 和 Error

  ```Swift
  // Info
  self.showPopupInfo("Info Message") {
      //
  }
  // Warning
  self.showPopupWarning("Warning Message") {

  }
  // Error
  self.showPopupError("Error Message") {
      //
  }
  ```
