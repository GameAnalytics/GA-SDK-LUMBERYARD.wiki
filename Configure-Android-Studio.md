Click [here](http://docs.aws.amazon.com/lumberyard/latest/userguide/android-studio-create-lumberyard-project.html) to see how to create a Lumberyard Project for Android Studio.

### LumberyardAndroidSDK/build.gradle

Add the following to the **repositories** section under allprojects:

``` gradle
maven { url 'http://maven.gameanalytics.com/release' }
```

### LumberyardAndroidSDK/[PROJECT_NAME]Launcher/build.gradle

Add the following anywhere in the root of the build.gradle file:

``` gradle
dependencies {
    // use latest version instead version number in this example
    compile 'com.gameanalytics.sdk:gameanalytics-android:3.2.4'
}
```

You can find the latest version of the Android library [here](https://github.com/GameAnalytics/GA-SDK-ANDROID).

&nbsp;

[**NEXT &nbsp;→**](Configure-XCode)