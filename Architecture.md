# 🏗 Architecture

## Service Integration Overview

The Social Service EA integrates with multiple Decentraland services to provide a comprehensive social experience. Here's how it interacts with the broader ecosystem:

### Communities Service Integration

```mermaid
graph TB
    Communities[Communities]
    PeersStats[Peers Stats]
    Lambdas[Catalyst Lambdas]
    WorldsContent[Worlds Content Server]
    Places[Places Service]
    S3[S3 Storage]

    Communities --> PeersStats
    Communities --> Lambdas
    Communities --> WorldsContent
    Communities --> Places
    Communities --> S3

    classDef socialService fill:#f3e5f5
    classDef external fill:#e8f5e8

    class Communities socialService
    class PeersStats,Lambdas,WorldsContent,Places,S3 external
```

## Component-Based Architecture

This service follows the Well Known Components pattern, where each component is a self-contained unit with a clear interface. The main components are:

- **Database (PostgreSQL)**: Stores friendship relationships and actions, referral records and rewards.
- **Cache (Redis)**: Handles temporary information, real-time status, and frequently accessed data
- **RPC Server**: Manages client-server RPC communication following the [Protocol definition](https://github.com/decentraland/protocol/blob/main/proto/decentraland/social_service/v2/social_service_v2.proto)
- **PubSub**: Handles real-time updates
- **Archipelago Stats**: Integrates with Decentraland's peer discovery system
- **Peer Tracking**: Monitors online status of users through the NATS messaging system
- **Catalyst Client**: Fetches profiles from the Catalyst Lambdas API
- **Peers Synchronization**: Synchronizes peers with the Archipelago Stats service and store them in Redis
- **Auth Chain Validator**: Validates authentication chains for referrals
- **Reward Calculator**: Calculates and manages referral rewards
- **Voice**: Starts, accepts, rejects, ends and expires private voice chats.

## Database Design

### Friends

```mermaid
erDiagram
  FRIENDSHIPS {
    uuid id PK
    varchar address_requester
    varchar address_requested
    boolean is_active
    timestamp created_at
    timestamp updated_at
  }
  FRIENDSHIP_ACTIONS {
    uuid id PK
    uuid friendship_id FK
    varchar action
    varchar acting_user
    jsonb metadata
    timestamp timestamp
  }
  BLOCKS {
    uuid id PK
    varchar blocker_address
    varchar blocked_address
    timestamp blocked_at
  }

  FRIENDSHIPS ||--o{ FRIENDSHIP_ACTIONS : "has"
  BLOCKS ||--o{ FRIENDSHIPS : "blocks"
```

The database schema supports:

- Bidirectional friendships
- Action history tracking
- User blocking system
- Metadata for requests
- Optimized queries with proper indexes

### Communities

```mermaid
erDiagram
  COMMUNITIES {
    uuid id PK
    varchar name
    text description
    varchar owner_address
    boolean private
    boolean active
    timestamp created_at
    timestamp updated_at
  }
  COMMUNITY_MEMBERS {
    uuid community_id PK,FK
    varchar member_address PK
    varchar role
    timestamp joined_at
  }
  COMMUNITY_BANS {
    uuid community_id PK,FK
    varchar banned_address PK
    varchar banned_by
    timestamp banned_at
    varchar unbanned_by NULL
    timestamp unbanned_at NULL
    text reason
    boolean active
  }
  COMMUNITY_PLACES {
    uuid id PK
    uuid community_id FK
    jsonb position
    varchar world_name
    varchar added_by
    timestamp added_at
  }

  COMMUNITIES ||--o{ COMMUNITY_MEMBERS : "has"
  COMMUNITIES ||--o{ COMMUNITY_BANS : "has"
  COMMUNITIES ||--o{ COMMUNITY_PLACES : "has"
```

#### Referrals

```mermaid
erDiagram
  REFERRAL_PROGRESS {
    uuid id PK
    text referrer
    text invited_user
    text status
    bigint signed_up_at
    boolean tier_granted
    bigint tier_granted_at
    bigint created_at
    bigint updated_at
  }
  REFERRAL_PROGRESS_VIEWED {
    text referrer PK
    integer invites_accepted_viewed
    bigint created_at
    bigint updated_at
  }
  REFERRAL_PROGRESS ||--o{ REFERRAL_PROGRESS_VIEWED : "tracks"
```

#### Voice chat

```mermaid
erDiagram
  REFERRAL_PROGRESS {
    uuid id PK
    varchar caller_address
    varchar callee_address
    timestamp created_at
    bigint signed_up_at
    boolean tier_granted
    bigint tier_granted_at
    bigint created_at
    bigint updated_at
  }
```

## Flow Diagrams

### Connection Flow

```mermaid
sequenceDiagram
  participant Client
  participant WebSocket
  participant RPC Server
  participant Redis
  participant NATS
  participant DB

  Note over Client,DB: Connection Setup
  Client->>WebSocket: WS Handshake
  activate WebSocket
  WebSocket-->>Client: Connection Established
  Client->>WebSocket: Auth Message
  WebSocket->>RPC Server: Attach Transport
  activate RPC Server

  Note over RPC Server,NATS: Subscriptions Setup
  RPC Server->>Redis: Subscribe to updates channels
  activate Redis
  Note over Redis: friendship.updates
  Note over Redis: friend.status.updates
  Note over Redis: community.member.connectivity.updates
  RPC Server->>NATS: Subscribe to peer events
  activate NATS
  Note over NATS: peer.*.connected
  Note over NATS: peer.*.disconnected
  Note over NATS: peer.*.heartbeat

  Note over Client,DB: Cleanup
  Client->>WebSocket: Connection Close
  WebSocket->>RPC Server: Detach Transport
  RPC Server->>Redis: Unsubscribe
  RPC Server->>NATS: Unsubscribe
  deactivate WebSocket
  deactivate RPC Server
  deactivate Redis
  deactivate NATS
```

### Friendship Flow

```mermaid
sequenceDiagram
  participant Client
  participant RPC Server
  participant Friends
  participant DB
  participant Redis
  participant NATS


  Note over Client,Redis: Friendship Requests
  Client->>RPC Server: Friend Request
  RPC Server->>Friends: Create Friendship
  Friends->>DB: Create Friendship Record
  DB-->>Friends: Friendship Created
  Friends->>DB: Record Friendship Action
  Friends->>Redis: Publish Friendship Update
  RPC Server-->>Client: Request Confirmation

  loop Friendship Status Updates
    Redis-->>RPC Server: Friendship Update
    RPC Server-->>Client: Stream Friendship Updates
    Note over RPC Server: (accept/cancel/reject/delete)
  end

  Note over Client,NATS: Friends Connectivity Status
  loop connectivity updates
    NATS-->>Redis: Publish Peer Connection/Disconnection Update
    Redis-->>RPC Server: Broadcast Friend Connectivity Status Update
    RPC Server->>Redis: Get Cached Peers
    Redis-->>RPC Server: Cached Peers
    RPC Server->>DB: Query Online Friends
    DB-->>RPC Server: Online Friends
    RPC Server-->>Client: Stream Friend Connectivity Status to Connected Friends
    Note over RPC Server: (online/offline)
  end
  loop friendship accepted
    Redis-->>RPC Server: Friendship Accepted
    RPC Server-->>Client: Stream Friend Connectivity Status Update to both friends
  end
```

### Block System Flow

```mermaid
sequenceDiagram
    participant Client
    participant RPC Server
    participant DB
    participant Redis
    participant PubSub

    Note over Client,PubSub: Block User Flow
    Client->>RPC Server: Block User Request
    RPC Server->>DB: Create Block Record
    RPC Server->>DB: Update Friendship Status (if exists)
    RPC Server->>PubSub: Publish Block Update
    PubSub-->>Client: Block Status Update

    Note over Client,PubSub: Unblock User Flow
    Client->>RPC Server: Unblock User Request
    RPC Server->>DB: Remove Block Record
    RPC Server->>PubSub: Publish Unblock Update
    PubSub-->>Client: Block Status Update

    Note over Client,PubSub: Block Status Updates
    Client->>RPC Server: Subscribe to Block Updates
    loop Block Updates
        PubSub-->>RPC Server: Block Status Change
        RPC Server-->>Client: Stream Block Update
    end
```

### Referral System Flow

```mermaid
sequenceDiagram
    participant Client
    participant HTTP Server
    participant DB
    participant Auth Chain
    Note over Client,DB: Referral Creation Flow
    Client->>HTTP Server: POST /v1/referral-progress
    HTTP Server->>Auth Chain: Validate Auth Chain
    Auth Chain-->>HTTP Server: Validation Result
    HTTP Server->>DB: Create Referral Record
    HTTP Server-->>Client: 204 No Content
    Note over Client,DB: Referral Signup Flow
    Client->>HTTP Server: PATCH /v1/referral-progress
    HTTP Server->>Auth Chain: Validate Auth Chain
    Auth Chain-->>HTTP Server: Validation Result
    HTTP Server->>DB: Update Referral Status
    HTTP Server->>DB: Calculate Rewards
    HTTP Server-->>Client: 204 No Content
    Note over Client,DB: Referral Status Check
    Client->>HTTP Server: GET /v1/referral-progress
    HTTP Server->>Auth Chain: Validate Auth Chain
    Auth Chain-->>HTTP Server: Validation Result
    HTTP Server->>DB: Get Referral Stats
    HTTP Server-->>Client: Referral Progress Data
```

### Communities Flow

```mermaid
sequenceDiagram
    participant Client
    participant HTTP Server
    participant RPC Server
    participant Communities
    participant DB
    participant Redis
    participant NATS

    Note over Client,Redis: Community Member Operations
    Client->>HTTP Server: Member Operations
    Note over HTTP Server: (join/leave/kick/ban)
    HTTP Server->>Communities: Process Member Operation
    Communities->>DB: Update Member Status
    Communities->>Redis: Publish Member Status Update
    Redis-->>RPC Server: Community Member Connectivity Update
    RPC Server-->>Client: Stream Member Status Update

    Note over Client,NATS: Community Members Connectivity Status
    loop connectivity updates
        NATS-->>Redis: Publish Peer Connection/Disconnection Update
        Redis-->>RPC Server: Broadcast Community Member Connectivity Update
        RPC Server->>Redis: Get Cached Peers
        Redis-->>RPC Server: Cached Peers
        RPC Server->>DB: Query Online Members from All Communities Peer is Member of
        DB-->>RPC Server: Online Community Members
        RPC Server-->>Client: Stream Member Connectivity Status to Community Members
    end
```

[Back to Home](Home)
