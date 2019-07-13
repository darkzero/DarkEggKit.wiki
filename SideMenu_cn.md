# DarkEggKit/SideMenu

## 安装和导入

### 安装

 ```Shell
 pod 'DarkEggKit/SideMenu'
 ```

### 导入

```Swift
import DarkEggKit
```

## 使用方法

### 创建你自己的侧边菜单ViewController

```Swift
// SideMenuViewController
let sideMenuId = "SideMenuViewController"
self.sideMenu = (storyboard?.instantiateViewController(withIdentifier: sideMenuId) as! SideMenuViewController);
```

### 显示

```Swift
var config = DZSideMenuConfiguration()
// side menu position, .left and .right, default is left
config.position = .left
// animationType, .default and .cover
config.animationType = .default
self.dz_showSideMenu(self.sideMenu, configuration: config)
```
