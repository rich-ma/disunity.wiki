# Frontend Routes:

# Components
* ```Root```
  * ```App```
    * (main component goes here)

# App Routes:
* `/`
  * ```Logged in:```
    * Header
    * Server Container
    * User Info/Server Info
  * ``Not Logged in:``
    * Header(nav, login, social media)
    * Splash
    * Footer

* `/signup` - user signup page
* `/login` - user login page
* `/servers` - servers index page
* ```/servers/:serverId/:channelId```
  * `Header`
  * `ServerIndex`
    * ServerIndexItem
  * `channelIndex`
    * ChannelIndexItem
  * `messageIndex`
    * MessageIndexItem
  * `messageForm`/`message/new`
    * messageForm
  * `serverInfoIndex`
    * ServerIndex