# scoop-bucket

Scoop bucket for [SearchDeadCode](https://github.com/KevinDoremy/SearchDeadCode) —
dead code detection for Android projects (Kotlin & Java).

```powershell
scoop bucket add kevindoremy https://github.com/KevinDoremy/scoop-bucket
scoop install searchdeadcode
```

The manifest is updated automatically by SearchDeadCode's release pipeline,
and carries `checkver`/`autoupdate` against the published SHA-256 as a
belt-and-suspenders for `scoop update`.
