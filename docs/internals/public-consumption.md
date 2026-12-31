# Public consumption at v0.0.4

From an empty Blood project, consuming this repository did not work:

```sh
blood new app2 --name app2
cd app2
blood pkg add github:Hemorva-HQ/hemorva@v0.0.4 --dry-run
```

Result: manifest missing for package.blood. The repository root is a
workspace, and the package lives in packages/hemorva/, so the default
lookup fails.

With an explicit subpath the same command resolves and prints the grants
a consumer must add:

```sh
blood pkg add github:Hemorva-HQ/hemorva@v0.0.4 --path packages/hemorva --dry-run
```

That works, but it is not the documented first-party form. Version 0.1.0
must fix the root lookup instead of asking every user to remember the
subpath flag.

## Fixed in 0.1.0

The package is flat at the repo root (`src: "."`, sources in
`main.blood`). From an empty project:

```sh
blood pkg add github:Hemorva-HQ/hemorva@v0.1.0
```

resolves without `--path`. A consumer still needs caps for the helpers:
`.Env` for `server_config`, `.Random` for `RequestIdApp`, and `.Net`
(or `.Fs`/`.Process`/`.Tty`) for `serve_graceful`. Without them,
`blood check` rejects the wiring and names the missing capability.

Consumer code that names `http.*` must also declare `http` as a
`direct Dep`. Once it is direct, a `hemorva -> http` grant is rejected,
so only the deeper `schedule`/`tls`/`tls.io` grants remain. The root
`hemorva` package declares the full capability ceiling
(`.Clock, .Db, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio`)
so example members that use SQLite and stdio are not cut off.