Once you are done with development, you may wish to make production builds. You have two options:

- [Build a set of double-clickable Electron applications](#Build a set of double-clickable Electron applications)
- Build for a hosted (browser-based) application

# Build a set of double-clickable Electron applications

Kui is an [Electron](https://electron.atom.io/) application. Electron
is a framework for developing rich client applications, using browser
technologies. Electron applications can be built to provide local
double-clickable clients on Windows, macOS, and Linux. Browser
deployments are also possible, further extending the reach of Kui.

To pack up a set of platform clients for subsequent distribution, you
may leverage several npm targets expressed in the
[package.json](../../package.json):

This command will build Electron clients for Windows, MacOS, and Linux, and place them in
`dist/electron`:

```sh
npm run build:electron:all
```

You may choose to build just for one platform by changing the "all" part to one of "win32", "mac", or "linux". You may also wish, while debugging your production builds, to skip the build step that creates the archives. To do so, set the `NO_INSTALLER=true` environment variable.