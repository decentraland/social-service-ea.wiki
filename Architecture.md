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
    boolean unlisted
    boolean active
    float4 ranking_score
    boolean editors_choice
    timestamp last_score_calculated_at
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
  COMMUNITY_POSTS {
    uuid id PK
    uuid community_id FK
    varchar author_address
    text content
    timestamp created_at
  }
  COMMUNITY_POST_LIKES {
    uuid post_id PK,FK
    varchar user_address PK
    timestamp liked_at
  }
  COMMUNITY_RANKING_METRICS {
    uuid community_id PK,FK
    integer events_count
    integer photos_count
    integer streams_count
    integer events_total_attendees
    integer streams_total_participants
    timestamp updated_at
  }

  COMMUNITIES ||--o{ COMMUNITY_MEMBERS : "has"
  COMMUNITIES ||--o{ COMMUNITY_BANS : "has"
  COMMUNITIES ||--o{ COMMUNITY_PLACES : "has"
  COMMUNITIES ||--o{ COMMUNITY_POSTS : "has"
  COMMUNITY_POSTS ||--o{ COMMUNITY_POST_LIKES : "has"
  COMMUNITIES ||--o| COMMUNITY_RANKING_METRICS : "has"
```

### Referrals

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

### Private voice chats

```mermaid
erDiagram
  PRIVATE_VOICE_CHATS {
    uuid id PK
    varchar caller_address
    varchar callee_address
    timestamp created_at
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

### Community Ranking System Flow

```mermaid
sequenceDiagram
    participant Job as Daily Ranking Job
    participant Ranking as Ranking Component
    participant DB as Database
    participant Communities as Communities API

    Note over Job,DB: Daily Ranking Calculation (Every 24 hours)
    loop Every 24 hours
        Job->>Ranking: Calculate ranking scores for all communities
        Ranking->>DB: Get all communities with ranking metrics
        DB-->>Ranking: Communities with metrics from community_ranking_metrics
        for each community
            Ranking->>Ranking: Calculate score using formula
            Ranking->>DB: Update community ranking_score
        end
    end

    Note over Communities,DB: Ranking-based Sorting
    Communities->>DB: Get communities (sortBy: ranking)
    DB-->>Communities: Communities sorted by ranking_score
    Communities-->>Client: Ranked communities list
```

The ranking system calculates normalized scores (0-1) using weighted metrics with logarithmic scaling and a new community boost:

**Metrics and Weights:**

- **Has Thumbnail**: 0.15
- **Has Description**: 0.1
- **New Members Count**: 0.2
- **Events Count**: 0.15
- **Events Total Attendees**: 0.1
- **Posts Count**: 0.1
- **Places Count**: 0.08
- **Streams Count**: 0.07
- **Streams Total Participants**: 0.04
- **Photos Count**: 0.01

**Formula:**

1. Normalize each metric to 0-1 range (logarithmic scaling for most metrics)
2. Calculate weighted sum: `score = Σ(normalized_metric × weight)`
3. Apply new community boost (1.05-1.15x multiplier for communities < 30 days old, decaying after 7 days)
4. Clamp final score to 0-1 range

Scores are calculated daily via a scheduled job that queries metrics from the `community_ranking_metrics` table and calculates counts from related tables, ensuring data accuracy.

### Private voice chats flow

```mermaid
sequenceDiagram
	actor U1 as Caller
	actor U2 as Callee
	participant SS as Social Server
	participant DB as Database
	participant Redis as Redis
  participant CGK as Comms Gatekeeper

Note over U1,CGK: Start private voice chat
U1->>SS: Start private voice chat with callee
break Caller or callee allow only calls from friends and they're not friends
	SS-->>U1: Forbidden error
end
break Caller or callee are ringing another user
  SS-->>U1: Conflicting error
end
SS->>CGK: Get voice chat status for caller and calle
CGK-->>SS: Voice chat status
alt Caller or callee are in another private voice chat
  SS-->>U1: Conflicting error
else
  SS->>DB: Create the voice chat
  SS-->>U1: Call id
  SS-->>Redis: Publish start with callee
end

Note over U1,CGK: Accept private voice chat
U2->>SS: Accept private voice chat using the id
SS->>DB: Get private voice chat by id
DB-->>SS: Private voice chat information
break The private voice chat doesn't exist
	DB-->>SS: No private voice chat found
	SS-->>U2: Not found error
end
SS->>CGK: Get credentials for both users
CGK-->>SS: Connection URLs
SS->>DB: Delete private voice chat
DB-->>SS: Deleted private voice chat
rect rgb(127, 197, 75)
	Note over U2,CGK: Race condition prevention
	alt The private voice chat was deleted
		SS->>Redis: Publish call accepted
		SS-->>U2: Token
	else The private voice chat was not deleted
		SS->>CGK: Destroy room
		CGK-->>SS: Ok
		SS-->>U2: Not found error
	end
end

Note over U1,CGK: End private voice chat
U1->>SS: End private voice chat with id
SS->>DB: Get private voice chat
opt Private voice chat exists
  SS->>DB: Delete private voice chat
  DB-->>SS: Private voice chat deleted
  rect rgb(127, 197, 75)
	Note over U1,Redis: Race condition prevention
	  break Private voice chat was deleted
		  SS->>Redis: Publish private voice chat ended
		  SS-->>U1: Ok
		end
	end
end
SS->>CGK: End private voice chat
CGK-->>SS: Voice chats deleted
break No private voice chats ended
	SS->>U1: Not found error
end
SS->>Redis: Publish private voice chat ended

Note over U1,CGK: Reject private voice chat
U2->>SS: Reject private voice chat by id
U2->>DB: Get private voice chat by id
DB-->>U2: Private voice chat
break The private voice chat doesn't exist
  SS-->>U2: Not found error
end
SS->>DB: Delete the private voice chat
DB-->>SS: Deleted private voice chat
rect rgb(127, 197, 75)
	Note over U2,Redis: Race condition prevention
  alt The private voice chat was not deleted
    SS-->>U2: Not found error
	else The private voice chat was deleted
  	SS->>Redis: Publish rejected
	  SS-->>U2: Ok
	end
end

Note over U1,CGK: Get incoming private voice chat
U2->>SS: Get incoming private voice chat
SS->>DB: Get incoming private voice chat
alt There is an incoming private voice chat
	DB-->>SS: Private voice chat
	SS-->>U2: Call id
else There isn't an incoming private voice chat
	DB-->>SS: No incoming private voice chat
	SS-->>U2: Not found error
end

Note over U1,CGK: Expire voice chats
loop Repeat each X seconds
	SS->>DB: Remove expired voice chats
	DB-->>SS: Expired voice chats
	SS->>Redis: Publish voice chat expirations
end

Note over U1,CGK: User disconnection
alt Caller disconnects
	U1->>SS: Disconnects
else Callee disconnects
	U2->>SS: Disconnects
end
SS->>DB: Get outgoing / incoming voice chat
DB-->>SS: Outgoing / incoming voice chat
rect rgb(127, 197, 75)
	Note over U1,CGK: End private voice chats
end

Note over U1,CGK: Updates subscription flow
U1->>SS: Subscribe to private voice updates
U2->>SS: Subscribe to private voice updates
loop Update subscription
	alt Private voice chat started published
		Redis-->>SS: Read started
		SS-->>U2: Notify started from caller with id
	else Private voice chat accepted published
		Redis-->>SS: Read voice chat accepted
		SS-->>U1: Notify voice chat accepted with connection URL
	else Private voice chat rejected published
		Redis-->>SS: Read voice chat rejected
		SS-->>U1: Notify voice chat rejected with id
	else Private voice chat ended published
		Redis-->>SS: Read voice chat ended
		alt Voice chat ended due to disconnection
			SS-->>U2: Notify voice chat ended with id
			SS-->>U1: Notify voice chat ended with id
		else Voice chat ended by callee
			SS-->>U1: Notify voice chat ended with id
		else Voice chat ended by caller
			SS-->>U2: Notify voice chat ended with id
		end
	else Private voice chat expired published
		Redis-->>SS: Notify voice chat ended with id
		SS-->>U2: Notify voice chat expired with id
		SS-->>U1: Notify voice chat expired with id
	end
end
```

[Back to Home](Home)
