# API Contract

## Overview

This contract reflects the flow in the updated sketch:

1. Discover the whole team in an organization.
2. Group people into teams.
3. Start a game using previously generated groups and define how long it lasts.
4. Retrieve the people who have participated within a time period.
5. Retrieve score data for the active challenge.

The API is REST-based and uses JSON for all requests and responses.

## Assumptions

- People belong to a single organization.
- Grouping is created from the organization member list.
- The client can choose either:
  - how many groups to create, or
  - how many people should be in each group.
- If people cannot be split evenly, one group may be smaller.
- Only one challenge is active at a time.
- The active challenge can be queried without passing a challenge ID.

## Common Conventions

### Base URL

`/api/v1`

### Content Type

`Content-Type: application/json`

### Error Format

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "peoplePerGroup must be greater than 0."
  }
}
```

## Data Models

### Person

```json
{
  "id": "person_123",
  "name": "Jane Doe",
  "email": "jane.doe@example.com"
}
```

### Group

```json
{
  "id": "group_001",
  "name": "Group 1",
  "memberIds": ["person_001", "person_002", "person_003"]
}
```

### Grouping

```json
{
  "groupingId": "grp_abc123",
  "organizationId": "org_001",
  "totalPeople": 10,
  "groupCount": 3,
  "groups": [
    {
      "id": "group_001",
      "name": "Group 1",
      "memberIds": ["person_001", "person_002", "person_003", "person_004"]
    },
    {
      "id": "group_002",
      "name": "Group 2",
      "memberIds": ["person_005", "person_006", "person_007"]
    },
    {
      "id": "group_003",
      "name": "Group 3",
      "memberIds": ["person_008", "person_009", "person_010"]
    }
  ],
  "hasSmallerGroup": true
}
```

### Challenge

```json
{
  "challengeId": "challenge_001",
  "groupingId": "grp_abc123",
  "status": "active",
  "startsAt": "2026-03-17T00:00:00Z",
  "endsAt": "2026-03-24T00:00:00Z"
}
```

### Score Entry

```json
{
  "groupId": "group_001",
  "groupName": "Group 1",
  "score": 42
}
```

## Endpoints

### 1. Discover Whole Team

Returns all people in the organization.

**Endpoint**

`GET /api/v1/people`

**Response**

`200 OK`

```json
{
  "people": [
    {
      "id": "person_123",
      "name": "Jane Doe",
      "email": "jane.doe@example.com"
    },
    {
      "id": "person_456",
      "name": "John Smith",
      "email": "john.smith@example.com"
    }
  ],
  "total": 2
}
```

**Possible Errors**

None expected in normal operation.

### 2. Group People

Creates groups from the organization member list.

The client must provide both `groupCount` and `peoplePerGroup` in a single request. Either value can be set to `0` to mean "everyone in one group" (the whole team plays together).

**Endpoint**

`POST /api/v1/groupings`

**Request Body**

```json
{
  "groupCount": 3,
  "peoplePerGroup": 0
}
```

Or to set groups by people per group:

```json
{
  "groupCount": 0,
  "peoplePerGroup": 4
}
```

To have everyone in one group:

```json
{
  "groupCount": 0,
  "peoplePerGroup": 0
}
```

**Response**

`201 Created`

```json
{
  "groupingId": "grp_abc123",
  "organizationId": "org_001",
  "totalPeople": 10,
  "groupCount": 3,
  "groups": [
    {
      "id": "group_001",
      "name": "Group 1",
      "memberIds": ["person_001", "person_002", "person_003", "person_004"]
    },
    {
      "id": "group_002",
      "name": "Group 2",
      "memberIds": ["person_005", "person_006", "person_007"]
    },
    {
      "id": "group_003",
      "name": "Group 3",
      "memberIds": ["person_008", "person_009", "person_010"]
    }
  ],
  "hasSmallerGroup": true
}
```

**Behavior**

- Returns generated group IDs.
- Supports an uneven split by allowing one smaller team.
- Fails only when no valid grouping can be created.

**Possible Errors**

- `400 Bad Request`: both `groupCount` and `peoplePerGroup` are zero.
- `400 Bad Request`: both `groupCount` and `peoplePerGroup` are non-zero.
- `409 Conflict`: not enough people to create the requested grouping.

**Example Error**

```json
{
  "error": {
    "code": "INSUFFICIENT_PEOPLE",
    "message": "Not enough people to create the requested grouping."
  }
}
```

### 3. Start Game

Starts a challenge using a previously generated grouping and defines the challenge duration.

**Endpoint**

`POST /api/v1/challenges`

**Request Body**

```json
{
  "groupingId": "grp_abc123",
  "startsAt": "2026-03-17T00:00:00Z",
  "endsAt": "2026-03-24T00:00:00Z"
}
```

Or use `"latest"` to reference the most recently created grouping:

```json
{
  "groupingId": "latest",
  "startsAt": "2026-03-17T00:00:00Z",
  "endsAt": "2026-03-24T00:00:00Z"
}
```

**Response**

`201 Created`

```json
{
  "challengeId": "challenge_001",
  "groupingId": "grp_abc123",
  "groupIds": ["group_001", "group_002", "group_003"],
  "status": "active",
  "startsAt": "2026-03-17T00:00:00Z",
  "endsAt": "2026-03-24T00:00:00Z"
}
```

**Possible Errors**

- `404 Not Found`: grouping does not exist.
- `409 Conflict`: another challenge is already active.
- `422 Unprocessable Entity`: `endsAt` is earlier than `startsAt`.

### 4. Retrieve Active Challenge Status

Returns comprehensive score and participation data for the active challenge, including all participants organized by group with their individual scores and update periods. This provides a standardized format for displaying challenge progress across all client applications.

No challenge ID is required because only one challenge can be active at a time.

**Endpoint**

`GET /api/v1/challenges/active/status`

**Response**

`200 OK`

```json
{
  "challengeId": "challenge_001",
  "status": "active",
  "period": "daily",
  "groups": [
    {
      "groupId": "group_001",
      "groupName": "Group 1",
      "groupScore": 127,
      "participants": [
        {
          "personId": "person_001",
          "name": "Jane Doe",
          "email": "jane.doe@example.com",
          "score": 42,
          "period": "daily",
          "completed": true
        },
        {
          "personId": "person_002",
          "name": "Alice Johnson",
          "email": "alice.johnson@example.com",
          "score": 85,
          "period": "weekly",
          "completed": true
        }
      ]
    },
    {
      "groupId": "group_002",
      "groupName": "Group 2",
      "groupScore": 95,
      "participants": [
        {
          "personId": "person_005",
          "name": "John Smith",
          "email": "john.smith@example.com",
          "score": 95,
          "period": "daily",
          "completed": true
        }
      ]
    }
  ]
}
```

**Response Fields**

- `challengeId`: ID of the active challenge
- `status`: Current status of the challenge
- `period`: Default update period for the challenge (e.g., `daily`, `weekly`)
- `groups`: Array of groups with their participants
  - `groupScore`: Sum of all participant scores in the group
  - `participants`: Array of people in the group
    - `score`: Individual participant's score
    - `period`: Update frequency for this participant (can differ from group default)
    - `completed`: Whether the participant completed their task in the current period

**Possible Errors**

- `404 Not Found`: no active challenge exists.

## Suggested Flow

1. Call `GET /api/v1/people`.
2. Call `POST /api/v1/groupings`.
3. Call `POST /api/v1/challenges` using the returned `groupingId`.
4. Call `GET /api/v1/challenges/active/status` to retrieve participants and scores for the active challenge.

## Notes

- The grouping response returns group IDs that are reused when a challenge starts.
- The challenge start endpoint also stores the active date range.
- The participant endpoint is written for the "single active challenge" rule from the sketch.
