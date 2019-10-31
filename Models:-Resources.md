Kui commands may respond with a model that represents a Resource. Optionally, commands can offer a set of Views over this resource.

## Resource Model

Kui adopts the resource schema of Kubernetes for its base resource form:

```typescript
interface MetadataBearing {
  kind: string
  metadata: {
    name: string
    namespace?: string
  }
}
```

For example, a command might return a Kubernetes-like resource model:
```typescript
listen('/get', () => ({
  kind: 'neutron',
  metadata: {
    name: 'magnetar'
  }
}))
```

Such a response, on its own, is consumable by other commands, but does not have an associated view. That is, Kui does not know how to view random data structures; it needs some help from plugin developers as to the way to cast a resource model into a view.

# Views over Resources

A Kui command response can be the intersection of the resource's metadata with an optional specification of how to present that resource. Kui terms this intersection as a "multi-modal response", because the response offers both a resource model and one or more "modes" of viewing that resource:

```typescript
// a response is some type of metadata-bearing resource, optionally combined with views over it
type MultiModalResponse<T extends MetadataBearing> = T & View<T>
```

The view part of a resource is one or more `Mode`, and zero or more `Button`. Modes allow users to switch between orthogonal visual interpretations; each mode will, as of this writing, be rendered as graphical tab. Buttons allow users to request operations against that resource.

```typescript
interface View {
  modes: Mode[]
  buttons?: Button[]
}

Each mode is defined by a `Label`, some `Content`, and optional `Traits` for advanced use.

```typescript
interface Mode = Label & Content & Traits
```

## Example

Let's update the above example, extending a bare Resource to a MultiModalResponse:

```typescript
listen('/get', () => ({
  kind: 'neutron',
  metadata: {
    name: 'magnetar'
  },
  modes: [
  ]
}))
```
