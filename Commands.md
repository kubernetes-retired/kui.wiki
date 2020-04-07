A plugin may offer a new command structure to users. For example, if you wish for Kui to respond to the command `hello` with the emoji 😉, your plugin can **listen** and respond:

```typescript
import { Arguments, Registrar } from '@kui-shell/core'

export default (commandTree: Registrar) => {
  commandTree.listen('/hello', () => '😉')
}

```

## Register Commands
If Kui finds a plugin-xxx/dist/plugin.js, it will automatically process the default export of this file, and register your command handlers.

```typescript
import { Registrar } from '@kui-shell/core'
import sayHello from './commands/hello-world'

export default async (commandTree: Registrar) => {
  await sayHello(commandTree)
}
```

## Command Arguments
In this simple example, the command handler takes no arguments. In general, commands will! In this second example, we want `hello kitty` to respond with the emoji 🐱.

```typescript
 import { Arguments, Registrar } from '@kui-shell/core'

 const doHello = () => (args: Arguments) => {
   const helloWithAnimal = args.argvNoOptions[1]
   
   const emoji = !helloWithAnimal ? '😉'
    : helloWithAnimal === 'kitty' ? '🐱'
    : ''
    
   return emoji 
 }

 export default (commandTree: Registrar) => {
   commandTree.listen('/hello', doHello())
 }

```

Or perhaps we want to extract optional arguments, e.g. `hello --animal kitty` should respond with 🐱, `hello --animal puppy` should respond with 🐶.

```typescript
import { Arguments, Registrar } from '@kui-shell/core'

const doHello = () => (args: Arguments) => {
  const helloWithAnimal = args.parsedOptions.animal
   
  const emoji = !helloWithAnimal ? '😉'
    : helloWithAnimal === 'kitty' ? '🐱'
    : helloWithAnimal === 'puppy' ? '🐶'
    : ''
  return emoji 
 }

 export default (commandTree: Registrar) => {
  commandTree.listen('/hello', doHello())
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

In this example, we want the command 'hello world --animal dog' shows an emoji 🐶 in sidecar mode.

```typescript
import { Arguments, Registrar, MultiModalResponse, ParsedOptions } from '@kui-shell/core'

 const dogInSidecar: MultiModalResponse = {
   metadata: { name: 'puppy' },
   kind: 'animal',
   modes: [{
     mode: 'hello-puppy',
     label: 'Hello Puppy!',
     content: '🐶',
     contentType: 'text/markdown'
   }]
 }

 interface Options extends ParsedOptions {
   animal: string
   count: number
 }

 // Arguments accepts an optional type argument that
 // allows you to define the types of your optional arguments
 const doHello = () => (args: Arguments<Options>) => {
   const helloWithAnimal = args.argvNoOptions[1] || args.parsedOptions.animal

   return !helloWithAnimal ? '😉'
    : helloWithAnimal === 'kitty' ? '🐱'
    : helloWithAnimal === 'puppy' ? dogInSidecar
    : ''
 }

 export default (commandTree: Registrar) => {
   commandTree.listen('/hello', doHello())
 }

```

We can also decorate the sidecar toolbar to have a button that present a 🐱 in repl.

``` typescript
 export default {
   when: (resource) => {
     return resource.kind === 'animal' && resource.metadata.name === 'puppy'
   },
   mode: {
     mode: 'hello-kitty',
     label: 'Show Cat',
     kind: 'drilldown' as const,
     command: () => {
       return `hello kitty`
     }
   }
 }

```

*Next Step*: 
- [Enhance Kubectl Plugin with Sidecar Modes](https://github.com/IBM/kui/wiki/Separation-of-Concerns:-Resource-Decoration#example)

- Learn more about [Resources](https://github.com/IBM/kui/wiki/Resources)
