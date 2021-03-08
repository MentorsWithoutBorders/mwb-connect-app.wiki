Some good tutorials for understanding the architecture of the app:
* https://medium.com/flutter-community/flutter-firebase-realtime-database-crud-operations-using-provider-c242a01f6a10
* https://www.raywenderlich.com/6373413-state-management-with-provider#toc-anchor-011
* https://pusher.com/tutorials/clean-architecture-introduction

The get_it library is used as a service locator (dependency injection): https://pub.dev/packages/get_it

Any service or viewmodel file should be registered in **service_locator.dart**. Additionally, the viewmodels also have to be included in the MultiProvider list of **main.dart**.