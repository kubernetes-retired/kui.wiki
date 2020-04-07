# Getting Started

To get started, first clone and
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

# Contributing
There are many ways in which you can enhance Kui, for example:

| Commands        | Sidecar Modes     |
| :-------------: |:-------------:|
| <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/hello-in-repl.png" width=200>      |  <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/dog-in-sidecar.png" width=200>  |  <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/status-stripe2.png" width=200>  |
| [Decorate command response in Repl](https://github.com/IBM/kui/wiki/Commands) | [Decorate Commands Response with Sidecar Modes](https://github.com/IBM/kui/wiki/Commands#command-responses) | 

# Advanced
[How to build and deploy a release?](https://github.com/IBM/kui/wiki/Building-a-distribution)