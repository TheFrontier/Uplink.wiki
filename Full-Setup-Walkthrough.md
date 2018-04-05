**In here I will walk you through from start to finish how to setup Uplink for your server (mainly for servers with custom modpacks/modpack launchers).**

In this walkthrough I will use [ToastyNetworks](https://toastynetworks.net/) as my example.

# Discord Bot App Setup

1. Head over to the [Discord Bot Apps](https://discordapp.com/developers/applications/me) page.
2. Click the `New App` button.
3. Set the `App Name` to `ToastyNetworks`, and upload an `App Icon`. Finally click `Create App`.

![](https://imgur.com/9NN2FS6.png)

4. Scroll down to the `Rich Presence` section and click `Enable Rich Presence`.

![](https://imgur.com/SsU6uGm.png)

5. Upload assets for all servers that have IPs that can be directly connected to by players, as well as an asset for `state-default` and one for `state-unknown-server`.

![](https://imgur.com/2yACTXg.png)

6. Scroll back up to the top and grab the bot's `Client ID` for the next section.

![](https://imgur.com/k2rnFYF.png)

# Mod Config Setup

7. Download the latest mod jar for your Minecraft version [here](https://github.com/TheFrontier/Uplink/releases) (supported MC versions: 1.7.10, 1.10.2, 1.12.2).