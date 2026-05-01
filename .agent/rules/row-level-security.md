---
trigger: always_on
---

Default Deny: Every table must have RLS enabled (ALTER TABLE ... ENABLE ROW LEVEL SECURITY;).

Role Specificity: Always use the TO operator to target authenticated, anon, or specific roles. Do not create policies for service_role (it bypasses RLS by design).

Performance Optimization: Always wrap auth.uid() in a subquery: (SELECT auth.uid()). This caches the value and prevents PostgreSQL from re-evaluating the function for every single row, improving performance by up to 100x on large datasets.