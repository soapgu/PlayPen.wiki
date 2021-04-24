### AndroidX
* fragment 

`implementation "androidx.fragment:fragment:1.3.3"`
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
* androidx.paging

分页库，动态加载数据（微博，今日头条既视感）
```
    def paging_version = "3.0.0-rc01"
    implementation "androidx.paging:paging-runtime:$paging_version"
    // optional - RxJava3 support
    implementation "androidx.paging:paging-rxjava3:$paging_version"
```

### ReactiveX
* rxjava3
```
implementation 'io.reactivex.rxjava3:rxandroid:3.0.0'
implementation 'io.reactivex.rxjava3:rxjava:3.0.2'
```
[参考](https://github.com/ReactiveX/RxJava)

### 日志库
* Logger
```
implementation 'com.orhanobut:logger:2.2.0'
```
### HTTP
* OkHttp
```
implementation "com.squareup.okhttp3:okhttp:4.9.0"
```
### Json
* Gson
```
implementation 'com.google.code.gson:gson:2.8.6'
```
### 图片
* Glide
```
implementation 'com.github.bumptech.glide:glide:4.12.0'
```

### 依赖注入

### 第三方杂项
* ndroid-serialport

`implementation 'com.licheedev:android-serialport:2.1.2'`