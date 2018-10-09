Components will be defined as follows
- Root
  - app
    - NavBar
    - ChannelNavBar
    - SessionForm
    - ServerIndexContainer
    - ServerIndex
    - ServerIndexItem
    - ServerForm
    - MessageIndexItem
    - MessageIndex
    - MessageIndexContainer
    - MessageForm
    - ChannelIndex
    - ChannelIndexItem
    - ChannelIndexContainer
    - MemberIndexItem
    - MemberIndex
    - MemberIndexContainer
    - Footer


The following routes will be defined in App - only the splash page and login pages have the navbar and footer
- `/`
  - Splash
- `/login`
  - SessionForm
- `/signup`
  - SessionForm
- `/channels/serverId/channelId`
  - ChannelNavBar
  - ServerIndex
    - ServerIndexItem
  - ChannelIndex
    - ChannelIndexItem
  - MessageIndex
    - MessageIndexItem
    - MessageForm
  - MemberIndex
    - MemberIndexItem
- `/channels/@me/userId`
  - ChannelNavBar
  - ChannelIndex (list of users that you've messaged)
    - ChannelIndexItem
  - MessageIndex
    - MessageIndexItem
    - MessageForm
- `/servers/new`
  - ServerForm


A lot of things in Discord appear to dynamically display - a lot of functionality will be handled with component renders rather than routes

