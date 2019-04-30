# Requirements

- Linear migration paths
- Checksums to prevent running a migration if it has been tampered with
- Pre- and post-command hooks
- Automatically rollback and apply all outstanding migrations if there are gaps in the migration path, due to out-of-order branch merges

# Non-goals

- **No direct integration with any programming language, framework, or database.** git-dbm(1) only provides a way to manage your migrations and ensure a linear history.

# Design

- Sub-command to git(1): `git-dbm(1)`

## Commands

The following commands would be prefaced with `git dbm`:

| Command | Description |
| --- | --- |
| `init` | Initialize the git-dbm(1) plugin for the current repository |
| `add [-t TEMPLATE] NAME` | Create a new migration with the given `NAME` and optional `TEMPLATE`. |
| `apply` | Apply all outstanding migrations.|
| `apply @REF` | Apply all outstanding migrations up to, and including, `REF`. The migration pointed at by `REF` must occur after the currently-applied migration. |
| `rollback` | Roll back the last-applied migration. |
| `rollback @REF` | Roll back all migrations down to, and including, `REF`. `REF` must be older than the currently-applied migration. |
| `edit [-d] NAME` | Edit the upwards migration `NAME`. If `-d` is specified, edit the downwards migration for `NAME`. |
| `server add [NAME] DSN [-t DBTYPE]` | Register a new, upstream database server. If `NAME` is not specified, `default` will be used. Database names must be distinct. `DSN` is the "data source name", which can also be referred to as the "connection string". This would be passed to the command-line client used to apply the migrations. |

## Migration templates

git-dbm(1) will not provide integrated support for migrations written in various languages, nor will it provide direct integration with any specific database. The reasoning behind this is that it is infeasible to be able to support a matrix of however many programming languages, and however many database libraries/frameworks there are for those languages. Instead, git-dbm(1) will provide the means for users to provide their own templates to cut down on the amount of boilerplate required for each, new migration.

Specifying the `-t TEMPLATE` argument to `git dbm add` will simply create the new migration files given templates from the `.git/dbm/skel` directory. There is no validation of the `-t TEMPLATE` flag, as its value would imply there is already a template for that migration type in `.git/dbm/skel`.

For example, `git dbm add initdb -t go` would create a new migration called "initdb", seeding the migration scripts with the contents of `.git/dbm/skel/go.{up,down}`.

## Applying and rolling back migrations

git-dbm(1) will not integrate with any programming language or database, but it will still need a way to apply migrations. To accomplish this, it will rely on shelling out to other commands to apply the migrations.

For example, if a migration is meant to target a PostgreSQL database `git dbm apply` would execute something such as:

```
psql $DSN < .git/dbm/migration/.../up
```

The command to execute for that database type is controlled by the `dbm.command.apply.DB_TYPE` git-config(1) option. git-dbm(1) will provide defaults for more-popular databases.

# Files

TODO