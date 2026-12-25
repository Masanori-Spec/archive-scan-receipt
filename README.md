# ArchiveScanReceipt

[配布ZIPをダウンロード](./ArchiveScanReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline audit and minimum-scope static archive group planner for bounded GNU ELF link migrations.** MIT · Python 3.10+ standard library · no package installation or network at runtime.

日本語（配布ZIP内: `README.ja.md`） · Validation and sources（配布ZIP内: `VALIDATION.md`）

## Why

A change in static library order can leave a previously resolved strong undefined symbol unresolved. Grouping every archive is a blunt fix: rescanning can extract other members, introduce new references and change weak-symbol outcomes. A group that works for one executable's root symbols may violate another's reviewed contract.

This tool compares old and candidate archive order on a fixed, explicitly supplied symbol inventory. It finds a common set of permitted non-overlapping contiguous groups that restores selected old outcomes, protects unspecified candidate outcomes and member inclusion, and minimizes the total number of positions covered by groups, then group count, then lexicographic interval order. It never rewrites build files or executes linked artifacts.

## Quick start

In the extracted folder:

    python archive_scan.py plan examples/three-archive-rescan/contract.json --output reviewed-plan.json > receipt.json
    python archive_scan.py check examples/three-archive-rescan/contract.json reviewed-plan.json > checked.json

The example selects group [0,3): C, B and A in the candidate order; D stays outside. Strong requests actually pull B/middle, A/tail and C/extra; weak-only hint remains undefined. The example names and libraries are synthetic. Inspect the receipt before manually adapting your build.

Exit status: 0 ready (including a no-op), 2 hold (no permitted solution or a checked proposal violates its contract), 1 malformed/unsupported input or I/O failure. On hold, **no proposal is written**, and the receipt's reviewed groups are a diagnostic nearest candidate, not a recommendation. Use a new output file; the tool exclusively creates the proposal. Shell redirection itself may truncate an existing stdout destination, so use a fresh path there too.

The check command binds a proposal to a canonical contract SHA-256 and re-evaluates that specific layout. It does not claim that an externally edited but allowed proposal is minimal; use plan to recompute the optimum.

## Input contract

A minimal example:

    {
      "archives": {
        "A": [{"id":"a","defs":["a"],"refs":[],"weak":[]}],
        "B": [{"id":"b","defs":["b"],"refs":["a"],"weak":["hint"]}]
      },
      "old": {"order":["B","A"],"groups":[]},
      "candidate":["A","B"],
      "allowed_groups":[[0,2]],
      "scenarios":[{
        "id":"export-set-1",
        "root":["b"], "root_weak":[],
        "restore":["a"], "free":[],
        "mutable_members":["A/a"]
      }]
    }

- Inventory: each archive contains one or more modeled members (id, strong defs, strong refs, weak refs). Strong providers are globally unique. IDs and symbols follow a bounded ASCII grammar; no path, command, versioned or reserved linker symbol is accepted.
- Both orders contain each archive exactly once. Old groups are sorted internally and non-overlapping; candidate starts with no groups. Intervals are zero-based half-open positions in the respective order. Only candidate intervals explicitly listed in allowed_groups may be selected; length ≥ 2, no nesting or overlaps.
- A scenario is one aggregate ordinary-object prefix. Root references are the undefined strong or weak symbols present at that point; all ordinary objects precede archives. No ordinary-object definitions are modeled. Each root list is disjoint from the other.
- The complete symbol universe is the union of all declared exports, archive refs and scenario roots. Restored symbols must equal their old state. Free symbols may change; **all others must retain their candidate state**, even absent → weak-undefined. All members not in mutable_members must retain candidate inclusion. Changing a member does not itself authorize changes to its symbols. A guard scenario can have an empty restore list; at least one restored symbol must exist across the contract.
- Four outcomes: absent, strong-undefined, weak-undefined, defined:archive/member. A symbol defined even without a request counts as defined. For unresolved symbols strong dominates weak. A weak-only request does not select a member.
- Limits: 1..10 archives, ≤32 modeled members, ≤160 symbols, 1..6 scenarios, ≤16 allowed intervals, ≤8192 permissible layouts, 1 MB text input. Duplicate JSON keys, nonfinite constants and unexpected fields are rejected.

The sample contract requires [0,2), since when A is first no strong reference to a exists yet. Repeated scanning lets A/a resolve b's later request. If a second symbol exported by A/a were protected as absent, the planner would hold unless explicitly allowed.

## Acquire an inventory from a text report

For your own **already reviewed, trusted** ordinary GNU ELF archives, run GNU nm yourself from the directory with simple basename-only names:

    LC_ALL=C nm -A -g -P A.a B.a > archives.nm.txt
    python archive_scan.py inventory archives.nm.txt > inventory.json

This reads text only. For example, use examples/three-archive-rescan/archive.nm.txt as input; compare its inventory.json. Paste the resulting object into archives and complete the orders/policies manually. Capture accepts simple A.a[m.o] lines, strong defined T/D/B/R/S/G, strong undefined U, weak undefined w/v. Definitions must carry a hexadecimal value; undefined lines must not. Weak definitions, common symbols, GNU unique/IFUNC/versioned symbols, other kinds, paths, malformed lines and duplicate providers are rejected. Confirm all modeled archive members and external symbol rows were captured; a symbol report is not an ELF verification or a proof of completeness. Members with no exported symbol cannot be represented as active members in this profile. For root prefix, supply reviewed unresolved symbols considering all ordinary objects together; do not pass root objects as archives.

## Evidence and limits

The receipt reports old, candidate and reviewed member sets and symbol states per scenario, modeled extraction steps (group pass, archive round, requested symbols and prior requesters), changed symbols with their policy, added/removed members, mismatches and layout cost. Trace is a deterministic **model witness**, not the exact GNU link-map ordering. Only final membership and symbol outcomes were compared with native ld. Search visits every legal subset in deterministic cost order up to first feasible; if none, all are visited and the least-violation layout is shown by cost as tie-break.

No full link/success/ABI/semantic equivalence is asserted. GNU ld -r can legitimately leave unresolved symbols and is used solely to inspect relocatable output. This profile excludes multiple providers, weak definitions, common symbols, standalone definitions, shared libraries, linker scripts, file search paths, LTO, COMDAT/section GC/ICF, visibility/versioning, plugin behavior, symbol wrapping, forced extraction, repeat archive occurrences, whole-archive, nested groups and special relocations/linker-created symbols. It does not verify ELF headers, actual archive indices, flags, sizes or binary contents. Check the actual project and complete its normal build separately. Cost is group coverage, not elapsed time or code size. The baseline may itself be unresolved.

## Reproduce tests

From the source folder, in an isolated copy (fixtures.py creates examples, so move the included examples directory aside first):

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

The oracle uses a differently structured graph-closure algorithm, exhaustive subset enumeration and native GNU as/ar/ld/nm. It builds only synthetic, non-executable relocatable fixtures with fixed tool args; no project code is built or executed. Use python -B tests/oracle.py --pure if GNU tools are unavailable. The included examples contain exact receipts, nm text and native observations. See verification/ and VALIDATION.md.
