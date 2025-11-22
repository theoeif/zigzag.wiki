# Deployment Strategy: Safe Multi-Step Release with Backward Compatibility

## Context
app ios needs to continue working with new feature that impact backend. 
complete rollback on db migrations is generally not advised. Thus you can rollback the code but not the database.

## Purpose
Introduce new database schema and backend features without breaking existing clients.  
This strategy ensures old frontend/mobile apps continue to work before activating new backend logic.


---

# Branch Structure

## Branch 1: `feature/db_models`
Contains:
- Database model changes
- Migration files
- Optional helper functions
- No new backend endpoints
- No view/serializer changes
- No frontend changes

Purpose:
- Deploy database schema updates only.
- Confirm that existing clients continue functioning with the new schema.

After deployment:
- Apply migrations
- Start the backend normally
- Test old clients (mobile, web, admin, API)

If issues occur:
- Redeploy the previous backend code
- Do not attempt to roll back database migrations

---

## Branch 2: `feature/views_of_db`
Contains:
- Everything included in `feature/db_models`
- New backend endpoints
- Updated views, serializers, business logic
- Frontend implementation of the new feature

Purpose:
- Activate the new feature after ensuring backward compatibility.
- Deploy full functionality with minimal risk.

Deployment:
- Run normally; no new migrations should apply if Branch 1 was deployed first.

---

# Why Split the Release?

Splitting the release allows:
- Database updates to be validated independently
- Safe testing of old clients against new schema
- Controlled activation of new backend behavior
- Simple rollback (redeploy previous backend code) Warning : without migrate command in settings of redeploy 
- Avoidance of dangerous database migration rollbacks

---

# Rules

- Generate migration files only during development using `makemigrations`
- Commit migration files into version control
- Production should only run `migrate`, never `makemigrations`
- Database rollbacks should not be used in normal workflows
- Additive schema changes are safest (adding fields, tables, relationships)

---

# Summary Table

| Step | Branch | Contains | Purpose | Deployment Order |
|------|--------|----------|----------|-------------------|
| 1 | `feature/db_models` | Models + migrations | Validate old clients with new schema | Deploy first |
| 2 | `feature/views_of_db` | Backend logic + frontend updates | Release full feature | Deploy second |

---

# Notes

- Always test old clients after deploying Branch 1.
- Branch 2 should be merged and deployed only after compatibility is confirmed.
- If deployment of Branch 2 fails, redeploy the backend from Branch 1 or the previous stable version.


# Railway rollback

No complete rollback is possible , that why its important to design db models correctly.
migrations once done are not easily unmigrated.

Th order is:

## 1. Deploying new database schema (Branch 1)
Use "Redeploy"
→ because this is the moment you want migrations to run (exactly once).
After this, do not redeploy again unless you intend to run migrations again (dangerous).

## 2. Deploying backend changes (Branch 2)
Use a normal deploy (or redeploy) — this time no migrations should exist.

## 3. Rolling back if backend is incompatible

Use Rollback (= previous image)
→ instantly restores old backend
→ does not run migrations
→ does not undo migrations
→ does not touch the database

=> Rollback works because migrations are not undone and not re-executed.

❌ Never use Redeploy for rollback

NB : 
Redeploy rebuilds and uses updated commands
Rollback restores a past image and ignores updated commands
Changing the migrate command affects Redeploy, not Rollback.


# Backward Compatibility

What is a backward-incompatible migration?
These WILL break rollback:

❌ Removing a column old code requires

Old code expects the field → crash.

❌ Renaming a column

Old code still queries the old name → crash.

❌ Making nullable fields required

for a field : null == True to null = False. Add a constraint.
Old code might write NULL → fail.

❌ Changing enum/int meaning or type

declaration of constant in models
Old code doesn’t know the new logic → inconsistent behavior.

❌ Deleting tables that old code depends on

Old code queries them → fail.
