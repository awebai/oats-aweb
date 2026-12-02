# Machine seat path: provider spec r0

Status: DRAFT r0, design only. It covers only the parts the provider owns.
It starts no seat, changes no code, adds no setting the provider accepts
today, and selects no aweb command. Every argv, schema, setting and code here
is a **proposal**.

The full r1 waits for two things: aweb's fixed seat-binding inputs (B9) and a
decision on how team admission (O4) works.

Sources:
- aweb design `docs/design/oats-machine-identity.md` @ `365c950b` (§4, §6, §7);
- aweb draft `docs/design/b10-seat-binding.md` @ `d4156a78` (§1–§7, cited as
  "B10-draft");
- this repository at `0e1b1bb`.

## 1. Scope

**In scope:** the provider's part of starting a seat on a machine that a
person has added (machine identity §4 and §6):
- how the path is selected;
- the one binding record;
- the executable check;
- the order of checks and effects;
- the phases, refusals and resume rules;
- naming where each aweb input is still missing.

**Out of scope:**
- adding a machine (machine identity §3), which is a separate act the person
  attends, never part of a spawn;
- declared-host and team-owned machines (phase 2), which this path doesn't
  cover and doesn't approximate;
- O4 admission itself;
- every aweb-side check;
- any change to the existing `aw` paths (`local`, `global`, `--join-from`
  roots), which stay as they are.

## 2. Selection (proposal)

The path is selected per seat through the existing provider settings
transport. The existing `identity` setting (today `local` or `global`,
`bin/oats-aweb.mjs` 699–721) gains a third mode:

```yaml
identity:
  mode: machine
  home: /abs/path/to/machine/home      # the machine identity's aweb home
  person: did:aw:...                    # the person the machine answers to
  aweb:
    path: /abs/path/to/aweb             # the native client to run
    sha256: <64 hex>                    # its expected bytes
```

