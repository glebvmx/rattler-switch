# Switch conformance audit

This is the switch side of the [network-specs audit][catalog]. Its [RSTP profile][profile] supplies test questions. The [register][register] has three open requirements. An AnTT result establishes a model property under its assumptions. Agreement with a Go oracle checks the executable on the supplied inputs. Neither result settles the source review.

## Evidence

Track four fields independently for each row. `source_review` stays **open** until the published clause, applicable amendments, exceptions and units have been checked. The other columns name the `implementation`, `proof` and `test` symbols. A dash indicates missing evidence. Never infer a pass for an entire protocol from a row.

The [baseline][base] is commit `3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f`. The links below pin its model, checked theorems and existing test sources. [Portable CI][ci] checks the tree and unit tests. The linked driver and differential tests run separately under [stand CI][stand]. The baseline's verified `results.sha256` digest is `faa0baa843dfe46d5059ab8eaf977fcc1c173ee6679d48219c428af1c8636057`. See the [reproduction procedure](evidence/README.md). A replay with a separate revision lists its own evidence below.

## RFC index

The [offline index](ci/catalog) maps every identifier in [Network specifications][catalog] to a review queue. The switch supplies the topics, traversal and priorities. The source project's [license notes](https://github.com/glebvmx/network-specs/blob/f6e99fe8e9e08a558b3f3fe3c9501f1ebd4ba1d2/LICENSES.md) distinguish [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) contributions from third-party material. The report contains identifiers and metadata. The audit does not redistribute RFC text.

Use a read-only copy of `network-specs` at `f6e99fe8e9e08a558b3f3fe3c9501f1ebd4ba1d2`. Set `SPECS` to its root. The first command checks all 14 catalog inputs. The Go reader independently pins the three JSON files it uses and requires no network access.

```sh
(cd "$SPECS" && sha256sum --strict -c SHA256SUMS)
go run -mod=readonly -trimpath -buildvcs=false ./ci/catalog "$SPECS" > index.tsv
echo '631ebaeece70809f6fe552024a3a47632198eb74c102b982307f83649772642c  index.tsv' | sha256sum --strict -c -
```

There are 9,887 unique RFC rows in catalog order. The first matching reason below controls the queue. The separate topic columns preserve overlaps. No row implies a completed source review.

| Reason | RFCs | Interpretation |
|---|---:|---|
| `focus` | 44 | Explicit switch question in the table below |
| `adjacent` | 60 | Direct update or replacement relationship with a focus RFC, in either direction |
| `linked` | 1,184 | Longer path through updates and replacements. Check whether the affected clauses actually overlap |
| `title` | 1,961 | Keyword candidate only. Includes routing and overlay exclusions for inspection |
| `P7-unmapped` | 6,638 | No match under these rules. Applicability remains undetermined |

Read `outgoing` from the row to the named document and `incoming` from the named document to the row. Each column accounts for 2,175 updates and 1,548 replacements. For example, RFC 9868 updates 768. RFC 9776 replaces 3376 and updates 2236. RFC 9777 replaces 3810 and updates 2710. The `verified` column contains 3,873 erratum IDs with types. The other 4,443 entries retain their individual statuses. Read the actual correction before changing a requirement.

