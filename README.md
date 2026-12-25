# PackKeyReceipt

[配布ZIPをダウンロード](./PackKeyReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline, reversible MessagePack root-map key migration for Python ingestion.** MIT · Python 3.10+ · no runtime packages · no network.

日本語（配布ZIP内: `README.ja.md`）

## Why

A data exporter can emit a valid MessagePack map whose keys have distinct wire types: integer 1, boolean true, float 1.0, Unicode text "sku", and binary bytes 73 6b 75. A Python consumer can reject non-text/binary keys under msgpack's default strict setting. Turning strict checking off can silently overwrite numeric pairs in a Python dictionary. Turning raw-string conversion on can additionally merge a text key with a binary key carrying identical UTF-8 bytes.

PackKeyReceipt reads the pairs **before dictionary conversion**. It produces a bounded, inspectable receipt and optionally writes a new map that meets both tested strict-reader profiles (raw=False and raw=True). Each permitted key rewrite is an explicit new text alias. The original encoded key bytes are captured, all values and the map header stay byte-for-byte unchanged, and the original file can be restored exactly. This is a migration for a **new lookup contract**, not a claim that legacy code looking up the old keys will keep working.

## Run

From the extracted directory:

    python packkey.py plan examples/numeric-collision/input.msgpack
    python packkey.py plan examples/raw-collision/input.msgpack --editable examples/raw-collision/editable.json --output migrated.msgpack > receipt.json
    python packkey.py restore migrated.msgpack receipt.json --output original-restored.msgpack

The optional editable file is a JSON array of unique, 1-based root-pair positions, for example [2,4]. Omit it to allow all root positions. An empty array allows none. First use plan without an output path to inspect the receipt. Existing output paths are never overwritten. Choose **new paths** for shell redirection as the shell itself can overwrite a file before Python starts.

- Exit 0: ready plan / exact restoration. The optional output is created.
- Exit 2: valid supported source, but held migration. The receipt explains why; no output file is created.
- Exit 1: invalid or unsupported source, selection, receipt, or file operation. Diagnostic on stderr.

Plan writes one JSON object to stdout, including source and prospective output SHA-256, root pair count, positions of strict-rejected key categories, typed duplicate and relaxed dictionary collision groups, selection, reasons, and each pair's original encoded key bytes (hex), value-wire SHA-256, new alias if edited, and edit indicator. A ready no-op has matching source/output hashes. Restore requires the ready receipt, verifies the exact migrated SHA, value/position/alias correspondence, reconstructs the source, verifies its hash, and independently replays the deterministic plan before writing the restored file. Keep the receipt with the migrated data; the digest detects accidental mismatch, **not authenticity**. Protect the receipt as source-equivalent key material.

## Definition of the supported profiles

- Exactly one map at the root, no trailing objects. Each root key is a valid UTF-8 string, binary, integer, finite float, boolean or nil. Integer wire widths are not identity. Float identity uses the exact decoded finite binary value including the sign of zero, and ignores width when the decoded value is identical. This tool-defined identity is deliberately stricter than Python equality. Distinct finite float values that round to the same representation on a different consumer are not modeled.
- Values support nil, bool, signed/unsigned integers, finite binary floats, valid UTF-8 text, binary, arrays and nested maps with unique **text-only** keys. Nested maps are validated, never changed. Extension and timestamp tags, invalid UTF-8, nonfinite floats, array/map keys, nested non-text keys or duplicate nested keys are refused.
- Bounds: 4 MiB per MessagePack input/output, 512 root pairs, 1,024 encoded bytes per map key, nesting depth at most 16 (root depth 0), 50,000 decoded objects; 8 MiB receipt, 16 KiB editable JSON. Non-minimal legal integer, text, binary, array and map wire widths are accepted and preserved wherever no rewrite occurs.
- Root duplicate **typed** keys (even different encodings of the same typed identity) are held. The tool does not decide which duplicate is authoritative.
- The two tested destination profiles are msgpack-python 1.2.4 strict_map_key=True, raw=False and raw=True, with normal Python dict materialization. Binary keys may remain. This is not a JSON-key-only export, general MessagePack schema validator, JavaScript interoperability certificate, or cross-language safety guarantee.
- Local files only. Use synthetic fixtures to explore first. Receipt stores original key bytes; do not provide confidential data or live credentials to an untrusted party. This tool does not contact a service or inspect arbitrary external records.

## Why the migration is minimal

Every non-str/bin root key must be renamed to meet strict_map_key=True. After removing typed duplicate ambiguity, each raw=True collision among remaining original str/bin keys contains exactly one string and one binary key with the same bytes. Different such pairs are disjoint; each requires at least one rename. If both are editable, the binary key is renamed to preserve the original Unicode text key. If only one is editable, that key is renamed. If a mandatory key is locked or both keys of a collision are locked, the whole request is held. No edits are emitted on hold.

New alias text has the form "~pk:POSITION", with ".1", ".2", etc. appended as necessary. All original text/binary raw names, including those to be changed, and earlier aliases are reserved. Therefore aliases add no new collisions. The mandatory set plus one key per disjoint collision is a lower bound, and the construction attains it. This minimizes **number of changed root key positions** under the documented profiles, not alias length, storage, or application migration cost.

The raw object scanner preserves the original map-header bytes, pair order, every original value wire span and every unmodified key wire span. It only splices the chosen root key objects. Output is parsed again under the stated constraints. Restoration is byte-level and does not rely on serializing a Python dict.

## Evidence and differentiation

Primary references (checked for this implementation):

- MessagePack specification, object types, map sequence, and serialization formats: https://github.com/msgpack/msgpack/blob/master/spec.md
- msgpack-python README, raw conversion, strict_map_key, and object_pairs_hook: https://github.com/msgpack/msgpack-python/blob/main/README.md
- msgpack-python pure-Python implementation, map construction and strict key check: https://github.com/msgpack/msgpack-python/blob/main/msgpack/fallback.py
- Python built-in mapping types and equal-key behavior: https://docs.python.org/3/library/stdtypes.html#mapping-types-dict

The library's pair hook solves pair retention at decode time; strict key checking solves type admission. Neither option alone creates a minimal, explicitly permitted alias migration across these two profiles, with exact source wire-span retention and a reversible receipt. This project complements those built-in features by combining evidence, all-or-nothing planning, and exact restoration. It differs from MemberReceipt (JSON repeated member names) because MessagePack typed keys and Python decoder projection can collide even when no typed source key is repeated. No patent or market novelty is claimed.

## Verification

PackKeyReceipt itself uses only the Python standard library. The optional independent oracle uses **already installed msgpack 1.2.4**, both its C extension and pure Python fallback. No package installation is needed for the main tool.

    python -B tests/oracle.py
    python -B tests/guards.py

The oracle constructs synthetic wire cases independently, uses real msgpack streams to split keys and values, tests actual dictionary construction under both raw settings and strict/relaxed modes, and searches all allowed small-case key rewrite subsets using a separate alias scheme. The 512-pair no-op is a direct native boundary check, not an exponential search. It verifies every candidate ready/held outcome, minimum edit count, original map header, unchanged key wires, exact unchanged value wires, pair order, and native reading after byte-exact restoration.

Recorded result (see verification/oracle.json): 277 contracts / 1,881 root positions; 140 ready, 137 held; each implementation tried 10,806 alternative maps and agreed with the minimum. Both reported 498 strict rejections across the two raw settings (249 sources) and 264 overwritten pair instances across relaxed settings (117 raw=False, 147 raw=True). 329 chosen rename positions; 768 unchanged key wires (565 outside selection); 1,097 unchanged value wires / 60,484 value bytes. Every ready file restored exactly; 20 no-ops. 41 real plan CLI invocations and 22 restore invocations in the native oracle. The two independent readers are implementations of the same Python package, not unrelated ecosystems.

The stdlib guard suite exercises 92 malformed wire forms, 15 invalid selection files, 28 receipt/migrated-file mismatch cases, 9 boundary/overwrite checks, and 138 CLI invocations. CLI and fixtures were exercised under Python 3.12.16 and 3.13.5. The included 16 cases in examples/ are generated via the actual CLI; they cover typed numeric collision, Unicode-text/binary collision, locked choices, duplicates, alias reservation, large integer precision, exact/inexact float width, nil, no-op and empty maps. Native oracle was run under the runtime with msgpack 1.2.4; the other runtime was used for stdlib guard checks and deterministic example regeneration.

No production data, user study, throughput benchmark, independent third-party parser outside msgpack-python, JavaScript decoder, arbitrary nested map migration, or extension-type support is claimed.
