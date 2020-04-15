# Getting Started

First clone and build the code, and initiate a watcher. The watcher will recompile and reload any open Kui windows whenever you edit and save source files. This includes changes to TypeScript, CSS, and SCSS source files.

```sh
git clone git@github.com:IBM/kui.git
cd kui && npm ci && npm start
```

To verify your installation, try `npm run open`. You should see a Kui window open and present you with a prompt. Issue a command, such as `ls`, and click on the links in the table. Clicking on a JSON or YAML file should display the contents in an editor in the Kui **Sidecar**.

# Approaches for Enhancing Kui

Currently, there are four ways to enhance Kui:

<table align="center">
    <tr>
        <td align="left" valign="top"><h4>Option 1: Directing Command Output to the Terminal</h4><p>Kui Provides a fully-featured terminal. In response to certain commands, Kui augments the basic ASCII art presented by those commands with graphics.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/AnimalApp/plugins/plugin-example/src/commands/hello-cat-dog-terminal.ts#L19-L25">Source</a> | <a href="https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Terminal">Read more</a></p></td>
        <td align="left" valign="top" width="425px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-terminal.gif?raw=true" alt="terminal-oriented commands">    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 2: Directing Command Output to the Sidecar</h4><p>Your commands can fetch structured information, organize it into one or more tabs. Kui presents tab-structured content in the <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Sidecar/TopNavSidecar.tsx">TopNavSidecar</a>.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/AnimalApp/plugins/plugin-example/src/commands/hello-sidecat.ts#L20-L35">Source</a> | <a href="https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Sidecar">Read more</a></p></td>
        <td align="left" valign="top" width="425px"><img src="https://lh3.googleusercontent.com/Z_veoWjWRrKsh3YNliybyBn538t3lNRpmfqeFNlx1Yo9kbmpAdPZpmFArXkH4-Tr9p09YanoPA_SAY6OoP7expGU62HF7-Y7-DuhP4RASOZukqTfBaZ-0OTrSvWq8C3LlmoGIX6wFmk=w800-h412-no" alt="left-nav-sidecar-oriented commands"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 3: Directing Command Output to the Alternate Sidecar</h4><p>The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Sidecar/LeftNavSidecar.tsx">LeftNavSidecar</a> is a Sidecar variant that optimizes layout for a hierarchical presentation. It also uses a narrower sidecar than the TopNavSidecar.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/AnimalApp/plugins/plugin-example/src/commands/hello-catnav.ts#L20-L58">Source</a> | <a href="https://github.com/IBM/kui/wiki/Commands-that-Interact-with-Sidecar">Read more</a></p></td>
        <td align="left" valign="top" width="425px"><img src="https://lh3.googleusercontent.com/jTK9PYeRJhHph13-lt28vO5rktkVEtxfONKD0aamoevWCg6bfrucz14uwqZBZWrWbkr5G4FwkdcmAuIhHi3HCWTiEk7NX6rmHsiyZM4zNVzLlU5DdXDLtmW7LgFcOq48hOYtodEXNIA=w800-h412-no" alt="left-nav-sidecar-oriented commands"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 4a: Custom Layout</h4><p>This image shows a custom layout used to support Kui in Popup mode. This client 1) does not include a UI for switching tabs, 2) places the command input as a StatusStripe widget, and 3) uses the Terminal only for presenting command output.</p><p><a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Popup.tsx">Source</p></td>
        <td align="left" valign="top" width="425px"><img src="https://lh3.googleusercontent.com/iuSRJ59jwBjrHQZpBQu0JS3t5DR9OcHSjlGXP3OcRt8-gPEiqk5czzdXe2G1Is7DGRu9gQc3F3DSfGLhDWj7hV8DRbTe5_nkbKf_nYBTUlhlFZOWuRnHHxsRYhsFvUt7-sG10Ea4Zpg=w748-h450-no" alt="status-stripe-widgets"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 4b: Status Stripe Widgets</h4><p>The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Kui.tsx"><code>&lt;Kui/&gt;</code></a> React component allows for some customization without having to go fully custom. You may instantiate it with your own  <a href="https://github.com/IBM/kui/tree/master/plugins/plugin-client-common/src/components/StatusStripe">StatusStripe</a> widgets. This image shows two widgets that, when clicked, execute a terminal command.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/AnimalApp/plugins/plugin-example/src/view/CatDogWidget.tsx">Source</a></td>
        <td align="left" valign="top" width="425px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-status-stripe.gif?raw=true" alt="status-stripe-widgets"></td>    </tr>
</table>

## Other Examples

- The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-default/src/index.tsx#L34-L45">default client</a> places five widgets in the StatusStripe.

# Next Steps

- Customize the overall layout of the UI. [Coming Soon]. For the first three enhancement options, this is an optional step. Only consider this if you have a need to customize the layout of the client.
- [Build and deploy a production release](https://github.com/IBM/kui/wiki/Building-for-Production). You may build and distribute your own version of Kui as either a set of double-clickable platform-local applications, or as a hosted service.