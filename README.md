# Chat Application

A real-time public and private chat application built with Kotlin and Spring Boot. Users sign in with GitHub and exchange messages over WebSocket/STOMP. SQLite stores messages and user identities; Redis is an optional cache for recent public chat history.

## Features

- GitHub OAuth2 sign-in and sign-out.
- A shared public chat with join notifications.
- Private, one-to-one conversations with users who have signed in previously, including offline recipients.
- Persistent public and private message history in SQLite.
- Redis-backed public history caching with SQLite fallback.
- Server-derived sender identity, authenticated messaging destinations and CSRF protection.
- Browser-based chat UI with conversation selection, timestamps, history deduplication and error messages.

## Technology stack

| Technology | Version / role |
| --- | --- |
| Spring Boot | 4.0.0; servlet-based Spring MVC, embedded Tomcat, WebSocket and Security |
| Kotlin | 2.2.0 |
| Java | JDK 25 build toolchain; Java and Kotlin target JVM 22 |
| Gradle | JDK 25-compatible Gradle 9.x; no Gradle wrapper is included |
| SQLite JDBC | 3.50.3.0 |
| Redis | 7.4-alpine in the optional Docker Compose service |
| Thymeleaf | Server-rendered HTML |
| SockJS client / STOMP.js | 1.3.0 / 2.3.3, loaded from cdnjs |
| JUnit | JUnit Platform via Spring Boot test dependencies |

## Getting started

### Prerequisites

- JDK 25 and a compatible Gradle installation on your PATH.
- A GitHub account and OAuth App credentials.
- Internet access for dependencies, GitHub sign-in and the browser-side CDN scripts.
- Optional: Docker with Docker Compose, or an existing Redis server.
- Optional: Node.js 18+ to run the JavaScript tests.

Set your Java environment if needed:

```bash
export JAVA_HOME=/path/to/java-25
export PATH="$JAVA_HOME/bin:$PATH"
```

Clone the repository:

```bash
git clone https://github.com/C0d3N1nJ4/chat-application.git
cd chat-application
```

### Configure GitHub sign-in

Create a GitHub OAuth App under **Settings > Developer settings > OAuth Apps** using:

- Homepage URL: `http://localhost:8080`
- Authorization callback URL: `http://localhost:8080/login/oauth2/code/github`

Set the OAuth credentials before starting the application:

```bash
export GH_OAUTH_CLIENT_ID='your-client-id'
export GH_OAUTH_CLIENT_SECRET='your-client-secret'
```

These environment variables are required for normal application startup. Never commit your credentials. In GitHub Codespaces, save them as Codespaces secrets using the same names.

For Codespaces or another reverse-proxy deployment, register the externally accessible callback URL in the OAuth App. Set the exact matching URL, for example:

```bash
export GH_OAUTH_REDIRECT_URI='https://YOUR-CODESPACE-8080.app.github.dev/login/oauth2/code/github'
```

When this override is set, the SockJS endpoint explicitly allows the callback URL's HTTP(S) origin. Without the override, the endpoint defaults to same-origin access and OAuth uses the incoming request's base URL. Login and logout redirects are relative to support forwarded URLs.

### Start the application

Optionally start the local Redis cache:

```bash
docker compose up -d redis
```

Start Spring Boot:

```bash
gradle bootRun
```

