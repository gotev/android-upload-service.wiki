It's possible to proxy all the requests of Upload Service through Orbot, using [NetCipher library](https://github.com/guardianproject/NetCipher) ([#296](https://github.com/gotev/android-upload-service/issues/296))

### Setup with OkHttp stack
Add this to your build.gradle
```groovy
def uploadServiceVersion = "3.2.5"
def netCipherVersion = "2.0.0-alpha1"

compile "net.gotev:uploadservice:${uploadServiceVersion}"
compile "net.gotev:uploadservice-okhttp:${uploadServiceVersion}"
compile "info.guardianproject.netcipher:netcipher:${netCipherVersion}"
compile "info.guardianproject.netcipher:netcipher-okhttp3:${netCipherVersion}"
```

Then, in your Application delegate (follow [setup](https://github.com/gotev/android-upload-service/wiki/Setup#okhttp)):
```java
try {
    StrongOkHttpClientBuilder.forMaxSecurity(this).build(new StrongBuilder.Callback<OkHttpClient>() {
        @Override
        public void onConnected(OkHttpClient okHttpClient) {
            UploadService.HTTP_STACK = new OkHttpStack(okHttpClient);
        }

        @Override
        public void onConnectionException(Exception e) {
            // handle exception
        }

        @Override
        public void onTimeout() {
            // do something on timeout
        }

        @Override
        public void onInvalid() {
            // do something on invalid
        }
    });
} catch (Exception exc) {
    Log.e("Error", "Error while initializing TOR Proxy OkHttpClient", exc);
}
```
### Setup with HttpURLConnection (HURL) stack
Add this to your build.gradle
```
def uploadServiceVersion = "3.2.5"
def netCipherVersion = "2.0.0-alpha1"

compile "net.gotev:uploadservice:${uploadServiceVersion}"
compile "net.gotev:uploadservice-okhttp:${uploadServiceVersion}"
compile "info.guardianproject.netcipher:netcipher:${netCipherVersion}"
```