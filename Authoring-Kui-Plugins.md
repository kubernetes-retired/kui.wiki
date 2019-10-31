# Plugin Roles

Kui plugins can serve a number of roles:

1. add new **Commands** that take **Arguments**, fetch data, and respond with a **Resource** [Link](#adding-commands)
2. decorate Resources fetched by other commands (even those in other plugins) [Link](#decorating-resources)
3. provide APIs to other plugins [Link](#providing-apis)

# Adding Commands

A plugin may offer a new command structure to users. For example, if you wish for Kui to respond to the command `hello` with the string "world", your plugin can **listen** and respond:

```typescript
import { Commands } from '@kui-shell/core'

export default ({ listen }: Commands.Registrar) => {
  listen('/hello', () => 'world')
}
```

If Kui finds a file named `plugin.js` in either the top level of your plugin, or under `dist/plugin.js`, it will automatically process the default export of this file, and register your command handlers.

## Command Arguments
In this simple example, the command handler takes no arguments. In general, commands will! In this second example, we want `hello2 nebula` to respond with the string "hello nebula"

```typescript
  listen('/hello2', ({ argvNoOptions }) => `hello ${argvNoOptions[1]})
}
```

Or perhaps we want to extract optional arguments, e.g. `hello3 nebula --which orion` should respond with "hello orion nebula"

```typescript
  listen('/hello3', ({ argvNoOptions, parsedOptions }) => `hello ${parsedOptions.maybe || ''} ${argvNoOptions[1]})
}
```

## Command Responses

Commands may respond with the following data types:
* strings, as shown in the examples so far
* pre-rendered HTML
* a [**Table**](https://github.com/IBM/kui/wiki/Models:-Table) model
* a [**Resource**](https://github.com/IBM/kui/wiki/Models:-Resources) model

In all cases except the last, Kui will print the response immediately below the current command prompt -- i.e. it will behave like a normal terminal. If your command responds with a Resource model, Kui will instead open a sidecar and display the resource model in that side panel.

# Decorating Resources

# Providing APIs to other Plugins

In some cases, it is helpful to export a programmatic API for consumption by other plugins. If your plugin defines a `main` field in its package.json, you can, in the normal NodeJS way, export your API.