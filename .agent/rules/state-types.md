---
trigger: always_on
---

Use React Context (or Zustand for simplicity) for app-wide data like user role, selected month, and credits multiplier—eliminates prop drilling in sidebars and dashboards.

Define const objects for repeated strings post-enum removal: const ROLES = { admin: 'admin', supervisor: 'supervisor', member: 'member' } as const; with type Role = keyof typeof ROLES;.

Single /types/wfh.ts file for all unions (roles, shift states, calendar colors).