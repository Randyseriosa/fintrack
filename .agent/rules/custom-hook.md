---
trigger: always_on
---

Extract shared logic into custom hooks named useSomething (e.g., useSupabaseProfiles, useWFHCredits, useRolePermissions). This centralizes Supabase queries, realtime subscriptions, and role checks, avoiding duplicated fetches across dashboards and calendars.