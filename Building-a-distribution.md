Once you are done with development, you may wish to make production builds. You have two options:

- Build a set of double-clickable [Electron](https://electron.atom.io/) applications
- Build for a hosted (browser-based) application

# Build a set of double-clickable Electron applications

[Electron](https://electron.atom.io/) is a framework for developing rich client applications, using browser
technologies. Electron applications can be built to provide local
double-clickable clients on Windows, macOS, and Linux.

To pack up a set of platform clients for subsequent distribution, you
may leverage several npm run targets expressed in Kui's top-level
[package.json](../../package.json). For example, this command will build Electron clients for Windows, MacOS, and Linux:

```sh
npm run build:electron:all
```

When it completes, you should find three archive files in `dist/electron` --- one each for Windows, Linux, and MacOS. You may choose to build just for one platform by changing the "all" part to one of "win32", "mac", or "linux". You may also wish, while debugging your production builds, to skip the build step that creates the archives. To do so, set the `NO_INSTALLER=true` environment variable.

### FAQ about Electron Client Builds

> Content coming soon

- How can I customize the client, e.g. with my own custom application icon or custom application mame?
- How do I change the version displayed to users?
- How do I update or change the version of Electron used by these builds?

# Build for a hosted (browser-based) application

Browser deployments are also possible, further extending the reach of Kui.