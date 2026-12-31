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