# Custom App Configuration Guide

**Note: This guide is mostly intended for server owners who have their own mod launchers.**

## Custom Discord Apps

### 1. Go here: https://discordapp.com/developers/applications/me (login if needed).

### 2. Click the "New App" button:
![](https://imgur.com/RHm5z97.png)

### 3. Edit the "App Name" and "App Icon" sections:
![](https://imgur.com/8jlWr4T.png)

### 4. Once finished, click the "Create App" button:
![](https://imgur.com/VuexTfY.png)

### 5. When on the next page, scroll down until you see "Rich Presence", and click the Enable button:
![](https://imgur.com/US1nTQP.png)

## Uploading Assets

### Scroll down to this section of your Custom App page.
![](https://imgur.com/mN8sKOW.png)

**List of asset names required for proper operation:**
- `state-default`: The default icon when loading the game for example.
- `state-unknown-server`: The icon shown when there is no asset for a server.
- `server-<ip (. replaced with _)>`: All servers that players connect to directly (no proxied).

Example server ip:
- Actual: mc.hypixel.net
- Asset: server-mc_hypixel_net

### Visual Steps
![](https://imgur.com/DLb6ulh.png)