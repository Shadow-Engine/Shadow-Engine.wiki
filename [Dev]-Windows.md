# Developer page

Only developers of Shadow Engine should use these pages, they're useless to the end user

Not to be confused with the operating system, windows are the backbone of many GUI programs, including Shadow Engine. I try and make sure the window system in Shadow Engine is as dynamic as possible so that you can develop for Shadow with ease, but things get sticky when working with [Electron](https://electronjs.org), as it doesn't like to play nice with tabbed windows, which are a big part of Shadow.

Let's talk windows now. In Shadow Engine, windows are handled by [src/toplevel/WindowManager.ts](https://github.com/Shadow-Engine/Shadow-Engine/blob/master/src/toplevel/WindowManager.ts). But again, Electron isn't to happy with this, because all window managment events have to be handled by the Main Process([src/main.ts](https://github.com/Shadow-Engine/Shadow-Engine/blob/master/src/main.ts)) but this leads to unorganized code, so what do we do about it? Use the remote electron module? No, thats deprecated for a [variaty of reasons](https://nornagon.medium.com/electrons-remote-module-considered-harmful-70d69500f31)
