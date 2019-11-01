Kui allows you to divide your code into **resource-producing logic** versus **view-decorating logic**. This can lead to better code quality, and also allows the two aspects of logic to be hosted by different plugins. Refer [here](https://github.com/IBM/kui/wiki/Resources) for the details of definine resources and views. This section covers how to separate the two.

In Kui, a plugin can register this mapping at initialization time. If Kui finds a find `preload.js` or `dist/preload.js`, it will invoke the default export of that file, and automatically associate the anticipated view modes with command responses.

# Mode Registration

A plugin can register modes. A **Mode Registration** is a filter `when`, which identifies the subset of resources that this mode should decorate, and a [**Mode**](https://github.com/IBM/kui/wiki/Resources#modes) definition.

## Example
```typescript
import { ResourceWithMetadata } from '@kui-shell/core/api/models'
import { registerMode } from '@kui-shell/core/api/registrars'
import { KubeResource, isKubeResource } from '@kui-shell/plugin-kubeui'

/** the when filter definition */
function hasLastApplied(resource: ResourceWithMetadata) {
  return isKubeResource(resource) &&
    resource.metadata.annotations['kubectl.kubernetes.io/last-applied-configuration'] !== undefined
}

/** the mode definition */
const lastApplied = {
  mode: 'last applied',
  content: (_, resource: KubeResource): KubeResource => {
    return JSON.parse(resource.metadata.annotations['kubectl.kubernetes.io/last-applied-configuration'])
  }
}

/** the default export that registers our mode */
export default () => {
  registerMode({
    when: hasLastApplied, // <-- the filter part
    mode: lastApplied
  })
}
```