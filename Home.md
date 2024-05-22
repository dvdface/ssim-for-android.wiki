#### how to build for android by android-ndk

1. create a Android.mk in project root dir, have following content
```
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)
LOCAL_MODULE := ssim
LOCAL_C_INCLUDES := $(LOCAL_PATH)/include/
LOCAL_SRC_FILES := $(wildcard $(LOCAL_PATH)/src/*.cpp) (wildcard $(LOCAL_PATH)/src/*.h)
include $(BUILD_EXECUTABLE)
```

2. run ndk-build command in the project root directory to build project

```
ndk-build APP_BUILD_SCRIPT=Android.mk NDK_PROJECT_PATH=.
```

3. artifacts are under following directory

```
<project root>/libs/
```