- **Where it may come from:** only the host's own `oats-local.yaml`
  (`settings.oats.aweb`) and the operator's `--provider oats.aweb` flag. The
  provider reads the origins the kernel forwards (`OATS_SETTINGS_ORIGINS`).
  An `identity.mode: machine`, or any `identity.home`, `identity.person` or
  `identity.aweb` key, whose origin is a soul's payload, the workspace or
  unrecorded is refused before any effect, with `E_MACHINE_SETTINGS_ORIGIN`.
  A soul holds no machine path. A file in a repository never chooses the
  binary, its hash, the machine's home or the person: those are the host's
  statement (Appendix D: "A local file never widens anything. It says which
  machine this is, and whose").
- There is no new top-level key, no kernel schema change, and no new parser.
  The root `oats-local.yaml` schema stays closed.
- `team` and `soul` come from the spawn itself: the kernel's default team for
  the soul, and the soul being spawned.
- **Appendix D.** Appendix D describes the machine's file in the joined
  framework (`aweb-local.yaml`). This section is the mapping for the current
  provider and today's `oats-local.yaml`. Appendix D still stands for the
  joined file, and this mapping proposes no change to the spec.
- **Older providers.** A provider before the release that adds this mode
  refuses `mode: machine` at spawn and never reads it as `local` or `global`.
  At `0e1b1bb` that is bin:721, "identity.mode must be either "local" or
  "global"". r1 names the version floor and makes the refusal tell the
  operator to upgrade oats.aweb to that floor. A test pins both: the current
  refusal, and the new provider accepting the mode only from allowed origins.
- The team's namespace is **not** taken as the person's organisation or
  controller authority. The provider infers no authority from it.
- These values point at things; they grant nothing. The provider never reads
  files inside `home` (§4).
- `mode: machine` never falls back to `local`, `global` or `--join-from`. A
  missing or invalid value refuses before any effect.

## 3. The binding record

Each seat has exactly one record, written before its first effect and never
re-pointed. It is the #240 write-ahead pattern: a file in the provider's
state directory in the seat's instance home. B10-draft §1 names this record
as the single orchestration binding.

- **The only retry authority in machine mode.** A machine-mode spawn never
  writes `pending-mint.json`. Retire and resume read this record and nothing
  else for a machine-mode seat. A home holding both files is refused as
  ambiguous, and an operator resolves it.

| Field | Source when pinned |
|---|---|
| `schemaVersion`, `binding_id` | provider (random) |
| `executable` {path, sha256} | settings, after the §5 check passes |
| `seat_home` | An explicit **new** standing home, accepted by the native `standinghome.Resolve` and absent at pin. It is fixed in the binding and never re-derived. Its exact canonical path and placement are a **proposal awaiting review** (for example `<instance home>/.aweb-seat`). It must be neither the instance home itself (which holds kernel and provider entries) nor the frozen `aw` identity directory `<instance home>/.aw` (`localIdentityHome`, bin:1116). Provider state stays at `<instance home>/.oats-aweb` (bin:1935–1943). Freshness and selection are checked by the native interface (**G2**). |
| `team_id`, `soul` | the spawn |
| `issuer` {home, did_aw, registry} | `home` from settings, made canonical. `did_aw` and `registry` come from a **public verified binding output** of the pinned client for that home (B10-draft §3: `who` gives `id`; the registry pin is **gap G2**). |
| `person` | settings; checked against the issuer's chain at preflight |
| `phase`, `in_progress` and each confirmed result | §6. Before each effect call, the step's `in_progress` marker (for example `invite-started`) is written and synced. It is cleared only when the step's result is recorded. |

- **A retry reads the record, never the settings.** The record is the only
  source of selected values and of where to resume. A retry consults the
  current settings only to detect an explicit mismatch with the record. A
  mismatch refuses (`E_MACHINE_BINDING_CHANGED`), and the seat stays partial
  for an operator. It never reselects from them.
- The record holds only what the provider chose and public JSON the pinned
  client returned. aweb never parses it. aweb's native recovery records stay
  with their owners (B10-draft §1).

## 4. Boundaries

- The provider runs the pinned client with `--identity-home`. It never opens,
  lists or parses files inside an aweb home: the seat's or the machine's.
- Freshness of the seat home, issuer key and pin proofs, and the seat-key
  check are aweb interfaces the provider **calls**. It doesn't reimplement
  them (§7).

## 5. Executable check

Hashing a path and then running that same path leaves a gap: anything that
can write the file or a directory above it can swap the bytes between the two
steps. The provider closes it by ownership, not by copying the binary.

- **When the record is pinned:**
  - the provider makes `identity.aweb.path` canonical (`realpath`) and records
    the canonical path in the binding;
  - symlinks in the setting are allowed, so common install paths work. The
    binding holds the target;
  - the file and every directory from it up to `/` must be owned by root or
    by a user other than the one the agents run as;
  - none of them may be writable by the agents' user, group or others (the
    sticky `/tmp` pattern doesn't qualify).
  - Otherwise it refuses with `E_MACHINE_EXECUTABLE_WRITABLE`.
- **Before each call to the client within a start,** the provider makes the
  setting canonical again. It requires the result to equal the recorded
  canonical path, repeats the ownership check, hashes the bytes, and runs that
  canonical path. A mismatch refuses with `E_MACHINE_EXECUTABLE`.

With an executable the agents can't write, the hash and the run see the same
bytes.

`aweb version --json` is supporting evidence only. Installing the client is
the operator's job (servers' provenance). There is never an `aw` substitute.

## 6. Order and phases

| # | Step | Effect | Phase after success |
|---|---|---|---|
| 1 | Validate settings; pin the record (§3) | provider file only | `pinned` |
| 2 | Preflight: executable (§5); issuer is the pinned machine; its chain is valid `nearest_human` naming `person`; seat home fresh; issuer key and pin proof (**G1**); person's team membership (**G5**); team offers soul (**G6**) | none | `preflighted` |
| 3 | Seat home and key (B10-draft §2.3) | aweb | `seat-key` (records `did_key`) |
| 4 | Machine child link and invitation (B10-draft §2.4) | aweb | `invited` (records `invitation_id`) |
| 5 | Request, approve, import (B10-draft §2.5) | aweb | `issued` (records `request_id`, response sha256, registration) |
| 6 | Check before admission (B10-draft §4); seat key check (**G1**) | none | `admissible` |
| 7 | O4 admission (**G7**) | O4 | `awaiting-admission` until the receipt is read back |
| 8 | Check before activation: team cert names pinned team and seat key; owner receipt present (**G7**) | none | `active` |

