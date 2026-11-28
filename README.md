# Socketbase

Pocketbase alternative in C*

> Kindof not really. this is more of a personal project for me to learn a lot of low level shit like performance, security and handling data at a more primitive level.
> I will be ofc using a lot of C libraries and no AI.

- I know, using libraries may seem like self defeating but the point is the start with it up and running then after we get certain things implemented, I'll slowly start to drop libraries.

## Features for MVP or a very basic usable system
- Database SQLITE3 with predefined schema and migrations
- HTTP router
- Serve static pages
- Basic security implementation
- Async route handling
- File storage
- Dashboard
- Logging

### What i won't be doing on this version
- TLS or HTTPS. just reverse proxy via nginx or caddy
- Reverse proxy :p
- Authentication systems like OAuth
- Realtime updates or websockets
- Job scheduling
- Sending mails
- Event hooks
- Middleware


## Libraries to use
- Async: [neco](https://github.com/tidwall/neco) | [libvu](https://github.com/libuv/libuv)
- DB: SQLite3
- Lua for some scripting maybe?
