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

Currently, there are four ways of enhancing Kui:

<table align="center">
    <tr>
        <td align="left"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-terminal.gif" alt="terminal-oriented commands">
        <td align="left"> Kui Provides a fully-featured terminal. In response to certain commands, Kui augments the basic ASCII art presented by those commands with graphics.</td>
    </tr>
    <tr>
        <td align="left"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-sidecat.jpg" alt="left-nav-sidecar-oriented commands"></td>
        <td align="left">Kui presents structural information in a top-nav sidecar. You can piece out and organize information into multiple tabs and navigate between them.</td>
    </tr>
    <tr>
        <td align="left"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-catnav.jpg" alt="left-nav-sidecar-oriented commands"></td>
        <td align="left">Left-nav sidecar is a variant of the top-nav sidecar. It contains secondary navigation and optimizes for hierarchical information that has different contexts.</td>
    </tr>
    <tr>
        <td align="left"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-status-stripe.gif" alt="status-stripe-widgets"></td>
        <td align="left">Status stripe at the bottom gives you additional  context-specific indicators and quick access to commands when you need them.</td>
    </tr>
</table>

# Advanced Topics

- [How do I build and deploy a production release?](https://github.com/IBM/kui/wiki/Building-for-Production) You may build and distribute your own version of Kui as either a set of double-clickable platform-local applications, or as a hosted service.