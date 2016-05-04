## NOTICE!! This is work in progress and it refers to the upcoming 3.0 release. It will be completed by the time the release will be ready, approximately before the end of may 2016

This page explains the Android Upload Service architecture, how it works inside and the conventions that have been used. The purpose is to ease other developers like you, who wants to extend the library by adding new features or improve the existing ones. Here I assume that you are familiar with the library and you already know how to use it and how it works as a "black box". After you read this, it shouldn't be a "black box" anymore.

## The architecture
![Upload Service Architecture](http://www.gotev.net/images/uploadservice-architecture.png?nonce=1)

At the core of the architecture there's an [Android Service](http://developer.android.com/guide/components/services.html) which uses a `ThreadPoolExecutor` inside to be able to handle multiple parallel uploads in the background, each one in its own thread.

To start a service, an [Intent](http://developer.android.com/reference/android/content/Intent.html) has to be created and sent to it, with all the required parameters to perform the desired operation. This is often a tedious, error prone and not-so-straightforward operation, which can waste many of your time to get it done right. For this reason, `UploadRequest` class was created.

`UploadRequest` provides a base class from which to start to implement custom request types. It uses a `Builder`-like pattern to build up the request with all the required parameters. This choice was made to make the code more readable and to make the resulting class easier to use. `UploadRequest` takes care of getting all the basic required parameters and to create the `Intent` which will start the service, to enable you to write only the methods you need to gather the parameters needed by your specific upload request type.

When an `Intent` arrives, the `UploadService` extracts the name of the class which will perform the upload and instantiates a new object. The original `Intent` gets passed to the new object, too, so it could get all the parameters that were set in the request. Every task runs in its own thread and is responsible of notifying status updates with broadcast intents and to update the notification in the notification center. `UploadTask` is the base class to extend to implement new upload protocols. It implements the retry logic, the handling of the notification life cycle and provides the methods to send broadcast intents. 

The implementation of an upload protocol is composed basically of:
* A class which extends `UploadRequest`, responsible of "building" the request by gathering all the required parameters
* A class which extends `UploadTask`, responsible of handling the upload process in the background and notify status.

If you need to pass more parameters than those included in `UploadTaskParameters`, create a new `Parcelable` class and add eveything you need in it. Set the values in the `UploadRequest` subclass and pass the parcelable class in the `Intent`. In the `UploadTask` subclass, get the parcelable class from the `Intent` and use the values in it. You can see an example by looking at how `HttpUploadRequest` and `HttpUploadTask` are implemented. Since the `Intent` data is a key-value pair, I suggest you to define a constant in your `UploadTask`, which defines the name of the key you will use to set/get the parcelable class you implemented. In this way you will avoid string duplication between `UploadRequest` and `UploadTask` subclasses. Again, you can see an example by looking at `HttpUploadTask` class.