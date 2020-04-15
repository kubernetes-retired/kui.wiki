Kui Provides a fully-featured terminal. In response to certain commands, Kui augments the basic ASCII art presented by those commands with graphics.

- [Basic Layout](#basic-layout)
- [Commands Response](#command-response)

## Basic Layout

The UI of Terminal is divided into `Command Blocks`. Each of the Command Block contains `Command Input` and `Output`.

![](https://github.com/myan9/kui/blob/wiki_image/docs/example/images/terminal2.png?raw=true)

## Command Response
If your command handler returns one the following data types, it will be rendered in the Kui Terminal view: `string`, `boolean`, and [`Table`](https://github.com/IBM/kui/blob/master/packages/core/src/webapp/models/table.ts). More complex data types can be presented in custom views, see [Commands that Interact with Views](). For example, Kui includes a Sidecar view component, some examples of which are shown on the [top page](https://github.com/IBM/kui/wiki/). This page focuses on command handlers that are intended to be presented in the Terminal.

#### Option 1: Return a string to terminal
```typescript
export const printString = () => 'Hello!'
```

#### Option 2: Return a boolean to terminal
```typescript
export const printOK = () => true
```

#### Option 3: Return a Table to terminal
To render a table in terminal, your command handler will return a [Table](https://github.com/IBM/kui/blob/master/packages/core/src/webapp/models/table.ts) model. Kui then visualizes the table for you using a built-in view. This built-in view uses the [Carbon Components](https://www.carbondesignsystem.com) library. Here's an example of returning a 2x2 Table:

```typescript
import { Table } from '@kui-shell/core'

// shown in image labed B
export const printTable = (): Table => ({
  header: { name: 'Column1', attributes: [{ value: 'Column2' }]},
  body: [
    { name: 'Row1Column1', attributes: [{ value: 'Row1Column2' }]},
    { name: 'Row2Column1', attributes: [{ value: 'Row2Column2' }]}
  ]
})
```