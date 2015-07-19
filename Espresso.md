# Espresso

Run espresso from the command line.

List instrumentation

```
$ adb shell pm list instrumentation
instrumentation:<test_package_name>/<runner_class> (target=<target_package_name>)
```

Run located instrumentation

```
adb shell am instrument -w --no-window-animation <test_package_name>/<runner_class>
```

Note for Jacoco, a special JacocoRunner is required to work around [this android bug](https://code.google.com/p/android/issues/detail?id=170607).