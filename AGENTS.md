# Agents Context

a fully typed client for trakt's api

---

agents
- see [IDEA.md](./IDEA.md) for the project vision
- see [STANDARDS.md](./STANDARDS.md) for coding standards
- see [WORKFLOW.md](./WORKFLOW.md) for the dev workflow


---

## Trakt API Reference

- **Docs**: https://docs.trakt.tv/docs/getting-started
- **API Spec**: https://github.com/trakt/trakt-api
- **Reference**: https://docs.trakt.tv/reference
- **LLMs Index**: https://docs.trakt.tv/reference/llms.txt

## Key API Details

- **Base URL**: `https://api.trakt.tv`
- **Auth**: OAuth 2.0 (auth code or device flow); `access_token` valid 7 days, `refresh_token` to renew
- **Headers**: `Content-Type: application/json`, `trakt-api-key` (client id), `trakt-api-version: 2`, `Authorization: Bearer <token>` for user endpoints
- **Content-Type**: `application/json` for all requests
- **Rate limits**: 1,000 calls per 5 minutes per app; 1,000 calls per 5 minutes per user
- **Pagination**: `X-Pagination-Page`, `X-Pagination-Limit` (max 100), `X-Pagination-Page-Count`, `X-Pagination-Item-Count` response headers
- **Extended info**: `?extended=full|metadata|images` query param
- **Filters**: `?years=2020-2024&genres=action,drama&countries=us` on list endpoints
- **Note on Limited Access**: Some endpoints are tagged 🫣 Limited Access or 🔥 VIP Only
- **Standard media objects**: movie, show, season, episode, person, list — each with `ids` block (trakt, slug, imdb, tmdb, tvdb)

==================
<br/>
copyright 2026 by sleet.near
