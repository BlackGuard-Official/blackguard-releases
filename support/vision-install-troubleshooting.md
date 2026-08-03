# BlackGuard Vision: "Couldn't find resource fivem-bg-vision"

**Cause:** Vision ships inside an `optional-vision/` folder in the bundle. If you copy that whole wrapper folder into `resources/`, FiveM never sees the `fivem-bg-vision` resource nested inside it, so it never starts.

**Fix:** Open `optional-vision/` and copy the **inner** `fivem-bg-vision` folder itself into `resources/`, next to `blackguard`. Don't copy the wrapper folder.

**screenshot-basic:** Vision depends on the official `screenshot-basic` resource. It's not bundled, install it separately, and start it before `fivem-bg-vision`.

**ensure order in server.cfg:**
```
ensure screenshot-basic
ensure blackguard
ensure fivem-bg-vision
```

**Verify:** your console should show `Started resource fivem-bg-vision` on boot. Still seeing `Couldn't find resource fivem-bg-vision`? The folder is still nested one level too deep, move it up.

Vision stays shadow-only. It reviews footage, it never bans.
