Kui Views can listen to command response and present them. Currently, Kui has three built-in Views: [`Terminal`](https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Terminal), `TopNavSidecar` and `LeftNavSidecar`. Kui also allows you to create custom views to link View with Terminal. This page focuses on the two built-in Sidecar Views. 

- [TopNavSidecar](##TopNavSidecar)
- [LeftNavSidecar](##LeftNavSidecar) (coming soon)

## TopNavSidecar
- [Basic Layout](###Basic-Layout)
- [Commands Response](###Command-Response)

### Basic Layout
TopNavSidecar is optimal to present tab-structured content. The UI of TopNavSidecar is divided into three areas:

- **Title Bar**: Displays the kind and descriptive metadata of the resource with [Breadcrumb](https://www.carbondesignsystem.com/components/breadcrumb/code). The Breadcrumb item may have onclick handler, which allows you to quickly browse resources in related contexts. 
- **Tab**: Allows you to switch between different views.    
- **Tab Content**: 
    - **Toolbar**: Contains information about the resource you view and files you edit. Also contains buttons that allows you to perform action that are related to the resource.
    - **Content**: The main area to view your resource. You can also edit your files with the built-in [Monaco Editor](https://microsoft.github.io/monaco-editor/) support of Kui. 


![](https://github.com/myan9/kui/blob/wiki_image/docs/example/images/sidecat-view.png?raw=true)


### Command Response

When a command execution completes, Kui EventBus will broadcast the command response. If the command response type is [MultiModalResponse](https://github.com/IBM/kui/blob/master/packages/core/src/models/mmr/types.ts), Kui will open the TopNavSidecar and present it.


#### Example of MultiModalResponse


```typescript
import { MultiModalResponse } from '@kui-shell/core'

const printCatInTopNavSidecar = (): MultiModalResponse => {
  kind: 'American Shorthair', // shown in the image labeled A
  metadata: {
     name: 'tumble', // shown in A
     namespace: 'orange cat' // shown in A
  }, 
  modes: [
    {
      mode: 'Markdown Tab', // shown in B
      content: 
        '### Hello!\n #### **Kui** is a platform for enhancing the terminal experience with visualizations.\n\n ![](images/cat.png)', // shown in D
      contentType: 'text/markdown'
    },
    {
      mode: 'React Tab', // shown in B
      react: reactContent() // shown in D
    }
  ],
  buttons: [
    { mode: 'show dog', command: 'hello dog', kind: 'drilldown' }, // shown in C
    { mode: 'catnav', command: 'hello catnav', kind: 'drilldown' } // shown in C
  ]
}
```

In the example above, `printCatInTopNavSidecar` is a command handler which can be routed to a command-line string. Read [previous section](https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Terminal#command-handler-and-response) for details.