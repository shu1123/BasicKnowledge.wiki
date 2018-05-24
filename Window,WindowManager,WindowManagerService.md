WindowManagerService 就是位于 Framework 层的窗口管理服务，它的职责就是管理系统中的所有窗口

窗口的本质是什么呢？其实就是一块显示区域，在 Android 中就是绘制的画布：Surface，当一块 Surface 显示在屏幕上时，就是用户所看到的窗口了

WindowManagerService 添加一个窗口的过程，其实就是 WindowManagerService 为其分配一块 Surface 的过程，一块块的 Surface 在 WindowManagerService 的管理下有序的排列在屏幕上，Android 才得以呈现出多姿多彩的界面

### 1、Window 分类
Window 是分层的，每个 Window 都有对应的 z-ordered，层级大的会覆盖在层级小的 Window 上面

Window 有三种类型，分别是

应用 Window：对应一个 Acitivity；层级范围是 1~99

子 Window ：子 Window 不能单独存在，需要依附在特定的父 Window 中，比如常见的一些 Dialog 就是一个子 Window；1000~1999

系统 Window：系统 Window是需要声明权限才能创建的 Window，比如 Toast 和系统状态栏都是系统 Window；2000~2999

这些层级范围对应着 WindowManager.LayoutParams 的 type 参数