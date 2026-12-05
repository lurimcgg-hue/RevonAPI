# RevonAPI (FastLogin fork by RevonMC)

Original FastLogin (games647, MIT license) + native support for RevonLogin. Output: `bukkit/target/RevonAPI.jar`.

Changes vs upstream (everything else is untouched):
- New hook `RevonLoginHook` (first in the hook list) -> RevonLogin is detected automatically.
- Plugin name is now `RevonAPI` (data folder `plugins/RevonAPI/`); permissions `fastlogin.*` unchanged,
  command alias `/fastlogin` kept.
- `RevonLogin` added to softdepend. Jar name: RevonAPI.jar.

Do NOT install original FastLogin together with RevonAPI.
Needs ProtocolLib with support for your exact Minecraft version, server `online-mode=false`,
and `autoRegister: true` in plugins/RevonAPI/config.yml.

## Minecraft 1.21.x / 1.21.11
RevonAPI is compiled against the Paper 1.21.6 API (forward compatible) and the packet work is done by ProtocolLib,
so 1.21.11 support = ProtocolLib 5.4.0+ (or a dev build that lists 1.21.11 as supported).
On startup RevonAPI logs your Minecraft + ProtocolLib versions and warns if they don't fit (class RevonCompat).
