While coding your Kui plugin, you can employ a tight edit-debug loop. We will use an example here that leverages one of the starter kits: [plugin-kubectl-boilerplate](https://github.com/kui-shell/plugin-kubectl-boilerplate).

This boilerplate leverages the capabilities offered by the [kubeui plugin](https://github.com/kui-shell/plugin-kubeui), and is geared to use cases that wish to offer enhanced commands or view modes on top of basic Kubernetes support.

# Step 1: Clone and Own

```sh
git clone https://github.com/kui-shell/plugin-kubectl-boilerplate && cd plugin-kubectl-boilerplate
npm ci
npm start
```

You should see a window pop up with a terminal prompt. This is a Kui electron window. If your normal terminal is already configured to talk to your Kubernetes cluster, then you should be able to use any `kubectl` command in that popup window.

# Step 2: Start a TypeScript watcher

This starter kit has TypeScript source. As you modify the source, it is convenient to have a TypeScript compiler watching for changes:

```sh
npm run watch
```

# Step 3: Edit and Reload or Restart

For most changes to source code, a simple reload (Ctrl+R, or Command+R on macOS) of that Kui window suffices to manifest your changes in the running Kui. In some cases, you may need to quit and restart (via `npm start`) the process. For example, if you [register a new command](https://github.com/IBM/kui/wiki/Commands), then a restart will be necessary. If, on the other hand, you only modify the source underlying existing command registrations, a quick reload (after the TypeScript watcher is done recompiling the source) is all that is necessary.