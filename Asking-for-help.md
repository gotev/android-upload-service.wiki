If you need help because you can't make a successful upload to your server, first check the [troubleshooting](https://github.com/gotev/android-upload-service/wiki/Troubleshooting) page on this wiki. If you still haven't solved your issue after that, ask on stack overflow, not here. Ask also "how to.." questions there. The issue tracker here on GitHub is used for library bugs and enhancements. Add this to help others help you:
* Android API version
* Android Upload Service version
* Code used to generate the request. Replace sensible data values.
* Library debug output
* Server output

Also, don't create an issue here with the link on stack overflow in the hope of getting more attention.

Remember, there's nothing more annoying than:
> Hi, I've setup everything right by following the instructions, but it doesn't work! Help me!

You've just won a one way ticket to the hell :smile: 

### Bug reporting
If you have discovered a bug in the library, create a new issue and add all the details to be able to reproduce and address the error you encountered:
* the code you use to make the request, 
* log from LogCat (enable [debug log](https://github.com/gotev/android-upload-service/wiki/Recipes#logging-))
* log from your server (replace sensible data)
* what did you expect
* what happened instead
* version of Android
* version of Android Upload Service

[Here](http://coenjacobs.me/2013/12/06/effective-bug-reports-on-github/) there's a nice blog post about effective bug reports.
If you already know how to fix the bug, send a pull request.

### Readability
When posting code, logs or stack traces, please use the following Markdown syntax to improve readability:
<pre>
```java
your code, log or stack trace
```
</pre>
Thank you :)