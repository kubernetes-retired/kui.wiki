In Kui, a View listens for command completion events, and present the models returned by those commands. Currently, Kui has three built-in Views: [`Terminal`](https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Terminal), `TopNavSidecar` and `LeftNavSidecar`. This page focuses on the two built-in Sidecar Views.

- [TopNavSidecar](###https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Sidecar#topnavsidecar)
- [LeftNavSidecar](##https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Sidecar#leftnavsidecar)

> Comon Soon: Kui also allows you link a custom View with commands executed in the Terminal.

## TopNavSidecar

The TopNavSidecar is designed to present tab-structured content. It allows commands to fetch data, parcel the data into one or more tabs, and then pass this model on for subsequent rendering in the TopNavSidecar view. It also allows for the view to be given a multi-part title, and to have buttons that can operate on the resource represented by this data.

- [Basic Layout](###Basic-Layout-of-TopNavSidecar)
- [Commands Response](###Command-Response-of-TopNavSidecar)

### Basic Layout of TopNavSidecar

The UI of TopNavSidecar is divided into three areas:

- **Title Bar**: Displays the kind and descriptive metadata of the resource with [Breadcrumb](https://www.carbondesignsystem.com/components/breadcrumb/code). The Breadcrumb item may have onclick handler, which allows you to quickly browse resources in related contexts. 
- **Tab**: Allows you to switch between different views.    
- **Tab Content**: 
    - **Toolbar**: Contains information about the resource you view and files you edit. Also contains buttons that allows you to perform action that are related to the resource.
    - **Content**: The main area to view your resource. You can also edit your files with the built-in [Monaco Editor](https://microsoft.github.io/monaco-editor/) support of Kui. 


![](https://github.com/myan9/kui/blob/wiki_image/docs/example/images/yaml-tab5.png?raw=true)


### Command Response of TopNavSidecar

When a command execution completes, Kui will broadcast an even that signifies and describes the command response. The TopNavSidecar listens for command responses of type [`MultiModalResponse`](https://github.com/IBM/kui/blob/master/packages/core/src/models/mmr/types.ts), and renders them.

> Coming Soon: Using the Kui EventBus

#### Example of MultiModalResponse


```typescript
import { MultiModalResponse } from '@kui-shell/core'

/** A no-argument Command Handler */
function printCatInTopNavSidecar(): MultiModalResponse {
  kind: 'American Shorthair', // shown in the image labeled A
  metadata: {
     name: 'tumble', // shown in A
     namespace: 'orange cat' // shown in A
  }, 
  modes: [
    {
      mode: 'Yaml Tab', // shown in B
      content: 'kind: Aerican Shorthair\nmetadata:...', // shown in D
      contentType: 'yaml'
    },
    {
      mode: 'Markdown Tab', // shown in B
      content: markdownContent, // shown in D
      contentType: 'text/markdown'
    },
    {
      mode: 'React Tab', // shown in B
      react: reactContent() // shown in D
    }
  ],
  buttons: [
    { mode: 'show dog', command: 'hello dog', kind: 'drilldown' }, // shown in E
    { mode: 'catnav', command: 'hello catnav', kind: 'drilldown' } // shown in E
  ]
}

```

In this example code, `printCatInTopNavSidecar` is a Kui Command Handler that happens to take no arguments. For more information on Command Handlers, how they can consume required and optional parameters, and how to link your handler to a particular command-line string, consult the [Kui Command Documentation](https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Terminal#command-handler-and-response).

## LeftNavSidecar
The LeftNavSidecar is a Sidecar variant that optimizes layout for a hierarchical presentation. Just as [TopNavSidecar]() allows commands to fetch data and parcel the data into tabs, LeftNavSidecar allows commands to parcel the data into one or more menus, and then pass this model on for subsequent rendering in the LeftNavSidecar view.

- [Basic Layout](###Basic-Layout-of-LeftnavSidecar)
- [Commands Response](###Command-Response-of-LeftnavSidecar)

### Basic Layout of LeftNavSidecar

The UI of LeftNavSidecar is divided into four areas:

- **Title Bar**: Displays the title of a command response with breadcrumb navigation - signifying where the current response is within a hierachical context.
- **Menus**: Each menu contains one or items, associating with a menu title for you to switch between different contexts.
- **Content**: The main area to view the content of each menu item. 
- **Links**: Links to related commands, or external page.


![](https://github.com/myan9/kui/blob/wiki_image/docs/example/images/catnav5.png?raw=true)


### Command Response of LeftNavSidecar

When a command execution completes, Kui will broadcast an event that signifies and describes the command response. The LeftNavSidecar listens for command responses of type [`NavResponse`](https://github.com/IBM/kui/blob/master/packages/core/src/models/NavResponse.ts), and renders them.

> Coming Soon: Using the Kui EventBus

#### Example of NavResponse


```typescript
import { NavResponse } from '@kui-shell/core'

/** A no-argument Command Handler */
function printCatInLeftNavSidecar(): NavResponse {
  apiVersion: 'kui-shell/v1',
  kind: 'NavResponse',
  breadcrumbs: [{ label: 'Animal' }, { label: 'cat', command: 'hello cat' }], // shown in image labeled A
  menus:[
    {
      label: 'Sweet', // shown in E
      items: [
        {
          mode: '😻', // show in F
          content: '### Hello!\n ...', // shown in C
          contentType: 'text/markdown'
        },
        {
          mode: '😺',
          react: reactContent()
        }
      ]
    },
    {
      label: 'Crazy',
      items: [
        {
          mode: '🙀',
          content: 'kind: Aerican Shorthair\nmetadata:...',
          contentType: 'yaml'
        },
        {
          mode: '🙀',
          react: reactContent()
        }
      ]
    }
  ],
  links: [
    { label: 'See 🐶', command: 'hello dog' },
    { label: 'Buy 🧀', href: 'https://github.com/IBM/kui' }
  ]
}

```

In this example code, `printCatInLeftNavSidecar` is a Kui Command Handler that happens to take no arguments. For more information on Command Handlers, how they can consume required and optional parameters, and how to link your handler to a particular command-line string, consult the [Kui Command Documentation](https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Terminal#command-handler-and-response).