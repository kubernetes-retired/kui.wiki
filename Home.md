# Getting Started

First clone and build the code, and initiate a watcher. The watcher will recompile and reload any open Kui windows whenever you edit and save source files. This includes changes to TypeScript, CSS, and SCSS source files.

```sh
git clone git@github.com:IBM/kui.git
cd kui && npm ci
npm run watch
```

To verify your installation, try `npm run open`. You should see a Kui window open and present you with a prompt. Issue a command, such as `ls`, and click on the links in the table. Clicking on a JSON or YAML file should display the contents in an editor in the Kui **Sidecar**.

# Approaches for Enhancing Kui

Currently, there are four ways to enhance Kui:

<table align="center">
    <tr>
        <td align="left" valign="top"><h4>Option 1: Directing Command Output to the Terminal</h4><p>Kui Provides a fully-featured terminal. In response to certain commands, Kui augments the basic ASCII art presented by those commands with graphics.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/plugin-example/src/commands/hello-cat-dog-terminal.ts#L19-L25">Source</a></p></td>
        <td align="left" valign="top" width="450px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-terminal.gif" alt="terminal-oriented commands">    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 2: Directing Command Output to the Sidecar</h4><p>Your commands can fetch structured information, organize it into one or more tabs. Kui presents tab-structured content in the <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Sidecar/TopNavSidecar.tsx">TopNavSidecar</a>.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/plugin-example/src/commands/hello-sidecat.ts#L20-L35">Source</a></p></td>
        <td align="left" valign="top" width="450px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-sidecat.jpg" alt="left-nav-sidecar-oriented commands"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 3: Directing Command Output to the Navigational Sidecar</h4><p>The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Sidecar/LeftNavSidecar.tsx">LeftNavSidecar</a> is a Sidecar variant that optimizes layout for a hierarchical presentation. It also uses a narrower sidecar than the TopNavSidecar.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/plugin-example/src/commands/hello-catnav.ts#L20-L58">Source</a></p></td>
        <td align="left" valign="top" width="450px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-catnav.jpg" alt="left-nav-sidecar-oriented commands"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 4: Status Stripe Contributions</h4>The Kui <a href="https://github.com/IBM/kui/tree/master/plugins/plugin-client-common/src/components/StatusStripe">StatusStripe</a> is the row of buttons at the bottom of the window. You may add buttons or small utilization or status indicators. This image shows two widgets that, when clicked, execute a terminal command.</td>
        <td align="left" valign="top" width="450px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-status-stripe.gif" alt="status-stripe-widgets"></td>    </tr>
</table>

# Next Steps

- Customize the overall layout of the UI. [Coming Soon]. For the first three enhancement options, this is an optional step. Only consider this if you have a need to customize the layout of the client.
- [Build and deploy a production release](https://github.com/IBM/kui/wiki/Building-for-Production). You may build and distribute your own version of Kui as either a set of double-clickable platform-local applications, or as a hosted service.