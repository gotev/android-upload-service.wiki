### HTTP Multipart Upload <a name="multipart"></a>
This is the most common way to upload files on a server. It's the same kind of request that browsers do when you use the `<form>` tag with one or more files. Here's a minimal example:

```java
public void uploadMultipart(final Context context) {
    try {
        String uploadId =
          new MultipartUploadRequest(context, "http://upload.server.com/path")
            .addFileToUpload("/absolute/path/to/your/file", "your-param-name")
            .setNotificationConfig(new UploadNotificationConfig())
            .setMaxRetries(2)
            .startUpload();
    } catch (Exception exc) {
        Log.e("AndroidUploadService", exc.getMessage(), exc);
    }
}
```
This upload request type lets you add multiple files per request, custom headers and parameters.

To discover all the available options, check [MultipartUploadRequest JavaDocs](http://alexbbb.github.io/android-upload-service/javadoc/com/alexbbb/uploadservice/MultipartUploadRequest.html)

### Binary Upload <a name="binary"></a>
The binary upload uses a single file as the raw body of the upload request.
Here's a minimal example:

``` java
public void uploadBinary(final Context context) {
    try {
        String uploadId =
          new BinaryUploadRequest(context, "http://upload.server.com/path")
            .setFileToUpload("/absolute/path/to/your/file")
            .setNotificationConfig(new UploadNotificationConfig())
            .setMaxRetries(2)
            .startUpload();
    } catch (Exception exc) {
        Log.e("AndroidUploadService", exc.getMessage(), exc);
    }
}
```
This upload request type allows you to upload only one file per request and to add custom headers. You can't add request parameters. It is more bandwidth efficient than HTTP/Multipart if all you need is to upload only one file to a server, without passing additional data in the request.

To discover all the available options, check [BinaryUploadRequest JavaDocs](http://alexbbb.github.io/android-upload-service/javadoc/com/alexbbb/uploadservice/BinaryUploadRequest.html)
