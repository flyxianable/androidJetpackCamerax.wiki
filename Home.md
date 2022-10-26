Welcome to the androidJetpackCamerax wiki!

# 参考：

## 【总揽】
https://developer.android.com/training/camerax?hl=zh-cn

**### 以下两个地址都是官方的，有两套指南，建议用第二个java和kotlin可以切换着看。**

## 【Codelab： 只有kotlin代码】

https://developer.android.com/codelabs/camerax-getting-started?hl=zh-cn#1

## 【文档指南： java和koltin两种代码】

https://developer.android.com/training/camerax/preview?hl=zh-cn


## 一、依赖

dependencies {

  def camerax_version = "1.1.0-beta01"

  implementation "androidx.camera:camera-core:${camerax_version}"

  implementation "androidx.camera:camera-camera2:${camerax_version}"

  implementation "androidx.camera:camera-lifecycle:${camerax_version}"

  implementation "androidx.camera:camera-video:${camerax_version}"

  implementation "androidx.camera:camera-view:${camerax_version}"

  implementation "androidx.camera:camera-extensions:${camerax_version}"
}
