Kui plugins can serve a number of roles:

1. [Add new **Commands**](https://github.com/IBM/kui/wiki/Commands) that take **Arguments**, fetch data, and respond with a [**Resource**](https://github.com/IBM/kui/wiki/Models:-Resources)
2. [Decorate Resources](https://github.com/IBM/kui/wiki/Decorate) fetched by other commands (even those in other plugins) [Link](#decorating-resources)
3. provide APIs to other plugins [Link](#providing-apis)

# Providing APIs to other Plugins

In some cases, it is helpful to export a programmatic API for consumption by other plugins. If your plugin defines a `main` field in its package.json, you can, in the normal NodeJS way, export your API.