| Topic | Focus RFCs | Verified errata | Review boundary |
|---|---|---:|---|
| P0 framing | 894, 948, 1042, 9542 | 3 | [Capture, EtherType and LLC boundaries](#ethernet-vlan-and-fdb) |
| P1 multicast | 1112, 2236, 2710, 3376, 3810, 4541, 4604, 9776, 9777 | 10 | Separate host behavior from bridge snooping. Check 4541 errata 63, 914 and 8862 before adding per-VID state |
| P1 access | 3580, 4675 | 3 | Future 802.1X admission and VLAN assignment |
| P2 IPv4 | 791, 792, 6864 | 13 | [Header validation](policy/src/lib.rt), fragmentation and ICMP structure |
| P3 transit | 826, 2464, 4861, 6085, 8200, 9673 | 10 | ARP and IPv6 carriage, multicast addressing, no router or Neighbor Discovery endpoint |
| P4 transport | 768, 9293, 9868 | 5 | [Strict ACL](#strict-ipv4-acl), TCP data offset and RFC 9868 erratum 8834 |
| P5 measurement | 1242, 2285, 2544, 2889, 5180, 6815, 8239 | 10 | Compare [benchmarks](benchmarks/index.md) with offered load, frame size, loss, latency and switching methodology |
| P6 management | 2863, 3411, 3635, 4188, 4363, 6241, 7950, 8040, 8343, 9166 | 30 | Evaluate bridge, port and multicast state against management models. The driver stream is a test interface |

The pinned IANA registry has 152 data rows covering 256 protocol numbers, including the range 148–252. The delegated IPv4 classifier inspects 1, 6 and 17. All other protocol numbers fail that delegation. Ordinary Ethernet forwarding does not require IP protocol recognition. IGMP (2) and ICMPv6 (58) need separate treatment for snooping. The three IEEE cards map to the bridge, Ethernet and LACP sections below. The three registered RSTP behaviors each have their own section.

## RSTP-TIMERS

Source review is open for **every row**. Trace the historical [timer rules](DESIGN.md#port-timers) to [802.1Q-2022][q] and assess Qcj, Qcw, Qcz, Qdj, Qdx and Qdy individually. Separate management attributes from transition rules. The controller supplies elapsed whole seconds. The bridge FDB has its own clock.

| Behavior | Implementation in [rstp][rt] | AnTT proof | Go comparison |
|---|---|---|---|
| Round age, apply Max Age and clamp Hello | `info_lifetime` | [Timers][timers] `lifetime`, `interval` | [checkTimers][clock-test] |
| Decrement eight durations by 256 units per second, saturating at zero | `tick` | [Timers][timers] `countdown`, `tick-add` | [checkTimers][clock-test] |
| Remove expired information before election | `advance_time` | [Timers][timers] `expiry`, `reelect` | [checkTimers][clock-test] |
| Reload only rcvd_info_while on accepted receipt | `receive_info` | [Reception][rx] `expired`, `live`, `updated`, `ignored` | [checkReception][rx-test] |
| Advance each port once and elect after arrival | `receive_frame` | [Arrival][arrival] `once`, `elected` | [checkArrival][arrival-test] |
| Reload hello_when on periodic service | `wait_agreement` | [Wait][wait] `reload`, `skip` | [checkWait][wait-test] |
| Decrement tx_count by one per second, enforce hold limit and charge one successful transmission | `tick`, `release_agreement` | [tick][tick] and [Timers][timers] `tick-add`, [Transmit][tx] `deferred`, `accounting` | [checkTimers][clock-test], [checkAgreementFrame][tx-test] |
| Apply fd_while only on matching phase confirmation | `confirm_phase` | [Confirmation][confirm] `accepted`, `delay`, `unchanged` | [checkConfirmation][confirm-test] |
| Start or preserve tc_while on an active port | `tc_step` | [TopologyChange][tc] `reload`, `running` | [checkTopologyChange][tc-test] |

The countdown row includes rr_while, rb_while, mdelay_while and edge_delay_while. The model reads the first two during port transitions. The controller supplies all four initial values. Their start and reset rules remain open.

### Reproduce the boundary trace

[checkTimerAudit](harness/timer_audit_test.go) drives opcode 19 in `TestDriverStream`. One enabled port sees a superior Designated BPDU. Hello is 512 units. After one second, the same valid BPDU reloads the lifetime to 1536 and selects Root. A truncated 52-byte capture behaves like silence.

| Initial rcvd_info_while | Silence or truncation | Same valid BPDU |
|---|---|---|
| 255 | 0, Designated | Recorded |
| 256 | 0, Designated | Recorded |
| 257 | 1, Root | Repeated |

The chained case records at second 0, refreshes at 5 and observes one second left at 10. A truncated capture at 11 coincides with expiry and the first loss of Root. A delayed copy at 12 restores Root. Each comparison includes the action, full priority vector, role, stored information, all clocks and the unchanged bridge header.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/12e938ecdb4fb9e6aa6e1b3551722bc5839e8764/harness/timer_audit_test.go) at `12e938ecdb4fb9e6aa6e1b3551722bc5839e8764` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53002282774). The separate stand run has `results.sha256` digest `693ca40d367edd04adb89a52c25250e3a8a957b785acf5ae30b537edf43154b9`.

## RSTP-ROLES

Source review against [802.1Q-2022][q] remains open. The [historical role rules](DESIGN.md#local-port-roles) describe the current profile. The following symbols share the baseline above.

| Behavior | Implementation in [rstp][rt] | AnTT proof | Go comparison |
|---|---|---|---|
| Minimize the full priority vector | `select_root` | [RootChoice][choice] `selected`, `root-port` | [checkRoots][root-test] |
| Assign a role to each port, including disabled ports | `select_roles` | [Roles][roles] `snapshot`, `disabled`, `root-role` | [checkRoles][roles-test] |
| Elect on the complete snapshot after each capture | `receive_frame` | [Arrival][arrival] `once`, `elected` | [checkArrival][arrival-test] |
| Block forwarding on a stale role observation | `port_step` | [Transitions][transitions] `discard`, `forwarding` | [checkTransitions][transition-test] |

[checkRoleAudit](harness/role_audit_test.go) delivers two advertisements for one root in both orders. Port numbers stay sorted throughout. The six pairs of runs vary path costs in both directions, then hold costs equal to test sender Bridge ID, sender Port ID and local port priority. The test compares both final snapshots byte for byte, rejects disabling the winner with stale information and checks failover after its record is removed. Phase probes after each event supply the previous roles with forwarding set. They check controller requests only. The test does not apply them to a bridge.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/278c69e3576010b682dc82da77f83d3472b5cf48/harness/role_audit_test.go) at `278c69e3576010b682dc82da77f83d3472b5cf48` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53002837821). The separate stand run has `results.sha256` digest `e945cd6ac7eaf65af98e68a63ee59ae18b5acea86e94e0543082be8d87a954ba`.

## RSTP-HANDSHAKE

Source review against [802.1Q-2022][q] remains open. The [point-to-point profile](DESIGN.md#agreement-exchange) now has an explicit link check. The following links use the [driver source revision][link-source] `e0e0a0ef581911824323c64d18606836e0448989`.

| Behavior | Implementation in [rstp][link-rt] | AnTT proof | Go comparison |
|---|---|---|---|
| Keep reception and election but suppress Agreement on shared links | `begin_link_exchange` | [ExchangeTrace][exchange] `link-start`, `shared-link` | [checkWait][link-test] |
| Wait for discard, issue once from the final sample | `step_exchange`, `release_exchange` | [ExchangeTrace][exchange] `sequence`, `release`, `closed` | [checkWait][link-test] |
| A surviving offer is unchanged and has no accepted reply. Role changes cancel the offer and stale captures cannot satisfy it | `receive_agreement` | [Receipt][receipt] `survivor`, `changed`, `stale`, `once` | [checkReceipt][receipt-test] also checks survival on loss |
| Gate rapid transition on the current election and link mode | `agreement_step` | [AgreementStepProof][step] `cancelled`, `confirmed`, `accelerated` | [checkAgreementStep][step-test] |

The responder receives a Proposal while a second port is learning and forwarding. The harness checks the discard mask and absence of an early frame, then supplies the quiet observation one second later. It passes the resulting 60-byte reply to the proposer. A missing capture followed by a role or medium change closes the offer even if the old reply arrives after restoration. The shared-link run uses the same initial BPDU and checks both release attempts. The controller owns observations, link changes and capture epochs.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/6ea704b1058ef04eac78c88fd1aaa0f8b3df7468/harness/wait_test.go) at `6ea704b1058ef04eac78c88fd1aaa0f8b3df7468` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53003782168). The separate stand run has `results.sha256` digest `a069af28de7bd09772747f8ad8644f17d511653059aaa057244d89710a10256c`.

