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
        <td align="left" valign="top" width="425px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-terminal.gif" alt="terminal-oriented commands">    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 2: Directing Command Output to the Sidecar</h4><p>Your commands can fetch structured information, organize it into one or more tabs. Kui presents tab-structured content in the <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Sidecar/TopNavSidecar.tsx">TopNavSidecar</a>.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/plugin-example/src/commands/hello-sidecat.ts#L20-L35">Source</a></p></td>
        <td align="left" valign="top" width="425px"><img src="https://lh3.googleusercontent.com/lBJjRSpT2PmM4tm1eJ-5W92RdQcMdaZCBefysP-w1tefguNdWPMaiHx61SNljN4HGymvv4rD-j1YIQwj79uMUVM_f-yGZOumMOSR9TB9Yv5PJOfn7O0koD-5vDg_THvSdztBgGzKfop5t4BBDBqyqCoUMe-lWWdUGr5Snpt1WgRnladvLYxYgBqbcgr-7YVtGT9A21EV48S8TvzvbF-8cdR3pqtgIXkJH2rnJnjH86V0m_9sNd8UK29B9zBZP8mDV1GPxM9tSgctijXSnwEQrI7dGXZdNY41-joYrA3_nUTtqSQPgzWJ0jIrNWJgDFmLbPhXGZFP_s6XaLL5js0r5X5w0Lj681vLgSUpZhTdruXrhMxlt4PudOzerfjLIobJFn4psvgk1449qS71ZLFcIPaAwDofb7sumHRNH7iN_UU9Jd_2WTBB4Xuy8yd73K0LqHLoU42DfJr05buXIgSwBFiAxqwzdj8jNdr-I3H1hXV10Q8nScMi4LFUnmYVF5M7Lfvb3gt9j0qLXsZbZXBt1wuBz9wEueh5rWKud_FLCTw_YnWdwiXyx4jsKCZf0kXkkXOur7TrTsWiOffcdYuyklxBJHIv5ZYEadrVZzR7i7RHA27Y8RSbo5PXsqTZBWDalvQv_-qK9OLQ79sixwGaRNIurDHPAXK08rU1led5FYVFjzdlIKbRZGuaXmxrSqw=w800-h412-no" alt="left-nav-sidecar-oriented commands"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 3: Directing Command Output to the Alternate Sidecar</h4><p>The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Sidecar/LeftNavSidecar.tsx">LeftNavSidecar</a> is a Sidecar variant that optimizes layout for a hierarchical presentation. It also uses a narrower sidecar than the TopNavSidecar.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/plugin-example/src/commands/hello-catnav.ts#L20-L58">Source</a></p></td>
        <td align="left" valign="top" width="425px"><img src="https://lh3.googleusercontent.com/d70G1E_t-dO3-13rn-OVCpXKcTq3inzLgB2vSZaNsdbIEXjP7hf_5NllZAqymJp8VVZ-8omaxpiyqAxwJTnR8QZmUlsZEumN1CyvNgqDpRrUOYSkuwf3ndJWGZpVB98t206Hmi7L1-ELrTUSDjBSe5ZiSTdSvIwjsUiMyQRpA6caDTyIXuKt4687gVTbuI5J_QsWG6ibHBL2qgcHcGv6usiBmRhSVW8_ziLQJcDuIRtmS5rFUpzrkAWvRMyq4cAUy-7fmqs_9XuMKgwQUqCRvvfwlSJkdLZPfXxibnYsJYN6iNK5keKtvvInaE8n8K9LPtMLgbhTYj8XFs2sxxsWWOTkPyu1mPjQTpolXAz5cLGlQ0PAfAcLOEiUVBADcCjiCd-hCKg7RYQ6CJTBYdj1kg4DO6aYnoGS9l5Hm7A5eAjaIdksUNUs4OqNn56bhI_Q-ioBj6H6qq3oiO73kzbgHvaKrt0BPR3o9z21OkRu6V_PshcFxW3PSeFeaqKqwfVD4DFa606yD22BS_ipv-q3Kx5pNotdb5_uBnBfAYi7XMJAYxPJI4p8bIslllCBeILgYgCAVbeO-JYE4iGoMbUZv_21kuFI8dYYC-KfidPDNKYF5mM7ChxpABd-1v4VlsJkzAauAm9_ifhxD8o0xAAcGtdHcapQET9hKo7U7lNveymCP7JUcladDdBwaAlkFOo=w800-h412-no" alt="left-nav-sidecar-oriented commands"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 4a: Custom Layout</h4><p>This image shows a custom layout used to support Kui in Popup mode. This client 1) does not include a UI for switching tabs, 2) places the command input as a StatusStripe widget, and 3) uses the Terminal only for presenting command output.</p><p><a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Popup.tsx">Source</p></td>
        <td align="left" valign="top" width="425px"><img src="https://lh3.googleusercontent.com/YK2qw5LPLebaSjO5w2gdhTpQteUgQ15rKgPsPkyo937_66GZzgj6JY7pVFbr1K_hjMVsiC_ZQaHPkbYnPr6_Zqk3Lpsw_IanZ9J5brbB3wsFNSdTJkypP6y2z_mWoC1XvxB3160Co0BoT2kapEI0o4FUhHbcCBhJUw6PQaQthZBssuDf9LGdvhfaebBUQhy3NPXNRNCR7ycYs_q-ngzZITya_c2R7jvDDCwyOkN3cV12-OPWyeItRnsDtmLDbdMbWG6zFl4LKVwYHGOCM_50lS3Xpp-kZ-p7v-2h_lXFe5DZcZg_-4dyEH8Atp09bsWmDncvJ2hpSMVtDD4Tn4_3xZeZepAl_lSPDN29_H93rxbkzLfCjDnHbaU4FpdVbHhiqCVehdfpJ3dbH5RJtsgmoVcp3Bk7VSUW46yjN5jCNKNQ2J3WJsWwfHoNoTbxHfXgF-hXpOOSGlQ15Lgc1hkH-aVXCVpaCFHxkIOZi87hE4wgb-eqgv-0tzoiQ78X1QgYDWPpdW4MeyP_cNaCR8rDeiASEiMPvNiveOcInOb9l9ELPU_mMjSTPJ1Hu7s16-UjjT-TWTOy0Vjcn3_NxaLyhxCF-z4kFO9_Yx7ow4bCMO4JAH_oz49nE49TTEC5BnrIv-Shkcl-t72OksjSJsi4iSNOYSseFlvFlAnjqZUTU4UrrhOUpHQKLCbrCu7-1gs=w748-h450-no" alt="status-stripe-widgets"></td>    </tr>
    <tr>
        <td align="left" valign="top"><h4>Option 4b: Status Stripe Widgets</h4><p>The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-common/src/components/Kui.tsx"><code>&lt;Kui/&gt;</code></a> React component allows for some customization without having to go fully custom. You may instantiate it with your own  <a href="https://github.com/IBM/kui/tree/master/plugins/plugin-client-common/src/components/StatusStripe">StatusStripe</a> widgets. This image shows two widgets that, when clicked, execute a terminal command.</p><p><a href="https://github.com/IBM/kui/blob/master/docs/example/plugin-example/src/view/CatDogWidget.tsx">Source</a></td>
        <td align="left" valign="top" width="425px"><img src="https://github.com/myan9/kui/blob/wiki_image/docs/example/images/hello-status-stripe.gif" alt="status-stripe-widgets"></td>    </tr>
</table>

## Other Examples

- The <a href="https://github.com/IBM/kui/blob/master/plugins/plugin-client-default/src/index.tsx#L34-L45">default client</a> places five widgets in the StatusStripe.

# Next Steps

- Customize the overall layout of the UI. [Coming Soon]. For the first three enhancement options, this is an optional step. Only consider this if you have a need to customize the layout of the client.
- [Build and deploy a production release](https://github.com/IBM/kui/wiki/Building-for-Production). You may build and distribute your own version of Kui as either a set of double-clickable platform-local applications, or as a hosted service.