Open [http://localhost:8080](http://localhost:8080) and select **Sign in with GitHub**.

Redis is not required for message persistence or history availability. Without a working Redis connection, public history reads fall back to SQLite.

### Use the chat

1. Select **Public chat** to send messages to all connected users.
2. Select **Private: username** to exchange messages with another registered user.
3. Use **Refresh users** if a user who has recently signed in does not appear.
4. Select **Sign out** to end your authenticated session.

A recipient does not need to be online when a private message is sent. They can select the conversation to retrieve their saved messages after signing in.

To stop the optional Redis container:

```bash
docker compose down
```

## Configuration

Application defaults are defined in [application.properties](src/main/resources/application.properties).

| Setting | Default / purpose |
| --- | --- |
| `GH_OAUTH_CLIENT_ID` | Required GitHub OAuth client ID |
| `GH_OAUTH_CLIENT_SECRET` | Required GitHub OAuth client secret |
| `GH_OAUTH_REDIRECT_URI` | Optional external callback URL; otherwise derived from the request base URL |
| `CHAT_DATABASE_URL` | `jdbc:sqlite:chat.db` |
| `REDIS_HOST` | `localhost` |
| `REDIS_PORT` | `6379` |
| `SPRING_DATA_REDIS_PASSWORD` | Optional password for an external Redis instance |
| `SERVER_PORT` | `8080` (Spring Boot default) |

SQLite schema initialization runs at startup. The connection pool is limited to one connection, with a SQLite busy timeout of 5 seconds. Redis connection and operation timeouts are configured to 500 ms.

The Compose file binds Redis to `127.0.0.1:6379`, sets a 64 MB memory limit for cached data and uses the allkeys-LRU eviction policy. It does not configure a persistent volume.

## Architecture

The application uses Spring MVC and Spring's in-process STOMP message broker, not a reactive WebFlux stack or an external message broker.

```mermaid
flowchart LR
    Browser[Browser] <-->|HTTP and STOMP| Spring[Spring Boot / Tomcat]
    Spring <-->|OAuth2| GitHub[GitHub]
    Spring --> SQLite[(SQLite)]
    Spring --> Redis[(Redis public history cache)]
```

The Kotlin code is organized by feature in [src/main/kotlin/com/chat](src/main/kotlin/com/chat):

| Package | Responsibility |
| --- | --- |
| `config` | OAuth2 and WebSocket security, session lifecycle, STOMP broker, relative redirects and message error handling |
| `web` | Login and chat page routing |
| `user` | User directory, session API and persistent GitHub account identities |
| `message` | Public messaging, history, SQLite repository and Redis cache |
| `conversation` | Private messaging, participant-scoped history and SQLite repository |

Controllers delegate to services and repositories. The public history service also uses the Redis cache component. Templates, CSS, JavaScript and the SQL schema are in [src/main/resources](src/main/resources).

### Message delivery and storage

- Public chat messages and join events are stored before they are broadcast to `/topic/public`.
- Private messages are stored separately and delivered to the sender's and recipient's `/user/queue/private` subscriptions, including their other connected sessions.
- Public history and each private conversation return the latest 100 stored records in ascending database ID order. SQLite retains older messages; the UI does not provide pagination.
- The browser merges saved and live messages by message ID to avoid duplicate rendering.
- Public history cache entries expire after 60 seconds. Keys include the database namespace and latest public message ID, so a new write selects a new cache key. Cache failures fall back to SQLite; private history does not use this cache.
- Persistence failures prevent messages from being broadcast and are reported to the requesting session.

The default SQLite database is `chat.db` in the working directory. It and its journal/WAL files are excluded from Git. Keep and back up the database to retain history across restarts. To relocate the database, set `CHAT_DATABASE_URL` to a SQLite JDBC URL whose parent directory already exists.

### Interfaces

All listed API endpoints and STOMP destinations require authentication.

| HTTP endpoint | Purpose |
| --- | --- |
| `GET /api/session` | Current user and CSRF header/token for STOMP |
| `GET /api/users` | Other registered users |
| `GET /api/messages` | Recent public chat history |
| `GET /api/conversations/{recipientId}/messages` | Recent private conversation with the authenticated user |

STOMP connects through SockJS at `/chat-websocket`.

| Destination | Purpose |
| --- | --- |
| `/app/chat.sendMessage` | Send public chat message |
| `/app/chat.addUser` | Publish a join event |
| `/app/chat.sendPrivateMessage` | Send private message |
| `/topic/public` | Subscribe to public messages |
| `/user/queue/private` | Subscribe to your private messages |
| `/user/queue/errors` | Subscribe to errors for your session |

## Security and limitations

- GitHub OAuth2 requests the `read:user` scope. SQLite stores GitHub IDs and usernames, not passwords or OAuth access tokens. The application uses Spring Security's OAuth2 client handling.
- Senders are derived from authenticated identities rather than trusted from client payloads. Private conversations are queried using the authenticated participant's ID.
- STOMP subscriptions and sends are allowlisted; clients cannot publish directly to the broker or subscribe to arbitrary queues.
- CSRF is enforced on STOMP CONNECT and HTTP logout. SockJS transport requests are exempt from HTTP CSRF checks so they can use the STOMP token instead.
- WebSocket sessions are linked to HTTP sessions and closed on logout or session invalidation.
- Private messages have server-side nonblank and 4,000-character validation, and must target another registered user. The browser also limits the input to 4,000 characters for public messages, but the public controller does not enforce this limit server-side.
- Messages are rendered as text rather than HTML in the browser.
- Private messages are access-controlled, not end-to-end encrypted. Message content is stored in plaintext in SQLite; protect the database and backups, and use HTTPS outside localhost.
- The current implementation is intended for a single application instance. Redis is a cache, not a distributed STOMP broker, and the repository does not implement horizontal chat scaling.

## Testing

Run the Kotlin unit and integration tests:

```bash
gradle test
```

The suite includes message persistence, cache fallback, private conversation access controls, STOMP authorization and CSRF, plus end-to-end HTTP and WebSocket sessions using a local stub OAuth provider. Tests use dummy credentials and do not require a live GitHub OAuth App or Redis service.

Run the browser logic tests separately using Node.js:

```bash
node --test src/test/javascript/main.test.js
```

These tests cover public and private history merging, deduplication, private message routing, late history responses and history-fetch errors.

## Development

Spring Boot DevTools is included in the development configuration. During `gradle bootRun`, compile modified Kotlin sources from another terminal with:

```bash
gradle classes
```

The Gradle build configures Error Prone for Java compilation; it is not a Kotlin static analysis tool.

## License

This project is released under the [MIT License](LICENSE).
