Let's face it, doing network programming is not easy as there are many things that can go wrong, but if upload doesn't work out of the box, first:
* make sure you have followed the steps described in this wiki, in which you can find how to setup everything and make it work
* [check JavaDocs](http://gotev.github.io/android-upload-service/javadoc/) for full class and methods docs and search [in the issues](https://github.com/gotev/android-upload-service/issues). Your question may have already been answered.

Then, check the following:
* Is the server URL correct?
* Is the server URL reachable from your device? Check if there are firewalls or other kind of restrictions between your device and the server.
* Are you sure that the server side is working properly? For example, if you use PHP in your server side, and you get an EPIPE exception, check if the content size you are trying to upload exceeds the values of `upload_max_filesize` or `post_max_size` set in your `php.ini`
* Have you properly set up the request with all the headers, parameters and files that the server expects?
* Have you tried to make an upload using the [demo app and one of the provided server implementations](Testing and working examples)? I use the node.js version which provides good feedback and supports both HTTP Multipart and binary uploads.
* If you are using HTTPS, be sure to have valid and trusted certificates on your server. You can easily check by visiting your server address from Google Chrome or Mozilla Firefox. If a security message pops up, then something is wrong with your certificates. Fix that. If you just want to ignore that exception while you are testing in your own environment, go in the advanced topics of the wiki and see how to enable self-signed certificates.

<a name="new-issues"></a>
> When you post a new issue regarding a possible bug in the library, make sure to add as many details as possible to be able to reproduce the error you encountered. Thank you :)

The following is always useful in those cases:
* Android API version
* Device vendor and model
* Code used to generate the request. Replace sensible data values. Use markdown syntax highlight.
* LogCat output
* Server output