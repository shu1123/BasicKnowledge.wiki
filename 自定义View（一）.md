PhoneView包含一个WIndowManager的常量mWindowManager,WindowManager创建一个ViewRootImpl对象和WIndowManagerService进行沟通

WIndowManagerService获取触摸事件、键盘事件或轨迹事件，并通过ViewRootImpl将事件分发给各个Activity

ViewRootImpl负责整个GUI的绘制

## 二、Graphics2D
### 1、Point类：framework/base/graphics/java/android/graphics/Point.java

### 2、创建Bitmap
     Bitmap = Bitmap.createBitmap(width,height,Config);   
     一旦创建就不可修改，但是但是复制
     copy(Config,boolean isMutable)isMutable为true表示复制的新位图可以修改
### 3、BitmapDrawable比Bitmap占用的资源少，性能更高
     Bitmap---->BitmapDrawable:BitmapDrawable drawable = new BitmapDrawable(Resource,BItmap)
     BitmapDrawable---->Bitmap:BitmapDrawable.getBitmap();
### 4、Bitmap和BitmapDrawable的宽和高
    Bitmap：getWidth()和getHeight();
    BitmapDrawable:getIntrinsicHeight()和getIntrinsicWidht();




