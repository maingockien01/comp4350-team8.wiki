The project is set up in `Monorepo` structure such that `backend` and `frontend` can share some codes in shared `packages`.

# Workspaces

- Backend: `@team8/backend`
- Frontend: `@team8/frontend`
- Packages:
  - Types: `@team8/packages`
  - Utils: `@team8/utils`
  - Constants: @team8/constants`

## Using shared code
- Just create `.ts` file in shared packages folder and make sure to have `export` in file.
- Run `make packages` in other terminal
- In FE or BE files, `import ... from @team8/[package]/[file]`

## Interact with workspace
```
$ yarn workspace @team8/[workspace] [command]
```

For example, adding new library to workspace:

```
$ yarn workspace @team8/backend add jest
```
or to build:

```
$ yarn workspace @team8/backend run build
```
