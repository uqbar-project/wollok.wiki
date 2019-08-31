
The whole flow of testing begins when a user requests a `.wtest` file to be tested:

![Tests](https://user-images.githubusercontent.com/4549002/64067821-39e93b80-cc05-11e9-8ceb-a19a7831f73a.gif)

## First part: launching tests

![Wollok_Testing_Launch](https://user-images.githubusercontent.com/4549002/64067884-d90e3300-cc05-11e9-82ec-f3e6da8e9df7.png)

Before Wollok Launcher starts, we need to setup some things: **WollokTestLaunchDelegate** sets up **WollokLauncherParameters** object:

- `tests` flag pointing to `true` value
- `testPort` number set to the listening port set by `WollokContextStateNotifier`

