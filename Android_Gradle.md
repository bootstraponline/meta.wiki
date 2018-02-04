# Android Gradle

- [Android Gradle build plugin](https://bintray.com/android/android-tools/com.android.tools.build.gradle/view)
  - [Android Gradle build plugin release notes](http://tools.android.com/tech-docs/new-build-system)
- [Android Studio 1.4 announcement](http://android-developers.blogspot.com/2015/09/android-studio-14.html)

- Update gradle wrapper
  - Run in parent of `gradle` folder
  - `gradle wrapper --distribution-type all`

- `build.gradle`
```gradle
wrapper {
    distributionType = Wrapper.DistributionType.ALL
}
```