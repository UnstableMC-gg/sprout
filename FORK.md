# UnstableMC's fork of Sprout

This is [zephrynis/sprout](https://github.com/zephrynis/sprout) with our own features on top. It runs at sprout.unstablemc.gg. The license is upstream's MIT license.

`main` always holds all of upstream's `main`. New upstream commits are merged every hour, once the tests pass and the images build. History is never rewritten.

## Adding a feature

1. Branch from `main`, and open a pull request against **this** repository. GitHub suggests upstream by default.
2. Merge it when CI and Images pass. The server picks up the new images within about an hour.

Keep features easy to merge around:

- Put code in folders of its own, such as `apps/api/src/unstable/` and `apps/web/src/components/unstable/`. In upstream's files, change only the lines that connect it.
- List every folder that is ours in `fork/owned-paths`. If upstream ever changes one, the update waits for someone to look.
- Give our database tables a schema, a migrations folder and a migrations table of their own (`migrationsTable: '__unstable_migrations'`), run after upstream's. Do not add columns to upstream's tables, and never add to `apps/api/drizzle`.
- Never edit a migration that has shipped, and only add: the previous version must keep working on the new schema.
- Add tests. They are what tells us that an update broke a feature.
- This repository is public: no secrets, server addresses or player data.

A fix that is useful to everyone belongs upstream. Offer it there first.
