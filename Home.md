问题1：

描述：在是用 Arouter 时，项目运行异常
![image](https://user-images.githubusercontent.com/23026075/180589122-35b4ac9d-7ab2-4718-ad2a-05974a4cfbe8.png)
![image](https://user-images.githubusercontent.com/23026075/180589128-c97b6358-cb97-4572-ba7d-308a475b61b0.png)

解决方案：
在项目根目录下，gradle.properties 文件中添加 `android.enableJetifier=true` ，
android.enableJetifier：当此标志设置为true时，Android 插件会自动迁移现有的第三方库以通过重写其二进制文件来使用 AndroidX 依赖项。false如果未指定，则默认为该标志。

问题2：

描述：在使用 moshi 1.13.0 时，无法序列化 Kotlin
![image](https://user-images.githubusercontent.com/23026075/180601956-cb4e560a-f381-4adc-becf-30a9fe85267a.png)


https://stackoverflow.com/questions/58677339/moshi-1-9-x-cannot-serialize-kotlin-type

https://www.zacsweers.dev/a-closer-look-at-moshi-1-9/