## Ethernet, VLAN and FDB

Source review against [802.3-2022][ethernet] and [802.1Q-2022][q] remains open for all rows. The baseline above identifies the implementation and proofs. [The new tests](sim/datapath_audit_test.go) send identical inputs to [the Go oracle](sim/oracle_test.go) and the linked driver. [Replay](sim/trace_test.go) compares acceptance, ordered output bytes and the full FDB after each event. On a mismatch it reports the first divergent step and a reduced trace.

| Behavior | Implementation | AnTT proof under the [bridge assumptions](PROOFS.md) | Go comparison |
|---|---|---|---|
| Accept a complete Ethernet II header and 0–1500 payload bytes, with at most one C-tag | [parse, serialize](ethernet/src/lib.rt) | [Roundtrip](ethernet/specs/Roundtrip.antt) `parsed-valid`, `frame_roundtrip`, `wire_roundtrip` | TestEthernetAudit, [TestWire](sim/boundaries_test.go) |
| Reject reserved group destinations before learning | [addresses, admit](bridge/src/lib.rt) | [Pipeline](bridge/proofs/Pipeline.antt) `ingress-iff` requires the model filter for forwarding. [admit and process](bridge/specs/Lib.antt) specify the learning gate | TestEthernetAudit |
| Apply PVID to untagged and priority-tagged inputs, enforce membership at both ports | [classify, member](vlan/src/lib.rt) | [Lemmas](vlan/specs/Lemmas.antt) `classified-pvid`, `classified-member`, `classified-delivery` | TestVLANAudit |
| Emit untagged on access, preserve PCP and DEI on trunks | [egress](vlan/src/lib.rt) | [Lemmas](vlan/specs/Lemmas.antt) `egress-member`, `tagged-output`, `untagged-output`, [Wire](bridge/proofs/Wire.antt) `wire-constraints` | TestVLANAudit |
| Refresh or move an existing key at capacity, leave new keys out, expire at TTL | [learn, age](fdb/src/lib.rt) | [Lemmas](fdb/specs/Lemmas.antt) `replacement`, `full-miss`, `survives`, `expires` | TestFDBAudit, [TestFDBCollisions](sim/boundaries_test.go) |
| Suppress a blocked hit without flooding, reject stale flushes | [process, manage](bridge/src/lib.rt) | [Pipeline](bridge/proofs/Pipeline.antt) `selection`, `copy-exact`, [Trace](bridge/proofs/Trace.antt) `flush-epoch`, `flush-stale`, `flush-hit` | TestFDBAudit, [TestFlushPort](sim/boundaries_test.go) |

