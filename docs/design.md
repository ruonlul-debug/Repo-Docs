# Communities Module Design Document

## User Stories

1. As a member, I want to view all communities so that I can discover groups that match my interests.
2. As a member, I want to search communities by name so that I can quickly find a specific community.
3. As a member, I want to open a community's details page so that I can understand its purpose before joining.
4. As an organizer, I want to create a community so that I can establish a shared space for a topic or activity.
5. As an administrator, I want to ensure community records have valid required fields so that the directory remains useful.
6. As an administrator, I want missing communities to return a not-found response so that API consumers can handle invalid identifiers correctly.

## Roles

| Role | Level | Responsibilities |
| --- | --- | --- |
| Organizer | Community level | Creates and manages a community, including its name, description, type, and basic moderation duties. |
| Member | Community level | Browses and searches communities and views community details. |

The current module does not implement authentication or authorization. These roles describe intended access for later modules and can be enforced after authentication is added.

## Entities

### Community

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique community identifier. |
| `name` | string | Yes | Human-readable community name. |
| `description` | string | Yes | Summary of the community's purpose. |
| `type` | string | Yes | Community category or classification. |
| `createdAt` | string/ISO 8601 date | Yes | Time at which the community was created. |

### User

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique user identifier. |
| `name` | string | Yes | Display name. |
| `email` | string | Yes | Unique account email address. |

### Membership

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique membership identifier. |
| `userId` | string | Yes | Identifier of the member. |
| `communityId` | string | Yes | Identifier of the community. |
| `role` | string | Yes | Member or organizer role within the community. |

### Post

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique post identifier. |
| `communityId` | string | Yes | Community containing the post. |
| `authorId` | string | Yes | Identifier of the user who created the post. |
| `title` | string | Yes | Post title. |
| `content` | string | Yes | Post body. |

### Comment

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Unique comment identifier. |
| `postId` | string | Yes | Post containing the comment. |
| `authorId` | string | Yes | Identifier of the comment author. |
| `content` | string | Yes | Comment body. |

## API

All endpoints are rooted at `/api/communities`.

| Method | Endpoint | Description | Query parameters | Request body | Success response | Error response |
| --- | --- | --- | --- | --- | --- | --- |
| `GET` | `/api/communities` | List all communities, optionally filtered by name. | `search` (optional): case-insensitive substring match against `name` | None | `200 OK` with an array of communities | `500` for an unexpected server error |
| `GET` | `/api/communities/:id` | Retrieve one community by identifier. | None | None | `200 OK` with the matching community | `404 Not Found` if the identifier does not exist |
| `POST` | `/api/communities` | Create a community. | None | `{ "name": "string", "description": "string", "type": "string" }` | `201 Created` with the newly created community | `400 Bad Request` if required fields are missing or invalid |

### POST behavior

The service generates `id` and `createdAt`; callers do not provide these fields. The initial implementation stores communities in memory in an array owned by `CommunitiesService`. Restarting the server clears the array.

No controller changes should be required when the in-memory repository is replaced by MongoDB next week.
