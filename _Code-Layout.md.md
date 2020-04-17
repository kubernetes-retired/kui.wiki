Kui allows you to divide your code logic into **commands that return a data model**, such as `kubectl get pods` fetches data and returns a pods resource model, versus **decorating model returned by existing commands**. This section covers where to place your code:

### Option 1: Prototype your code with plugin-skeleton 


|   | I want to write commands that return model | I want to decorate model that returned by existing commands |
|:--:|:------------------------------------|:-----------:|
| Step 1 | consult [this](https://github.com/IBM/kui/wiki/Commands#command-routing-and-registration) to figure how to write command handler| consult [this](https://github.com/IBM/kui/wiki/Views:-Decorating-Existing-TopNavSidecars#mode-registration) to figure how to decorate model |
| Step 2 | place that code into [plugin-skeleton/src/plugin.ts](https://github.com/IBM/kui/blob/master/plugins/plugin-skeleton/src/plugin.ts) | place that code into [plugin-skeleton/src/preload.ts](https://github.com/IBM/kui/blob/master/plugins/plugin-skeleton/src/preload.ts) |
| Step 3 | re-run `npm start` from the top-level of Kui |  |

For example, hello