Week 1 Assignment: The Design Document and the First Module
Instructions



Write the core's design document, then build a Communities Module that stores communities in memory (in an array inside the service).

Memory is wiped every time the server restarts - that's fine; next week we replace it with MongoDB, and the controller won't need to change at all.
To - Do Inside your repo full-stack-software-engineering

Create docs/design.md with four sections: User Stories (at least six), Roles (both levels), Entities (all five, with fields), and API (the endpoint table).

Generate CommunitiesModule, CommunitiesController and CommunitiesService inside src/core/communities.

Define a Community type with id, name, description, type and createdAt.

Implement GET /api/communities (with an optional search query parameter that matches names), GET /api/communities/:id (404 if missing) and POST /api/communities.

Test each endpoint (see the solution for how), commit and open a pull request into your fork's main.