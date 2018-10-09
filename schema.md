# Database Schema
## ```Users```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`username`       | string        | not null, indexed
`email`          | string        | not null, indexed, unique
`password_digest`| string        | not null
`session_token`  | string        | not null, indexed, unique
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- index on `username` is NON-UNIQUE (Discord uses ids for uniqueness)
- index on `session_token, unique: true`

## ```Servers```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`owner_id`       | integer       | not null, indexed
`name`           | string        | not null, indexed, unique
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `owner_id` references `users`
- index on `owner_id`
- index on `name, unique: true`

## ```Channels```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`server_id`      | integer       | not null, indexed
`name`           | string        | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `server_id` references `servers`
- index on `server_id`
- indexed on [`name`, `server_id`], unique: true (within scope of server)

## ```Memberships```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`user_id`        | integer       | not null, indexed
`server_id`      | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `server_id` references `servers`
- `user_id` references `users`
- index on `[:server_id, :user_id]`, unique: true
- index on `user_id`

## ```Messages```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`channel_id`     | integer       | indexed
`user_id`        | integer       | not null, indexed
`body`           | string        | not null
`edit_flag`      | boolean       |
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `channel_id` references `channel`
- `user_id` references `user`
- index on `channel_id`
- index on `user_id`
- `channel_id` is not required - some messages are sent directly to other `users`
- `edit_flag` is important - Discord reveals that a message has been edited

## ```Invites```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`server_id`      | integer       | not null, indexed
`url`            | string        | not null, indexed
`number of uses` | integer       | not null
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `server_id` references `servers`
- index on `server_id`
- Timestamps especially important here so that invites can expire properly

## Schema for Bonus features
### Bonus features include: Friends, Blocks, Roles and Permissions, Emoji and Reacts, and Categories

## ```Friends```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`user_id`        | integer       | not null, indexed
`buddy_id`       | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `buddy_id` references `users`
- `user_id` references `users`
- index on `[:buddy_id, :user_id]`, unique: true
- index on `user_id`

## ```Blocks```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`user_id`        | integer       | not null, indexed
`jerk_id`        | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `jerk_id` references `users`
- `user_id` references `users`
- index on `[:jerk_id, :user_id]`, unique: true
- index on `user_id`

## ```Roles```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`name`           | string        | not null
`user_id`        | integer       | indexed
`server_id`      | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `server_id` references `servers`
- `user_id` references `users`
- `user_id` is not required - a server can have a role, but not assign it to anyone
- index on `server_id`
- index on `user_id`

## ```Permissions```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`role_id`        | integer       | not null, indexed
`read_mes`       | boolean       | not null
`write_mes`      | boolean       | not null
`edit_mes`       | boolean       | not null
`delete_mes`     | boolean       | not null
`manage_roles`   | boolean       | not null
`kick_user`      | boolean       | not null
`ban_user`       | boolean       | not null
`make_channel`   | boolean       | not null
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `role_id` references `roles`
- index on `role_id`

## ```Ban List```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`server_id`      | integer       | not null, indexed
`user_id`        | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `server_id` references `servers`
- `user_id` references `users`
- index on `[:server_id, user_id]`, unique: true
- index on `user_id`

## ```Emoji```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`name`           | string        | not null, indexed, unique
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- index on `name`, unique: true
- Will use ActiveStorage for the actual pictures

## ```Server Emoji```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`emoji_id`       | integer       | not null, indexed
`server_id`      | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `emoji_id` references `emoji`
- `server_id` references `servers`
- index on `[:emoji_id, :server_id]`, unique: true
- index on `server_id`

## ```Reacts```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`message_id`     | integer       | not null, indexed
`reactant_id`    | integer       | not null, indexed
`emoji_id`       | integer       | not null, indexed
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `reactant_id` references `users`
- `emoji_id` references `emoji`
- `message_id` references `messages`
- index on `[:message_id, :reactant_id, :emoji_id]`, unique: true
- index on `reactant_id`
- index on `emoji_id`

## ```Categories```

**column name**  | **data type** | **details**
-----------------|---------------|-----------------------
`id`             | integer       | not null, primary key
`channel_id`     | integer       | not null, indexed
`name`           | string        | not null
`created_at`     | datetime      | not null
`updated_at`     | datetime      | not null

- `channel_id` references `channels`
- index on `channel_id`

