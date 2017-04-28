Check [JavaDocs](http://gotev.github.io/android-upload-service/javadoc/) for full API reference.

### HTTP multipart/form-data upload ([RFC2388](https://tools.ietf.org/html/rfc2388)) <a name="multipart"></a>
This is the most common way to upload files on a server. It's the same kind of request that browsers do when you use the `<form>` tag with one or more files. Here's a minimal example:

```java
public void uploadMultipart(final Context context) {
    try {
        String uploadId =
          new MultipartUploadRequest(context, "http://upload.server.com/path")
            // starting from 3.1+, you can also use content:// URI string instead of absolute file
            .addFileToUpload("/absolute/path/to/your/file", "your-param-name")
            .setNotificationConfig(new UploadNotificationConfig())
            .setMaxRetries(2)
            .startUpload();
    } catch (Exception exc) {
        Log.e("AndroidUploadService", exc.getMessage(), exc);
    }
}
```
This upload request type lets you add multiple files per request, custom headers (you can also set headers with request interceptors if you use OkHttp stack) and parameters. By default `US-ASCII` charset is used, but if you want to add non-latin file names and parameters, just add `.setUtf8Charset()` when you build the request. Bear in mind that this upload type does not support resuming failed uploads, as described in the RFC, so if an upload fails at some point, the temporary data will be discarded automatically by your server and the upload will start from the beginning on the next request.

To discover all the available options, check [MultipartUploadRequest JavaDocs](http://gotev.github.io/android-upload-service/javadoc/net/gotev/uploadservice/MultipartUploadRequest.html)

### HTTP binary upload <a name="binary"></a>
The binary upload uses a single file as the raw body of the upload request.
Here's a minimal example:

``` java
public void uploadBinary(final Context context) {
    try {
        // starting from 3.1+, you can also use content:// URI string instead of absolute file
        String filePath = "/absolute/path/to/file";
        String uploadId =
          new BinaryUploadRequest(context, "http://upload.server.com/path")
            .setFileToUpload(filePath)
            .addHeader("file-name", new File(filePath).getName())
            .setNotificationConfig(new UploadNotificationConfig())
            .setMaxRetries(2)
            .startUpload();
    } catch (Exception exc) {
        Log.e("AndroidUploadService", exc.getMessage(), exc);
    }
}
```
This upload request type allows you to upload only one file per request and to add custom headers (you can also set headers with request interceptors if you use OkHttp stack). You can't add request parameters. It is more bandwidth efficient than HTTP/Multipart if all you need is to upload only one file to a server, without passing additional data in the request. If you want to pass the original file name to your server using this kind of request, the only way you can do it is by setting a custom header. Bear in mind that HTTP headers are encoded in US-ASCII, so don't use non-latin values. This upload type also does not support resuming failed uploads.

To discover all the available options, check [BinaryUploadRequest JavaDocs](http://gotev.github.io/android-upload-service/javadoc/net/gotev/uploadservice/BinaryUploadRequest.html)

### [FTP Upload](https://github.com/gotev/android-upload-service/tree/master/uploadservice-ftp)
Starting from release 3.0, you can also make FTP uploads by adding the FTP upload module. Refer to the link for installation instructions end examples.

### What is the upload ID?
When you create an upload request (like shown above), you will get a unique string which identifies the upload task. Save that string somewhere as you will need it to [monitor upload status](https://github.com/gotev/android-upload-service/wiki/Monitoring-upload-status) and to be able to [stop the upload task](#stop-upload-tasks).<br>
If you need it, you can generate an uploadID yourself and pass it to the constructor of the upload request that you are creating. When doing that, be careful to always generate unique strings to avoid problems.

### Notification configuration
Starting from release 3.0, you can also use [placeholders](https://github.com/gotev/android-upload-service/blob/master/uploadservice/src/main/java/net/gotev/uploadservice/Placeholders.java) in notification strings:
```java
UploadNotificationConfig notificationConfig = new UploadNotificationConfig()
    .setTitle("File upload")
    .setInProgressMessage("Uploading at [[UPLOAD_RATE]] ([[PROGRESS]])")
    .setErrorMessage("Error while uploading")
    .setCompletedMessage("Upload completed successfully in [[ELAPSED_TIME]]");
```

You can also (and you are encouraged to) use your localized strings (e.g.):
```java
UploadNotificationConfig notificationConfig = new UploadNotificationConfig()
    .setTitle(getString(R.string.your_title_string_key))
    .setInProgressMessage(getString(R.string.your_progress_string_key))
    .setErrorMessage(getString(R.string.your_error_string_key))
    .setCompletedMessage(getString(R.string.your_success_string_key));
```

Refer to [UploadNotificationConfig](http://gotev.github.io/android-upload-service/javadoc/net/gotev/uploadservice/UploadNotificationConfig.html) for all the available configuration options.

### HTTP Basic Auth <a name="basic-auth"></a>
If you use Basic Auth authentication, you can simply set your username and password like this when you build the requests:
```java
.setBasicAuth("username", "password");
```

### Stop upload tasks <a name="stop-upload-tasks"></a>
Call this method from anywhere you want to stop all the active upload tasks.
```java
UploadService.stopAllUploads();
```
After that each upload task is stopped, your [broadcast receiver's](http://gotev.github.io/android-upload-service/javadoc/net/gotev/uploadservice/UploadServiceBroadcastReceiver.html) `onCancelled(final String uploadId)` method will be called.

You can stop a particular upload with `UploadService.stopUpload(uploadId);`

### Cookies <a name="cookies"></a>
Sometimes you need to login into your server before doing uploads, and your implementation may have been done with sessions, so you need to pass cookies in the request. How to do that?

#### HttpUrlConnection
If you use `HttpUrlConnection` to perform the login into your server, add the following two lines into your `Application` subclass, before any network request is done:
```java
CookieManager cookieManager = new CookieManager();
CookieHandler.setDefault(cookieManager);
```
and cookie management will be done automatically for you!

#### OkHttp
If you use `OkHttp`, setup a persistent cookie store on your `OkHttp` client, for example [this one by Fran Montiel](https://gist.github.com/franmontiel/ed12a2295566b7076161), and initialize the library to use `OkHttp` stack (look at the Setup wiki page). Cookie management will be done automatically for you! 

If you use a release of Android Upload Service < 2.1, I advise you to update it to the latest, which enables you to use `OkHttp` stack easily and effortlessy. However, if for whatever reason that is not possibile, read further. Add this method somewhere in your code:
```java
public String getSessionCookie(PersistentCookieStore persistentCookieStore, 
                               String sessionCookieName) {
    if (persistentCookieStore != null && sessionCookieName != null) {
        for (final HttpCookie cookie : persistentCookieStore.getCookies()) {
            if (cookie.getName().equalsIgnoreCase(sessionCookieName)) {
                return cookie.getValue();
            }
        }
    }
    return null;
}
```
Then, when you build your upload request:
```java
String sessionCookieValue = getSessionCookie(persistentCookieStore, sessionCookieName);
```
If `sessionCookieValue` is not null, add this statement in the upload request, before `startUpload()`:
```java
.setHeader("Cookie", sessionCookieName + "=" + sessionCookieValue);
```
Where `sessionCookieName` is a string containing the name of your session cookie, defined somewhere in your code.

### Logging <a name="logging"></a>
By default the library logging is disabled. Starting from release 2.1+, you can enable debug log by invoking:
```java
Logger.setLogLevel(LogLevel.DEBUG);
```
You can adjust the level of detail from DEBUG to OFF.

The library logger uses `android.util.Log` by default, so you will get the output in `LogCat`. If you want to redirect logs to different output or use a different logger, you can provide your own delegate implementation like this:
```java
Logger.setLoggerDelegate(new Logger.LoggerDelegate() {
    @Override
    public void error(String tag, String message) {
        //your own implementation here
    }

    @Override
    public void error(String tag, String message, Throwable exception) {
        //your own implementation here
    }

    @Override
    public void debug(String tag, String message) {
        //your own implementation here
    }

    @Override
    public void info(String tag, String message) {
        //your own implementation here
    }
});
```
