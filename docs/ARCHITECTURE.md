# Architecture Overview

BlogSpace uses a clean client-server separation between its static frontend and Express REST API.

```mermaid
flowchart LR
    UI["Frontend Pages (index, login, register, dashboard, create-blog)"]
    JS["Fetch API Clients (script.js, dashboard.js, create-blog.js)"]
    API["Express Backend (backend/server.js :5000)"]
    STORE["In-Memory Store (Module 2)"]

    UI --> JS
    JS -- "HTTP / JSON + CORS" --> API
    API --> STORE
```

## Layers

1. **Presentation (`index.html`, `pages/*.html`, `css/style.css`)**: Responsive multi-page UI.
2. **Client API Layer (`js/*.js`)**: Handles form validation, authentication requests, blog creation, and deletion via `fetch`.
3. **Backend API (`backend/server.js`)**: Express server exposing `/api/register`, `/api/login`, and `/api/blogs` endpoints with CORS enabled.
4. **Planned Persistence (Module 3)**: Database migration to MongoDB or Supabase.
