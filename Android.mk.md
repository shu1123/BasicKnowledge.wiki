
在一个 Android.mk 中可以生成多个APK应用程序，JAVA库，C\C++可执行程序,C\C++动态库和C\C++静态库

## (1)编译APK应用程序模板

### a.编译一个简单的apk

LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_SRC_FILES := $(call all-subdir-java-files)

LOCAL_PACKAGE_NAME := LocalPackage

include $(BUILD_PACKAGE)

### b.编译一个依赖静态.jar文件的apk

 LOCAL_PATH := $(call my-dir)

 include $(CLEAR_VARS)

LOCAL_STATIC_JAVA_LIBRARIES := static-library

LOCAL_SRC_FILES := $(call all-subdir-java-files)

LOCAL_PACKAGE_NAME := LocalPackage

include $(BUILD_PACKAGE)

注：LOCAL_STATIC_JAVA_LIBRARIES 后面应是你的APK程序所需要的JAVA库的JAR文件名

### c.编译一个需要platform key签名的apk

  LOCAL_PATH := $(call my-dir)

  include $(CLEAR_VARS)

  LOCAL_SRC_FILES := $(call all-subdir-java-files)

  LOCAL_PACKAGE_NAME := LocalPackage

  LOCAL_CERTIFICATE := platform

  include $(BUILD_PACKAGE)

  注：LOCAL_CERTIFICATE 后面应该是签名文件的文件名

d.编译一个普通的第三方apk

  LOCAL_PATH := $(call my-dir)

  include $(CLEAR_VARS)

  LOCAL_MODULE := LocalModuleName

  LOCAL_SRC_FILES := $(LOCAL_MODULE).apk

  LOCAL_MODULE_CLASS := APPS

  LOCAL_MODULE_SUFFIX := $(COMMON_ANDROID_PACKAGE_SUFFIX)

  LOCAL_CERTIFICATE := platform

  include $(BUILD_PREBUILT) 