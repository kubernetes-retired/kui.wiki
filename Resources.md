Kui commands may respond with a model that represents a [**Resource**](#resource-model). For example, a command `kubectl get pod myPod` can fetch and return the Kubernetes model for that named resource. Optionally, commands can choose to offer a set of [**Views**](#views-over-resources) over this resource. Continuing the Kubernetes example, one may desire to display a graphical summary of the specification or state of that resource.

# The Resource Model

Kui adopts the resource schema of Kubernetes for its base resource form:

```typescript
interface MetadataBearing {
  kind: string
  metadata: {    name: string
    namespace?: string
  }
}
```

For example, a command might return a Kubernetes-like resource model:
```typescript
listen('/get', () => ({ kind: 'neutron', metadata: { name: 'magnetar' }}))
```

Such a response, on its own, is consumable by other commands, but does not have an associated view. Kui does not know how to give meaningful views over random data structures; it needs some help from plugin developers as to the way to cast a resource model into a view.

# Views over Resources

A Kui command response can be the intersection of the resource's metadata with an optional specification of how to present that resource. Kui terms this intersection a [**MultiModalResponse**](#multi-modal-response), because it offers both a resource model and one or more "modes" of viewing that resource:

<a name="multi-modal-response"></a>
```typescript
// a command response may be the combination of some type of Metadata
// that describes the resource and Views over it
type MultiModalResponse<R extends MetadataBearing> = R & View<R>
```

The view part of a resource is one or more `Mode`, and zero or more `Button`. Modes allow users to switch between orthogonal visual interpretations; each mode will, as of this writing, be rendered as graphical tab. Buttons allow users to request operations against that resource:
```typescript
interface View {
  modes: Mode[]
  buttons?: Button[]
}
```

## Modes
Each mode is defined by a `Label`, some `Content`, and optional `Traits` for advanced use:
```typescript
interface Mode = Label & Content & Traits
```

For example:
```typescript
const myMode: Mode = {
  // this is the Label part
  mode: 'summary',
  label: i18n.t('Summary'),

  // this is the Content part
  content: 'Filler...'

  // this is an optional Trait
  order: -1 // <-- place this mode first
}
```

## Supported Content Types

The content offered by a Mode is either simple "scalar" content such as strings, a pre-rendered HTML DOM, or a [**Table**](https://github.com/IBM/kui/wiki/Tables); or it is a function that produces such content:
```typescript
type Content<R extends MetadataBearing> = Scalar | ContentProducer<R>

type ScalarType = Simple | Typed | Table
type Scalar = ScalarType | PromiseLike<ScalarType>

interface Simple {
  content: string | HTMLElement
}

interface Typed {
  content: string
  contentType: 'yaml', 'text/markdown', 'text/html'
}

// a function that produces Content
type ContentProducer<R extends MetadataBearing> = (ctx: Tab, resource: R) => Scalar
```

## Example

Let's update the above example, extending a bare Resource to a MultiModalResponse. In this example, we present a resource with one mode. This mode uses a function that dumps the resource to a YAML-formatted string, and tells Kui to interpret that string as 'yaml'.

```typescript
import { safeDump } from 'js-yaml'

// our command handler
const doGet = () => ({
  kind: 'neutron',
  metadata: {
    name: 'magnetar'
  },
  modes: [{
    mode: 'raw',
    content: (_, resource) => ({
      content: safeDump(resource),
      contentType: 'yaml'
    })
  }]
})
```

## Separating Resources and Views

So far, we have shown how to generate responses that combine Resources and Views. In some cases, this is good enough. Generally, you may find that better code results from separating the two. This separation of code into **resource-producing logic** versus **view-decorating logic**, also allows the two to be hosted by different plugins.

In Kui, a plugin can register this mapping at initialization time. Kui will automatically associate the anticipated view modes with command responses.

*Next Step*: Learn more about [Resource Decoration](https://github.com/IBM/kui/wiki/Separation-of-Concerns:-Resource-Decoration)