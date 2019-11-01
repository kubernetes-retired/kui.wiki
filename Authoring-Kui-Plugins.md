Kui plugins can serve a number of roles:

1. [Add new **Commands**](https://github.com/IBM/kui/wiki/Commands) that take **Arguments**, fetch data, and respond with a [**Resource**](https://github.com/IBM/kui/wiki/Models:-Resources)
2. [**Decorate**](https://github.com/IBM/kui/wiki/Separation-of-Concerns:-Resource-Decoration) resources fetched by other commands (even those in other plugins)
3. [Provide APIs](https://github.com/IBM/kui/wiki/_Advanced#providing-apis-to-other-plugins) to other plugins

By convention, these three aspects of a plugin should be authored in three source files: `plugin.js`, `preload.js`, and `index.js`, respectively.

For those eager to start coding, we recommend starting with a plugin **Starter Kit** 👉