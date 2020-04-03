# Getting Started

To get started with developing and extending Kui, first clone and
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
* [Where to put your code?](https://github.com/IBM/kui/wiki/Where-to-put-your-code%3F) 
* [How to offer a new command?](https://github.com/IBM/kui/wiki/Commands)
* [How to offer a new view?](https://github.com/IBM/kui/wiki/Separation-of-Concerns:-Resource-Decoration)
* [How to build and deploy a release?](https://github.com/IBM/kui/wiki/Building-a-distribution)

# Advanced Topic
* Building an external client
