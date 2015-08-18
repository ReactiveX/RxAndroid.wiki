RxAndroid adds the minimum classes to RxJava that make writing reactive components in Android applications easy and hassle-free.

Since it cannot provide every type of binding to Android in one place, a variety of third-party add-ons are available to fill in the gaps:

 * [RxLifecycle](https://github.com/trello/RxLifecycle) - Lifecycle handling APIs for Android apps using RxJava
 * [RxBinding](https://github.com/JakeWharton/RxBinding) - RxJava binding APIs for Android's UI widgets.
 * [SqlBrite](https://github.com/square/sqlbrite) - A lightweight wrapper around SQLiteOpenHelper and ContentResolver which introduces reactive stream semantics to queries.
 * [Android-ReactiveLocation](https://github.com/mcharmas/Android-ReactiveLocation) - Library that wraps location play services API boilerplate with a reactive friendly API.
 * [rx-preferences](https://github.com/f2prateek/rx-preferences) - Reactive SharedPreferences for Android

*Note: this list is not for libraries which simply use RxJava to expose observables but for specifically those which aim to make interacting with Android APIs reactive.*