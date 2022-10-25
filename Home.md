Welcome to the androidJetpackCamerax wiki!

参考：

https://developer.android.com/training/camerax?hl=zh-cn

https://developer.android.com/codelabs/camerax-getting-started?hl=zh-cn#1




一、依赖

dependencies {

  def camerax_version = "1.1.0-beta01"

  implementation "androidx.camera:camera-core:${camerax_version}"

  implementation "androidx.camera:camera-camera2:${camerax_version}"

  implementation "androidx.camera:camera-lifecycle:${camerax_version}"

  implementation "androidx.camera:camera-video:${camerax_version}"

  implementation "androidx.camera:camera-view:${camerax_version}"

  implementation "androidx.camera:camera-extensions:${camerax_version}"
}
