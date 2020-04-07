A plugin may offer a new command structure to users. For example, if you wish for Kui to respond to the command `hello` with the emoji 😉, your plugin can **listen** and respond:

#### **`kui/plugins/plugin-hello/src/commands/hello-world.ts`**
```typescript
import { Arguments, Registrar } from '@kui-shell/core'

export default (commandTree: Registrar) => {
  commandTree.listen('/hello/world', () => '😉')
}

```

## Register Commands
If Kui finds a plugin-xxx/dist/plugin.js, it will automatically process the default export of this file, and register your command handlers.

#### **`kui/plugins/plugin-hello/src/plugin.ts`**
```typescript
import { Registrar } from '@kui-shell/core'
import sayHello from './commands/hello-world'

export default async (commandTree: Registrar) => {
  await sayHello(commandTree)
}
```

## Command Arguments
In this simple example, the command handler takes no arguments. In general, commands will! In this second example, we want `hello world --kitty` to respond with the emoji 🐱.

#### **`kui/plugins/plugin-hello/src/commands/hello-world.ts`**
```typescript
import { Arguments, Registrar } from '@kui-shell/core'

export default (commandTree: Registrar) => {
  commandTree.listen('/hello/world', ({ parsedOptions }) => {
    return parsedOptions.kitty ? '🐱' : '😉'
  })
}

```

Or perhaps we want to extract optional arguments, e.g. `hello world --animal kitty` should respond with string 'hello kitty world'.

#### **`kui/plugins/plugin-hello/src/commands/hello-world.ts`**
```typescript
import { Arguments, Registrar } from '@kui-shell/core'

export default (commandTree: Registrar) => {
  commandTree.listen('/hello/world', ({ argvNoOptions, parsedOptions }) => {
    return `hello ${parsedOptions.animal || ''} ${argvNoOptions[1]}`
  })
}
```

## Types for Commands

If you are coding in [TypeScript](https://www.typescriptlang.org), it is helpful to type your command handlers:

```typescript
import { Commands } from '@kui-shell/core'

interface Options extends Commands.ParsedOptions {
   parsecs: number
}

// Commands.Arguments accepts an optional type argument that
// allows you to define the types of your optional arguments
function runHandler(args: Commands.Arguments<Options>): Commands.Response {
  if (args.parsedOptions.parsecs >= 12) {
    throw new Error('not a valid Kessel run')
  } else {
    return 'ok, that is pretty fast'
  }
}

export default ({ listen }: Commands.Registrar) => listen('/kessel/run', runHandler)
```

With this example, if a user enters "kessel run --parsecs 8", then will see the string response "ok, that is pretty fast".

## Command Responses

Commands may respond with the following data types:
* strings, as shown in the examples so far
* pre-rendered HTML; in TypeScript, a Kui response can be an `HTMLElement`
* a [**Table**](https://github.com/IBM/kui/wiki/Tables) model
* a [**Resource**](https://github.com/IBM/kui/wiki/Resources) model

In all cases except the last, Kui will print the response immediately below the current command prompt &mdash; i.e. it will behave like a normal terminal. If your command responds with a Resource model, Kui will instead open a sidecar and display the resource model in that side panel.

*Next Step*: Learn more about [Resources](https://github.com/IBM/kui/wiki/Resources)
