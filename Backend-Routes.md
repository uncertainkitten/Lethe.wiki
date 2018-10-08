# HTML
- GET / StaticPagesController#root

# Users
- GET /api/users/:userId - gets profile information for a given user
- POST /api/users - allows user signup
- PATCH /api/users/:userId - updates user information (such as password change or username change)
- DELETE /api/users/:userId - deletes user

# Session
- POST /api/session - log in
- DELETE /api/session - log out

# Servers
- GET /api/servers/serverId - shows a server's information (members and channels)
- POST /api/servers - creates a new server
- PATCH /api/servers/serverId - change the name or other information of a server
- DELETE /api/servers/serverId - delete a server

# Channels
- POST /api/channels - creates a new channel
- DELETE /api/channels/channelId - deletes a channel
- PATCH /api/channels/channelId - change channel name or other details

# Memberships
- POST /api/memberships - join a server
- DELETE /api/memberships/users/memberId - leave a server
- GET /api/memberships/users/memberId - Get all servers a user is a member of
- GET /api/memberships/servers/serverId - Get all members of a server

# Messages
- GET /api/messages/channels/channelId - get all messages from a channel
- DELETE /api/messages/messageId - delete a message
- PATCH /api/messages/messageId - edit a message
- POST /api/messages/channelId - send a message
- GET /api/messages/users/userId - get all messages from a user
- GET /api/messages/messageId - show message