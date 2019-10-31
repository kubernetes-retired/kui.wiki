Kui commands may respond with a model that represents a Resource. Kui adopts the resource schema of Kubernetes for its base resource form:

```typescript
interface MetadataBearing {
  kind: string
  metadata: {
    name: string
    namespace?: string
  }
}
```

A Kui command response is the union of the resource's metadata and an optional specification of how to present that resource. Kui schematizes the view intents as *modes*. Each mode offers a way to view a given resource, and is defined by a Label, some Content, and optional traits for advanced use.

```typescript
interface Mode = Label & Content & Traits
```

The view part of a resource is one or more Modes, and zero or more Buttons:
```typescript
interface View {
  modes: Mode[]
  buttons?: Button[]
}

Combining these, a Kui command can return the union of a resource and a view:
```typescript
type MultiModalResponse<T extends MetadataBearing> = T & View
```
