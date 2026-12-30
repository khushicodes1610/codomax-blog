# BlogSpace REST API Reference

Base URL: `http://localhost:5000`

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Health check |
| `POST` | `/api/register` | Register a new user |
| `POST` | `/api/login` | Authenticate an existing user |
| `GET` | `/api/blogs` | List blogs (supports `?author=<name>`) |
| `GET` | `/api/blogs/:id` | Fetch a single blog post |
| `POST` | `/api/blogs` | Create and publish a blog post |
| `DELETE` | `/api/blogs/:id` | Delete a blog post by ID |

## Example

```bash
curl http://localhost:5000/api/blogs
```