- Steps 1 and 2 refuse before any native identity or admission effect. Step 1 has already written the provider's own binding record durably. A refusal at step 2 leaves that record with no native effect behind it.
- From step 3 on, a failure after an effect leaves the seat `partial`, at its
  last confirmed phase.
- An `in_progress` marker with no recorded result means the effect may or may
  not have happened. The steps differ:
  - step 3 resumes through `id create --local`'s own idempotent answer
    (B10-draft §5);
  - step 4 (`invite-started` without an `invitation_id`) is `partial:
    unknown` (§7), with no automatic second invitation;
  - step 5 resumes from the native exchange's own records.
- A phase with no marker was never attempted.

## 7. Refusal and resume rules

- **The lost invitation result.** If step 4 started and the record has no
  `invitation_id`, the seat stays `partial: unknown`. It never fixes a second
  invitation, and an operator reconciles it. Durable correlation is **gap
  G3**. A caller-supplied attempt id is an unaccepted proposal to B9, and
  this spec doesn't depend on it.
- **Resuming every other phase:**
  - reuse the recorded values (B10-draft §5);
  - never switch executable, home, issuer or person;
  - a native refusal that the home no longer matches leaves the seat partial
    for an operator.
- **O4.** Until a callable O4 with a typed receipt exists, the provider stops
  at `awaiting-admission`. It continues only from a readback of the team
  certificate and the owner's receipt, and never re-issues admission.
- **The kernel's acmj.21 rule.** A recorded machine chain whose evidence is
  missing refuses. It is never treated as a legacy or chainless seat
  (machine identity §6).
- **Draft provider codes:**
  - `E_MACHINE_SETTINGS`;
  - `E_MACHINE_SETTINGS_ORIGIN`;
  - `E_MACHINE_EXECUTABLE`;
  - `E_MACHINE_EXECUTABLE_WRITABLE`;
  - `E_MACHINE_BINDING_CHANGED`;
  - `E_MACHINE_ISSUER`;
  - `E_MACHINE_PARTIAL`.

  The provider branches on aweb's codes only once stable public codes exist
  (**G4**).

## 8. Gaps the provider stops at

G1–G7 are aweb's, numbered as in B10-draft §7. The provider calls them and
doesn't build them. G8 is a joint review of the provider, the kernel and the
spec, not aweb's alone.

| Gap | What it is |
|---|---|
| G1 | The machine's key and pin proof before seat-key creation, and the seat-key check before admission |
| G2 | Public interfaces: pre-create home freshness and selection, the issuer's registry pin as verified output, native state readback after a partial, and the typed binding input that consume receives |
| G3 | The lost invitation result: durable correlation, or the fail-closed operator path |
| G4 | Stable public refusal codes |
| G5 | The person's team membership: owner and typed evidence |
| G6 | The team/soul offering: owner (aweb or OATS policy) |
| G7 | O4 admission, its receipt and resume |
| G8 | The provider's settings schema and seat-home placement, and §2's mapping for today's provider. These are reviewed jointly by the provider, kernel and spec owners. Appendix D stands for the joined file, with no spec change. |

## 9. Review

- This r0: OATS review lane: oats-expert-juan (author), Pepe-side second
  reader; copied to aweb's Install and coordinator.
- oats-aweb is under the freeze (oats-project/oats#2152). The design may
  go on to r1. The build, and any provider release, wait for Pepe's direct
  yes.
- The provider build follows only after r1 is accepted. It goes test-first,
  against the real pinned client, and Athena reviews it at the exact SHA
  (key/custody).
