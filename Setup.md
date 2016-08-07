#### Gradle
```
dependencies {
    compile 'net.gotev:uploadservice:3.0.1'
}
```
#### Maven
```
<dependency>
  <groupId>net.gotev</groupId>
  <artifactId>uploadservice</artifactId>
  <version>3.0.1</version>
  <type>aar</type>
</dependency>
```

If you're upgrading from an older release:
* from 2.1 to 3.0, read [3.0 migration notes](https://github.com/gotev/android-upload-service/releases/tag/3.0)
* from 1.6 to 2.1, read [2.0 migration notes](https://github.com/gotev/android-upload-service/releases/tag/2.0)
* from 1.5 to 1.6, read [1.6 migration notes](https://github.com/gotev/android-upload-service/releases/tag/1.6)

So for example if you are upgrading from 1.5 to 2.1, you have to read 1.6 and 2.0 migration notes.

To start using the library, you have to initialize it in your [Application subclass](http://developer.android.com/reference/android/app/Application.html):
```java
public class Initializer extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        // setup the broadcast action namespace string which will
        // be used to notify upload status.
        // Gradle automatically generates proper variable as below.
        UploadService.NAMESPACE = BuildConfig.APPLICATION_ID;
        // Or, you can define it manually.
        UploadService.NAMESPACE = "com.yourcompany.yourapp";
    }
}
```
and now you're ready to rock! At this point you can also tune other library settings. Refer to the [Advanced topics](https://github.com/gotev/android-upload-service/wiki/Advanced-topics) Wiki page.

#### Use custom HTTP stack

Starting from release 2.1+, you can also specify a custom HTTP stack to be used by the library.
By default it uses Android standard's `HttpURLConnection` (a.k.a. `HurlStack`), but `OkHttp` is also supported.

>Note that starting from Android 4.4 KitKat, OkHttp is used internally to provide `HttpURLConnection` implementation, as reported [here](https://twitter.com/JakeWharton/status/482563299511250944). The version used changes across different Android releases, so you may experience different behaviours and encounter some known bugs on older releases (e.g. [#114](https://github.com/gotev/android-upload-service/issues/114) on Android 4.4). To avoid having to deal with that, I suggest you to switch to the `OkHttp` stack implementation, to be sure to have a consistent behaviour across all Android versions and to have the most updated version of `OkHttp` as well.

To use `OkHttp`, add also this to your dependencies:
```
compile 'net.gotev:uploadservice-okhttp:3.0.1'
```
and then you can do the following when you perform the initialization:
```java
OkHttpClient client = new OkHttpClient();
UploadService.HTTP_STACK = new OkHttpStack(client); // you pass your own client

or

UploadService.HTTP_STACK = new OkHttpStack(); // a new client will be automatically created
```
`uploadservice-okhttp` module depends on `OkHttp` 3.4.1. Bear in mind that you can't use request interceptors to set request headers and parameters ([#122](https://github.com/gotev/android-upload-service/issues/122#issuecomment-217398645)). You have to set them using the proper UploadRequest methods.

Check [OkHttpStack](https://github.com/gotev/android-upload-service/blob/master/uploadservice-okhttp/src/main/java/net/gotev/uploadservice/okhttp/OkHttpStack.java) and [HurlStack](https://github.com/gotev/android-upload-service/blob/master/uploadservice/src/main/java/net/gotev/uploadservice/http/impl/HurlStack.java) to see the configuration options that you have out of the box.

If you want to implement your own HTTP stack, [read this](https://github.com/gotev/android-upload-service/wiki/Advanced%20topics#custom-http-stack-implementation-).

### Setup Troubleshooting
#### Android Support Libraries version mismatch
Android Upload Service depends on Android Support v4 and Android AppCompat v7 libraries, to guarantee compatibility for notifications across different Android versions. When your app uses different versions of the support libraries than the ones upon which Android Upload Service depends, you may encounter compilation issues. By using Gradle, there is a solution to this problem.<br>
Example of an App which uses android support libraries 22.2.0:
```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 22
    buildToolsVersion "21.0.0"

    defaultConfig {
        applicationId "net.gotev.testing"
        minSdkVersion 14
        targetSdkVersion 22
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:22.2.0'
    compile 'com.android.support:design:22.2.0'
}
```
When for example you include:
```
compile 'net.gotev:uploadservice:2.0'
```
in the `dependencies` section and you sync your gradle file, you get something like this:
```
/Users/alex/workspace/Testing/app/build/intermediates/res/merged/debug/values-v23/values-v23.xml
Error:(3) Error retrieving parent for item: No resource found that matches the given name 'android:TextAppearance.Material.Widget.Button.Inverse'.
Error:(24) Error retrieving parent for item: No resource found that matches the given name 'android:Widget.Material.Button.Colored'.
Error:Execution failed for task ':app:processDebugResources'.
> com.android.ide.common.process.ProcessException: org.gradle.process.internal.ExecException: Process 'command '/Users/alex/workspace/sdk/build-tools/21.0.0/aapt'' finished with non-zero exit value 1
```
And then your Android Studio opens an xml file. To resolve this issue, you just need to add this in the `android` section of your gradle file:
```
configurations.all {
    resolutionStrategy {
        force 'com.android.support:support-v4:22.+'
        force 'com.android.support:appcompat-v7:22.+'
    }
}
```
Then sync again and the error should be resolved. Note that `22.+` has to be replaced with the version used by your app, so if you use version 21, you will have to write `21.+`. If you still have build errors after this fix, check your other project dependencies to find where the problem is. Managing dependencies the right way is not a straightforward process. You have to be patient and care about every single detail, because the mess is always around the corner.