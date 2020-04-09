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

# Approaches for Enhancing Kui

| Terminal        | TopNav Sidecar      |
| :-------------: |:-------------------:|
| <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/hello-cat-dog-terminal.gif" width="350">      | <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/sidecat-big.jpg" width="400" > |

| Status Stripe        | LeftNav Sidecar      |
| :-------------: |:-------------------:|
| <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/cat-dog-status-stripe1.gif" width="350" >      | <img src="https://github.com/myan9/kui/blob/wiki/docs/wiki/images/catnav.jpg" width="400" > |


# Advanced
[How to build and deploy a release?](https://github.com/IBM/kui/wiki/Building-a-distribution)