---
title: "Your Code Has Git. Does Your Database?"
slug: database-version-control-with-migrations
date: 2026-12-19
description: "How database migrations give your database a version history: the types of migrations, how tools track them, how to rename a column with zero downtime, and what to check before running one in production."
tags: ["Database", "Migrations", "SQL", "PostgreSQL", "Backend"]
cover: "https://raw.githubusercontent.com/Vishal287/blog-posts/main/images/database-version-control-with-migrations-cover.png"
draft: false
---

When we build projects in college and a requirement changes, we change the source code directly. That's fine, and there is no issue with it. But when we start an internship, we notice that every company uses a version control system to maintain its project code. Today that's usually Git.

Why do companies use version control? It makes the code more reliable and helps manage different environments with specific versions of the code. But the major reason is that when we deploy changes to production, we know which version is currently running there.

This helps most when something goes wrong. If we find a major issue, we can revert to the previous version so the application works as expected again. (Many things happen behind the scenes during a deployment. It's a long process, and I'll cover it in another blog.) We can also track the history of every change, which helps when we need to debug.

There is another part that's just as important as the code. Have you ever wondered if version control exists for the database? How do we manage new schemas, new fields and changes to the data structure in production?

It does exist. It's called database version control, and **migrations** are how we do it.

## What is a database migration?

The term has two meanings:

- **Moving data from one source to another**, for example from MySQL to PostgreSQL, while maintaining reliability, integrity and security.
- **Changing the same database over time:** adding new fields, changing the data structure, updating the schema, or removing old fields and tables.

This blog covers the second one.

## How do migrations version your database?

Each change goes into its own migration file, and each file has a version. The files live in Git next to your code:

```text
migrations/
  V1_create_users.sql
  V2_create_orders.sql
  V3_add_user_email.sql
```

The migration tool also keeps a **history table** inside the database. It's a simple list of which versions have run and when.

When you run the tool, it compares your files with this table and runs only the new ones, in order. This is how you know which version of the schema each environment is on.

## Types of migrations

We can mainly consider two types:

- **Schema migrations:** schema-level changes, like adding a field, renaming a field or deleting a field.
- **Data migrations:** changes to the stored data, like updating or deleting records, or moving values from one field to another.

There is also a special type of script called a **seeder**. It inserts default or testing data into the database and doesn't do any other operation.

## Migration strategies

Based on the requirement, we can write schema and data migrations in different ways. These aren't the only ones available, but they're the ones we mainly use.

### One-time migrations

We execute this script only once per database. It may have schema changes or data changes, and the history table stops it from running a second time. Some examples are adding a field, deleting a field or setting default values.

### Idempotent (repeatable) migrations

We write this migration so it's safe to run again. If we run it today and again after some days, it doesn't affect the data that's already updated. It only applies to new data that needs the change. We mainly use this type for data migrations.

### Up-down migrations

Here we write two scripts for one migration. The `up` script makes the change, and the `down` script reverses it. This is the type we mainly use in real projects.

For example, say we want to rename the `email` column in the `users` table to `user_email`. The first step is to add the new column:

```sql
-- up
ALTER TABLE users ADD COLUMN user_email TEXT;

-- down
ALTER TABLE users DROP COLUMN user_email;
```

A `down` script has a limit: it can't always bring your data back. If `up` drops a column, `down` can create the column again, but the values are gone unless you have a backup. Because of this, many teams prefer to fix a production problem with a new migration instead of running `down`.

### Zero-downtime migrations

Some applications run 24x7 and don't allow any maintenance window. For these, the migration script alone isn't enough. We also need to change the code, so the old and new versions of the application can both work with the database while we deploy.

Renaming `email` directly would break any code that still reads the old name. We do it in steps instead:

1. **Expand:** add the new `user_email` column. The old code keeps working because nothing was removed.
2. **Dual-write:** deploy code that writes to both `email` and `user_email`. It still reads from `email`.
3. **Backfill:** copy the old values into the new column. You need this step whenever existing rows need the new field, and you can skip it if they don't. On a big table, do it in batches:

   ```sql
   UPDATE users
   SET user_email = email
   WHERE id IN (
     SELECT id FROM users
     WHERE user_email IS NULL AND email IS NOT NULL
     ORDER BY id
     LIMIT 1000
   );
   ```

   Run it until it updates 0 rows. It's also idempotent, so if it stops in the middle, you can start it again.
4. **Switch reads:** deploy code that reads from `user_email`, but keep writing to both columns. If something goes wrong, you can go back to the old column without losing data.
5. **Enforce:** once all rows are filled, add the constraints the new column needs, such as `NOT NULL`.
6. **Contract:** when the new reads are stable, stop writing to `email`, then drop it in a later migration. If `email` is `NOT NULL`, remove that constraint before you stop writing to it, or new inserts will fail.

The cost is more work: one rename becomes several migrations and deployments. If your application can have a short maintenance window, a simple migration may be the better choice.

## Common tools

| Type | Tools |
| :--- | :--- |
| Standalone tools | Flyway, Liquibase, Atlas |
| ORMs with migrations | Prisma Migrate, TypeORM, Sequelize |
| MongoDB | `migrate-mongo` |

## Best practices

### When writing a migration

- **Give every migration a version**, and decide how it will run: one time, idempotent, up-down or zero downtime.
- **Never edit a migration that has been applied.** Other environments already ran the old version, so they will no longer match. Write a new migration instead.
- **Keep each migration small, with one purpose.** It holds locks for less time, it's easier to review, and you know exactly what failed.
- **Make it safe to run again** where you can, for example with `IF NOT EXISTS`. A migration can stop in the middle and need a retry.
- **Keep it compatible with the previous version of your code.** During a rolling deployment, old and new code use the same database. If you drop a column the old code still reads, you get errors.
- **Separate schema changes from data changes.** A backfill can run for a long time, and you don't want it holding schema locks while it runs.
- **Know which schema changes are slow.** Many are fast, but some rewrite the table or block writes. In PostgreSQL, for example, a normal `CREATE INDEX` blocks writes until it finishes, while `CREATE INDEX CONCURRENTLY` doesn't.

### Before running it in production

- **Take a backup and test that you can restore it.** A database dump works for a small database. For a large one, use snapshots or point-in-time recovery, because a dump is slow and restoring it loses everything written after it was taken.
- **Test it on production-size data**, or at least do a dry run. A migration that takes one second on your laptop can take an hour in production.
- **Set timeouts**, and avoid long-running migrations during working hours.
- **Get approval from a senior person** on the team.

### While it's running

- **Process large data in batches.** Read and update a limited number of rows at a time, so the script doesn't load everything into memory and crash with an out-of-memory (OOM) error.
- **Watch the migration.** Log the start time, end time and duration. Monitor locks, CPU and replication lag, and set an alert for migrations that run too long.

## The takeaway

Git can take your code back to the previous version in minutes. Your database also holds data that changes every second, so going back is much harder. Put every database change in a versioned migration, keep it in Git with your code, and plan how you'll recover before you run it.
