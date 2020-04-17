Kui allows you to divide your code logic into **commands that return a data model**, such as `kubectl get pods` fetches data and returns a pods resource model, versus **decorating model returned by existing commands**. This section covers where to place your code:

### Option 1: prototype your code with plugin-skeleton 


|   | I want to add commands that return model | I want to decorate model that returned by existing commands |
|:--:|:--:|:--:|
| 1) | consult [this](https://github.com/IBM/kui/wiki/Commands#command-routing-and-registration) to figure how to write command handler| consult [this](https://github.com/IBM/kui/wiki/Views:-Decorating-Existing-TopNavSidecars#mode-registration) to figure how to decorate model |
| 2) | place that code into [plugin-skeleton/src/plugin.ts](https://github.com/IBM/kui/blob/master/plugins/plugin-skeleton/src/plugin.ts) | place that code into [plugin-skeleton/src/preload.ts](https://github.com/IBM/kui/blob/master/plugins/plugin-skeleton/src/preload.ts) |
| 3) | re-run `npm start` from the top-level of Kui |  |

### Example of adding a command that returns string

If you wish Kui to respond to the command-line `> hello world` with a string `Hello!`, you would place the following code in [plugin-skeleton/src/plugin.ts](https://github.com/IBM/kui/blob/master/plugins/plugin-skeleton/src/plugin.ts):

```typescript
import { Registrar } from '@kui-shell/core'

const printString = () => 'Hello!'

export default async (kui: Registrar) => {
  kui.listen('/hello/world', printString)
}
```