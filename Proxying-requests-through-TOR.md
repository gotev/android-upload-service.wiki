It's possible to proxy all the requests of Upload Service through Orbot, using [NetCipher library](https://github.com/guardianproject/NetCipher) ([#296](https://github.com/gotev/android-upload-service/issues/296)). Refer to [their repo and issues](https://github.com/guardianproject/NetCipher) if you have problems in establishing a connection to Orbot or TOR. Open me an issue if the information in this page is outdated or incorrect and provide needed fixes.

### Setup with OkHttp stack
Add this to your `build.gradle`. For latest upload service version, look at [Setup](https://github.com/gotev/android-upload-service/wiki/Setup).

```groovy
def netCipherVersion = "2.0.0-alpha1"

compile "net.gotev:uploadservice:${uploadServiceVersion}"
compile "net.gotev:uploadservice-okhttp:${uploadServiceVersion}"
compile "info.guardianproject.netcipher:netcipher:${netCipherVersion}"
compile "info.guardianproject.netcipher:netcipher-okhttp3:${netCipherVersion}"
```

Then, in your Application delegate (follow [setup](https://github.com/gotev/android-upload-service/wiki/Setup#okhttp)):
```java
public class Initializer extends Application {

    public static volatile boolean orbotConnected = false;

    @Override
    public void onCreate() {
        super.onCreate();
        // setup the broadcast action namespace string which will
        // be used to notify upload status.
        // Gradle automatically generates proper variable as below.
        UploadService.NAMESPACE = BuildConfig.APPLICATION_ID;
        // Or, you can define it manually.
        UploadService.NAMESPACE = "com.yourcompany.yourapp";

        initNetCipher(this);
    }

    public static void initNetCipher(Context context) {
        final String LOG_TAG = "NetCipherClient";
        Log.i(LOG_TAG, "Initializing NetCipher client");
        
        Context appContext = context.getApplicationContext();

        if (!OrbotHelper.get(appContext).init()) {
            orbotConnected = false;
            appContext.startActivity(OrbotHelper.getOrbotInstallIntent(appContext));
            return;
        }

        try {
            StrongOkHttpClientBuilder.forMaxSecurity(appContext).build(new StrongBuilder.Callback<OkHttpClient>() {
                @Override
                public void onConnected(OkHttpClient okHttpClient) {
                    UploadService.HTTP_STACK = new OkHttpStack(okHttpClient);
                    orbotConnected = true;
                    Log.i("NetCipherClient", "Connection to orbot established!");
                    // from now on, you can create upload requests
                    // as usual, and they will be proxied through TOR.
                    // Bear in mind that
                }

                @Override
                public void onConnectionException(Exception exc) {
                    orbotConnected = false;
                    Log.e("NetCipherClient", "onConnectionException()", exc);
                }

                @Override
                public void onTimeout() {
                    orbotConnected = false;
                    Log.e("NetCipherClient", "onTimeout()");
                }

                @Override
                public void onInvalid() {
                    orbotConnected = false;
                    Log.e("NetCipherClient", "onInvalid()");
                }
            });
        } catch (Exception exc) {
            Log.e("Error", "Error while initializing TOR Proxy OkHttpClient", exc);
        }
    }
}
```
The NetCipher callback is asynchronous, so make sure you do not start requests before the Http Stack is in place. So, for example, in your Activity:
```java
if (Initializer.orbotConnected) {
    //perform the request
} else {
    //handle orbot not connected
}
```
You have also other ways of notifying your activities of orbot connection status, for example by launching a broadcast intent or by creating a custom Rx observable which you will observe in your activities. It's up to you to make the implementation which suits best your needs. The above code is for example purpose only.