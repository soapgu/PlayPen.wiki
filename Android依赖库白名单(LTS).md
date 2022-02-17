## AndroidX
* fragment 

`implementation "androidx.fragment:fragment:1.3.3"`

[参考](https://developer.android.google.cn/guide/fragments)

* lifecycle

绑定，数据变化通知
```
    def lifecycle_version = "2.3.1"

    // ViewModel
    implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
    // LiveData
    implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"
    // Lifecycles only (without ViewModel or LiveData)
    implementation "androidx.lifecycle:lifecycle-runtime:$lifecycle_version"
```
[参考](https://developer.android.google.cn/topic/libraries/architecture/livedata)
* androidx.paging

分页库，动态加载数据（微博，今日头条既视感）
```
    def paging_version = "3.0.0-rc01"
    implementation "androidx.paging:paging-runtime:$paging_version"
    // optional - RxJava3 support
    implementation "androidx.paging:paging-rxjava3:$paging_version"
```
[参考](https://developer.android.google.cn/topic/libraries/architecture/paging/v3-overview)
## ReactiveX
* rxjava3
```
implementation 'io.reactivex.rxjava3:rxandroid:3.0.0'
implementation 'io.reactivex.rxjava3:rxjava:3.0.2'
```
[Github](https://github.com/ReactiveX/RxJava)
[站点](http://reactivex.io/)

## 日志库
* Logger
```
implementation 'com.orhanobut:logger:2.2.0'
```
[Github](https://github.com/orhanobut/logger)
## HTTP
* OkHttp
```
implementation "com.squareup.okhttp3:okhttp:4.9.0"
```
[Github](https://github.com/square/okhttp)
[站点](https://square.github.io/okhttp/)
* Retrofit
```
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
implementation "com.squareup.retrofit2:adapter-rxjava3:2.9.0"
```
[Github](https://github.com/square/retrofit)
[站点](https://square.github.io/retrofit/)
[Documentation for MockRetrofit](https://github.com/square/retrofit/issues/1413)
## Json
* Gson
```
implementation 'com.google.code.gson:gson:2.8.6'
```
[Github](https://github.com/google/gson)
## 图片操作
* Glide
```
implementation 'com.github.bumptech.glide:glide:4.12.0'
```
[Github](https://github.com/bumptech/glide)
[站点](https://bumptech.github.io/glide/)

## 依赖注入
* Hilt

在project的build.gradle
```groovy
dependencies {
        //...
        classpath 'com.google.dagger:hilt-android-gradle-plugin:2.37'
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
```
在app的build.gradle

```groovy
dependencies {
    //...
    implementation "com.google.dagger:hilt-android:2.37"
    annotationProcessor "com.google.dagger:hilt-android-compiler:2.37"
}
```
[Github](https://github.com/google/dagger)
## 第三方杂项
### 串口
* android-serialport

已转为本地引用
`implementation 'com.licheedev:android-serialport:2.1.2'`

[Github](https://github.com/licheedev/Android-SerialPort-API)

### 二维码
* zxing
```
implementation "com.google.zxing:core:3.4.1"
```
[Github](https://github.com/zxing/zxing)


***

### 工具类
```
implementation 'com.blankj:utilcodex:1.30.6'
```
[Github](https://github.com/Blankj/AndroidUtilCode)

