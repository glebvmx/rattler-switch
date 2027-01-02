# Evidence matrix

The [v0.1.11 release notes](https://github.com/glebvmx/l2-switch/releases/tag/v0.1.11) freeze the P01–P16 results, indexed FDB, port flush and RSTP through target selection at [fc489b8](https://github.com/glebvmx/l2-switch/commit/fc489b89c1743c26d6d8993af1f19496a25aa110). The [framing proofs](#rst-bpdu-framing) were added on the development branch after that release.

The P01–P16 matrix for the 0.1.0 source series applies to the implementation and proof inputs checked at [3f32bbb](https://github.com/glebvmx/l2-switch/commit/3f32bbb7b6c1731e2bc07368a44594a98f24a0cb) on x86-64 Linux. For the exact release revision, full stand digest and source archive digest, consult the [release notes](https://github.com/glebvmx/l2-switch/releases). The [stand record](evidence/README.md) identifies the checked inputs and results.

The library functions carry total Rattler contracts. The [bridge entry point](bridge/src/lib.rt) refines [the transition](bridge/specs/Lib.antt). The proof modules below use those same definitions. Each ID names an argument in that chain. Bounds safety is a family of generated verification conditions. The remaining rows use named AnTT declarations in addition to the generated obligations.

| ID | Checked property and scope | Checked declarations and implementation |
|---|---|---|
| P01 | Both round trips and validity on successful parse of octets | [Roundtrip](ethernet/specs/Roundtrip.antt) `frame_roundtrip`, `parsed-valid`, `wire_roundtrip` and [parse, serialize](ethernet/src/lib.rt) |
| P02 | Index, slice, word and arithmetic safety under each function's preconditions on the selected target | Total crates listed in [the original switch manifest](https://github.com/glebvmx/l2-switch/blob/3f32bbb7b6c1731e2bc07368a44594a98f24a0cb/ci/switch.sha256), including [ports.index](ports/src/lib.rt), [IPv4 reads](policy/src/lib.rt) and [step](bridge/src/lib.rt). Excludes the stream adapter and resource limits |
| P03 | Both endpoints admit the same VID. Reparsed output recovers it, including PVID and priority tags | [VLAN lemmas](vlan/specs/Lemmas.antt) `classified-member`, `classified-delivery`, `tagged-output`, `untagged-output`, `reclassifies`, [Wire](bridge/proofs/Wire.antt) `wire-constraints` |
| P04 | An output with the ingress ID implies hairpin | [Pipeline](bridge/proofs/Pipeline.antt) `ingress-key`, `constraints`, `no-hairpin` and [path](control/src/lib.rt) |
| P05 | Forwarding requires administrative enable, no blocked role and mode 2 on both ends | Pipeline `ingress-iff`, `open-link`, `constraints`, [SwitchLaw](model/src/Lib.antt) `forwarding` and [from_stp](ports/src/lib.rt) |
| P06 | Isolated endpoints cannot exchange a frame | Pipeline `separation`, SwitchLaw `isolation` and `copy_to` |
| P07 | Bounded FDB with at most one entry for each VID and MAC | [FDB lemmas](fdb/specs/Lemmas.antt) `learned-unique`, `learned-bounded`, `kept-unique`, [Trace](bridge/proofs/Trace.antt) `reachable` |
| P08 | Refresh or move an existing key, insert with space, preserve other keys, leave full misses unchanged | FDB `replacement`, `with-space`, `full-miss`, `learned-lookup`, [learn](fdb/src/lib.rt) and bridge `process` |
| P09 | At a valid tick, each hit expires at or beyond TTL and survives below TTL. Misses stay absent | FDB `expires`, `survives`, `kept-miss`, `age` and bridge `manage` |
| P10 | Match a learned unicast in the updated table, otherwise consider all ports for unknown or group destinations. No fallback on a suppressed hit | Pipeline `selection`, `copy-exact`, `pipeline` with bridge `addresses`, `destination` and `process` |
| P11 | Denied ingress cannot learn. Each output requires its own permit. IPv4 delegation requires both validity and permit | Pipeline `denied`, `ingress-iff`, `constraints`, [Decisions](policy/proofs/Decisions.antt) `attached_empty`, `first_hit`, `skip_miss`, `delegated` and [permit](policy/src/lib.rt) |
| P12 | One successor and one ordered output vector for the same state, optional frame and event | Trace `deterministic`, Wire `ordered-trace` and bridge `step` |
| P13 | A validated and generation-matched change commits in one step. Rejection leaves state intact | Trace `commit`, `reject`, `projection`, [valid](ports/src/lib.rt) and bridge `manage` |
| P14 | Every output has an ingress witness, a configured egress, all gates, exact bytes and a reparsed frame | Pipeline `every-output`, `witness`, `constraints`, Wire `wire-constraints` and bridge `copies` |
| P15 | Every configured port satisfying the independently specified path gets one copy in strictly increasing ID order | Pipeline `ingress-iff`, `sufficient`, `once-in-order`, Wire `ordered-trace` |
| P16 | Table, configuration, snapshot alignment and clock invariants at every finite prefix from initialization | Trace `initial`, `preserved`, `trace`, `reachable`, `ordered-ports`, `projection` and bridge `init`, `step` |

The `Path` witness never refers to a produced output. It uses the shared VLAN classifier, ACL, address filter and learned-table semantics. Its eligibility formula expands the forwarding gates independently of the output loop. The constructive theorem `sufficient` takes a configured index and a path and returns an output index. Together with strict order this rules out both a drop-all implementation and duplicate copies.

## Indexed FDB research after v0.1.0

[Index.antt](fdb/specs/Index.antt) defines 257 ordered chains. The bucket number is `((MAC mod 257) + VID) mod 257`. A lookup still compares both fields.

| Declaration | Scope |
|---|---|
| `slot-bound` | For all natural VID and MAC values the slot is below 257. |
| `chain-find` | Searching the selected chain returns the same first entry or miss as searching the entire list. This holds even with collisions and duplicate keys. |
| `chain-kept` | Projecting a chain commutes with removal by key, port or expiration. |
| `chain-updated` | An accepted write updates just its selected chain. The global capacity decision remains in `learned`. |
| `indexed-update`, `indexed-purge` | Updating a stored chain or purging every chain preserves agreement with the ordered list for every in-range slot. |

The [Rattler FDB](fdb/src/lib.rt) carries both a size invariant and the `indexed` predicate. The [implementation proofs](fdb/proofs/Lib.antt) establish them at initialization, learning, aging and port removal. A full miss returns the input table. The `lookup-returns` proof combines the slot bound, the stored chain invariant and `chain-find` to recover the original lookup contract. The bridge still reasons about capacity and the ordered list through [Table](fdb/specs/Lib.antt). Equality in this model concerns observable state, excluding allocation and physical layout.

[TestFDBCollisions](sim/boundaries_test.go) checks outputs and ordered snapshots against the Go oracle. The [current manifest](ci/switch.sha256) pins the linked verdict and proof objects. These checks make no claim about uniform hashing, constant-time lookup or performance.

## Port flush after v0.1.0

The [bridge specification](bridge/specs/Lib.antt) and [trace proofs](bridge/proofs/Trace.antt) cover an explicit controller command with no frame bytes.

| Property | Checked result |
|---|---|
| Admission | `flush-epoch` requires the current nonzero generation, a prior nonzero sequence and strict increase. `flush-stale` rejects replay. `flush-unknown` uses the link alignment invariant to reject an unconfigured port. |
| State and output | `flush-reject` preserves the state. `flush-commit` changes only the sequence and FDB. Both return no frames. |
| Membership | Under the state invariant, `flush-hit` removes a hit exactly when its current port matches. Every other hit keeps the entire entry, including its timestamp. `flush-miss` preserves absence. Both quantify over VID and MAC. |
| Composition | `preserved`, `reachable` and `projection` include this event. The control projection tracks the shared sequence. The [pipeline](bridge/proofs/Pipeline.antt) covers the silent command and the rejection of accompanying frame bytes. |

The controller supplies the decision and target. The separate [RSTP target calculation](#rstp-topology-change-targets) covers selection within a confirmed snapshot. The controller supplies the [port mapping](#fdb-flush-planning) and dispatches the [ordered commands](#ordered-flush-commands). A sequence of port flushes has no joint atomicity guarantee.

## RST BPDU codec after v0.1.0

The [total Rattler functions](rstp/src/lib.rt) implement the [AnTT specification](rstp/specs/Lib.antt) for the [strict payload profile](DESIGN.md#rst-bpdu-profile). The [round-trip proofs](rstp/specs/Roundtrip.antt) use natural numbers for machine words. `Valid` supplies field widths and the flag restriction. `Bytes` restricts list elements to octets.

| Property | Checked result |
|---|---|
| Fields to bytes and back | `field-roundtrip` proves that each valid record encodes successfully into 36 octets and decodes to the identical record. |
| Bytes to fields and back | `parsed-valid` establishes all record bounds on a successful parse of octets. `wire-roundtrip` proves that encoding the result reproduces the entire input. |
| Rejection | `decoded` recovers the length, header, flag and final-octet checks and the decoded fields. `reject` covers every failed profile check. `reserved` excludes encoding a set high flag bit. |

The [driver test](harness/rstp_test.go) compares individual decoded numbers against Go and checks the re-encoded bytes. The stand checks the linked verdict and [compiled proof digests](ci/switch.sha256). The codec proves no properties of LLC framing, BPDU reception policy, role selection, timer validity or protocol transitions.

## RST BPDU framing

The [AnTT theorems](rstp/specs/Framing.antt) compose the [IEEE 802.3 and LLC envelope](DESIGN.md#rst-bpdu-framing) with the checked 36-byte codec.

| Property | Checked result |
|---|---|
| Structured round trip | `frame-roundtrip` gives successful serialization and recovery for a six-byte source, valid payload fields and zero or seven padding bytes. |
| Accepted frames | `checked` ties success to the destination, declared length, LLC header, total size, source, inner decoder and exact padding suffix. `valid` establishes the field and size premises on byte inputs. |
| Wire round trip | `exact` reconstructs every accepted octet, including nonzero padding. |
| Size and rejection | `wire-size` gives the precise envelope length. `bad-padding` and `bad-flags` reject malformed padding lengths and reserved flag bits on serialization. |

The [stream test](harness/framing_test.go) exercises every length field, 15 byte positions, truncations and 512 pairs of padded and stripped captures. It also checks rejection on the ordinary data path. FCS, source policy, reception, transmission and protocol state updates are outside the framing proof.

## RSTP reception

The [AnTT theorems](rstp/specs/Reception.antt) cover the [single-port update](DESIGN.md#rstp-reception) for a sequence of captures and whole-second intervals.

| Property | Checked result |
|---|---|
| Input validation | `invalid` characterizes failure by the old row alone. `malformed`, `rejected` and `ignored` show that ignored captures only advance the clocks and expire the old message. |
| Replacement | `expired` records an eligible arrival at or after expiry. `live` distinguishes repeated information, changed information from the same sender port, a better vector and a losing competitor. |
| Provenance | `accepted` and `updated` tie each write to a decoded, eligible frame and its classification. The resulting row is the advanced row with the received BPDU and its computed lifetime installed. |
| Invariant | `fresh` excludes retained messages with zero remaining lifetime. `preserved` and `sequence` establish row validity after a step and existence of a valid final row for every finite trace starting from a valid row. |

The [Go test](harness/reception_test.go) compares the linked driver with network-order byte comparisons, checks expiry ties and feeds changed Proposal flags to synchronization. The proof covers the received record on one port. It assumes a controller supplies timing and port identity. It does not establish peer authenticity, global role consistency, convergence or loop freedom.

## RSTP snapshot reception

The [AnTT theorems](rstp/specs/Arrival.antt) compose [single-port reception](#rstp-reception), timer expiry and local role selection in [one snapshot step](DESIGN.md#rstp-snapshot-reception).

| Property | Checked result |
|---|---|
| Atomic result | `checked` and `complete` characterize success by the row limit, original clock checks, full-ID lookup, target transition, updated rows and election on those rows. `election-failure` excludes a partial result when selection fails. |
| Single interval | `once` identifies exactly one original position with the full target ID. Its output and action match `receive_info`. Every other position contains exactly `elapse` of its own input for the same interval. |
| Invariants and roles | `stable` preserves the row count and establishes consistent timers and ordered output. `elected` ties each returned role to the row at the corresponding index and the final root vector. |

The [stream test](harness/arrival_test.go) checks full rows and uses sorted network-order keys for election. It covers 512 generated snapshots, expiry boundaries, path overflow and the 255-port limit. The controller owns scheduling and activation. This local proof does not establish global convergence or loop freedom.

## RSTP flags and priorities

The [priority proofs](rstp/specs/Priority.antt) use the [pinned election specification](https://github.com/glebvmx/stp/blob/v0.1.0/election/specs/Lib.antt) for vectors, cost addition and ordering. The [implementation](rstp/src/lib.rt) accepts a 32-bit local cost and satisfies the same mathematical addition contract. The dependency's executable addition takes a 16-bit local cost.

| Property | Checked result |
|---|---|
| Advertised flags | `flags-roundtrip` covers every combination of five booleans and four roles. `octet-roundtrip` covers every value below 128. `decoded-flags` links successful BPDU parsing to the flag inverse. `reserved-bit` rejects values from 128 upward. |
| Root path | `path-key` adds the local cost exactly and preserves all four IDs if the sum fits. `overflow` excludes an overflowing result. `positive-cost` proves that a successful positive increment strictly worsens an otherwise identical vector. |
| Comparison | `local-order` reduces a message tie on the advertised fields to the receiving Port ID. `path-order` reduces comparison of two successful extensions to the five input components with their respective sums. Flags and timers cannot change this order. |

The [Go checks](harness/rstp_test.go) use network-order byte comparisons and inspect the bridge before and after the test stream. Neither the stream protocol nor the Go oracle is formally verified.

## RSTP root choice

The [loop invariant](rstp/proofs/Invariants.antt) relates the remaining scan to the original input for both validation and winner selection. The [AnTT proofs](rstp/specs/RootChoice.antt) use the [ordered snapshot profile](DESIGN.md#root-port-selection). The dependency exports its comparator and election specification across the crate boundary. The required order lemmas are checked locally.

| Property | Checked result |
|---|---|
| Admission | `accepted`, `reject` and `selected` characterize the count bound and row checks, including a late invalid record or overflowing remote path. |
| Minimum | `election` equates the scan to the pinned election over the bridge and non-reflected paths. `selected` gives an origin and a lower bound against the bridge and every eligible row. `unique` proves that any two such minima coincide. |
| Receiving port | `distinct` excludes repeated receiving port numbers. `root-port` returns either the bridge vector or a unique input position with a positive port number, different sender address, exact path sum and strictly lower root ID. |

The [independent Go test](harness/root_test.go) sorts network-order keys. The theorem assumes a supplied snapshot. It makes no claim that packets were fresh, ports were enabled, the snapshot was complete or that a selected path is safe to activate. Timers, remaining roles and network convergence are outside this result.

## RSTP local roles

The [AnTT theorems](rstp/specs/Roles.antt) cover [local selection](DESIGN.md#local-port-roles). The [loop invariants](rstp/proofs/Invariants.antt) relate the accumulated messages and role list to the full input.

| Property | Checked result |
|---|---|
| Admission | `complete` gives a result for every bounded, ordered snapshot whose stored messages pass root validation. `reject` covers excessive counts, invalid port rows and failed root election. |
| Coverage | `snapshot` ties the returned vector to the election on stored messages and proves the length and pointwise order of the role list. |
| Root role | `root-role` proves absence for a local win and exactly one Root position for a remote win. Its witness identifies the enabled input port before filtering. |
| Other roles | `disabled` proves the equivalence with a disabled input. `no-message` gives Designated for an enabled port without a stored message. `non-root` uses strict priority and the other-port reflection predicate to distinguish Designated, Backup and Alternate. |

The [Go test](harness/roles_test.go) sorts path keys and compares raw advertisement bytes. The proof assumes the controller's input. It does not establish alignment with a live configuration, safe activation of selected roles or convergence.

## RSTP synchronization

The [synchronization proofs](rstp/specs/Sync.antt) cover the [single Proposal profile](DESIGN.md#proposal-synchronization). `checked` and `complete` link the result to a fresh computation of local roles. `coverage` and `observed` require matching counts, IDs and roles with selection complete and no update pending. `source` identifies the proposed port and `remote` checks its role, Proposal bit and sender address against the stored message.

`pending` specifies each discard request. `safety` proves that readiness excludes both learning and forwarding on every non-Root port. Conversely `blocked` gives a non-Root witness and its discard request when `quiet` is false. The [Go test](harness/sync_test.go) exercises both Proposal targets for every combination of learning and forwarding on a six-port example. Neither the proof nor this test establishes observation freshness or actual discard completion.

## Fresh Proposal

The [AnTT theorems](rstp/specs/Fresh.antt) connect [snapshot reception](#rstp-snapshot-reception) to [synchronization](#rstp-synchronization) for the [current capture](DESIGN.md#fresh-proposal).

| Property | Checked result |
|---|---|
| Arrival and suppression | `retain` preserves a failed or successful arrival regardless of observations. `ignored` excludes any plan on an ignored frame, including when the old Proposal is still live. |
| Current frame | `source` identifies the decoded input BPDU in the target row, its set Proposal bit, a different sender address and the resulting Root or Alternate role at that position. |
| Plan | `checked` ties a plan to a non-ignored arrival, aligned observations and the existing synchronization result. `complete` gives the exact readiness and discard mask for a confirmed new offer. |
| Readiness | `safety` ties each observed role to the final election and requires completed selection with no pending update. When ready, every observed non-Root port has stopped learning and forwarding. |

The [Go test](harness/fresh_test.go) checks full arrivals with and without a plan, role changes at expiry, reflections, stale observations and flag combinations. The proof covers one event. Replay prevention between calls, real observation times and agreement transmission remain outside it.

## Pending Proposal

The [AnTT proofs](rstp/specs/Pending.antt) cover [discard completion](DESIGN.md#pending-proposal) using one initial capture followed by clock intervals and observations.

| Property | Checked result |
|---|---|
| Origin and termination | `start` ties a waiting round to a decoded Proposal at the target. `terminal` rejects polling a closed or ready round. |
| Recheck | `checked` and `complete` relate each poll to the timer step. `changed` cancels the plan on a role change. `current` and `resume` connect a surviving plan to synchronization with unchanged roles. |
| Finite traces | `sequence` reduces the final rows and election of any nonempty successful poll sequence to one advance by the summed intervals. A surviving plan uses the last observations and preserves the original roles. |
| Expiry and readiness | `live` requires strictly more remaining target lifetime at the start than the elapsed duration. `safety` rules out observed learning and forwarding on every non-Root port when ready. |

The [stream test](harness/pending_test.go) covers partial discard, cancellation, 42 pairs of intervals and up to 256 polls. The trace assumes no intervening capture or configuration change. It establishes no real-time scheduling, transmission, convergence or network-wide loop freedom.

## Agreement request

The [AnTT proofs](rstp/specs/Agreement.antt) cover the [request transition](DESIGN.md#agreement-request) and its composition with reception and polling.

| Property | Checked result |
|---|---|
| Availability | `skip` preserves a pending or closed round. `ready` and `issued` prove both directions of the ready condition and preservation of the timed rows and election. |
| At most once | `once` shows that after a request the returned round is unchanged by another take, yields no further request and rejects every poll. |
| Binding | `immediate` and `delayed` establish `Bound` at reception and after any nonempty successful poll sequence. The receiving row still holds the input Proposal, its role is Root or Alternate and the request uses the original bridge, full receiving ID and final elected vector. |
| Readiness | `safety` excludes learning and forwarding on every observed non-Root port in the last sample supporting the request. |

The [driver test](harness/pending_test.go) compares both takes and the complete residual snapshot. The guarantee follows one round through its returned states. External replay, actual link state, wire transmission and network convergence remain outside the proof.

## Agreement frame

The [AnTT proofs](rstp/specs/AgreementFrame.antt) compose [frame preparation](DESIGN.md#agreement-frame) with the request transition and existing codecs.

| Property | Checked result |
|---|---|
| Request | `issued` extracts the exact successful take and both validation results. `complete` proves the converse. `skip` preserves the round on failure. `once` excludes a second frame even with different inputs. |
| Advertisement | `fields` relates the decoded flags, identifiers, cost, source and timers to the request, confirmed observation and timer values. `port-state` checks target identity, selection, Root or quiet Alternate, and TC from the target row. |
| Times | `clocks` checks the effective timer constraints, the local root case and remote age rounding on both sides of the half-second boundary. |
| Wire | Given the six-byte source length and Rattler widths of bridge, target, elected root ID and cost, `wire` proves successful encoding, length 60 and recovery of the same frame by decoding. |

The [Go oracle](harness/agreement_frame_test.go) compares the frame and residual state byte for byte. The proof assumes ordered controller events and fresh samples. It covers frame preparation without transmission, rate control or a network-wide convergence claim.

## Agreement transmit eligibility

The [AnTT proofs](rstp/specs/Transmit.antt) relate one [transmit decision](DESIGN.md#agreement-transmit-eligibility) to frame preparation and the resulting timed snapshot.

| Property | Checked result |
|---|---|
| Deferral | `deferred` covers a failed guard, zero Hello timer, exhausted count or excessive limit. `unchanged` proves that every result without a frame preserves the entire round. |
| Eligibility | `sent` extracts the target row, successful guard and identical prepared frame. `complete` proves the converse given those inputs. |
| Accounting | `accounting` ties the changed row to the advertised Port ID and the Proposal target. Its count increases by one within the limit and its Hello timer reloads. `Single` preserves length and every other index. The election stays fixed and the plan clears. |
| One issue | `once` excludes a second issue from the returned round even with different transmit parameters or a different limit. |

The [Go oracle](harness/agreement_frame_test.go) compares the frame and every row after two attempts. [Timer cases](harness/pending_test.go) exercise opposite budgets on Root and Alternate and the tick at Hello expiry. The proof assumes rapid mode, a current sample and serialized use of returned rounds. It establishes no eventual issue, physical delivery, standards conformance or network-wide loop freedom.

## Deferred Agreement

The [AnTT proofs](rstp/specs/Wait.antt) cover one [wait step](DESIGN.md#deferred-agreement) and its composition with a retry.

| Property | Checked result |
|---|---|
| Admission | `admissible` requires a ready plan, bounded parameters, at most one second and a blocked release for every transmit input at that limit. `complete` constructs the result from the guard and a valid timer step. |
| Timers | `checked` identifies the exact post-tick election, recheck and periodic action. The port projection is unchanged by that action. `reload` replaces one row, retaining its post-tick count. `skip` leaves a live timer or a non-ready round untouched. |
| Freshness | `current` ties every surviving plan to unchanged roles, synchronization on the new observations and a target lifetime strictly greater than the interval. |
| Retry | `retry` binds the issued Port ID to the original target of the wait and proves every observed non-Root port is neither learning nor forwarding. |

The [Go cases](harness/wait_test.go) compare the complete residual state, including a timer reload while the budget remains exhausted. The proof assumes a current sample and consistent configuration across calls. Longer wait sequences are tested up to 256 steps. Eventual transmission and general periodic BPDU generation remain open.

## Agreement exchange

The [AnTT proofs](rstp/specs/ExchangeTrace.antt) follow the [exchange API](DESIGN.md#agreement-exchange) over finite lists of elapsed intervals and observations.

| Property | Checked result |
|---|---|
| Sample binding | `start` binds the original target and configuration to the initial sample. `sequence` preserves both across any number of accepted steps and identifies the final lookup, including an empty trace. |
| Link type | `link-start` recovers the original point-to-point result. On shared media `shared-link` preserves the received rows and election, removes the plan and rules out both release and further steps. |
| Wire state | `release` locates the transmitting port in that sample and ties the decoded Agreement, Learning and Forwarding bits and the full Port ID to a successful release. Its successor has no plan. |
| Cancellation | `closed` makes release an identity with no frame and rejects every nonempty suffix from a planless exchange, including after issue. |

[Opcode 26 tests](harness/wait_test.go) compare both release attempts, the complete wire frame and residual snapshot. They include renewed discard while waiting, timer service, changing Root flags, cancellation, invalid continuation and the 256-sample limit. The proof covers one threaded exchange. It assumes the controller supplies current observations and cannot prevent replay of the original input as a separate exchange.

The same harness uses opcode 46 to compare both media on a newly recorded Proposal. It checks shared reception with quiet and forwarding neighbors, rejects an extra poll on a closed round and compares the point-to-point result with opcode 26. After delayed discard the actual reply bytes drive the [receipt tests](harness/receipt_test.go), including a missing capture followed by a role or medium change and late delivery. The controller supplies the medium and terminates the exchange on link changes.

## Agreement receipt

The [AnTT proofs](rstp/specs/Receipt.antt) cover the [proposing side](DESIGN.md#agreement-receipt) for one controller-ordered exchange.

| Property | Checked result |
|---|---|
| Origin | `registered` ties the private outstanding state to a decoded Designated Proposal and the original epoch. `survivor` shows that any offer remaining after a finite prefix is the original one with no earlier acceptance. |
| Acceptance | `accepted` checks the current and captured epochs, selected Designated port, vector and link mode. `wire` identifies the decoded reply, flag bits, root and priority comparison. `complete` proves acceptance for a current offer and matching frame. |
| Stale events | `stale` preserves a live offer on a capture epoch mismatch. `changed` proves that loss of the Designated role or a current epoch change closes the offer and prevents acceptance through any suffix. |
| Consumption | `once` and `closed` exclude a second acceptance, including after role recovery. |

The [driver cases](harness/receipt_test.go) use frames produced by the Root and Alternate exchange tests, sweep all 256 flag octets on each side, and check duplicates, stale queues, local invalidation, malformed envelopes and 256 events. Epoch assignment and actual capture time are controller inputs. The receipt proof does not cover replay first observed after reissue or hardware delivery.

## Agreement and port transition

The [AnTT proofs](rstp/specs/AgreementStepProof.antt) connect [one combined step](DESIGN.md#agreement-and-port-transition) to both component specifications.

| Property | Checked result |
|---|---|
| Same snapshot | `checked` and `complete` characterize success with one timer advance and target lookup. `composition` identifies the election, the receipt on that role and the exact `port_step` with the derived Agreement flag. |
| Ordinary transition | `cancelled`, `stale` and `invalidated` recover the entire request with `agreed=false` for a missing offer, either epoch mismatch, a different role or loss of proposing eligibility. |
| Acceleration | `accelerated` requires acceptance for either Designated promotion with delay remaining. Entry to Forwarding requires observed learning. `confirmed` binds acceptance to the full port, elected vector, epochs and reply and closes the offer. |
| Positive case | `promote` proves the requested phase for an accepted Agreement with the remaining guards clear. |

The [Go cases](harness/agreement_step_test.go) compare receipt, residual offer, phase, delay, election and all timed rows. They cover 1,536 combinations at the expiry boundary, election changes, both reply roles and malformed input. This is a single-step guarantee. The controller owns observation freshness and epoch changes.

## Port phase confirmation

The [AnTT module](rstp/specs/Confirmation.antt) checks the [controller boundary](DESIGN.md#port-phase-confirmation) across successive samples.

| Property | Checked result |
|---|---|
| Issuance and election | `issued` ties the command to the combined step, bridge, full port ID, generation and exact change. `tick` reduces each valid poll to resolution on the new timer snapshot and election. |
| Rejection | `cancelled` closes the command on bridge, generation or elected role change and target removal. `queued` preserves a live command on an unrelated report. `unchanged` preserves all post-tick rows and the election on every unconfirmed result. |
| Confirmation | `accepted` and `complete` characterize the matching target, both generations, roles, stable selection and exact phase. Success consumes the command. `closed` excludes a second confirmation when carrying the result forward. |
| Delay | `delay` preserves every row on a hold. Otherwise the existing single-replacement lemma identifies the target index and preserves every other index. The replacement retains all fields except `fd_while`. |

[Opcode 29](harness/confirmation_test.go) exercises 1,920 combinations, expiry during confirmation, role and generation cancellation, replay, holds and a 256-sample trace. It compares the final election and every timed row. Generation uniqueness, accurate reports and physical application remain controller obligations.

## RSTP timers

The [timer proofs](rstp/specs/Timers.antt) use the [explicit tick profile](DESIGN.md#port-timers). The [loop invariants](rstp/proofs/Invariants.antt) tie the timed rows and their projection to the original input.

| Property | Checked result |
|---|---|
| Received lifetime | `lifetime` characterizes zero lifetime on both sides of the half-second boundary. `interval` gives the exact positive duration and its bounds of 768–196,605 units for a 16-bit Hello Time. |
| Countdown | `countdown` gives the exact zero threshold and remaining duration. `tick-add`, `elapse-add` and `batch` compose elapsed times across all timers, the transmit counter and message removal. |
| Expiry | `preserved` maintains the message and timer consistency predicate. `size`, `position` and `expiry` preserve the port metadata and order and retain the message exactly until expiry. |
| Election | `reelect` and `complete` characterize acceptance and election on the updated snapshot. `two-steps` equates two successful steps to a combined step. The sum must fit the 32-bit interface to call it directly. |
| Synchronization | `proposal-live` requires any successful check on the resulting snapshot to have a source at the target ID with more received lifetime than the elapsed interval. |

The [driver tests](harness/timers_test.go) feed returned timer values and message presence into later events. The scheduler, real elapsed time, elapsed intervals containing other actions, and state transitions triggered by the other timers remain outside the proof.

## RSTP port state transitions

The [AnTT theorems](rstp/specs/Transitions.antt) cover a [single non-edge port request](DESIGN.md#port-state-transitions) evaluated after timer expiry and role selection.

| Property | Checked result |
|---|---|
| Target | `checked` identifies a matching timer row and role at the same index of the updated snapshot. `complete` gives the exact decision for a present port after successful election and a valid delay. |
| Role and state | `discard` gives the reset on a veto. `active` restricts Learning and Forwarding to stable Root or Designated roles and checks synchronization, dispute and re-root guards. |
| Order | `hold`, `learn` and `forward` specify waiting and permitted steps. `enter-learning` requires release and reloads the delay. `no-skip` and `forwarding` require observed learning for every Forwarding result. |
| Acceleration | `rapid` requires the role-specific condition to bypass a running delay. `others` checks the re-root timer of every other port when retirement succeeds. |

The [driver test](harness/transitions_test.go) covers all 40,960 combinations of five elected roles and thirteen binary inputs on one fixture, plus delay boundaries, stale roles, malformed requests and port count limits. Timing, observations and protocol flags are controller inputs. The proof does not establish their freshness, actual actuation, conformance of a complete RSTP state machine or network-wide loop freedom.

## RSTP topology change signals

The [AnTT theorems](rstp/specs/TopologyChange.antt) cover one [rapid signalling step](DESIGN.md#topology-change-signals) on confirmed port state.

| Property | Checked result |
|---|---|
| Snapshot and target | `checked` ties a successful result to the selected role and timer at the same position after expiry and to a stable observation. `complete` gives the exact result for a matching original row, successful election and valid controls. |
| Local detection | `detection` requires entry on a non-edge Root or Designated port with observed learning and forwarding. `entry` gives detection, propagation, a new information request and a positive timer. |
| Repeated events | `steady` excludes repeated local detection, propagates exactly fresh receipts and requests new information only for propagation onto an idle timer. `inactive` clears all signals and the countdown. |
| Timer | `running` preserves a positive remainder on an active port. `reload` gives the exact conditions for starting an expired timer and the Hello Time plus one second duration. |

The [driver test](harness/topology_change_test.go) checks 2,560 combinations of five roles and nine binary inputs, a sequence with feedback, simultaneous expiry, malformed requests and port limits. The controller supplies the previous active bit, current observations, edge status, event provenance and Hello Time. There is no proof of freshness, delivery or convergence.

## Confirmed topology changes

[AnTT proofs](rstp/specs/ConfirmedTc.antt) connect [local detection](DESIGN.md#confirmed-topology-changes) with the result of [phase confirmation](#port-phase-confirmation).

| Property | Checked result |
|---|---|
| Confirmation boundary | `quiet` carries the complete unconfirmed result and history without a signal. `source` requires a confirmed step for every signal. `available` and `commit` recover the target after the delay write and give the exact result for a valid Hello Time. |
| Port history | `initial` starts inactive. `history` and `detection` store the latest activity under the full Port ID and preserve membership for every other ID. |
| Single event | `detection` equates detection with entry, and local propagation and new information with detection. `steady` excludes a repeated event even at zero remaining time. |
| Timer | `timer` preserves the election and every other row. The single replacement changes only the target TC timer in the confirmed snapshot. |

The [opcode 30 tests](harness/confirmed_tc_test.go) compare a Go map of confirmed activity, all signal fields and the final timed snapshot for 1,024 two-port traces. They also cover stale reports, expiry, replay, role changes, invalid inputs and a 256-sample run. The guarantee assumes a single history per bridge configuration, rapid non-edge commands and the controller obligations of phase confirmation. It excludes external TC events, delivery and FDB updates.

## RSTP topology change targets

The [AnTT proofs](rstp/specs/Targets.antt) cover [one source and a full port snapshot](DESIGN.md#topology-change-targets).

| Property | Checked result |
|---|---|
| Coherence | `coverage` and `aligned` give matching counts, full IDs, elected roles and valid observations at each position. `origin` locates the source sample. |
| Composition | `checked` connects each successful result to the source's `tc_step` on the same input and interval, and gives one bit per original row. `complete` guarantees success after a valid timer step with coherent inputs and a present source. |
| Exact selection | `exact` gives each bit as the conjunction of source propagation, a different Port ID and an active recipient. `safety` traces every true bit to a non-edge Root or Designated port observed learning and forwarding. |

The [driver test](harness/targets_test.go) checks 24,576 masks on six ports, rejection of invalid samples even for a quiet source, role reselection, port limits and malformed envelopes. The surrounding stream test checks that the FDB and sequence remain unchanged. The proof assumes controller-supplied event history and observations. It does not cover delivery, translation to configured IDs, application of flushes or global loop freedom.

## Confirmed topology change targets

The [AnTT module](rstp/specs/ConfirmedTargets.antt) relates the [combined operation](DESIGN.md#confirmed-topology-change-targets) to local confirmation and the existing target rule.

| Property | Checked result |
|---|---|
| Same sample | `checked` recovers the exact confirmation, matching stamps, coherent observations and mask calculation on the returned rows and election. `complete` proves the converse for a bounded snapshot. |
| Signal and mask | `quiet` gives the all-false mask on a missing signal or absent detection. `entry` gives the exact mask for a matching source. `width` identifies its length with the confirmed row count. |
| Selected bit | `detected` and `safety` require confirmation, earlier inactivity, a current detection and a matching source. At the selected position there is a different, non-edge, learning and forwarding Root or Designated port with the supplied stamp. |

The [driver tests](harness/confirmed_targets_test.go) cover 3,072 masks across five elected roles, delayed and duplicate reports, re-entry, mixed stamps, expiry, invalid observations, malformed requests and 255 ports. The guarantee assumes accurate controller observations and fresh stamps. It covers selection only. It does not establish delivery or FDB mutation.

## Confirmed TC propagation

[AnTT proofs](rstp/specs/Propagation.antt) connect [one propagation step](DESIGN.md#confirmed-tc-propagation) to the exact result of confirmed target selection.

| Property | Checked result |
|---|---|
| Composition | `complete` applies every accepted plan. `checked` recovers its original mask and preserves source history, signal, election, pending command and confirmation flag. |
| Position and timer | `width` and `position` align output rows and recipient requests with the original rows and mask. `timer` preserves unselected rows and running timers. Only a selected idle row starts Hello Time plus 256 ticks and requests new information. |
| No echo | `no_echo` relates each selected position to a different stamped port and to the existing active-port signal with propagation alone. Its detection and propagation flags are both false. |

[Driver tests](harness/confirmed_targets_test.go) compare opcode 31 and opcode 32 with a Go oracle, including 3,072 masks, 192 timer combinations, expiry, re-entry, independent sources, replay and 255 ports. These results cover a single local propagation step. They do not establish delivery, FDB mutation or network-wide convergence.

## FDB flush planning

[AnTT proofs](rstp/specs/FlushMap.antt) relate [the plan](DESIGN.md#fdb-flush-planning) to the target bits of a supplied propagation result.

| Property | Checked claim |
|---|---|
| Generation | `stale` rejects a mismatched generation. `checked` recovers the current nonzero generation and the exact ordered filter of the bindings. |
| Coverage | `checked` and `width` give equal lengths for configured IDs, bindings, timed rows and target bits. `unique` excludes equal bridge IDs at different positions. |
| Selection | `position` matches the full local ID, establishes configured membership and equates membership in the result with the target bit at that position. |

[Opcode 33 tests](harness/flush_map_test.go) exercise the bridge snapshot, reverse order, a live recipient timer, replay, malformed inputs and reconfiguration with unchanged IDs. The controller supplies the physical mapping and must keep the sample in its original configuration. These claims cover planning only.

## Ordered flush commands

[AnTT proofs](bridge/proofs/FlushCommands.antt) cover [command preparation](DESIGN.md#ordered-flush-commands) and a single writer's uninterrupted execution through the bridge transition.

| Property | Checked result |
|---|---|
| Admission | `stale` and `exhausted` reject a mismatched generation or insufficient sequence space. `empty` covers a current empty plan. `ready` constructs the list for a valid snapshot, distinct linked ports and sufficient space. |
| Numbering | `checked` recovers the current generation, range bound and exact command list. `position` assigns the port at zero-based index i the sequence number s + i + 1. |
| Execution | `accepted` proves every command succeeds in order starting from the preparation state. The final sequence increases by the list length. Generation, links and time are preserved. |

[Driver tests](harness/flush_commands_test.go) pass the plan bytes from opcode 33 into opcode 34, then dispatch the returned opcode 7 bodies. They cover two configurations, 255 ports, exact fit at the maximum sequence, exhaustion, replay and malformed requests. The proof assumes no intervening events. It gives no atomicity guarantee for transport failures.

## Combined FDB effect

[AnTT proofs](bridge/proofs/FlushEffect.antt) compose the [single-port results](#port-flush-after-v010) over a prepared command list. They assume the bridge invariant and uninterrupted execution through the last command, as established by `FlushCommands.accepted`.

- `lookup` quantifies over VID and MAC. The resulting lookup equals `retain` applied to the original lookup. This preserves misses and all fields of entries whose current port is absent from the plan.
- `replay` allows any subsequent trace of bridge events, including learning, MAC moves and reconfiguration. Reissuing any member of the completed list returns a silent rejection and leaves the entire later state intact. A driver reset starts a new lifetime outside that trace.

The [stream test](harness/flush_effect_test.go) checks exact snapshots after each command, with two VLANs, moves into and out of the selected ports and the same MAC on different VLANs. It retries the original commands out of order after relearning and again with a new generation and a lower sequence.

## Static forwarding graph

[AnTT proofs](rstp/specs/Forest.antt) relate the [Rattle scan](DESIGN.md#static-forwarding-graph) to an independent cut condition. For every wire in input order, there must be a labelling that assigns equal labels to the endpoints of every earlier wire and different labels to the new endpoints.

- `checked` constructs these labels for every accepted input and establishes the VLAN range. `accepted` proves the converse for valid VLANs.
- `cycle` rejects any wire whose endpoints are connected by a walk through earlier wires. Each hop identifies a wire position and a direction. A self-loop needs zero hops and a parallel pair needs one. In any cycle the last listed wire has such a walk.

The [Go test](harness/forest_test.go) compares opcode 35 with depth-first search on all 1,024 simple graphs on five vertices and 729 four-vertex graphs with up to two wires per pair. It repeats each case with reordered and reversed wires and checks the 4,096-wire boundary. The proof assumes an externally supplied graph. It does not establish its correspondence to live port states, packet delivery or safety during topology changes.

## Port graph projection

The [AnTT module](topology/specs/Projection.antt) verifies the [projection](DESIGN.md#port-graph-projection) from configuration and STP data into the wire list.

- `forwarding` traces an active status to matching positions and port IDs in the configuration and link snapshot. It requires administrative enablement, forwarding mode, an unblocked link and VLAN membership.
- `checked` recovers the VID range, coherent views, valid wiring and exact ordered filter. `both` and `eligible` connect selection in both directions to two active, non-hairpin endpoints with compatible tagging.
- `sound` and `complete` relate input cable positions and selected output wires. The filter retains separate occurrences of parallel links.

[Driver tests](harness/port_graph_test.go) cover 576 endpoint combinations, cyclic and blocked topologies, duplicate endpoints, missing links, stale local counters, mixed stamps and malformed records. The controller remains responsible for remote freshness, correct physical wiring and completeness. The proof covers one snapshot.

## Port graph transitions

The [AnTT transition proof](topology/specs/Transition.antt) connects the [maximum graph](DESIGN.md#port-graph-transitions) on fixed cables to the static forest theorem.

- `covered` shows each old/new endpoint combination is valid on a checked cable and any forwarding combination contributes its wire.
- `thin` restricts the cut for each retained wire to earlier retained wires. It preserves cable order and multiplicity.
- `safe` shows that accepting the maximum graph implies acceptance of every intermediate graph selected by independent endpoint choices. It assumes atomic port changes and the two supplied rounds. It gives no guarantee of convergence or enforcement by the controller.

The [driver tests](harness/port_graph_test.go) enumerate all 4,096 transitions on a triangle and 64 intermediate choices per transition. They also check mixed tagging, parallel cables, stale counters, invalid targets and malformed records.

## Staged changes

The [AnTT proofs](topology/specs/Staged.antt) cover the [two phases](DESIGN.md#staged-changes) under fixed configuration and wiring.

- `intersection` equates intermediate forwarding to forwarding in both supplied link states with the same administrative setting.
- `confirmed` requires the matching generation and exact ordered links at the original sequence or, for release, at the next sequence. Both command numbers fit in 64 bits.
- `both` establishes increasing stamps and forest acceptance for every independent choice of endpoint states within each phase.

The [driver tests](harness/port_graph_test.go) check 4,096 triangle plans, including cyclic inputs and targets, premature release, stale and incomplete reports, replay and sequence exhaustion. The driver assembles batches and binds each bridge to its plan. The proofs concern the library checks. The controller must enforce the phase boundary across bridges.

## VLAN coverage

The [AnTT coverage proof](topology/specs/Coverage.antt) checks the [port-wide planner](DESIGN.md#vlan-coverage) under the staged change assumptions.

- `coverage` characterizes the collected IDs as the requested VID plus the union of every allowed list. Repetition and bridge order do not change membership.
- `safe` applies the two-phase theorem to every configured VID. The participant records, link snapshots, stamps and cable list are fixed across checks. Endpoint choices are arbitrary within each phase.

[Driver tests](harness/port_graph_test.go) vary membership at all six triangle endpoints in both directions and check both blocking and release. They also cover a cycle on parallel links in remote-only VID 4094, a tagging mismatch outside the requested VLAN and reserved VIDs.

## Final STP confirmation

The [AnTT completion proof](topology/specs/Completion.antt) covers the final observation of a [staged change](DESIGN.md#staged-changes).

- `full` requires a nonempty plan, equal plan and report counts, and acceptance of both phases for all configured VLANs using the reconstructed intermediate states.
- `confirmed` identifies the report at each plan position. The bridge ID, end stamp, generation, original sequence plus two and complete ordered target links must match.

[Driver tests](harness/port_graph_test.go) cover 128 multi-VLAN plans, premature checks, stale and missing reports, changed port states, reordered bridges, sequence exhaustion and repeat observations. The controller supplies the original plan and current remote observations. This check establishes agreement with the target at the supplied round. It cannot authenticate remote data or reconstruct execution history.

## Staged change E2E

[The Go harness](harness/staged_bridges_test.go) starts three independent copies of the pinned driver with distinct generations and sequences. On a triangle A–B–D–A, B must block B–D before D opens D–A. A keeps both ports forwarding and must still confirm both phases.

The harness checks each opcode 38 batch byte for byte and dispatches the returned opcode 3 bodies to the corresponding processes. It tries all six orders in each phase, giving 36 complete changes. After each command it reads counters from every process and probes both cable ports and a host port with tagged broadcasts on VLANs 10 and 4094. All three trunks stay in forwarding mode, so ingress acceptance identifies the blocked bit in this fixture. Each accepted frame must leave exactly once on every other unblocked port.

All 144 partial rounds must reject release or completion. Each complete blocking round must release the target batch, and each final round must pass opcode 39.

## Tagged broadcast relay

The [relay test](harness/staged_relay_test.go) uses the planner's cable map to pass the exact bytes emitted by one driver to the peer port in another process. Each host broadcasts on both VLANs before the first command and after each of the six commands. The harness models the cables in user space.

An independent table specifies the expected ingress ports for each source along A–B–D, then A–B with D isolated, then B–A–D. A blocked ingress may receive a copy but must emit nothing. Each reachable remote host must receive one unchanged copy. Repeated acceptance, duplicate outputs and delivery back to the source fail the test. Across 36 order pairs, the harness checks 1,512 broadcasts and 2,160 host deliveries. These counts cover this triangle and command schedule.

## Learned unicast during a staged change

The [unicast test](harness/staged_unicast_test.go) uses the initial broadcasts to teach the same host addresses on VLANs 10 and 4094. Later broadcast probes use different sources so they cannot refresh these entries. Before the change and after every command, A sends to D. Across all 36 order pairs, 144 frames follow A–B–D. The other 360 reach B and stop without flooding because B still knows D on blocked port 7. Opening D–A alone does not repair the stale path.

After final confirmation, the harness selects port 7 on A and B and issues one flush per bridge. It compares the ordered FDB snapshots across both VLANs and checks the shared sequence counters. A now floods an unknown unicast to B and D. On D, A moves from port 53 to port 7 only in the VLAN that received the frame. D's reply teaches A the new path. All 72 recoveries require unchanged frames and a single output per hop in both directions on A–D.

## Interrupted flush dispatch

The [recovery test](harness/staged_flush_test.go) saves both snapshots and the exact opcode 7 commands returned by opcode 34 before dispatching to A then B. Of 36 runs, 12 proceed uninterrupted, 12 omit a command and 12 deliver a command but withhold its reply from the writer. Each interruption can occur at either bridge.

The writer reads both bridges before resuming. It compares generation, sequence, time and ordered FDB against the saved and expected states. Only the pending command may be in either state. The writer skips applied commands and sends the remaining original bytes. After B sends to A on both VLANs, A must have learned B again on port 7. Replaying both flushes in every run yields 72 rejections with unchanged snapshots.

The harness models loss at the writer boundary while keeping the driver streams synchronized. It assumes one writer, live processes and no intervening frames or ticks during recovery. It does not test reconnects or durable recovery after a crash.

## LACP version 1 payload

The [total codec](lacp/src/lib.rt) has contracts against the [wire model](lacp/specs/Lib.antt). The [AnTT proofs](lacp/specs/Roundtrip.antt) establish a 110-byte encoding, recovery of every field within its machine width after encoding and rejection when the length, subtype or version check fails. The [profile](DESIGN.md#lacp-version-1-payload) permits noncanonical input.

The [linked driver test](harness/lacp_test.go) compares decoded numbers and canonical output against independent Go expectations. It covers all shorter lengths, two oversized inputs, all 256 values at each of 110 offsets and both extremes of the data fields. This covers payload syntax. It leaves state interpretation, partner selection and link aggregation to later work.

## LACP state bits

The [StateBits proofs](lacp/specs/StateBits.antt) cover the shared [Actor and Partner mapping](DESIGN.md#lacp-state-bits). For every record of eight booleans, `flags-roundtrip` bounds the encoding below 256 and recovers the record. For every octet, `octet-roundtrip` recovers the original value after decoding and encoding.

The [driver test](harness/lacp_test.go) enumerates all 65,536 pairs in version 1 payloads. It independently checks each flag with Go bit masks and compares both re-encoded bytes. It also distinguishes a truncated request from unsupported payload lengths and versions. These checks cover representation only.

## LACP partner synchronization

The [AnTT proofs](lacp/specs/Partner.antt) characterize the [Partner comparison](DESIGN.md#lacp-partner-synchronization) in both directions. They cover an active sender and the two activity flags required for a passive sender. A positive synchronization result requires a synchronized sender and active maintenance. The proofs cover both the exact match required for an aggregatable sender and the solitary exception.

The [opcode 42 test](harness/lacp_partner_test.go) varies five identity mismatches and seven state bits across 4,096 combinations. It also flips each of 112 identity bits separately, checks 512 distinct triples of local, sender and reported state bytes and exercises four invalid requests. This is a decision for a supplied local snapshot and payload. It does not update stored Partner information.

## Recording a received LACPDU

The [RecordPdu proofs](lacp/specs/RecordPdu.antt) apply the [state bit inverses](#lacp-state-bits) to both output octets. They establish the local and remote identities, Partner version, clearing of local Defaulted and Expired, use of the checked Synchronization bit and preservation of the remaining flags. They cover both timeout choices from the local Actor.

The [opcode 43 test](harness/lacp_record_test.go) compares every byte of the [operational snapshot](DESIGN.md#recording-a-received-lacpdu) for all 65,536 pairs of local and sender state octets. It independently varies key agreement and reported activity, giving 262,144 snapshots. Four invalid requests cover malformed records and unsupported payloads. The proof concerns one update, independent of scheduling and storage.

## LACP Current expiry

The [Current proofs](lacp/specs/Current.antt) cover rejection of inconsistent snapshots and priority of a decoded arrival for every valid [Current sample](DESIGN.md#lacp-current-expiry). Without a packet, they cover expiry at zero, expiry with two passive ends and preservation of a pending sample. On expiry they establish both identities, the two output flag records, Partner version, nominal timeout and three seconds remaining.

The [opcode 44 test](harness/lacp_current_test.go) crosses 64 local states with 256 Partner states, three timer values (zero, one and full) and three inputs (absent, unsupported version and valid). It checks all 147,456 responses byte for byte, plus ten invalid snapshots and two malformed requests. Timekeeping between samples is outside the proof.

## LACP Expired recovery and defaults

The [Expired proofs](lacp/specs/Expired.antt) cover rejection, unchanged samples while waiting and priority of a decoded arrival at any valid timer value. Recovery clears both local receive flags and reloads the nominal timeout. On the [second timeout](DESIGN.md#lacp-expired-recovery-and-defaults) the proofs cover both identities, both flag records, Partner version and zero remaining time.

The [opcode 45 test](harness/lacp_expired_test.go) varies the three administrative Actor bits and point-to-point operation. Each of the 16 configurations admits 32 local and 64 stored Partner states. Four timer values and three payload cases (absent, truncated, valid) give 393,216 comparisons. Valid arrivals include both matching and incorrect echoed keys. The test also checks 18 inconsistent samples and three malformed requests.

## LACP Defaulted recovery

The [Defaulted proofs](lacp/specs/Expired.antt) establish acceptance of the administrative result (`default-ready`), rejection of an inconsistent sample (`default-reject`), stability without a decoded packet (`default-idle`) and refresh on receipt (`default-arrival`). The `restart` lemma applies the last rule directly to the output of the second timeout. The existing `recovered` lemma gives both cleared receive flags and the reloaded timer. The caller maintains [the operating assumptions](DESIGN.md#lacp-defaulted-recovery).

The [cycle test](harness/lacp_defaulted_test.go) compares each driver response with a Go expectation and passes the returned body to the next step. It crosses 16 administrative configurations, eight combinations of Mux flags and 256 administrative Partner states. Each of 32,768 cycles starts at the Current timeout, counts down the Expired timer, enters Defaulted, waits through absent and truncated input, recovers and checks that Current accepts the result. The test also covers 28 inconsistent samples and three malformed requests.

## LACP Initialize and PortDisabled

The [Port proofs](lacp/specs/Port.antt) separate BEGIN, a changed effective Aggregation bit, stable link loss and the operational case. The first two return the [administrative result](#lacp-expired-recovery-and-defaults) with Partner Synchronization cleared and an Unselected request. The latter two preserve selection. The `retained` and `unsynced` lemmas describe the final disable operation on either input. The caller supplies the current sample and link indication and applies the [controller actions](DESIGN.md#lacp-initialize-and-portdisabled).

The [opcode 48 test](harness/lacp_port_test.go) compares 16 administrative configurations, 256 local flag bytes and all four BEGIN and link combinations. It carries driver responses through loss, a medium change while down, a repeated indication, point-to-point restoration and BEGIN. Five malformed requests exercise all flag positions and the request length.

## LACP link restoration

The [Port proofs](lacp/specs/Port.antt) cover invalid inputs (`reject`), both flag records and the new timer (`restart`), an unchanged waiting interval after accounting for elapsed time (`waiting`), administrative defaults at three seconds (`timeout`) and priority of a decoded packet (`arrival`). The [RecordPdu proofs](#recording-a-received-lacpdu) apply to that packet. The controller supplies the [disabled sample and elapsed time](DESIGN.md#lacp-link-restoration).

The [opcode 49 test](harness/lacp_resume_test.go) takes actual opcode 48 responses after initialization and plain link loss. It crosses 16 administrative configurations, 32 compatible local states, both entry paths, four elapsed values and three packet cases. The 12,288 transitions include restart from zero, short and long retained timers. It also checks 16 rejected inputs with and without a packet and three malformed envelopes.

## LACP Current entry

The [Updates proofs](lacp/specs/Updates.antt) use the [Partner identity comparison](lacp/specs/Partner.antt) for both directions. `keep` and `unselect` cover every prior selection. `pending`, `quiet`, `aligned` and `request` establish that a pending request survives and an idle port stays quiet exactly when the peer has the required local fields. For any prior receive sample, `entry` ties both decisions to its original records and the resulting sample to the same `refresh` used by Receive. The [controller](DESIGN.md#lacp-current-entry) admits the arrival.

The [opcode 50 oracle](harness/lacp_updates_test.go) compares all received flag pairs for three selection values and both initial NTT values (393,216 combinations), including the recorded fields and timer. It flips each of the 112 identity bits in each direction, carries one response into a corrected arrival and checks six invalid requests.

## LACP periodic transmission

The [Transmit proofs](lacp/specs/Transmit.antt) cover invalid timers, reset precedence, two passive ends, blocked and idle steps, pending NTT, both rate changes and transmission. `emit` assumes a valid clock, an enabled port, a due request and a grant. `reload` gives the exact outgoing records, cleared NTT and the interval selected by the Partner. The [codec](#lacp-version-1-payload) produces the bytes. The [controller](DESIGN.md#lacp-periodic-transmission) supplies elapsed time and transmission opportunities.

The [opcode 51 oracle](harness/lacp_transmit_test.go) crosses 34 valid clock samples and six out-of-range samples with 4,096 flag combinations each. It checks the clock and every output octet. Nine linked steps start with the outstanding NTT from [Current entry](#lacp-current-entry) and cover denied grants, release, rate changes, expiry and link loss. Seven invalid requests exercise framing and strict field codes.

## LACP aggregator selection

The [loop invariants](lacp/proofs/Invariants.antt) relate the unvisited suffix to the full inventory during validation and lookup. In [Aggregation](lacp/specs/Aggregation.antt), `authorized` identifies an enabled input row with the returned ID, matching local system and key, and either matching group or vacant capacity. It proves the port was operational, detached, outside restoration wait and initially without Ready. `shareable` requires Aggregation on both ends. `reuse`, `fallback` and `reject` distinguish an existing match, a vacancy search and an invalid snapshot.

The [opcode 52 test](harness/lacp_selection_test.go) starts with a changed sender from opcode 50. It crosses twelve row classes at three positions, four endpoint Aggregation combinations and sixteen port states. It also checks empty and oversized inventories, the 255-row boundary, ordering, loopback and malformed records. Atomic reservation remains a [controller obligation](DESIGN.md#lacp-aggregator-selection).

## LACP Mux binding

The [MuxBinding proofs](lacp/specs/MuxBinding.antt) cover BEGIN and withdrawal even with a concurrent confirmation. `disabled` shows the detached state, retained counter, cleared Actor Mux flags, zero restoration timer and asserted NTT. `request` requires a committed selection and a new attempt. `receipt` ties completion to an outstanding request, both matching identifiers, a live selection and a quiescent Actor. The [controller](DESIGN.md#lacp-mux-binding) owns port identity, persistence and physical effects.

The [opcode 53 oracle](harness/lacp_mux_test.go) crosses 256 Actor state bytes, three selections and 64 control combinations. It feeds an actual [opcode 52](#lacp-aggregator-selection) choice into delayed attachment, withdrawal, a second attempt at the same ID and confirmation. It checks stale and duplicate reports, changed targets, counter exhaustion, inconsistent samples and ten malformed requests.

## LACP wait-to-restore

The [RestoreGate proofs](lacp/specs/RestoreGate.antt) require a live selection, matching ID, confirmed attachment, unchanged attempt, operational link, zero timer and no hold for eligibility. On loss the gate clears the three Actor Mux flags, retains NTT, reloads the timer and sets the hold. Countdown uses natural subtraction. Expiry suffices in revertive mode. A non-revertive hold blocks progress without release. The [controller assumptions](DESIGN.md#lacp-wait-to-restore) cover time and group decisions.

The [opcode 54 oracle](harness/lacp_restore_test.go) starts from an opcode 53 confirmation and follows loss, early release, a second loss and expiry in both modes. It crosses 256 Actor bytes, 32 control combinations and five timer boundaries. It also checks malformed input, inconsistent bindings, timer limits and withdrawal precedence.

## LACP Mux operation

The [MuxOperation proofs](lacp/specs/MuxOperation.antt) preserve rejection and blocked results from [wait-to-restore](#lacp-wait-to-restore). For an eligible result, `traffic` decodes the new Actor byte and proves that Synchronization is set, Collecting follows operational Partner synchronization and Distributing requires both collection and either coupled control or Partner collection. `changed` and `stable` cover NTT. The [controller](DESIGN.md#lacp-mux-operation) supplies a qualified Partner and applies the result.

The [opcode 55 oracle](harness/lacp_operation_test.go) uses a table indexed by the Partner bits and control mode. It checks all 256 Actor and 256 Partner bytes in both modes with both NTT values. A trace starts from an actual opcode 54 release and checks progression, direct entry, fallback, withdrawal, renewed loss and the timer boundary.

## LAG availability

[Availability](lacp/specs/Availability.antt) proves both directions on a [committed snapshot](DESIGN.md#lag-availability). `available` accepts a working member at any index in a valid enabled group. `witness` traces every up result to a single attached row with the target ID, both permissions, zero timer and no hold. Separate lemmas cover invalid input, administrative disable and the absence of a working member. The [loop invariants](lacp/proofs/Invariants.antt) relate the unvisited suffix to the full validation and membership queries.

The [opcode 56 oracle](harness/lacp_availability_test.go) replays opcode 55 replies across two members through partial loss, total loss, waiting, collection alone and recovery. It crosses every pair of Actor bytes with both administrative states, checks foreign and pending bindings, and rejects malformed requests, invalid tails and oversized inventories.

## Logical LAG link

[LagLink](bridge/proofs/LagLink.antt) follows a link lookup through the complete vector projection. Other ports retain their records. A positive [LAG decision](#lag-availability) preserves the requested link, including any role veto. Without a positive decision the target can neither learn nor forward. An accepted update installs the projected vector through the generation and sequence checks and preserves the FDB. The [single-group profile](DESIGN.md#logical-lag-link) assumes fresh, serialized controller input.

The [opcode 57 trace](harness/lag_link_test.go) crosses six member snapshots, three STP modes and eight administrative and blocking combinations. It checks tagged ingress and egress, VLAN isolation, learning and learned unicast through partial loss, total loss, recovery and explicit flush. A third port distinguishes a blocked hit from flooding. It also checks stale updates, an absent target, an invalid mode and broken framing.

## RSTP election on LAG changes

[LagElection](rstp/specs/LagElection.antt) ties enablement to administrative permission and positive LAG availability. It covers ordinary aging on a stable live port, eviction of received information and its lifetime on loss or return, Disabled and Designated roles, and generation-bound discard requests. The election lemma relates the resulting rows to role selection and the unconfirmed request. [Phase confirmation](#port-phase-confirmation) checks subsequent observations.

The [opcode 58 trace](harness/lag_role_test.go) compares complete timed rows, the root vector and all roles with a Go election. It exercises partial loss, failover, recovery, administrative disable, invalid membership, delayed discard, wrong roles, stale generations and replay. After recovery a [fresh Proposal](#fresh-proposal) still requires the other port to stop forwarding before synchronization succeeds.

## LAG recovery E2E

[TestLAGRecovery](harness/lag_recovery_test.go) keeps one bridge and FDB alive across the entire trace. The Go controller feeds [Mux](#lacp-mux-operation) replies to both the [election](#rstp-election-on-lag-changes) and the [bridge](#logical-lag-link). It compares the complete RSTP responses against the Go oracle and passes the returned rows to the next step. Read-only queries replay a command with additional observations. The controller commits each bridge change once.

One survivor keeps port 7 forwarding. Last loss moves traffic to port 9. Wait-to-restore and collection alone leave it there. After distribution resumes, a new Proposal forces port 9 to discard before port 7 can learn. A stale phase report leaves the command pending. A matching report permits learning, then a separate confirmation permits forwarding. Probes check exact tagged bytes, VLAN 30 exclusion on port 7 and a retained VLAN 20 destination that must never flood to port 9.

AnTT covers the individual transitions linked above. This trace tests their composition with simulated controller observations and fixed port bindings. It does not prove the controller or exercise physical member selection.

## LLDP mandatory TLVs

The [total codec](lldp/src/lib.rt) implements the [wire model](lldp/specs/Lib.antt). For two six-octet identifiers, [Roundtrip](lldp/specs/Roundtrip.antt) proves the 24-byte size and recovery of both identifiers and every TTL below 65536 after encoding. The rejection lemma covers inputs that fail the profile predicate. These claims concern the [mandatory-only profile](DESIGN.md#lldp-mandatory-tlvs).

The [Go oracle](harness/lldp_test.go) walks declared TLV lengths and compares acceptance, both identifiers, the widened TTL and exact encoded bytes. It checks every truncation, every single-byte substitution, shutdown and maximum TTL, swapped identifiers, duplicates, optional TLVs, padding and bad stream framing. The surrounding driver test checks that inspection preserves the bridge snapshot.

## LLDP neighbor lifetime

[Loop invariants](lldp/proofs/Invariants.antt) connect duplicate detection, snapshot validation and aging to the [list model](lldp/specs/Lib.antt). [Lifetime](lldp/specs/Lifetime.antt) proves expiry at or after the deadline, aging of unrelated live rows, removal of all old copies of the arriving key, zero-TTL withdrawal, insertion with space and the 256-row output bound. A matching key guarantees space for refresh. The full-table rule retains the aged rows.

[checkNeighbors](harness/lldp_neighbor_test.go) compares full snapshots against a Go map of deadlines with separate insertion order. The next request reuses the actual rows from the driver. Cases cover all 112 key bits, replacement at expiry, shorter TTL, repeated withdrawal, large elapsed intervals, saturation, invalid rows and malformed requests. These checks assume a [controller-owned clock and port mapping](DESIGN.md#lldp-neighbor-lifetime).

## Trusted base and limits

Follow the [Rattler threat model](https://github.com/glebvmx/qedran/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md). Trust includes the AnTT kernel, elaborator, enabled native operations and cache handling, source lowering to MIR, contract interpretation, formal semantics, library contracts, bootstrapped tools, build rules and machine models. Check the actual linked verdict for assumptions. Resource exhaustion can abort execution.

No claim extends to Go, TAP, the host kernel, physical delivery, topology convergence or global loop freedom. Protocol interpretation and external state inputs require separate review.

## Stand prerequisites

Use an exclusive, clean Linux x86-64 AVX2 workspace with tools outside the repository. Set `STAND` to a directory containing the exact paths in [the input manifest](ci/inputs.sha256). Verify the manifest against independently reviewed sources.

- Restore the [Control A pair](https://github.com/glebvmx/qedran/blob/256d6d17c77efbc04f4a104b985e787e0773b542/ci/stand/compiler.sha256) in a clean checkout of Rattle at `3237c1496bb7566637d2bacf51c67d8c984d4e56`. These retained tools are external prerequisites. A fresh compiler build does not identify the reference pair.
- Use [Bazel 9.3.1](https://releases.bazel.build/9.3.1/release/bazel-9.3.1-linux-x86_64) and the [pinned Go archive](https://github.com/glebvmx/qedran/blob/256d6d17c77efbc04f4a104b985e787e0773b542/docs/inputs/artifacts.tsv).
- Keep the original source archives for [rattler-stp 0.1.0](https://github.com/glebvmx/stp/releases/tag/v0.1.0) and [rattle_net_acl 0.0.2](https://github.com/glebvmx/acl-engine/releases/tag/v0.0.2). Later ACL Engine versions have separate version numbers.

See the [stand instructions](evidence/README.md) for the full check, including both rejection controls and the guest.

### Integration control

The [linked probe](probe/src/main.rt) checks the inclusive upper endpoint 443, its successor and the root chosen by a single bridge with no ports. The [negative fixture](tests/false_range/src/main.rt) claims that the upper endpoint is excluded. These clients test dependency compatibility. Neither proves a forwarding property. The eight identities in [the proof manifest](ci/proofs.sha256) cover the two top-level libraries and the probe. The binary verdict also checks its linked dependencies. The lock file starts from the published STP module's Bazel 9.3.1 resolution.

## Specification v1 for v0.1.0

Let S be the state (configuration, generation, links, STP sequence, logical time and FDB) reachable from an empty bridge. One writer orders events. Configuration and STP inputs supply full snapshots. Time is an unsigned 64-bit tick in seconds. Let F be the Ethernet II frame if present, and O the ordered list of (port, bytes) returned by the transition. The octet domain excludes FCS. Payload length is 0–1500 including any padding. Inputs outside the accepted wire profile are rejected.

- **P01–P02.** For every valid frame, encoding succeeds and parsing returns the frame. For every accepted octet list, encoding its parsed value returns the identical bytes. Every access and arithmetic operation in total code satisfies its bounds under its checked preconditions, including all rejection paths.
- **P03–P06.** For every (p,b) in O, classify b on p to the ingress VID. The port is administratively enabled, forwarding and free of a blocked role. If p is the input port then hairpin is enabled. Both endpoints cannot be isolated.
- **P07–P09.** Count at most one entry per (VID, MAC) in each reachable FDB. Admission in learning or forwarding state replaces that key with the ingress port and current time if present or space exists. A full miss leaves the table unchanged. Other keys are preserved. A time event retains exactly entries with elapsed time strictly less than TTL.
- **P10–P11.** For an admitted unicast, use only the hit in the updated FDB, or every configured port on a miss. For an admitted group destination consider all ports. Reserved bridge addresses do not enter this selection. Denied ingress cannot learn. Only an ingress permit and a permit for the particular egress can yield an output.
- **P12–P13.** Equal states, frames and events have equal successors and equal ordered outputs. A valid configuration with matching, incrementable generation replaces the whole configuration, clears links and FDB and resets the STP sequence. A stale, invalid or overflowing request is the identity with no outputs.
- **P14–P15.** Eligibility means admitted forwarding ingress, P10 candidacy, allowed hairpin and isolation, forwarding egress, VLAN membership and egress ACL permit. The resulting frame has the specified wire tag and identical addresses, EtherType and payload. Every output must have this independent witness. Conversely each eligible port occurs exactly once, in increasing ID order.
- **P16.** At every prefix of a finite event list, the FDB is bounded and unique, the configuration is valid or the initial empty configuration, and active links refer to that generation. Time and generation cannot decrease. The STP sequence only resets on a successful configuration replacement.

The [standalone epoch model](model/src/Lib.antt) proves monotone time and generation for every finite trace and rejection of stale sequences and failed configuration validation. Its admission predicates feed [total Rattler functions](control/src/lib.rt). The native natural-number extension is required and trusted. The epoch projection alone does not model frame bytes or learned entries.

## Interpretation

`Trace.projection` connects each event to the independent epoch model, including an empty initial generation and unexpected frame envelopes. `Trace.Inv` describes structural alignment. Generation matching and a strictly increasing sequence are enforced at acceptance, and replacing the configuration clears all links. The single writer authenticates snapshots and supplies the correct election result. The theorem cannot establish their origin, real elapsed time or network convergence.

The abstract lists model Rattler vectors and naturals model unsigned words within their representation bounds. Elapsed time uses truncated subtraction. Wire results assume octet inputs. Packet rules are the structural subset in [DESIGN.md](DESIGN.md). Checksums, FCS and protocol conformance outside that subset are outside the claim. The driver and Go test client are transport for experiments. There is no end-to-end theorem about their encoding or the TAP interface.

The name `admit` in the VLAN and ingress code denotes packet admission. Both functions are executable, have ordinary equations and return an option. Neither can supply evidence for an arbitrary proposition. The two deliberately false clients under `tests/` must be rejected. They are excluded from the positive dependency graph.

For this [pinned Rattle rule](https://github.com/glebvmx/qedran/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/bazel/rules.bzl#L239-L246), an ordinary proved binary declares a `.verdict.axioms` file only for a nonempty `axioms` attribute. The driver and probe have no such attribute. The empty-or-absent sidecar check is one diagnostic alongside review of BUILD rules, strict proof targets, matching compiler and proof digests, the standalone trust report and binary comparison.
