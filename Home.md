``RxAndroid adds the minimum classes to RxJava that make writing reactive components in Android applications easy and hassle-free.

# Extensions
Q
Since it cannot provide every type of binding to Android in one place, a variety of third-party add-ons are available to fill in the gaps:

 * [RxLifecycle](https://github.com/trello/RxLifecycle) - Lifecycle handling APIs for Android apps using RxJava
 * [AutoDispose](https://github.com/uber/AutoDispose) - Automatic binding+disposal of RxJava 2 streams (from Uber)
 * [RxBinding](https://github.com/JakeWharton/RxBinding) - RxJava binding APIs for Android's UI widgets.
 * [SqlBrite](https://github.com/square/sqlbrite) - A lightweight wrapper around SQLiteOpenHelper and ContentResolver which introduces reactive stream semantics to queries.
 * [Android-ReactiveLocation](https://github.com/mcharmas/Android-ReactiveLocation) - Library that wraps location play services API boilerplate with a reactive friendly API. (RxJava 1)
 * [RxLocation](https://github.com/patloew/RxLocation) - Reactive Location APIs Library for Android. (RxJava 2)
 * [rx-preferences](https://github.com/f2prateek/rx-preferences) - Reactive SharedPreferences for Android
 * [RxFit](https://github.com/patloew/RxFit) - Reactive Fitness API Library for Android
 * [RxWear](https://github.com/patloew/RxWear) - Reactive Wearable API Library for Android
 * [RxPermissions](https://github.com/tbruyelle/RxPermissions) - Android runtime permissions powered by RxJava
 * [RxPermission](https://github.com/vanniktech/RxPermission) - Reactive permissions for Android
 * [RxNotification](https://github.com/pucamafra/RxNotification) - Easy way to register, remove and manage notifications using RxJava
 * [RxClipboard](https://github.com/zsavely/RxClipboard) - RxJava binding APIs for Android clipboard.
 * [RxBroadcast](https://github.com/cantrowitz/RxBroadcast) - RxJava bindings for `Broadcast` and `LocalBroadcast`.
 * [RxBroadcastReceiver](https://github.com/karczews/RxBroadcastReceiver) - Simple RxJava2 binding for Android BroadcastReceiver
 * [RxAndroidBle](https://github.com/Polidea/RxAndroidBle) - Reactive library for handling Bluetooth LE devices.
 * [RxImagePicker](https://github.com/MLSDev/RxImagePicker) - Reactive library for selecting images from gallery or camera.
 * [ReactiveNetwork](https://github.com/pwittchen/ReactiveNetwork) - Reactive library listening network connection state and Internet connectivity (compatible with RxJava1.x and RxJava2.x)
 * [ReactiveBeacons](https://github.com/pwittchen/ReactiveBeacons) - Reactive library scanning BLE (Bluetooth Low Energy) beacons nearby (compatible with RxJava1.x and RxJava2.x)
 * [ReactiveAirplaneMode](https://github.com/pwittchen/ReactiveAirplaneMode) - Reactive library listening airplane mode (compatible with RxJava2.x)
 * [ReactiveSensors](https://github.com/pwittchen/ReactiveSensors) - Reactive library monitoring device hardware sensors with RxJava (compatible with RxJava1.x and RxJava2.x)
 * [RxDataBinding](https://github.com/oldergod/RxDataBinding) - RxJava2 binding APIs for Android's Data Binding Library.
 * [RxLocationManager](https://github.com/Zellius/RxLocationManager) - RxJava/RxJava2 wrap around standard Android LocationManager without Google Play Services.
 * [RxDownloader](https://github.com/oussaki/RxDownloader) - Reactive library for downloading files (compatible with RxJava2.x).


*Note: this list is not for libraries which simply use RxJava to expose observables but for specifically those which aim to make interacting with Android APIs reactive.*

# Upgrading

The move from 0.25.0 to 1.x is a big one; here's an overview of what can be done (from [here](http://blog.danlew.net/2015/09/01/how-to-upgrade-to-rxandroid-10/)).

## RxAndroid

**`AndroidSchedulers`** is all that remains in [RxAndroid](https://github.com/ReactiveX/RxAndroid), though some method signatures have changed.

## Moved

**`WidgetObservable`** and **`ViewObservable`** have been rolled into (and improved in) [RxBinding](https://github.com/JakeWharton/RxBinding).

**`LifecycleObservable`** has been moved to [RxLifecycle](https://github.com/trello/RxLifecycle). In addition, they've gone through a fairly extensive behavior refactor, so make sure to check the changelogs.

**`ContentObservable.fromSharedPreferencesChanges()`** has been moved (and improved) by [rx-preferences](https://github.com/f2prateek/rx-preferences).

## Orphaned

The rest of **`ContentObservable`** has yet to make the move. This could be a good project for someone looking to do some open source work!

`ReactiveDialog` has not been moved to a new project.

## Removed

**`AppObservable`** and its bind methods have been completely eradicated. There were a number of problems with it:

1. It tried to auto-unsubscribe, but it would only do so if the sequence emitted an item *after* the `Activity` or `Fragment` paused. As a consequence, sequences that never end might never unsubscribe.
1. It was designed to defend against notifications after pause, but it appears that bug only occurred due to [a subtle logic issue](https://github.com/ReactiveX/RxAndroid/issues/214) in the `HandlerScheduler`.
1. It automatically called `observeOn(AndroidSchedulers.mainThread())`, whether you wanted it or not.

In other words: it didn't do what it claimed to do, it was overly defensive, and it had undesirable side effects.

When removing it, make sure to:

1. Use manual `Subscription` handling (or [RxLifecycle](https://github.com/trello/RxLifecycle)) to unsubscribe from the sequence properly.
1. Check whether you need to add `observeOn(AndroidSchedulers.mainThread())` to the sequence.