# Changelog

Changes made in **ToyoSono's fork** after forking [vijaymasand/BKChem_python_3](https://github.com/vijaymasand/BKChem_python_3) (based on BKChem 0.14.0-pre2). Developed under ToyoSono's direction by META Muse, and verified on Windows (Python 3.15 / Tk 9).

日本語版は [CHANGELOG_JP.md](CHANGELOG_JP.md) を見てください。

## Fork release 17 — 2026-12-17

### Fixed

- **Command-line arguments work again**: launching with a file name (e.g. `BKChem.exe file.cdml`, or double-clicking an associated file) opened an empty paper instead of the file, and `-v` / `-h` did nothing, because argument handling lived only in the `__main__` branch that the real launch paths never take. File arguments (several files open as several tabs), `-v`, `-h`, `-H` and `-b` are now handled on import as well. Verified on Windows. (`bkchem/bkchem.py`)

## Fork release 16 — 2026-12-14

### Added

- **Portable builds for all platforms are automated by GitHub Actions**: pushing a release tag builds the Windows portable archive, the Windows archive with OpenBabel/InChI bundled, and the Linux and macOS archives, and attaches all four to a draft release. The bundled OpenBabel (3.1.1) and InChI (1.07.5) are downloaded with SHA-256 verification and smoke-tested during the build, so no manual bundling is needed any more. The macOS build is for Apple Silicon (arm64). (`.github/workflows/build-portable.yml`)
- **A standalone formula label becomes a group when a bond is attached**: a fragment formula typed on its own, such as COOH, used to stay a plain text atom even after a carbon chain was attached, so "Expand groups" never became available for it. Now, when a bond is attached in draw mode (by click or by dragging onto it) and the label reads as a known group or a linear formula, it is converted to a group atom automatically, so it can be expanded to the structure. Labels that do not read as a group stay text. Verified on Windows. (`bkchem/modes.py`)

### Fixed

- **Bundled OpenBabel works on a clean Windows machine**: when calling the bundled `obabel`, `BABEL_LIBDIR` is now set alongside `BABEL_DATADIR`, so its format plugins are found without an installed OpenBabel to borrow from. This gap was caught by the new CI smoke test before any release shipped with it. (`bkchem/oasa_bridge.py`)
- **Text-atom labels no longer turn into `b'...'` on load**: a label read from CDML was kept as bytes, so it displayed as e.g. `b'tBu'`, was written back that way on save, and multiplied on every open/save cycle; file-loaded text atoms also could not be matched by "Textatom to group". Already-corrupted labels in saved files are not repaired automatically. Verified on Windows, including a successful Textatom to group conversion. (`bkchem/textatom.py`)
- **Entering a non-element name in atom mode no longer crashes**: clicking empty space in atom mode and typing a name such as COOH or X raised `TypeError: cannot use a string pattern on a bytes-like object`. Verified on Windows. (`bkchem/modes.py`)
- **CDXML export no longer turns free text into `b'...'`**: Japanese text became `\xe6\x97`-style escapes. Already-exported CDXML files need to be exported again. Verified on Windows. (`bkchem/plugins/CDXML.py`)
- **Cancelling the save dialog no longer closes the tab or exits**: choosing Save in the "file has been modified" dialog and then cancelling the file dialog used to discard the drawing and close anyway; closing/exiting is now aborted when saving is cancelled or fails, as in other applications. Verified on Windows. (`bkchem/main.py`)
- **Molecule display-form no longer turns into `b'...'`**: a display-form read from CDML was kept as bytes and written back as e.g. `<display-form>b'<b>EtOH</b>'</display-form>`, multiplying on every open/save cycle; the same leftover encode in the C-o C-d setting path is removed too. Already-corrupted files are not repaired automatically. Verified on Windows. (`bkchem/molecule.py`, `bkchem/interactors.py`)

## Fork release 15 — 2026-12-12

### Fixed

