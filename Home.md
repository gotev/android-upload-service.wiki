### Welcome to the Android Upload Service wiki!

![WhatDoYouNeed](https://user-images.githubusercontent.com/16792495/70389297-b0909480-19bd-11ea-97bb-4605014d6121.png)

## What you can do
With this library you can:
- upload stuff while your app is either in foreground or in background
- display a progress notification which you can customize
- show progress and status inside your UI

All the uploads are executed in a multithreaded background service which reports its status, so you are safe launching upload requests from your fragments, activities and services without worrying about locking the thread in which you are.

You are also safe if your app is put in the background. All the uploads will continue to be executed also when your device is idle.

Bear in mind that if you kill your app, the service gets killed as well, as it's attached to your app's process and all the currently running uploads will be terminated abruptly.

## Resources
Follow the links on the right to learn how to use the library in your project and what you can do with it.

![compose-upload](https://user-images.githubusercontent.com/16792495/28752871-de82540e-7529-11e7-9037-de86b8f0ca27.gif)
![upload](https://user-images.githubusercontent.com/16792495/28752872-de9a8894-7529-11e7-823a-e51eda59f5b7.gif)