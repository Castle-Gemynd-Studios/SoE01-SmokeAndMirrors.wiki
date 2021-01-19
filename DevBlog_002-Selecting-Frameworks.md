# Selecting Frameworks

_Posted: 19 Jan 2021, 2:33 PM_  
_By: Gabriel Hanna_

[Back to DevBlog](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Home)

[Back to Home](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki)

***

In the previous post, we put Agile into practice and laid out our work for the first sprint. Next, we can start looking at some tools we can use to accelerate our project. Using the cards we put together, we can identify some technical requirements.

This guide will assume that the viewer has beginner-level programming knowledge and is using a Windows device. A list of sources is included at the end and links throughout for those who want to learn more.

## Hardware Requirments

We want the game to run on most desktop and mobile devices (including iOS, Android, Windows, and macOS). When setting up the development environment, we should choose frameworks and programs that will export to these devices.

One challenge, in the case of this project, will be exporting the game to iOS and macOS without XCode or a macOS. For now, we can focus on one or two platforms and add the others in future sprints.

Building to Android and Windows platforms will at least require a Windows device.

## Software Requirements

There are a few solutions to the difficulty of exporting to Apple devices. We ultimately still need XCode to bundle to Apple devices, but we can still write the app's code and export it to iOS and macOS later.

### Setting up our Development Environment

There are some prerequisites we need to install before we can build the project.

#### Node.js

First, we'll need to install the latest version of Node.js, a JavaScript runtime for desktop devices. It can be used for writing apps and running server-side code. Go to the [Download](https://nodejs.org/en/download/) page and install Node.js. We'll need this to install the frameworks we need.

After running the installer or installing the source code, verify that Node.js has been installed by running these commands in a console:

```
node -v  
npm -v
```

If you receive an error, you'll also want to verify that Node.js has been added to your environment PATH variable.

#### Source Control Provider (optional)

While not required for the game itself, having a source control provider will prevent potentially irreversible changes to your app. [Git](https://git-scm.com/downloads) is one of the more popular tools for source control and can be used [without code](https://desktop.github.com/).

### NativeScript

One popular framework for mobile devices is [NativeScript](https://docs.nativescript.org/), which transforms HTML, CSS, and JavaScript files into iOS and Android bundles _\[[1](https://nativescript.org/)\]_. These bundles can be published to Google Play and the Apple App Store. An advantage to using NativeScript is that the same source code is used in both builds, cutting down on the number of platform-specific builds.

Using the Node Package Manager (npm) let's install the NativeScript CLI from the command line:
```
npm i -g nativescript
```  
(The `i` command "installs" the CLI to the current npm package. Using the `-g` flag tells npm to install it to the device.)

Verify that NativeScript has been installed by running the command `tns -v`.

### Angular

Since this game is going to be an interactive text-adventure, having a clean user interface is a must if the final product is going to be impressive. Luckily, there is a front-end development framework that will help give the game just that.

[Angular](https://angular.io/) is a web development framework that can export a website that is capable of running on desktop and mobile devices _\[[2](https://angular.io/)\]_. It uses HTML, CSS, and TypeScript, a strongly-typed object-oriented programming language that transpiles to JavaScript.

Angular can be installed with this command...
```
npm i -g @angular/cli
```
...and verified with `ng version`.  
(The `@` indicates that the package is an Angular package.)

**SIDE NOTE:** There are two commonly used versions of this framework: Angular and AngularJS. The rest of this blog will refer to "Angular" as Angular and not AngularJS since we're using at least version 9 for this project.

### Electron

Another tool that we'll need is [Electron](https://www.electronjs.org/), a framework that converts HTML, CSS, and JavaScript files into apps for macOS, Windows, and Linux devices.

```
npm i -g electron  
electron -v
```

## Cross-Platform Design

Something that all of these tools have in common is that they convert web files into a native application. If you have at least basic web development knowledge (and a Mac for iOS and macOS devices), then you have everything you need to build a cross-platform app for desktop and mobile devices.

Here's the important part: If we want to build to as many devices as possible _and_ maximize our development time, we need all three frameworks.

## Two Builds

Doing this means that all platforms we export to (iOS, Android, Windows, and macOS) will be made from the same source code, which will be written just like an Angular app. From here on, having Angular knowledge will help but won't be required for this walkthrough.

## Build One: Angular + NativeScript = Mobile App

When an Angular project is built, it can be exported and hosted as a website by running `ng serve` in the command line. Though, it is a serverless application. Angular provides the front end of the web app but not the back end found on a server, where data can be preserved. In the context of gaming, a game made with just Angular wouldn't let you save your progress if you refresh the page because no server exists to handle save data. Even if `localStorage` is used, the data stored in the browser is accessible to any website you visit, making the application vulnerable to security exploits.

NativeScript removes this issue by providing an API to an iOS or Android device, which becomes a sort of "back end" for Angular. The NativeScript Docs describe this feature as [Code Sharing](https://docs.nativescript.org/angular/code-sharing/intro).

![NativeScript Code Sharing Build Process Diagram](https://docs.nativescript.org/angular/code-sharing/img/build-process.png?raw=true)  
Source: https://docs.nativescript.org/angular/code-sharing/build-process

We can use code sharing to build to mobile devices, maintaining the same source code for both iOS and Android.

## Build Two: Angular + Electron = Desktop App

The same formula is used when building to macOS and Windows. When we build desktop versions, the only change is that we can swap NativeScript out for Electron.

## Conclusion

In this tutorial, we covered the build process of our app. Next, we'll take a look at putting these steps into practice when we write our code.

***

[Back: Agile in Action](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog_001-Agile-in-Action)

***

## Further Reading

[NativeScript Docs](https://docs.nativescript.org/)

## Sources

1. [NativeScript](https://nativescript.org/)
3. [Angular.io](https://angular.io/)

***

[Back to DevBlog](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Home)

[Back to Home](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki)
