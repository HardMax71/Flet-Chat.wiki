The Flet-Chat application implements real-time communication to provide users with instant updates on new messages, message status changes, and unread message counts. This is achieved through a combination of WebSocket connections and Redis pub/sub mechanisms.

## Overview

1. The frontend (Flet application) establishes a WebSocket connection with the backend.
2. The backend uses Redis pub/sub to distribute events to all connected server instances.
3. When an event occurs (e.g., a new message is sent), it's published to the appropriate Redis channel.
4. The backend receives the event from Redis and forwards it to the relevant connected clients.

## Key Components

1. **Frontend Client**: Manages the connection in the Flet application.
2. **Backend Handler**: Handles connections and messages on the server side.
3. **Redis Client**: Manages pub/sub operations for real-time event distribution.
4. **Event Dispatcher**: Publishes events to Redis channels.
5. **Event Handlers**: Process incoming events and trigger appropriate actions.

## Communication Flow

1. User sends a message or performs an action that triggers a real-time update.
2. The backend processes the action and creates an event (e.g., MessageCreated).
3. The Event Dispatcher publishes the event to the appropriate Redis channel.
4. Redis distributes the event to all subscribed server instances.
5. Each server instance receives the event and forwards it to relevant connected clients.
6. The frontend receives the event and updates the UI accordingly.

## Sequence Diagram

<details>
<summary>Click to view/hide Real-time Communication Flow sequence diagram</summary>
<div>

![image](https://github.com/user-attachments/assets/73b20bab-d148-4333-a341-718ff4d17f25)

</div>
</details>

## Event Types

1. **MessageCreated**: Triggered when a new message is sent in a chat.
2. **MessageUpdated**: Triggered when a message is edited.
3. **MessageDeleted**: Triggered when a message is deleted.
4. **MessageStatusUpdated**: Triggered when a message is read by a user.
5. **UnreadCountUpdated**: Triggered when the unread message count for a user changes.

## Redis Channels

- `chat:{chat_id}`: For general chat events (new messages, updates, deletions)
- `chat:{chat_id}:status`: For message status updates
- `chat:{chat_id}:unread_count:{user_id}`: For unread count updates

## Implementation Details

### Frontend (Flet Application)

The Flet application uses the `ApiClient` class to manage WebSocket connections:

1. Establishes a WebSocket connection when logging in.
2. Subscribes to relevant channels based on user's active chats.
3. Processes incoming WebSocket messages and updates the UI.

### Backend (FastAPI)

1. **WebSocket Handler**: Manages WebSocket connections and subscribes to relevant Redis channels.
2. **Event Handlers**: Process events and forward them to connected clients.
3. **Redis Integration**: Uses `aioredis` for asynchronous Redis operations.

### Event Publishing

When an action occurs that requires real-time updates:

1. The relevant interactor (e.g., `MessageInteractor`) performs the action.
2. It then creates and dispatches an event using the `EventDispatcher`.
3. The `EventDispatcher` publishes the event to the appropriate Redis channel.

### Event Processing

1. Backend instances subscribe to Redis channels on startup.
2. When an event is received from Redis, it's processed by the appropriate event handler.
3. The event handler determines which connected clients should receive the update.
4. The update is sent to relevant clients via their WebSocket connections.