[RFC 9542 §3](https://www.rfc-editor.org/rfc/rfc9542.html#section-3) places the EtherType boundary at 1536. The Ethernet II path rejects 1500 through 1535 and admits 1536. RSTP uses a separate LLC codec. [RFC 894, Frame Format](https://www.rfc-editor.org/rfc/rfc894.html) excludes Ethernet padding from IP Total Length. The 59, 60 and 61 byte captures have identical IP lengths and a visible tail. This interface receives bytes without FCS. It preserves the tail and neither enforces a physical minimum nor generates padding or checks an FCS.

The [historical IEEE group listing](https://www.ieee802.org/1/files/public/docs2018/maint-seaman-public-group-addresses-0918-v01.pdf) distinguishes suffixes of `01:80:c2:00:00`. These labels guide the audit. The model applies one conservative data-path filter regardless of the control protocol.

| Hex suffix | Historical use | Tagged and untagged expectation |
|---|---|---|
| 00, 03, 08, 0e | Customer bridge, non-TPMR bridge, provider bridge and nearest bridge respectively | Drop |
| 01, 04, 02 | MAC control on 01 and 04, slow protocols on 02 | Drop |
| 07, 0b, 0d | E-LMI, EDE-SS PEP, provider MVRP | Drop |
| 05, 06, 09, 0a, 0c, 0f | Reserved in that listing | Drop |
| 10 | Historical bridge management group outside the filter | Flood only to eligible ports |

The VLAN cases exercise all 16 PCP/DEI combinations on VIDs 0, 1, 2, 4094 and 4095. VID 2 is allowed only downstream. The FDB trace refreshes and moves a source at tick 9, checks the other VLAN at 10 and 11, then probes the moved key at 18 and 19. The controller flushes before and after a configuration change. The [Linux comparison](integration/EVIDENCE.md#endpoint-vlans-and-maximum-payload) checks 31 frames including both endpoint VIDs, priority bits and a full payload. The [shared profile](integration/PROFILE.md) excludes malformed frames, VID 0, ageing and capacity limits.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/a06d2ec65f282f8148200207a3bf7cc7a0a0ae6f/sim/datapath_audit_test.go) at `a06d2ec65f282f8148200207a3bf7cc7a0a0ae6f` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53004467170). The separate stand run has `results.sha256` digest `4b4809f8b37f2721a60bcedf5a554963427b76868e1adca1b4aa006f4e434502`.

## STP and MSTP interoperability

The strict version 2 interface has no migration state. The [historical IEEE encoding proposal](https://www.ieee802.org/1/files/public/docs2009/aq-seaman-merged-bpdu-encoding-0509.pdf) supplies layouts for probes. It is historical working material. Source review against [802.1Q-2022][q] remains open, including the receive rules for later versions. The baseline identifies the existing implementation and proofs.

| Behavior | Implementation in [rstp][rt] | AnTT proof | Go comparison |
|---|---|---|---|
| Reject classic Configuration and TCN on the version 2 interface | `decode_frame`, `decode` | [Framing](rstp/specs/Framing.antt) `checked` requires the model header, length and payload decoder | [checkCompatibility](harness/compatibility_test.go) |
| Reject a version 3 prefix of the same size as an RST BPDU and a longer MST layout | `decode_frame`, `decode` | [Framing](rstp/specs/Framing.antt) `checked`, `exact` | [checkCompatibility](harness/compatibility_test.go) |
| An unsupported capture lets stored information age. A subsequent version 2 capture can restore the root | `receive_info`, `receive_frame` | [Reception][rx] `malformed` assumes a usable row and decoder failure. [Arrival][arrival] `once`, `elected` cover the resulting snapshot | [checkCompatibility](harness/compatibility_test.go), [arrivalReport][arrival-test] |

The seven inputs cover 35-byte Configuration, 4-byte TCN and 36-byte version 3 payloads with and without capture padding, plus a 102-byte MST layout with a 64-byte extension. The MST identifier is opaque. Each case starts with two seconds of root information. The first ignored arrival leaves one second. The second expires the root and the control capture restores it. The test also submits each input to the unfiltered forwarding access port and checks rejection, no output and an unchanged FDB.

Interoperation remains open. A classic STP profile needs version dispatch, migration timers and topology change handling. An MSTP profile also needs region matching, CIST and MSTI state, and a VLAN-to-instance mapping. The tests establish the limits of the current API only.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/ad0440349f2e4ed4ff904403bd438e7b23efcb97/harness/compatibility_test.go) at `ad0440349f2e4ed4ff904403bd438e7b23efcb97` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53005627794). The separate stand run has `results.sha256` digest `1982fbf37c94ffb1a9c9447e2b8b2dde71d44f2d23c59683d6e943287794db44`.

## LACP Receive

Source review remains open for [802.1AX-2020][ax] and 802.1AXdz-2025. [Figure 6-14 in the draft](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=72) guides these operational, LACP-enabled snapshots. The implementation, proofs and tests below use `e564a0340fd71dab616f23f5306cd08afe829f40`. The caller supplies elapsed time and unchanged administrative settings.

| Behavior | Implementation in [lacp](https://github.com/glebvmx/l2-switch/blob/e564a0340fd71dab616f23f5306cd08afe829f40/lacp/src/lib.rt) | AnTT proof | Go comparison |
|---|---|---|---|
| Expire on timeout or two passive ends, prefer a decoded arrival | `step_current` | [Current](https://github.com/glebvmx/l2-switch/blob/e564a0340fd71dab616f23f5306cd08afe829f40/lacp/specs/Current.antt) `timeout`, `passive`, `arrival` | [checkLACPCurrent](https://github.com/glebvmx/l2-switch/blob/e564a0340fd71dab616f23f5306cd08afe829f40/harness/lacp_current_test.go) |
| Restore defaults at the second timeout, recover if a packet arrives | `step_expired` | [Expired][expiry] `timeout`, `arrival`, `identities`, `actor`, `partner` | [checkLACPExpired](https://github.com/glebvmx/l2-switch/blob/e564a0340fd71dab616f23f5306cd08afe829f40/harness/lacp_expired_test.go) |
| Check the administrative result and wait without a decoded arrival | `step_defaulted` | [Expired][expiry] `default-ready`, `default-reject`, `default-idle` | [checkLACPDefaulted][cycle] |
| Return to Current, clear both local receive flags and reload the nominal timer | `step_defaulted`, `record_pdu` | [Expired][expiry] `default-arrival`, `restart`, `recovered` | [checkLACPDefaulted][cycle] |

[expiry]: https://github.com/glebvmx/l2-switch/blob/e564a0340fd71dab616f23f5306cd08afe829f40/lacp/specs/Expired.antt
[cycle]: https://github.com/glebvmx/l2-switch/blob/e564a0340fd71dab616f23f5306cd08afe829f40/harness/lacp_defaulted_test.go

Verified [test source](https://github.com/glebvmx/l2-switch/blob/5c30e04af23004b01d83c140031370e34ee31069/harness/lacp_defaulted_test.go) at `5c30e04af23004b01d83c140031370e34ee31069` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53006445203). The separate stand run has `results.sha256` digest `a653d01de1324c633055307b7c2fedd70ff79d5f2db3c1734188f537b1f9393e`.

### LACP global transitions

Source review remains open under the same draft limitations. [`port_disabled`](https://github.com/glebvmx/l2-switch/blob/a10c9b667c315a9373e98f12c6d3a9a189bfeb9d/lacp/src/lib.rt) evaluates BEGIN and changes to effective Aggregation before link loss. The [Port proof](https://github.com/glebvmx/l2-switch/blob/a10c9b667c315a9373e98f12c6d3a9a189bfeb9d/lacp/specs/Port.antt) covers initialization on both link indications, plain loss with retained selection, the absence of an override on a stable operational port and clearing Partner Synchronization. [checkLACPPort](https://github.com/glebvmx/l2-switch/blob/a10c9b667c315a9373e98f12c6d3a9a189bfeb9d/harness/lacp_port_test.go) compares all three results. The controller must discard queued captures on PortDisabled and apply the selection request. The test interface carries no selection state or buffered packet.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/b03de1773c1a578207a993c62db9f1724d59a52d/harness/lacp_port_test.go) at `b03de1773c1a578207a993c62db9f1724d59a52d` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53009703079). The separate stand run has `results.sha256` digest `db8fc50f7c391c2aad4bc4a1549521c6160c52b39b4c93cc46aef8c724267a58`.

### LACP link restoration

Source review against [802.1AX-2020][ax] and AXdz remains open. [`resume`](https://github.com/glebvmx/l2-switch/blob/aa213ed35749b1f6b9cd7be8d7bbe8bd5c2ef51c/lacp/src/lib.rt) takes the retained PortDisabled sample and time since link restoration. [Port](https://github.com/glebvmx/l2-switch/blob/aa213ed35749b1f6b9cd7be8d7bbe8bd5c2ef51c/lacp/specs/Port.antt) covers restart, rejection, waiting, timeout and receipt. [checkLACPResume](https://github.com/glebvmx/l2-switch/blob/aa213ed35749b1f6b9cd7be8d7bbe8bd5c2ef51c/harness/lacp_resume_test.go) exercises both entry paths and the three-second boundary. The caller must fence pre-restoration captures and retire the event after a terminal result.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/d57ad15f0b78d9c54af8bf921257924ce8fd7d5e/harness/lacp_resume_test.go) at `d57ad15f0b78d9c54af8bf921257924ce8fd7d5e` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53010569441). The separate stand run has `results.sha256` digest `df78fea93a8a510f3e5239028cb25fc247e14422030f59d89f05d1b8fa92c8b6`.

### LACP Current entry

Source review remains open for [802.1AX-2020][ax] and AXdz. The [draft §6.4.11](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=70) defines two comparisons before recordPDU. [`enter_current`](https://github.com/glebvmx/l2-switch/blob/c9f3466a48234fec63deefa7484f3166bd9ca1f9/lacp/src/lib.rt) uses the previous Partner for `update_selected` and the local Actor for `update_ntt`. The [Updates proofs](https://github.com/glebvmx/l2-switch/blob/c9f3466a48234fec63deefa7484f3166bd9ca1f9/lacp/specs/Updates.antt) cover preservation and reset of selection, pending NTT and agreement with the receive sample. [checkLACPUpdates](https://github.com/glebvmx/l2-switch/blob/c9f3466a48234fec63deefa7484f3166bd9ca1f9/harness/lacp_updates_test.go) checks both directions, invalid input and chained arrivals. The caller must supply an admitted packet and the operational records from before that arrival.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/09534848a9cf9244c50740221dd1a781c188e541/harness/lacp_updates_test.go) at `09534848a9cf9244c50740221dd1a781c188e541` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53012081692). The separate stand run has `results.sha256` digest `fb8736c82408a91dfe05b7aacf90316eed602d62bddef5d2be6bdb5f34bf6ddf`.

## LACP Transmit

Source review remains open for [802.1AX-2020][ax] and AXdz. [Draft §6.4.14 and Figure 6-17](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=81) guide [`transmit`](https://github.com/glebvmx/l2-switch/blob/4686df3cdf8ab491d82da8fa5646f185ba487bda/lacp/src/lib.rt). The [Transmit proofs](https://github.com/glebvmx/l2-switch/blob/4686df3cdf8ab491d82da8fa5646f185ba487bda/lacp/specs/Transmit.antt) cover the clock, NTT and grant conditions. [checkLACPTransmit](https://github.com/glebvmx/l2-switch/blob/4686df3cdf8ab491d82da8fa5646f185ba487bda/harness/lacp_transmit_test.go) checks emitted bytes and carries a pending NTT from the receive machine into transmission. Timing accuracy, rate enforcement and delivery belong to the controller.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/36756337a81a7576916607a4f4331b497c72b29c/harness/lacp_transmit_test.go) at `36756337a81a7576916607a4f4331b497c72b29c` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53013666531). The separate stand run has `results.sha256` digest `5ef57e653388d985279fcaff5eda37aaddf8999580736a0b1f8534c0860efddd`.

## LACP aggregator selection

Source review remains open for [802.1AX-2020][ax] and AXdz. [Draft §6.4.12.1](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=75) guides the detached port profile in [`select_aggregator`](https://github.com/glebvmx/l2-switch/blob/a0f5d9348143499faecb29830fcb987e23adc190/lacp/src/lib.rt). The [Aggregation proofs](https://github.com/glebvmx/l2-switch/blob/a0f5d9348143499faecb29830fcb987e23adc190/lacp/specs/Aggregation.antt) trace Ready to an enabled compatible row. [checkLACPSelection](https://github.com/glebvmx/l2-switch/blob/a0f5d9348143499faecb29830fcb987e23adc190/harness/lacp_selection_test.go) covers reuse, solitary links, allocation and rejection. The controller supplies a complete snapshot and reserves the choice atomically. Loopback, standby allocation and Mux are outside this result.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/6cbd1b4a9a3d1f9e05da21b03c2a3557e14beb25/harness/lacp_selection_test.go) at `6cbd1b4a9a3d1f9e05da21b03c2a3557e14beb25` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53015628216). The separate stand run has `results.sha256` digest `891fbc56b0713b5511a0d61d30d0ccdd54046730605aff58bcc49b56b6fb9695`.

## LACP Mux binding

Source review remains open for [802.1AX-2020][ax] and AXdz. [Draft §6.4.13, Figure 6-16](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=78) guides [`mux_binding`](https://github.com/glebvmx/l2-switch/blob/6b18a39b848491465457ca2c3777c73cbf26c139/lacp/src/lib.rt). The [MuxBinding proofs](https://github.com/glebvmx/l2-switch/blob/6b18a39b848491465457ca2c3777c73cbf26c139/lacp/specs/MuxBinding.antt) cover withdrawal, reset and the conditions for requesting and confirming attachment. [checkLACPMux](https://github.com/glebvmx/l2-switch/blob/6b18a39b848491465457ca2c3777c73cbf26c139/harness/lacp_mux_test.go) exercises cancellation and repeated attachment to one aggregator. The per-port attempt counter is a local safeguard. The controller owns physical attachment and detachment.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/8195d44b6d8c1f6cbba8c7a74f0d7cb71a9261f6/harness/lacp_mux_test.go) at `8195d44b6d8c1f6cbba8c7a74f0d7cb71a9261f6` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53017382004). The separate stand run has `results.sha256` digest `d8ec1311b64381526fb85b22cf1f73272980b96017b21cdf3766efa288122968`.

## LACP wait-to-restore

Source review remains open for [802.1AX-2020][ax] and AXdz. [Draft §6.4.13](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=79) guides [`mux_restore`](https://github.com/glebvmx/l2-switch/blob/a5c124379ca0f2e8fb0946b165edfaa6174ab36f/lacp/src/lib.rt). The [RestoreGate proofs](https://github.com/glebvmx/l2-switch/blob/a5c124379ca0f2e8fb0946b165edfaa6174ab36f/lacp/specs/RestoreGate.antt) cover loss, countdown, both release policies and eligibility. [checkLACPRestore](https://github.com/glebvmx/l2-switch/blob/a5c124379ca0f2e8fb0946b165edfaa6174ab36f/harness/lacp_restore_test.go) follows a confirmed binding through repeated loss and checks both sides of expiry. The controller supplies elapsed uptime and the group release decision. Forwarding transitions remain separate.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/e54675fc7f61c53de8e3cd3bbbec04bde0866630/harness/lacp_restore_test.go) at `e54675fc7f61c53de8e3cd3bbbec04bde0866630` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53019533258). The separate stand run has `results.sha256` digest `7a09ea4b9029f906e77b9222a2f9153031fac32306d4576f177260eab46ce6fb`.

## LACP Mux operation

Source review remains open for [802.1AX-2020][ax] and AXdz. [Draft §6.4.13, Figure 6-16](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=78) guides [`mux_operate`](https://github.com/glebvmx/l2-switch/blob/6a9ceb5f4ff7ffa7c8d0dc771f995697ad389daa/lacp/src/lib.rt). The [MuxOperation proofs](https://github.com/glebvmx/l2-switch/blob/6a9ceb5f4ff7ffa7c8d0dc771f995697ad389daa/lacp/specs/MuxOperation.antt) cover gate precedence, the Actor permissions and NTT. [checkLACPOperation](https://github.com/glebvmx/l2-switch/blob/6a9ceb5f4ff7ffa7c8d0dc771f995697ad389daa/harness/lacp_operation_test.go) checks independent and coupled control including direct entry and fallback. Applying permissions and maintaining group availability remain separate.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/152db8ab22773c55efda63bff90952255d711eca/harness/lacp_operation_test.go) at `152db8ab22773c55efda63bff90952255d711eca` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53020778523). The separate stand run has `results.sha256` digest `7358a29f608635906d1e6a03da0292b7dbdd29fc4c6b4a923794c4de3bdba4fe`.

## LAG availability

Source review remains open for [802.1AX-2020][ax] and AXdz. [Draft §6.3.12](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=52) and [§6.4.5](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=62) guide [`lag_operational`](https://github.com/glebvmx/l2-switch/blob/daa3e4e7364dcf5fb15c5763d85242cce5b89882/lacp/src/lib.rt). The [Availability proofs](https://github.com/glebvmx/l2-switch/blob/daa3e4e7364dcf5fb15c5763d85242cce5b89882/lacp/specs/Availability.antt) connect an enabled group's status to a member with both permissions. [checkLACPAvailability](https://github.com/glebvmx/l2-switch/blob/daa3e4e7364dcf5fb15c5763d85242cce5b89882/harness/lacp_availability_test.go) follows loss and recovery from Mux replies. The controller supplies a complete, current snapshot. The 255-row bound is local to this profile.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/5f080f75721faf1f4e0e9ef1b1a1950975be37b4/harness/lacp_availability_test.go) at `5f080f75721faf1f4e0e9ef1b1a1950975be37b4` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53022575333). The separate stand run has `results.sha256` digest `ec26e6f5d257aaab1197059046cf0cf2b08819ea57d6ffe69dc3b7657fbac9d2`.

## Logical LAG link

Source review remains open for [802.1AX-2020][ax], AXdz and IEEE 802.1Q. The [local bridge profile](DESIGN.md#logical-lag-link) consumes the [LAG availability](#lag-availability) decision in [`update_lag`](https://github.com/glebvmx/l2-switch/blob/0e5e8a2df1187504d52aa94c6b1986be1b02f185/bridge/src/lib.rt). [LagLink](https://github.com/glebvmx/l2-switch/blob/0e5e8a2df1187504d52aa94c6b1986be1b02f185/bridge/proofs/LagLink.antt) covers projection, learning, forwarding and snapshot ordering. [checkLagLink](https://github.com/glebvmx/l2-switch/blob/0e5e8a2df1187504d52aa94c6b1986be1b02f185/harness/lag_link_test.go) exercises VLAN and FDB behavior. RSTP role selection and physical member steering remain controller responsibilities.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/22195b8408fbc5372345b2ff6b94a530616dab9f/harness/lag_link_test.go) at `22195b8408fbc5372345b2ff6b94a530616dab9f` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53024325985). The separate stand run has `results.sha256` digest `56eb7d73c6b24965d464e326f4eb1f455a82717b766eb242bb1bc31d479e76d9`.

## RSTP election on LAG changes

Source review remains open for IEEE 802.1Q, [802.1AX-2020][ax] and AXdz. The [local profile](DESIGN.md#rstp-election-on-lag-changes) connects [LAG availability](#lag-availability) to role selection in [`lag_election`](https://github.com/glebvmx/l2-switch/blob/63334ca16a4cb6d1d0412b5c770f5ffb0691f282/rstp/src/lib.rt). [LagElection](https://github.com/glebvmx/l2-switch/blob/63334ca16a4cb6d1d0412b5c770f5ffb0691f282/rstp/specs/LagElection.antt) covers the resulting timed snapshot and discard request. [checkLagRole](https://github.com/glebvmx/l2-switch/blob/63334ca16a4cb6d1d0412b5c770f5ffb0691f282/harness/lag_role_test.go) checks failover and confirmation followed by a new Proposal. The controller owns binding freshness, exchange cancellation and application to the bridge.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/5fc86a951aa412b9f4a996b714939208e5c5027e/harness/lag_role_test.go) at `5fc86a951aa412b9f4a996b714939208e5c5027e` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53025637389). The separate stand run has `results.sha256` digest `3f3dc0eb3a7fa341c77328567deed13aa1eb491cb6326c8f134425947b9f9fb7`.

## LAG recovery E2E

Source review remains open for [802.1AX-2020][ax], AXdz and IEEE 802.1Q. [TestLAGRecovery](harness/lag_recovery_test.go) connects [Mux operation](#lacp-mux-operation), [RSTP election](#rstp-election-on-lag-changes), phase confirmation and [logical bridge updates](#logical-lag-link) in one driver session. The [trace and proof limits](PROOFS.md#lag-recovery-e2e) distinguish the tested controller sequence from the individual AnTT results.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/6aebc6df644f7b113eaa05c703d1b7756295051f/harness/lag_recovery_test.go) at `6aebc6df644f7b113eaa05c703d1b7756295051f` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53027390331). The separate stand run has `results.sha256` digest `c3913b46ad4ac553f13e25fefb9c6ee2fde7b867598c1b0b94b7d20f2bc8726e`.

## LLDP mandatory TLVs

Source review remains open for IEEE 802.1AB and applicable amendments. The IEEE working group contributions on [single-frame LLDP](https://www.ieee802.org/1/files/public/docs2025/new-bottorff-lldp-for-lsvr-0425-v00.pdf#page=3) and [MAC identifier subtypes](https://www.ieee802.org/1/files/public/docs2022/60802-Dorr-LLDP-0322-v01.pdf#page=3) inform the [local profile](DESIGN.md#lldp-mandatory-tlvs). [`decode` and `encode`](https://github.com/glebvmx/l2-switch/blob/d84a008fae2244d77cb8ec47bd8d61c40a6397eb/lldp/src/lib.rt) handle only the mandatory sequence with MAC identifiers. [Roundtrip](https://github.com/glebvmx/l2-switch/blob/d84a008fae2244d77cb8ec47bd8d61c40a6397eb/lldp/specs/Roundtrip.antt) covers size, field recovery and rejection. [checkLLDP](https://github.com/glebvmx/l2-switch/blob/d84a008fae2244d77cb8ec47bd8d61c40a6397eb/harness/lldp_test.go) compares a separate TLV parser with the executable.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/1f7e51e9e3f2f745126ec2f60b0e0e201041a84c/harness/lldp_test.go) at `1f7e51e9e3f2f745126ec2f60b0e0e201041a84c` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53028872722). The separate stand run has `results.sha256` digest `1d5b3c5ea73f5d4d3caf79f66d1c42099ee698c3af31810a465915babfaa64cb`.

## LLDP neighbor lifetime

Source review remains open for IEEE 802.1AB and applicable amendments. The [local table policy](DESIGN.md#lldp-neighbor-lifetime) uses [`update`](https://github.com/glebvmx/l2-switch/blob/00910844099c764f13a6f009a95744364f8d1c3a/lldp/src/lib.rt) with a bounded controller snapshot. [Lifetime](https://github.com/glebvmx/l2-switch/blob/00910844099c764f13a6f009a95744364f8d1c3a/lldp/specs/Lifetime.antt) covers aging, replacement and capacity. [checkNeighbors](https://github.com/glebvmx/l2-switch/blob/00910844099c764f13a6f009a95744364f8d1c3a/harness/lldp_neighbor_test.go) checks complete driver responses against a separate deadline model.

## Strict IPv4 ACL

[RFC 9868 §7](https://www.rfc-editor.org/rfc/rfc9868.html#section-7) allows a surplus area inside IP after the UDP datagram. [Sections 8–9](https://www.rfc-editor.org/rfc/rfc9868.html#section-8) describe alignment and the option checksum (OCS). [RFC 894](https://www.rfc-editor.org/rfc/rfc894.html) places Ethernet padding outside IP Total Length. Review of updates and errata remains open.

The [baseline][base] uses [parse_ipv4 and transport_ok](policy/src/lib.rt) with [AnTT contracts](policy/specs/Lib.antt) for the fixed header and length checks. The [policy proof](policy/proofs/Decisions.antt) covers first match and delegation. The [pipeline proof](bridge/proofs/Pipeline.antt) covers denial before learning and per-port output constraints. These results establish the local policy, including its stricter length requirement.

[TestUDPOptionsAudit](sim/udp_audit_test.go) uses an IPv4 header of 20 bytes and destination port 53. Each case passes through an ingress ACL on port 1, then through unfiltered ingress on port 2 with an egress ACL on port 3. A different source per event exposes accidental learning. Independent expected ports supplement the [Go oracle](sim/oracle_test.go).

| IP Total Length | UDP Length | Interpretation of `fe fb 01 00` at IP offset 28 | Strict ACL |
|---|---|---|---|
| 28 | 8 | Deliberately nonzero capture padding | Permit |
| 32 | 8 | Aligned OCS 0xfefb, NOP and EOL | Deny |
| 32 | 12 | Four bytes of UDP data | Permit |
| 28 | 7 or 9 | UDP header too short or datagram extending into padding | Deny |

The first compatibility difference is at `transport_ok` on the options case. The option area is structurally valid and its length plus the two words sum to 0xffff. The ACL requires UDP Length to equal IP Total Length minus 20. A failed delegation cannot fall through to the next permit rule. Keep this restriction in the default profile. A future option-aware parser needs a separate policy decision. The ACL does not validate checksums.

An IPv6 control with no next header is forwarded unchanged by the ordinary Ethernet path. IPv4 delegation denies it. These checks do not cover IPv6 classification.

Verified [test source](https://github.com/glebvmx/l2-switch/blob/5056740b41e12e504832256d84ba4a902ceecf6f/sim/udp_audit_test.go) at `5056740b41e12e504832256d84ba4a902ceecf6f` with [portable CI](https://github.com/glebvmx/l2-switch/actions/runs/53007035195). The separate stand run has `results.sha256` digest `7bec2555aa08ba83e3a9ee8e04f86d1bccf7d3798fb857287832c732a4029d60`.

## Remaining checks

| Area | Existing boundary | Next check |
|---|---|---|
| Ethernet, VLAN and FDB | [Capture and table tests](#ethernet-vlan-and-fdb) | Verify the group filter for the selected bridge type |
| STP and MSTP | [Version boundary](#stp-and-mstp-interoperability) | Check migration and classic TC semantics before adding MST region and per-instance models |
| LACP | [Receive cycle](PROOFS.md#lacp-defaulted-recovery), [global transitions](#lacp-global-transitions), [link restoration](#lacp-link-restoration), [Current entry](#lacp-current-entry), [Transmit](#lacp-transmit), [aggregator selection](#lacp-aggregator-selection), [Mux binding](#lacp-mux-binding), [wait-to-restore](#lacp-wait-to-restore), [Mux operation](#lacp-mux-operation), [LAG availability](#lag-availability), [logical LAG link](#logical-lag-link) and [RSTP election](#rstp-election-on-lag-changes) based on a draft. [LAG recovery E2E](#lag-recovery-e2e) tested | Check [802.1AX-2020][ax] and AXdz |
| LLDP | [Mandatory TLVs](#lldp-mandatory-tlvs) with MAC identifiers and [neighbor lifetime](#lldp-neighbor-lifetime) | Ethernet framing and optional TLVs |
| Other L2 profiles | Stacked tags rejected, ordinary multicast flooded subject to port policy | QinQ, IGMP and MLD snooping, 802.1X |
| IP and transport | [Strict UDP lengths and IPv6 control](#strict-ipv4-acl) | Review updates and errata, TCP and ICMP boundaries, and any separate UDP option profile |
| Measurement and management | [Driver benchmarks](benchmarks/index.md) and a test stream | Compare RFC 2544 and 2889 methodology and classify management dependencies |

For a discrepancy record the source and clause, smallest input trace, expected and actual results, first divergent event and affected SHA. Keep the case open until a regression test and the corresponding proof cover the correction.

[catalog]: https://github.com/glebvmx/network-specs/tree/f6e99fe8e9e08a558b3f3fe3c9501f1ebd4ba1d2
[profile]: https://github.com/glebvmx/network-specs/blob/f6e99fe8e9e08a558b3f3fe3c9501f1ebd4ba1d2/profiles/l2/rstp.md
[register]: https://github.com/glebvmx/network-specs/blob/f6e99fe8e9e08a558b3f3fe3c9501f1ebd4ba1d2/requirements/rstp.json
[q]: https://standards.ieee.org/ieee/802.1Q/10323/
[ethernet]: https://standards.ieee.org/ieee/802/10422/
[ax]: https://standards.ieee.org/ieee/802.1AX/6768/
[base]: https://github.com/glebvmx/l2-switch/tree/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f
[ci]: https://github.com/glebvmx/l2-switch/actions/runs/52999039164
[stand]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/ci/stand.sh
[rt]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/src/lib.rt
[timers]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Timers.antt
[rx]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Reception.antt
[arrival]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Arrival.antt
[wait]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Wait.antt
[tx]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Transmit.antt
[confirm]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Confirmation.antt
[tc]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/TopologyChange.antt
[clock-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/timers_test.go
[rx-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/reception_test.go
[arrival-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/arrival_test.go
[wait-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/wait_test.go
[tx-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/agreement_frame_test.go
[confirm-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/confirmation_test.go
[tc-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/topology_change_test.go
[tick]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Lib.antt#L275
[choice]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/RootChoice.antt
[roles]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Roles.antt
[transitions]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/rstp/specs/Transitions.antt
[root-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/root_test.go
[roles-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/roles_test.go
[transition-test]: https://github.com/glebvmx/l2-switch/blob/3d0cd1fcfbb8d8427aa1a23e2fe239c15e1f5c5f/harness/transitions_test.go
[link-source]: https://github.com/glebvmx/l2-switch/tree/e0e0a0ef581911824323c64d18606836e0448989
[link-rt]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/rstp/src/lib.rt
[exchange]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/rstp/specs/ExchangeTrace.antt
[receipt]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/rstp/specs/Receipt.antt
[step]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/rstp/specs/AgreementStepProof.antt
[link-test]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/harness/wait_test.go
[receipt-test]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/harness/receipt_test.go
[step-test]: https://github.com/glebvmx/l2-switch/blob/e0e0a0ef581911824323c64d18606836e0448989/harness/agreement_step_test.go
