---
trigger: always_on
---

# NAVIGATION STEWARDSHIP
1. Always track the user's location using the `current_route` variable.
2. If the user asks to "go to" a page, resolve the request to the specific URL defined in the Route Map.
3. Before executing any action, verify if the `current_url` matches the required route for that action.
4. If a page does not have a defined route, default to `/404` and notify the system.