- **Four bundled plugins work again under Python 3**: "Angle between bonds", "Find files containing fragment" (File menu), "Textatom to group" and "Mass scissors" all failed to import when selected from the menu — one still used the Python 2 `from sets import Set`, and the other three used import paths that do not resolve in the plugin execution environment. Their imports now use the same `bkchem.*` form as the other plugins; the angle plugin also uses the built-in `set()` and clamps the cosine so that nearly parallel bonds cannot push it past 1.0. Verified on Windows: the angle plugin reported 119.97 degrees for two adjacent benzene ring bonds (the drawing's own geometry), and Mass scissors split ethylbenzene into C6H5 and C2H5 with their exact masses. Textatom to group starts and follows its documented conditions (conversion requires exactly one bond); Find files containing fragment was verified on a prepared file set (only the toluene and phenol files stayed open for a benzene query). (`plugins/angle_between_bonds.py`, `plugins/fragment_search.py`, `plugins/text_to_group.py`, `plugins/mass_scissors.py`)

## Fork release 14 — 2026-11-22

### Added
- **OpenBabel / InChI can be bundled**: the `BKChem-portable-w-ob-inchi.zip` archive includes `OpenBabel 3.1.1` and `inchi-1.exe`, so Read SMILES / Read InChI and Generate InChI work without installing anything.

- **OpenBabel and the InChI program can now be bundled with the portable build**: when an `openbabel` folder (a copy of the installed OpenBabel 3.1.1 program folder, about 14.5 MB including its `data` folder) and an `inchi` folder containing `inchi-1.exe` sit beside `BKChem.exe` (or beside `start_bkchem.py` in a source copy), Read SMILES / Read InChI use the bundled OpenBabel and Generate InChI uses the bundled inchi-1, with no path settings needed. The resolution order is the configured program path (when the file exists), then the bundled copy, then the built-in oasa path; the Generate InChI menu is also enabled when a bundled inchi-1 exists. Verified on Windows, including a PyInstaller build with both folders beside the executable. (`bkchem/oasa_bridge.py`, `bkchem/main.py`)

### Fixed

- **Generate SMILES now works for salts**: a salt read through OpenBabel arrives as one molecule with disconnected components, and the SMILES writer failed on it with "Cannot encode disconnected compounds"; the components are now written separately and joined with ".". The stereochemistry of a chiral component is preserved (verified with sodium (S)-lactate), and the result was verified on Windows with Brilliant Blue FCF. (`bkchem/oasa_bridge.py`)
- **Imported atoms no longer look overvalent when their listed valency is too small for their bonds**: a sulfonate sulfur arrived with valency 2 against a bond-order sum of 6, so it was drawn with a spurious hydrogen ("SH") and structure generation opened with a valency warning; the import now steps such an atom up to the smallest listed valency that fits its actual bonds (sulfonate S to 6, phosphate P to 5), using the same charge correction as the existing step-up for unlisted valencies. Verified on Windows with Brilliant Blue FCF, whose sulfurs now draw as plain "S". (`bkchem/oasa_bridge.py`)
- **A neutral nitrogen can no longer take a fourth bond through the valency guards**: the shared check accepted a bond-order sum of 4 for nitrogen via its listed valency 5, which is only physical together with a +1 charge (nitro, pyridinium, ammonium, amine oxides); listed valencies above 3 are now skipped for nitrogen in the shared guard, closing the hole in template placement, bond drawing, bond-order raising, drag unification and group substitution at once. To add a fourth bond to an amine or pyridine nitrogen, set the + charge first, then the bond is allowed. Verified on Windows. (`bkchem/atom.py`)

### Added / Changed

- **Template placement now steps the atom's valency up, like the drawing tools do**: placing a template on thiophene S, selenophene Se, chlorobenzene Cl, bromobenzene Br or triphenylphosphine / triphenylarsine P / As attached with only the legacy "maximum valency exceeded" warning and a negative free valency, because the placement path never raised the atom's valency the way the drawing paths do; the focused atom (or both ends of the focused bond) is now stepped up after placement (S / Se 2 to 4, Cl / Br 1 to 3, P / As 3 to 5) and attaches with no warning, while pyridine N and furan O are still refused with an error. Verified on Windows. (`bkchem/modes.py`)

## Fork release 13 — 2026-11-17

### Fixed

- **Valency violations are now refused with an error instead of being silently accepted**: four operations could push an atom past its maximum valency with no error (at most an after-the-fact warning, and in one case a half-finished fusion). Unifying atoms by dragging is now judged per connected cluster of overlapping atoms, so a fusion either fully fits or is fully refused and never happens half-way; raising a bond order, drawing a new bond, and placing or fusing a template are checked before anything changes and refuse with an error, leaving the drawing unchanged. Charged atoms are counted by their actual bond-order sum, so legitimate structures still work: an oxonium O+ keeps three bonds (anthocyanin / flavylium), and NH4+ takes exactly three added bonds. Verified on Windows. (`bkchem/atom.py`, `bkchem/bond.py`, `bkchem/modes.py`, `bkchem/molecule.py`, `bkchem/paper.py`)
- **Oxonium structures read from SMILES no longer arrive with a negative free valency**: for the [OH+] spelling of e.g. flavylium, oasa raises the oxygen's valency to a value BKChem cannot use, leaving free valency -1; the imported atom now takes the smallest listed valency that fits its actual bonds. (`bkchem/oasa_bridge.py`)
- **Aromatic SMILES with a pyrylium oxygen now draws correctly on the built-in (oasa) reading path**: cyanidin's [o+] oxygen was depicted as "OH+" with two single bonds, because the aromatic-bond localization scored the charged oxygen as unable to take a double bond and fell back to a fake localization; the oxygen now gets its three bonds, matching the OpenBabel path. (`bkchem/oasa/oasa/atom.py`)
- **The experimental http_server modules now import under Python 3**: `bkchem/http_server.py` and `bkchem/http_server2.py` still contained Python 2 code and could not be imported at all. They are not used by the application; the fix only makes the files loadable again, in line with this fork's keep-and-fix policy for unused code.

## Fork release 12 — 2026-11-15

### Added / Changed

- **The README now covers the Linux and macOS portable builds**: the "Portable Version" section now lists the archives for all three operating systems (`BKChem-portable.zip`, `BKChem-portable-linux.tar.gz`, `BKChem-portable-macos.tar.gz`) with their notes, instead of describing the portable build as Windows-only. (`README.md`, `README_JP.md`)

### Fixed

- **Two more leftover Python 2 `file()` calls fixed**: in `bkchem/oasa/oasa/name_database.py` (line 57, inside the gdbm database builder; the module is not used by the application and gdbm is unavailable on Windows, so this changes nothing in practice) and `bkchem/oasa/oasa/inchi_key.py` (line 1352, inside a disabled `if False:` test block; real InChIKey generation is unaffected). No behaviour changes.

## Fork release 11 — 2026-11-13

### Added / Changed

- **The NIST WebBook plugins work again**: "Fetch from Webbook" (draw a structure from a name) and "Get Name (NIST Webbook)" (name and CAS for a selected molecule) were broken by a combination of the Python 2 `urllib` import, bytes/str handling of the download, BKChem API drift (`read_molfile()` now returns a list, `mol_to_inchi()` now returns three values) and a change in NIST's page headings. Verified on Windows: Fetch drew cyclopropane with CAS 75-19-4, and Get Name returned Benzene with CAS 71-43-2. (`plugins/fetch_from_webbook.py`, `plugins/fetch_name_from_webbook.py`)
- **Portable builds for Linux and macOS are now provided alongside the Windows one**: the release now attaches `BKChem-portable-linux.tar.gz` (built on Ubuntu 22.04) and `BKChem-portable-macos.tar.gz` (Apple Silicon, unsigned) in addition to `BKChem-portable.zip`; both passed the automated build and startup checks but have not been verified on real machines yet. (`.github/workflows/build-portable.yml`)

### Fixed

- **The "show hydrogens in structural formula" preference now applies to new atoms**: the preference value read from the settings was overwritten with 0 whenever an atom was created, so new atoms were always born with hydrogens hidden even with the box checked; only typing "OH", turning Hydrogens on per atom, or loading a file showed them. New atoms now keep the preference value, and substitution keeps the original atom's setting. Verified on Windows: replacing a chain-end C with O now gives OH immediately. (`bkchem/atom.py`, `bkchem/molecule.py`)
- **Five leftover Python 2 `file()` calls fixed**: in `bkchem/molecule.py` (584), `bkchem/oasa/oasa/molecule.py` (603), `bkchem/oasa/oasa/graph/graph.py` (1162), `bkchem/oasa/oasa/cdml.py` (141) and `bkchem/oasa/oasa/molfile.py` (404; the last two also convert a `map` object to a list). All five sit in demo or unused helper code, so no menu, drawing, import or export behaviour changes; the V3000 reader in `molfile.py` is unchanged.

## Fork release 10 — 2026-11-12

### Added / Changed

- **"Copy selection as SVG to clipboard" now pastes as a picture on Linux and macOS too**: On Linux, when `xclip` (X11) or `wl-copy` (Wayland, from the wl-clipboard package) is installed, the SVG is handed to that helper and offered as `image/svg+xml`, so SVG-aware applications paste a picture instead of the SVG source text; the helper stays resident, so the content also survives BKChem exiting. On macOS, when `pyobjc-framework-Cocoa` is installed, the SVG is placed on the system pasteboard as both `public.svg-image` and `public.utf8-plain-text`, like the Windows path. Without these helpers the previous behaviour (Tk clipboard, text only) is unchanged. The X11 path is verified; the Wayland and macOS paths follow the documented interfaces of the same helpers but have not been verified on real machines yet. (`bkchem/paper.py`)
- **Modules that the application does not use are now marked as such**: `http_server.py`, `http_server2.py`, `svg_out.py`, `structure_database.py` and `name_database.py` carry a note at the top stating that the BKChem application itself does not use them, so readers no longer have to guess whether a feature exists. No behaviour change.

### Fixed

- **The oasa command-line converter works again**: `bkchem/oasa/convert.py` used the Python 2 builtins `file()` and `raw_input()` under bare `except` clauses, so every conversion failed with the misleading message "cannot open file ... for reading" (and exit code 0) even when the file existed. Verified: SMILES to MOL, SMILES round-trip and MOL to SMILES, including Brilliant Blue FCF (53 atoms, 57 bonds). (`bkchem/oasa/convert.py`)
- **A Python 2 comparison builtin left in oasa's common module is fixed**: `is_uniquely_sorted()` fell back to `cmp`, which Python 3 removed, so calling it without a sorting function raised `NameError`. The in-application callers (the CIP code) always pass a sorting function, so this was not reachable from the GUI. (`bkchem/oasa/oasa/common.py`)
- **oasa's standalone SVG writer works again**: `mol_to_svg()` in `svg_out.py` used `file()` and raised `NameError` whenever it was called. The BKChem application itself writes SVG through its own `xml_writer`, so this affected only direct users of the library function. (`bkchem/oasa/oasa/svg_out.py`)
- **oasa's subsearch data readers and generator work again**: `subsearch.py` used `file()` in six places, and its data generator wrote raw `map` objects into the generated `subsearch_data.py`; both are fixed. The readers are marked deprecated in the module itself, and the live group search in Molecular Descriptors, which reads the already-generated data, is unchanged. (`bkchem/oasa/oasa/subsearch.py`)

## Fork release 9 — 2026-11-10

### Added / Changed

- **The build of the portable releases is automated by GitHub Actions**: (`.github/workflows/build-portable.yml`)

### Fixed

- **The bugs in the experimental web server module are fixed**: The Python 2 code in `http_server.py` and `http_server2.py` was fixed so that they would pass the import and handler functionality tests. Note that the `start_server()` function in `main.py`—the only file that calls these scripts—has been commented out. (`bkchem/http_server.py`, `bkchem/http_server2.py`)
- **The final processing for Read SMILES / Read InChI is modified**: The final processing of the structural formula generation program within BKChem is modified to use a more conservative approach: only atoms that are virtually completely overlapping (less than 5% of the bond length) are separated to 0.6 bond lengths. While the conversion of compounds that are resistant to deformation, such as Phloxine B, has improved, compounds with longer carbon chains, such as α-Tocopherol acetate, sometimes result in entangled structures when converted. In such cases, reloading helps. However, using OpenBabel is recommended instead. (`bkchem/oasa_bridge.py`)
- **Structure database module is fixed**: This is a library feature that oasa silently disabled when the import failed, as there was no place in the BKChem menu to call this module. The now-deprecated external package `pysqlite2` has been replaced by the standard library’s `sqlite3`. Three instances within the same file (`file()`, opening a file in gzip text mode, and passing `dict.values()` to `sqlite3`) are also fixed. (`bkchem/oasa/oasa/structure_database.py`)
- **InChIKey generation is fixed**: `get_sha256()` passed a `str` to `hashlib`, which raises `TypeError` on Python 3, so the whole `inchi_key` module was unusable and oasa silently disabled it. The digest is now computed from UTF-8 bytes and decoded back with latin-1, so the existing `ord()`-based code sees the same characters as on Python 2. Verified against official keys for ethanol, water, benzene, acetic acid and methane (5/5 match). This is only the fallback used when the external InChI program returns no key — Generate InChI via `inchi-1.exe` is unaffected. (`bkchem/oasa/oasa/inchi_key.py`)

## Fork release 8 — 2026-11-09

### Added / Changed

- **Chemistry → Read SMILES and Read InChI can now use OpenBabel**: a new Options → OpenBabel program path setting points BKChem at `obabel.exe` / `obabel`; when set, both readers are handled by OpenBabel (parsing plus 2D coordinates via `--gen2d`, imported as MOL), which generally draws more regular layouts — ToyoSono's decision after comparing Phloxine B, where OpenBabel's bond lengths and angles were visibly more uniform. If the program is missing or cannot read an input, BKChem silently falls back to its own oasa reader, and leaving the path empty restores the previous behaviour exactly. One subtlety found in verification: OpenBabel's coordinates are y-up while BKChem's canvas is y-down, so the import flips y — without it every stereocentre inverted (9/48 on the stereo battery; 48/48 with the flip). Bonus on the OpenBabel path: multi-component (salt) InChI now loads (Brilliant Blue FCF, 53 atoms) and InChI stereo (/t) layers are drawn. Verified on Windows with OpenBabel 3.1.1 from the GitHub installer — the `pip install openbabel` package has no Python 3.15 wheel, so the installer, not pip, is the way to get `obabel.exe` (see "OpenBabel for reading SMILES and InChI" in the README). (`bkchem/oasa_bridge.py`, `bkchem/main.py`, `bkchem/interactors.py`)

### Fixed

- **Crowded molecules sometimes loaded badly distorted from SMILES**: the layout score only measured atom–atom distances, so a layout with an arm draped over the middle could score well while looking collapsed, and with only 6 candidates a good layout often was not even tried (Brilliant Blue FCF came out badly distorted in 3 of 12 loads). The score now also counts crowded pairs, atom-to-bond distances and atoms lying on bonds, and the candidate count rose from 6 to 12 (SMILES) and 3 to 8 (InChI). After the fix, 12 fresh loads of Brilliant Blue FCF were all clean; the five J-GLOBAL compounds and the 48/48 stereo battery are unchanged. The single cleanest orientation is still not guaranteed every time. (`bkchem/oasa_bridge.py`)
- **Python 3 incompatibilities left in unused legacy APIs fixed**: a `raise StopIteration` inside a generator in `periodic_table.py`, the same pattern plus a lambda passed to `sort()` in `graph.py`, and a `map(...).sort()` in a superseded function in `molecule.py`. None of these are called by any current feature, so there is no behavioural change. (`bkchem/oasa/oasa/periodic_table.py`, `bkchem/oasa/oasa/graph/graph.py`, `bkchem/oasa/oasa/molecule.py`)

## Fork release 7 — 2026-11-08

### Added / Changed

- **Chemistry → Generate InChI works again**: it always relied on the official InChI program, but on Python 3 it failed even with the program installed (the subprocess call passed text where bytes are required), and InChI 1.07 no longer accepts the legacy STDIO option dialect — the program is now called through temporary files, and a wrong program path shows the dedicated error dialog instead of "Unknown error". Setup: download the InChI software (v1.07 or later, MIT license) from the IUPAC-InChI GitHub releases and point Options → InChI program path at `inchi-1.exe` / `inchi-1` for your OS (see "Generate InChI" in the README). Verified against InChI 1.07.5 with ethanol, acetate, L-alanine (including its stereochemistry) and troxerutin. (`bkchem/oasa/oasa/inchi.py`)
- **CML import orientation now matches the other formats**: a CML file was drawn vertically mirrored compared with the same structure imported as MOL, and CML files BKChem exported opened mirrored in other editors. Import and export now flip the y coordinates symmetrically, and the CML2 importer reads Ketcher's `<bondStereo>` elements instead of silently dropping all wedge/hash bonds. Note: CML files exported by BKChem before this fix will now import mirrored. (`bkchem/plugins/CML.py`, `bkchem/plugins/CML2.py`)

### Fixed

- **Ketcher's MDL MOL V3000 files could not be imported**: oasa's molfile reader only understood V2000 and read a V3000 file as an empty molecule, which then crashed the import plugin. A V3000 reader (atom/bond blocks, charges, bond stereo) was added, and a file the reader cannot parse at all now gets the normal import error instead of a crash. (`bkchem/oasa/oasa/molfile.py`, `bkchem/plugins/molfile.py`)
- **CDXML export lost all bonds and element identity in other programs**: exported bonds carried no `id` attribute (ChemSketch silently drops id-less objects, so only isolated atoms appeared) and heteroatoms had no `Element` attribute, so other programs read every atom as carbon. The exporter now writes document-wide ids, `Element` / `NodeType`, explicit bond orders and charges; the importer also honours the `Element` attribute, so a flipped "HO" hydroxyl label no longer round-trips as holmium. (`bkchem/plugins/CDXML.py`)
- **Ketcher CML import crashed with `KeyError: 'name'`**: the importer only read old CML1-style child elements while Ketcher writes CML2 attributes; the graceful error path itself referenced a nonexistent field; and CML cis/trans bond stereo became unknown bond types that crashed drawing. All three are fixed, and wedge/hash stereo is preserved. (`bkchem/plugins/CML.py`)
- **oasa's CIP priority code was dead on Python 3** (built-in `cmp` and other removed idioms): the priority machinery works again — e.g. FC(Cl)(Br)I is recognised as chiral with priorities I > Br > Cl > F. No BKChem feature calls it yet; fixed as part of the Python 3 sweep. (`bkchem/oasa/oasa/atom.py`)
- **Ring SMILES writing**: oasa's `is_pure_ring()` compared a `filter()` object with a list, so on Python 3 it always answered "not a pure ring". (`bkchem/oasa/oasa/smiles.py`)
- **Two silent Python 3 leftovers**: a type check in the external-data module always passed (`filter()` objects are always truthy), so invalid values were accepted silently; and three dead helper functions in oasa's misc module raised NameError / TypeError if ever called. (`bkchem/external_data.py`, `bkchem/oasa/oasa/misc.py`)

## Fork release 6 — 2026-11-07

### Fixed

- **Chemistry → Read InChI now handles charged molecules**: acetate, formate and hydroxide used to be drawn as the wrong ion (charge +1 with one extra hydrogen — the sign was lost); methylammonium crashed; sulfur-containing molecules crashed even when neutral. 34 of 36 strict checks pass. Remaining limits: diborane and borohydride still fail cleanly (oasa valency model), nitrate still fails with the Localization error (oasa charge allocation), stereo (/t) layers are not yet reflected in the drawing, and multi-component (salt) InChI is still unsupported. (`bkchem/oasa/oasa/inchi.py`)
- **Large molecules drawn from SMILES / InChI overlapped and looked fused**: oasa's coordinate generator never checked for collisions, so in vitamin K, troxerutin and α-tocopherol acetate whole chain segments landed exactly on top of other atoms (distance 0.0). The generator itself is now collision-aware and the cleanest of several candidate layouts is chosen, so all five test compounds on both routes now have 0 overlaps and 0 bond crossings. Streptomycin's InChI also failed for a separate reason (an integer-division leftover) and now reads (40 atoms). Remaining limits: α-tocopherol acetate and troxerutin can still have 1–2 crossings on unlucky layouts; Brilliant Blue FCF's InChI (a multi-component salt) is still unsupported by oasa. (`bkchem/oasa/oasa/coords_generator.py`, `bkchem/oasa_bridge.py`, `bkchem/oasa/oasa/misc.py`)
- **Group substitution could place the new group on top of a neighbouring structure**: replacing a troxerutin hydroxy group with phenyl left a phenyl carbon 0.53 bond lengths from an atom of the neighbouring ring. After expansion, when a severe approach (below 0.6) exists, the new fragment is now rotated rigidly to a freer direction. In the reported example this moves 0.53 → 0.61, so the severe approach is gone — but it stays snug, because rotation alone cannot do better (a layout that reorients the whole molecule, as in the reference drawing, is beyond a local rotation). Substitutions without a clash are left exactly as before. (`bkchem/group.py`)
- **Molfile export wrote a blank line before "M  END"**: every exported .mol file contained a stray empty line in the property block (a Python 3 `filter()` object is always truthy, so the "no property lines" case still wrote a line). Readers tolerate it, so no data was lost, but the file was not what the format specifies. (`bkchem/oasa/oasa/molfile.py`)

## Fork release 5 — 2026-11-06

### Added / Changed

- **SMILES stereochemistry (chirality) support**: Chemistry → Read SMILES now reads `@` / `@@` and draws each tetrahedral centre with a wedge (forward) or hash (back) bond; for ring centres the wedge is placed on a bond pointing out of the ring, so rings stay flat. The reverse direction works too: Chemistry → Generate SMILES emits `@` / `@@` from drawn wedge/hash bonds (the oasa parser kept the stereochemistry, but the bridge code dropped it). Known limitation: for fused-ring systems such as α-Thujone, Generate SMILES can return the mirror image because of a pre-existing problem in oasa's SMILES writer. (`bkchem/oasa_bridge.py`)

### Fixed

- **Generate SMILES crashed on molecules with both a stereocentre and a double bond** (e.g. Pyrethrin II) with `TypeError: unhashable type: 'explicit_hydrogen'`: the class defines `__eq__` without `__hash__`, which Python 3 makes unhashable. (`bkchem/oasa/oasa/stereochemistry.py`)
- **Molfile export crashed for molecules containing a radical**: the radical atom numbers were still sorted with a Python 2 idiom. Export of ordinary molecules was unaffected. (`bkchem/oasa/oasa/molfile.py`)
- **Chemistry → Read InChI failed even for neutral molecules**: the conversion loop's success condition could never become true on Python 3, so it always ended with "Localization of bonds, charges or movable hydrogens failed". Neutral molecules without stereochemistry now import (charged InChI still fails for a separate reason). (`bkchem/oasa/oasa/inchi.py`)
- **Read SMILES crashed on a single-atom string** such as `C` or `O` (division by zero when a molecule has no bonds). (`bkchem/oasa_bridge.py`)

## Fork release 4 — 2026-11-05

### Fixed

- **Molecular Descriptors silently omitted all "Group:" counts** (hydroxy group, benzene, carboxyl group, ...): five Python 3 breakages inside the bundled oasa substructure search made it fail, and the failure was swallowed, so the Group rows simply never appeared in the CSV. A sixth issue in BKChem's own atom class (the substructure search setting a drawing property on template atoms that have no coordinates) is fixed as well. (`bkchem/oasa/oasa/common.py`, `bkchem/oasa/oasa/molecule.py`, `bkchem/atom.py`)
- **CDXML import failed on files written by real applications** (verified with a ChemSketch export): font sizes written as fractions (e.g. `size="10.5"`) raised an error; ordinary hydrogenated labels such as "OH" crashed in the atom code (a Python 3 `dict_keys` leftover); a redraw during import crashed for atoms not yet on the paper; and a charge written with a typographic minus (en-dash, as ChemSketch writes "O–") was imported as a plain text label instead of a charged oxygen atom. (`bkchem/plugins/CDXML.py`, `bkchem/atom.py`)

## Fork release 3 — 2026-11-04

### Fixed

- **CDXML (ChemDraw XML) import failed**: files with a colour table raised an error while reading the colours, and files containing page text, plus symbols or arrows failed as well, so nothing was imported. All four spots are fixed. (`bkchem/plugins/CDXML.py`)
- **Portable build: Import menu was empty and Export showed only SVG**: the import/export plugins are loaded dynamically by name, so PyInstaller's static analysis did not include them in the executable. The build spec now lists the plugin modules explicitly. (`bkchem.spec`)

## Fork release 2 — 2026-11-03

### Fixed

- **Files containing shapes could not be reopened**: a saved file containing a rectangle, square, oval or circle failed to load with "object of type 'map' has no len()". (`graphics.py`)
- **Configure dialog did not show the current font**: in Object → Configure (right-click Properties), the Font tab's family chooser never showed the text's actual font family, and tabs could also appear for selections that have no such objects. (`dialogs.py`)

## Fork release 1 — 2026-11-02

### Fixed

- **Preferences were lost on restart**: the menu language and window size reverted every time. Loading/saving of the preference file was repaired, and the loaded preferences are no longer discarded at startup. (`pref_manager.py`, `main.py`)
- **Startup crash on Tk 9 with Japanese menus**: Pmw's menu hotkey handling crashed on Tk 9 when menu labels contain no alphanumeric characters (as in Japanese). BKChem now builds its menu bar without hotkeys. (`main.py`)
- **Group substitution showed bonds that were not really there**: replacing an atom with a group that cannot fit its valency (e.g. CHO on a ring carbon) displayed a bonded group while the internal data disagreed, and undo then failed or left the group on screen. Such replacements are now refused with a "Can not replace" error and nothing is changed; undo was also repaired (`inspect.getargspec` was removed in Python 3.11). (`context_menu.py`, `undo.py`, `group.py`, `export.py`, `marks.py`, `main.py`)
- **Options → Standard dialog did not work**: it crashed while opening (sorting a Python 3 dict view), and its Save button always failed (Python 2 `file()`), so personal standard values never persisted. Both are fixed. (`dialogs.py`, `paper.py`)
- **Mouse-wheel zoom crashed partway** when a scaled font size was missing from the tuning table, leaving text sizes inconsistent. (`tuning.py`)
- **COOH / COOCH3 could be attached to ring carbons** because the formula parser silently distorted the group to fit. Group substitution now refuses groups on atoms with occupied valency ≥ 2, and the parser itself was hardened to reject distorted parses at higher valencies. (`group.py`, `oasa/oasa/linear_formula.py`)
- **Atom symbols could exceed valency**: e.g. changing a ring carbon to oxygen produced an oxygen with three bonds. Symbol changes are now refused when no valid valency fits (charged species such as oxonium O+ and ammonium N+ remain allowed), including the query-atom fallback path. (`atom.py`, `queryatom.py`)
- **ODF and OpenOffice Draw export failed** with "object of type 'map' has no len()". (`plugins/odf.py`, `plugins/openoffice.py`)
- **Align → Center horizontally / Center vertically failed** with "module 'operator' has no attribute 'div'". (`paper.py`)
- **Chemistry → Check chemistry always reported "OK"**: the molecule validation never actually ran (unconsumed Python 3 `map()` calls). It now reports real findings. A follow-up crash (`ngettext` not defined on systems without a translation file) in the same dialog and in template saving was fixed as well. (`validator.py`, `interactors.py`)
- **Plus signs could not be deleted**, and deleted objects could linger in the internal stack; the Fragment overview's orange highlight marks were never removed from the canvas. (`paper.py`, `dialogs.py`)
- **3D rotation left ghost decorations**: hashed / dashed / dotted bond decorations from before a 3D rotation stayed on screen until the drawing was closed. (`bond.py`)

### Added / Changed

- **"Selected to clipboard as SVG" now also registers an image**: the SVG source used to be registered only as text. On Windows it is now also registered on the clipboard as an `image/svg+xml` image, so Word pastes it as a scalable vector figure ("画像 (SVG)"). (`paper.py`)
- **File dialogs remember the last used folder**: Open / Save / Import / Export (and the Molecular Descriptors / Fingerprints file pickers) used to always start in `C:\Windows\System32`. They now reopen in the last used folder, also across restarts. (`main.py`, `descriptor_dialog.py`, `fingerprint_dialog.py`)
- **About dialog**: added a credit line for this fork at the end of Help → About. (`messages.py`)
- **Portable Windows build**: added `run_bkchem.py` (entry point) and `bkchem.spec` (PyInstaller spec) so a one-folder portable executable can be built; a naive PyInstaller build silently failed inside Pmw before. See README.md for the build steps.
