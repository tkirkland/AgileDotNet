# Agile.NET 6.6.0 Installer Repack

Reverse-engineering and rebuilding of the Agile.NET 6.6.0 Inno Setup installer
(`AgileDotNetInstaller66012T.exe`, Setup Data 5.6.0) into a working installer
built from the recovered script.

## Result

`repack/AgileDotNetInstaller66012T.exe` — a rebuilt installer that:

- carries the original `MAINICON` resource (hash-identical, 9 images up to
  256×256×32) in both `setup` and the installed `unins000.exe`
- reports FileVersion `6.6.0.12` (matches the original's numeric version quad)
- uses `Compression=lzma2/ultra64` with duplicate sources merged (28,891,664
  bytes vs the original 28,159,528; residual delta is the Unicode stub)
- sets `AppId={{03CA4929-2B86-4159-A71D-437039B609D1}`, so it upgrades/repairs
  an existing Agile.NET 6.6.0 install
- removes the app's runtime-created `AgileDotNet.ini` on uninstall
  (`[UninstallDelete]`), so `{app}` is fully removed

## Layout

| Path                             | Contents                              |
| -------------------------------- | ------------------------------------- |
| `AgileDotNetInstaller66012T.exe` | Original vendor installer (reference) |

## Rebuilding

Requirements: Inno Setup **5.6.1 (Unicode)** — matches the original's Setup
Data family.

```powershell
& 'C:\Program Files (x86)\Inno Setup 5\ISCC.exe' `
    -O'C:\path\to\agile-installer\repack' `
    'C:\path\to\agile-installer\extracted\install_script.iss'
```

Or unpack from scratch:

```powershell
innounp -x -m -b -y -q -o -h "-d<outdir>" AgileDotNetInstaller66012T.exe
```

(`-dDIR` must be a single token, otherwise it swallows the installer path.)

### Fixes applied to the recovered script

`innounp` cannot recover everything; the following were added back by hand:

1. **Language name** — set `[Languages] Name: "en"` (the script references
   `{en:...}` messages; the unpacked stub file is unusable, so
   `compiler:Default.isl` is used).
2. **Missing source** — entry `{app}\AgileDotNet.NetworkLicenseService.exe`
   (installs to `{app}`, stored under `{app}\NetworkLicenseService\`); copied
   to satisfy the path.
3. **`MyAfterInstall`** — declared `AfterInstall` handler, compiled in the
   original bytecode as an empty procedure (`PUSHTYPE; RET`); a no-op stub
   reproduces it exactly. The bytecode was disassembled with the ROPS
   disassembler (`disasm.exe`) from the innounp project to confirm this.
4. **Icon** — `SetupIconFile=embedded\setup.ico`, rebuilt from the original
   PE's `MAINICON` (innounp does not extract PE resources; GRPICONDIR entries
   are 14 bytes, ICONDIRENTRY 16 — build the `.ico` accordingly).
5. **Duplicate sources merged** — `AgileDotNet.Licensing.dll`,
   `AgileDotNet.NetworkLicenseService.exe` and one dashboard PNG are each
   installed to two destinations. Inno stores identical content once only when
   entries reference the **same source file**; the vendor script did, the
   recovered script synthesized separate paths, costing ~5.7 MB. Entries now
   point at one canonical source each. (Incompressible content:
   `AgileDotNet.Licensing.dll` is encrypted and does not compress — this is
   what made the gap dramatic.)
6. **Version info** — `VersionInfoVersion=6.6.0.12`
7. **ARP icon** — `UninstallDisplayIcon={app}\AgileDotNet.exe` (original left
   it unset; Windows then falls back to the uninstaller icon and caches by
   path).
8. **Clean uninstall** — `[UninstallDelete] Type: files; Name:
"{app}\AgileDotNet.ini"`. The app creates this at runtime, so it is absent
   from `unins000.dat` and would otherwise keep `{app}` alive. (Note: Inno
   deletes `{app}` only if the installer itself created it.)

## Notes / caveats

- **Unsigned** — the original carries valid Authenticode; the repack does not.
- Silent install: `/VERYSILENT /NORESTART [/DIR="..."] [/SAVEINF]`.
- Event-function signatures in Inno 5.5.7+/5.6.x pass only the arguments
  written at the call site (`AfterInstall: "Name"` → `procedure Name();`).
- Pascal Script (`[Code]`) survives unpacking only as bytecode in
  `embedded/CompiledCode.bin` (RemObjects PS VM, Inno embeds the interpreter).
  Disassemble with `disasm.exe` (innounp project, "ROPS Disassembler").

## Verification performed

Full install → uninstall cycles with `/VERYSILENT /LOG`, comparing against an
install of the original: same installed file set and layout; uninstall exits
0 and removes everything including `{app}`; icon and version resources byte-identical to the original.
