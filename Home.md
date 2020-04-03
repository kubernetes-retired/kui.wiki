# Getting Started

This wiki is the main source of documentation for developers developing and extending Kui. To get started, first clone and
build the code, and initiate a webpack watcher:

```bash
git clone git@github.com:IBM/kui.git
export PATH=$PWD/kui/bin:$PATH
cd kui && npm ci
npm run watch
```

To verify your watcher, you can launch an electron client via `npm run open`. You should then be able to issue e.g. filesystem command ssuch
as `ls`, and click on the links in the table. Clicking on a JSON or
YAML file should display the contents in an editor in the sidecar.

# Next Steps
* [Where to put your command?](https://github.com/IBM/kui/wiki/code-structure)
* [How to offer a new command?](https://github.com/IBM/kui/wiki/Commands)
* [How to offer a new view?](https://github.com/IBM/kui/wiki/Separation-of-Concerns:-Resource-Decoration)
* [How to build and deploy a release?](https://github.com/IBM/kui/wiki/Building-a-distribution)
