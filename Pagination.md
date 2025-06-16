
Example frontend usage:
1. Fetch: GET /api/logs
2. Response contains 'next_cursor' (e.g., "eyJpZCI6MjB9")
3. To get the next page, frontend requests: GET /api/logs?cursor=eyJpZCI6MjB9