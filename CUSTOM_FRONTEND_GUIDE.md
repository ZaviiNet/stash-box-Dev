# Stash-Box: Custom Frontend & API Integration Guide

## Overview

This document covers how the stash-box codebase works, how its GraphQL API is authenticated, and practical strategies for running a custom frontend that connects to an existing hosted stash-box instance — enabling flexible filtering such as hiding content with specific tags (e.g. "VR").

---

## 1. What is stash-box?

Stash-box is a community-driven metadata database for video content, similar to MusicBrainz for music. It exposes a **GraphQL API** over HTTP. The backend is written in **Go** (using `gqlgen`) and the frontend is a **React/TypeScript** SPA built with Vite.

The canonical public instance is [StashDB](https://guidelines.stashdb.org/docs/faq_getting-started/stashdb/accessing-stashdb/).

---

## 2. The API: Starting Point

### API Entry Point

All GraphQL requests go to a single endpoint:

```
https://<host>/graphql
```

A GraphQL playground (non-production only) is available at:

```
https://<host>/playground
```

### Authentication — API Key

The server reads a header called `ApiKey` on every request (defined in `internal/api/server.go`):

```
const APIKeyHeader = "ApiKey"
```

**Two authentication methods exist:**

| Method | How it works |
|--------|-------------|
| Session cookie | POST credentials to `/login`; subsequent requests use a session cookie |
| API key | Set the `ApiKey` HTTP header to the user's API key value |

With a **READ-only API key**, you can execute any query decorated `@hasRole(role: READ)` in the schema — which covers all browsing queries (scenes, performers, tags, studios, etc.).

**Example request using curl:**
```bash
curl -X POST https://<host>/graphql \
  -H "Content-Type: application/json" \
  -H "ApiKey: YOUR_API_KEY_HERE" \
  -d '{"query": "{ version { version } }"}'
```

### Role system

| Role | Capability |
|------|-----------|
| READ | Query all data (scenes, tags, performers, studios, etc.) |
| VOTE | Vote on edits |
| EDIT | Submit and update edits/drafts |
| MODIFY | Create/update/delete entities directly |
| ADMIN | Full access including user management |

A READ-only API key is sufficient to query and browse all content.

---

## 3. Core Data Model (GraphQL Schema)

### Key entities

- **Scene** — A video scene with title, date, duration, URLs, studio, performers, tags, fingerprints, images.
- **Performer** — A person who appears in scenes.
- **Studio** — A production company.
- **Tag** — A label applied to scenes. Can have aliases, a description, and a category.
- **TagCategory** — Groups tags into `PEOPLE`, `SCENE`, or `ACTION` categories.
- **Edit** — A proposed change to any entity, subject to community voting.

### Querying scenes with tag filtering

The `queryScenes` GraphQL query accepts a `SceneQueryInput` which includes a `tags` field:

```graphql
query Scenes($input: SceneQueryInput!) {
  queryScenes(input: $input) {
    count
    scenes {
      id
      title
      release_date
      tags {
        id
        name
      }
      studio {
        id
        name
      }
    }
  }
}
```

#### `SceneQueryInput` fields relevant to tag filtering

```graphql
input SceneQueryInput {
  tags: MultiIDCriterionInput   # Filter by tag IDs
  text: String                  # Full-text search across title and details
  title: String                 # Filter by title
  studios: MultiIDCriterionInput
  performers: MultiIDCriterionInput
  # ... pagination and sorting
  page: Int! = 1
  per_page: Int! = 25
  direction: SortDirectionEnum! = DESC
  sort: SceneSortEnum! = DATE
}
```

#### `CriterionModifier` for tag filtering

```graphql
enum CriterionModifier {
  EQUALS
  NOT_EQUALS
  GREATER_THAN
  LESS_THAN
  IS_NULL
  NOT_NULL
  INCLUDES_ALL
  INCLUDES
  EXCLUDES      # ← Use this to HIDE scenes with specific tags
}
```

#### Example: Exclude VR scenes

First, find the tag ID for "VR":
```graphql
query {
  findTagOrAlias(name: "VR") {
    id
    name
    aliases
  }
}
```

Or search for it:
```graphql
query {
  searchTag(term: "VR", limit: 5) {
    id
    name
    description
    aliases
  }
}
```

Then use `EXCLUDES` to hide scenes with that tag:
```graphql
query {
  queryScenes(input: {
    page: 1
    per_page: 25
    sort: DATE
    direction: DESC
    tags: {
      value: ["<VR_TAG_ID>"]
      modifier: EXCLUDES
    }
  }) {
    count
    scenes {
      id
      title
      release_date
      tags { id name }
    }
  }
}
```

You can pass multiple tag IDs in the `value` array to exclude multiple tags at once.

---

## 4. Running a Custom Frontend

### Strategy A: Run the existing frontend against a remote server

This is the **simplest approach** — run this repo's own frontend in dev mode, pointed at the hosted stash-box instance.

**Steps:**

1. Install frontend dependencies:
   ```bash
   make pre-ui
   # or: cd frontend && pnpm install
   ```

2. Create `frontend/.env.development.local` (already templated as `.env.development.local.shadow`):
   ```env
   VITE_APIKEY=your_api_key_here
   VITE_SERVER_URL=https://your-hosted-stashbox.example.com
   VITE_SERVER_PORT=443
   PORT=3001
   ```

3. Start the dev server:
   ```bash
   make ui-start
   # or: cd frontend && pnpm run dev
   ```

   The frontend will open at `http://localhost:3001` and all GraphQL requests will be proxied to the remote server using your API key.

**How the API key injection works** (`frontend/src/utils/createClient.ts`):

```ts
const authLink = setContext((_, { headers, ...context }) => ({
  headers: {
    ...headers,
    ...(import.meta.env.VITE_APIKEY && {
      ApiKey: import.meta.env.VITE_APIKEY,
    }),
  },
  ...context,
}));
```

Every Apollo Client request automatically includes the `ApiKey` header if `VITE_APIKEY` is set in the environment.

**Remote server URL resolution** (`frontend/src/utils/createClient.ts`):

```ts
export const getPlatformURL = () => {
  let platformUrl = new URL(window.location.origin);

  if (isDevEnvironment()) {
    platformUrl = new URL(
      import.meta.env.VITE_SERVER_URL ?? window.location.origin,
    );
    platformUrl.port = import.meta.env.VITE_SERVER_PORT ?? "9998";
  }

  return platformUrl;
};
```

### Strategy B: Add tag-exclusion/hide functionality to the frontend

The `SceneList` component (`frontend/src/components/list/SceneList.tsx`) already supports tag filtering via the `TagFilter` component and URL query parameters. The filter is passed to `queryScenes` as:

```ts
tags: params.tag
  ? { value: [params.tag], modifier: CriterionModifier.INCLUDES }
  : undefined
```

To add a **"hidden tags" / tag exclusion** feature, you would:

1. Store a list of hidden tag IDs in `localStorage` or component state.
2. Pass them as an `EXCLUDES` criterion when querying:
   ```ts
   tags: hiddenTagIds.length > 0
     ? { value: hiddenTagIds, modifier: CriterionModifier.EXCLUDES }
     : undefined
   ```
3. Optionally combine with an include filter using a second query pass or by merging `MultiIDCriterionInput` values.

> **Note:** The GraphQL schema only accepts a single `tags` criterion per query. To simultaneously include some tags AND exclude others, you would need to either handle this client-side (fetch more results and filter) or use the `EXCLUDES` modifier for the hidden list.

### Strategy C: Direct GraphQL queries from any client

Since the GraphQL endpoint is standard HTTP, you can query it from any language or tool with your API key:

**Python example:**
```python
import requests

API_URL = "https://your-hosted-stashbox.example.com/graphql"
API_KEY = "your_api_key_here"
VR_TAG_ID = "the-vr-tag-uuid"

headers = {
    "Content-Type": "application/json",
    "ApiKey": API_KEY
}

query = """
query GetScenes($input: SceneQueryInput!) {
  queryScenes(input: $input) {
    count
    scenes {
      id
      title
      release_date
      tags { id name }
    }
  }
}
"""

variables = {
    "input": {
        "page": 1,
        "per_page": 25,
        "sort": "DATE",
        "direction": "DESC",
        "tags": {
            "value": [VR_TAG_ID],
            "modifier": "EXCLUDES"
        }
    }
}

response = requests.post(API_URL, json={"query": query, "variables": variables}, headers=headers)
data = response.json()
print(data)
```

**JavaScript/Node.js example:**
```javascript
const fetch = require('node-fetch');

const API_URL = 'https://your-hosted-stashbox.example.com/graphql';
const API_KEY = 'your_api_key_here';
const VR_TAG_ID = 'the-vr-tag-uuid';

const query = `
  query GetScenes($input: SceneQueryInput!) {
    queryScenes(input: $input) {
      count
      scenes {
        id
        title
        release_date
        tags { id name }
      }
    }
  }
`;

const variables = {
  input: {
    page: 1,
    per_page: 25,
    sort: 'DATE',
    direction: 'DESC',
    tags: {
      value: [VR_TAG_ID],
      modifier: 'EXCLUDES'
    }
  }
};

fetch(API_URL, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'ApiKey': API_KEY
  },
  body: JSON.stringify({ query, variables })
})
  .then(res => res.json())
  .then(data => console.log(JSON.stringify(data, null, 2)));
```

---

## 5. Useful GraphQL Queries Reference

### Get all tags (for finding IDs to exclude)
```graphql
query {
  queryTags(input: { page: 1, per_page: 100, sort: NAME, direction: ASC }) {
    count
    tags {
      id
      name
      description
      aliases
      category {
        id
        name
        group
      }
    }
  }
}
```

### Search for a specific tag by name
```graphql
query {
  searchTag(term: "VR", limit: 10) {
    id
    name
    description
    aliases
  }
}
```

### Find exact tag or alias match
```graphql
query {
  findTagOrAlias(name: "Virtual Reality") {
    id
    name
    aliases
  }
}
```

### Query scenes excluding multiple tags
```graphql
query {
  queryScenes(input: {
    page: 1
    per_page: 25
    sort: DATE
    direction: DESC
    tags: {
      value: ["tag-id-1", "tag-id-2", "tag-id-3"]
      modifier: EXCLUDES
    }
  }) {
    count
    scenes {
      id
      title
      release_date
      duration
      studio { id name }
      tags { id name }
      images { url width height }
    }
  }
}
```

### Check current authenticated user
```graphql
query {
  me {
    id
    name
    roles
  }
}
```

### Get server version
```graphql
query {
  version {
    version
    hash
    build_time
  }
}
```

---

## 6. Frontend Architecture Summary

| Layer | Technology | Location |
|-------|-----------|----------|
| API client | Apollo Client (GraphQL) | `frontend/src/utils/createClient.ts` |
| GraphQL queries | `.gql` files + codegen | `frontend/src/graphql/queries/` |
| State | React hooks + URL params | `frontend/src/hooks/` |
| Scene list + filters | `SceneList` component | `frontend/src/components/list/SceneList.tsx` |
| Tag search/filter | `TagFilter` component | `frontend/src/components/tagFilter/TagFilter.tsx` |
| Routing | React Router | `frontend/src/pages/` |
| Auth context | React Context API | `frontend/src/context.tsx` |

---

## 7. Summary of Recommended Approaches

| Goal | Recommended Approach |
|------|---------------------|
| Browse with VR hidden (no code changes) | Run dev frontend with `VITE_APIKEY` + `VITE_SERVER_URL`; use the existing tag filter with `EXCLUDES` modifier via URL `?tag=<id>` |
| Persistent tag exclusion in the UI | Modify `SceneList.tsx` to read hidden tag IDs from `localStorage` and add them as `EXCLUDES` to every query |
| Build a fully custom UI | Use GraphQL queries directly (any language) with `ApiKey` header; use `EXCLUDES` modifier for tag-based filtering |
| Automate data retrieval | Python/JS script hitting `/graphql` with API key header; paginate with `page`/`per_page` params |

---

## 8. Key Files at a Glance

| File | Purpose |
|------|---------|
| `internal/api/server.go` | HTTP server setup; API key header extraction (`ApiKey`) |
| `internal/api/directives.go` | `@hasRole` directive enforcement |
| `graphql/schema/schema.graphql` | All Query and Mutation definitions |
| `graphql/schema/types/scene.graphql` | `Scene` type + `SceneQueryInput` |
| `graphql/schema/types/filter.graphql` | `CriterionModifier` enum (includes `EXCLUDES`) |
| `graphql/schema/types/tag.graphql` | `Tag` type + `TagQueryInput` |
| `frontend/src/utils/createClient.ts` | Apollo Client setup; API key injection |
| `frontend/.env.development.local.shadow` | Template for dev env with API key + server URL |
| `frontend/src/components/list/SceneList.tsx` | Scene listing with tag filter UI |
| `frontend/src/components/tagFilter/TagFilter.tsx` | Async tag search/select component |
