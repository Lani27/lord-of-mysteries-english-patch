# Lord of Mysteries English Patch

The official public download repository for the CPDD community English patch for **Lord of Mysteries**.

> This is an unofficial community translation project. It is not affiliated with or endorsed by the game developer or publisher.

## Download

[**Download the latest English patcher for Windows**](https://github.com/Lani27/lord-of-mysteries-english-patch/releases/latest)

Only download the patcher from this repository or the [CPDD Discord](https://discord.gg/yyds).

## Installation

1. Close Lord of Mysteries. The BiliBili or TapTap launcher may remain open.
2. Download and open the latest patcher.
3. Select the folder ending in `Game\C7`, or use **Auto-detect**.
4. Wait for the pre-flight check.
5. Choose whether to enable the Statistics DPS meter everywhere and the optional Visual Clarity Patch.
6. Select **Install English**.

If the patcher reports an unsupported game state, use **Clean Files**, run **Repair** in the official launcher, launch the game once, close the game, and try again. The launcher may remain open.

## Automatic updates

Version 2.0 and later check this repository for a signed update manifest whenever they start.

- Compatible translation and Mod-file updates download automatically.
- New, changed, and removed files in the CPDD-owned Mod namespaces can be delivered without rebuilding the EXE.
- Translation-only updates do not rewrite the game PAK.
- If a newer EXE is available but the current EXE is still compatible, Mod data is updated normally and the patcher offers the newer download.
- If an update requires a newer EXE, installation is blocked until that version is downloaded.
- If GitHub is unavailable, the patcher uses the last verified cached release or its embedded offline release.
- Installed signed-release identity prevents an older embedded copy from replacing newer data.

Downloaded data is cached under:

`%LOCALAPPDATA%\LordOfMysteriesEnglishPatch\updates`

Only the newest two verified data releases are retained.

## Safety and privacy

The patcher:

- verifies an Ed25519 signature over the exact release manifest;
- verifies the archive and every extracted file with SHA-256;
- rejects rollback attempts and reused release sequences;
- installs only CPDD-owned Mod paths and the guarded bootstrap files;
- uses a crash-safe journal for the existing 4,660-byte bootstrap allocation;
- does not inject into game memory;
- does not collect or upload data from the game or the user.

The Windows executable is built natively in Rust but is not Authenticode-signed. Windows SmartScreen or antivirus software may therefore show an unknown-publisher warning. Verify the checksum against the release's `SHA256SUMS.txt` if needed.

## Release files

Normal users only need the `.exe`. The other release assets support automatic updates:

- `Lord-of-Mysteries-English-Patch-<version>.exe` - Windows patcher.
- `release.json` - signed update and compatibility manifest.
- `release.json.sig` - detached Ed25519 signature.
- `lom-english-patch-data.zip` - verified translation and Mod payload.
- `SHA256SUMS.txt` - public checksums.

## Troubleshooting

- **Install button disabled:** read the pre-flight message and close Lord of Mysteries. The launcher may remain open.
- **Unsupported game state:** use Clean Files, then official Repair.
- **Game update changed the PAK:** wait for a compatible patch release; the patcher will not force an unknown PAK.
- **Update check unavailable:** the embedded or last verified cached release remains usable.
- **Permission error:** move the game to a writable location or run the patcher as administrator.

For support and verified announcements, join the [CPDD Discord](https://discord.gg/yyds).
