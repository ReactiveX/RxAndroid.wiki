# Tips: RxAndroid And RxJAVA

## Error:
compile 'io.reactivex:rxandroid:1.2.1'
compile "io.reactivex.rxjava2:rxjava:2.0.0"

If Use “RxAndroid1.2.1” ，Auto produce -> rxjava-1.1.6.jar.
So explanatory note - > rxjava:2.0.0 


-----------------------
## Look:

//compile 'io.reactivex.rxjava2:rxandroid:2.0.1'
//compile 'io.reactivex.rxjava2:rxjava:2.0.1'
// Because RxAndroid releases are few and far between, it is recommended you also
// explicitly depend on RxJava's latest version for bug fixes and new features.


 rx.* 路径会改变。

