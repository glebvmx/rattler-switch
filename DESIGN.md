# Switch contract

The unit of reasoning is one bridge. A single writer supplies an ordered stream of events. A pure Qedran transition consumes the state, optional Ethernet bytes and event, returning the next state and a list of (port, bytes) pairs in ascending port order. Only a receive event carries bytes. A malformed event has no effect. Time advances only through an explicit monotone tick.

## Data path

1. Parse Ethernet II without the FCS. Accept at most one 0x8100 tag. Reject truncated headers, 802.3 lengths, stacked tags, reserved VID 4095, invalid source MACs and reserved bridge group addresses.
2. Classify ingress. Access accepts untagged and priority-tagged frames through its PVID. Trunk requires membership in its allowed set and needs an explicit PVID for untagged or VID 0 traffic. Valid VIDs are 1–4094.
3. Apply port state and ingress ACL before learning. A disabled, discarding or blocked port cannot learn or forward. Learning state only updates the FDB. A root or designated role does not authorize forwarding by itself.
4. Learn or refresh a unicast source by (VID, MAC). Moving a key updates its port. A full table accepts replacements but skips new keys. Expire at elapsed time greater than or equal to the configured lifetime, initially 300 seconds.
5. Select only the learned port for a known unicast. Flood unknown destinations, broadcast and ordinary multicast. Suppression of a selected output never turns a hit into a miss.
6. Check each candidate for VID membership, administrative and STP state, isolation, hairpin and egress policy. Two isolated ports cannot exchange traffic. Hairpin defaults to off.
7. Emit untagged on access and tagged on trunk, preserving PCP and DEI when available. Preserve both MAC addresses, EtherType and payload.

An absent ACL permits. An attached ACL evaluates ordered source MAC, destination MAC, VID and EtherType matches, with implicit deny. An IPv4 action delegates to the checked classifier for TCP, UDP and ICMP. This path requires IPv4 with IHL 5, a bounded total length, no fragmentation, matching UDP length, a valid TCP data offset or at least eight ICMP bytes. It only reads the structural fields needed by the classifier. IP and transport checksums and ICMP type semantics are outside the model. Unsupported headers and failed delegation deny the copy.

## Management

Validate the whole candidate before replacing a configuration with matching generation. Commit the new generation, clear the FDB and reset port forwarding to discarding together. Reject stale STP snapshots by configuration generation and update sequence. Rejection preserves all prior state.

The test interface carries bounded records between a Go harness and a Qedran process. Go owns external I/O and an independent oracle. The core never reads the clock, a TAP device or an operating system configuration.

## Components and ownership

| Unit | Responsibility |
|---|---|
| [ethernet](ethernet/src/lib.rt), [vlan](vlan/src/lib.rt) | Bounded octet slices, header fields and access/trunk policy |
| [ports](ports/src/lib.rt), [control](control/src/lib.rt) | Validate ordered port lists, align links, adapt `stp::Role`, check forwarding and generation fences |
| [policy](policy/src/lib.rt) | Per-direction first match with optional delegation to the published ACL library |
| [fdb](fdb/src/lib.rt) | Ordered entries for snapshots and a private, verified index for lookup. A successful update removes the previous key and appends the fresh record |
| [bridge](bridge/src/lib.rt) | Own all mutable state. `init` and `step` are the core API |
| [topology](topology/src/lib.rt) | Project paired bridge configurations and link snapshots into the RSTP graph |
| [driver](driver/PROTOCOL.md), [harness](harness/api.go) | Framed test transport and Go client |
| [sim](sim/trace_test.go), [integration](integration/bridge_linux_test.go) | Independent Go oracle and TAP backend with a Linux bridge reference inside QEMU |

A configuration has 1–255 ports with positive, strictly increasing IDs, capacity 1–65,535, positive TTL and ordered VLAN lists. Access has one VLAN and a matching PVID. A trunk may omit its PVID. No active links exist at startup or immediately after an accepted replacement. A full STP snapshot must match the generation and each configured ID in order. Sequence numbers increase strictly. Modes 0, 1 and 2 mean discarding, learning and forwarding. A blocked role vetoes both learning and forwarding. The stream supplies that veto directly. A caller using the STP crate can derive it with `ports::from_stp`. The bridge does not run STP timers or exchange BPDUs.

A state transition runs to completion under one owner. There is no shared configuration pointer or partially updated table. Port blocking retains learned entries. A known blocked destination receives no copies until the entry moves or is removed. Administrative changes replace the whole configuration and clear all learned entries. Decreasing ticks, stale snapshots, exhausted generation counters and malformed event envelopes are rejected. A failed stream exchange has an unknown outcome and cannot be retried blindly.

After the first link snapshot, the controller may issue `FlushPort(generation, sequence, id)` without frame bytes. Snapshots and flushes share one strictly increasing sequence. Gaps are allowed. Even a successful flush on an empty port consumes its number. A replay cannot erase entries learned after the original command. At the maximum sequence a new configuration generation is required. A flush removes exactly the entries still pointing to the selected port in every VLAN, even if blocked. It leaves link states and time unchanged. Subsequent misses follow the normal flooding rules. The controller chooses the port and orders each flush relative to snapshots and frames. Multiple commands are separate transitions.

## LACP version 1 payload

The [codec](lacp/src/lib.rt) handles one fixed 110-byte profile of the payload in the [IEEE P802.1AX-Rev/D1.0 draft, §6.4.2.3](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=55). It starts with subtype 1 and version 1. Ethernet headers and FCS are outside the interface. Exact size is a local profile restriction.

Actor and Partner data begin at offsets 4 and 24. Each contains a 64-bit system identifier (priority above the MAC address), a 16-bit key, 16-bit port priority, 16-bit port number and an eight-bit state. Collector delay at offset 44 is a 16-bit count of ten-microsecond units. All multibyte numbers use network order.

The decoder reads fixed positions and ignores the TLV type and length octets, including those of the terminator, following the [version 1 receive rule in §6.4.11](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=69). It also ignores reserved octets and padding. The encoder writes type/length pairs 1/20, 2/20, 3/16 and 0/0, zeroes all reserved bytes and appends 50 zero bytes. A decode followed by an encode can therefore change ignored bytes.

## LACP state bits

The Actor and Partner state octets at offsets 18 and 38 share the [bit layout in Figure 6-9 of the IEEE draft](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=56). The Actor reports its own flags and its view of the Partner. The caller passes either octet to `lacp::read_flags` and uses `lacp::encode_flags` for the inverse.

| Mask | Field | Meaning when set |
|---|---|---|
| 0x01 | `active` | Active LACP |
| 0x02 | `short_timeout` | Short timeout requested |
| 0x04 | `aggregation` | Link eligible for aggregation |
| 0x08 | `synchronization` | Link assigned to the correct group |
| 0x10 | `collecting` | Collection enabled |
| 0x20 | `distributing` | Distribution not definitively disabled |
| 0x40 | `defaulted` | Using default partner information |
| 0x80 | `expired` | Receive machine in the Expired state |

The codec preserves every combination. These reported bits alone cannot authorize forwarding or establish local synchronization.

## LACP partner synchronization

`lacp::check_partner(local, p)` evaluates the synchronization rule in [IEEE P802.1AX-Rev/D1.0, §6.4.11, recordPDU](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=69). Supply the current operational information for the local port and one decoded version 1 payload. The received Actor is the sender. The received Partner describes the sender's view of the local port.

- `matches` compares the received Partner with the local Actor. The system identifier including priority, key, port priority, port number and Aggregation bit must agree.
- `maintained` is true for an active sender. For a passive sender, the local port must be active and the received Partner must report that activity.
- `synchronization` requires the sender's Synchronization bit and active maintenance. If the sender advertises Aggregation, a match is also required. A solitary sender can therefore yield synchronization even when the reported Partner differs.

The result describes the bit to record for the peer. The caller still owns freshness, operational state, timers and forwarding decisions.

## Recording a received LACPDU

`lacp::record_pdu(local, p)` returns a new operational snapshot for one decoded version 1 payload. It follows [recordPDU in the IEEE P802.1AX-Rev/D1.0 draft, §6.4.11](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=69) for this profile.

The local Actor keeps its identity and clears Defaulted and Expired. Its other flags stay intact. The new Partner has version 1 and takes the received Actor's identity and flags, replacing only Synchronization with the [checked result](#lacp-partner-synchronization) for the same local port and packet. A mismatch can clear Synchronization while the sender's information is still recorded.

The local Short_Timeout flag selects [3 seconds when set and 90 seconds otherwise](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=61). The caller commits the returned snapshot and manages the receive timer. The function does not run a clock, select an aggregator or enable forwarding.

## LACP Current expiry

`lacp::step_current` evaluates [Figure 6-14 of IEEE P802.1AX-Rev/D1.0](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=72) once for an operational port in Current with LACP enabled. The caller accounts for elapsed time before the call and supplies the remaining whole seconds, saturating at zero. The snapshot must have Partner version 1, both local Defaulted and Expired clear and the nominal timeout selected by the local Short_Timeout bit. A larger remaining time or an inconsistent snapshot returns `None`.

A decoded arrival runs [recordPDU](#recording-a-received-lacpdu) and reloads the nominal timeout even at zero or when both stored activity bits are clear. Without an arrival, zero seconds or two passive ends cause expiry. The Actor sets Expired, the Partner clears Synchronization and sets Short_Timeout, and the new timer starts at three seconds. The nominal timeout stays intact. Otherwise the supplied sample is unchanged. The caller owns storage and scheduling.

## LACP Expired recovery and defaults

`lacp::step_expired` takes the [Expired snapshot](#lacp-current-expiry) after the caller accounts for elapsed time. It requires version 1, the local Expired bit set and Defaulted clear, a consistent nominal timeout and at most three seconds left. The stored Partner must request short timeout with Synchronization clear. The local Aggregation bit must agree with administrative Aggregation gated by point-to-point operation. A mismatch calls for initialization under [Figure 6-14](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=72), so this step rejects it.

A decoded arrival restores Current through [recordPDU](#recording-a-received-lacpdu) and restarts the receive timer, including at zero. Otherwise a positive timer leaves the sample unchanged even if both ports are passive.

At zero without a decoded arrival, [recordDefault](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=70) restores the administrative Partner with version 1. Entry to Defaulted sets Partner Synchronization. The local Actor clears Expired, sets Defaulted and takes its timeout preference from administration. Local activity and aggregation require both the corresponding administrative bit and point-to-point operation. The Actor keeps its identity and Mux flags. Remaining time stays zero. This step returns only the receive snapshot. The caller must clear selection on entry to Defaulted and handle selection and transmission updates on receipt.

## LACP Defaulted recovery

`lacp::step_defaulted` evaluates an operational port in Defaulted under unchanged administration. It checks the supplied state against [entry to Defaulted](#lacp-expired-recovery-and-defaults) with the same Actor identity and Mux flags. The Partner must have the administrative identity and flags with Synchronization set. Partner version must be 1. The nominal timeout must match the administrative preference and the remaining time must be zero. An inconsistent sample returns `None` even if a new packet arrives.

With no decoded arrival, the sample stays unchanged. On arrival, [recordPDU](#recording-a-received-lacpdu) restores Current and reloads the timeout. This follows the [draft Receive diagram](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=72). The controller must handle configuration changes, link loss, selection and transmission separately. The sample checks cannot detect a change that leaves the same effective defaults.

## LACP Initialize and PortDisabled

Evaluate `lacp::port_disabled` before processing a capture. The [draft Receive diagram, Figure 6-14](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=72) gives initialization priority over loss of the physical link. BEGIN or a difference between operational Aggregation and administrative Aggregation gated by point-to-point operation invokes [the administrative defaults](#lacp-expired-recovery-and-defaults). The result requests Unselected and immediately enters PortDisabled with Partner Synchronization clear. This also applies on a live link.

With matching Aggregation and no BEGIN, an inoperable link clears only Partner Synchronization. The previous selection and peer identity survive. The retained timer is inert while disabled. In both cases the caller must discard the pending capture. The controller owns selection, the disabled state and the link indication. An operational link without initialization returns no override. That result alone cannot authorize forwarding or resume a disabled timer. Administrative changes outside the Aggregation comparison require a controller decision about BEGIN.

## LACP link restoration

`lacp::resume` covers the first Expired interval after [PortDisabled](#lacp-initialize-and-portdisabled). Start from the retained disabled sample. Supply whole seconds since restoration, from zero through three. A pending initialization, an inoperable link, a synchronized Partner, a version other than 1, an inconsistent nominal timeout or a later sample returns `None`. The controller must service the deadline before processing any later arrival.

The previous timer is ignored. On restoration the local Actor sets Expired and the Partner requests short timeout. Partner Synchronization remains clear. The Actor retains Defaulted while using administrative Partner data. Both flags can therefore be set during this interval. The [ordinary Expired entry](#lacp-expired-recovery-and-defaults) from Current still requires Defaulted clear.

For each poll use the original disabled sample from this link event. Supply only the first fresh capture after restoration. Without a decoded arrival, three seconds minus elapsed time remain until the administrative defaults take effect. A decoded arrival wins even at the deadline. Commit the terminal Current or Defaulted sample and stop polling this event. The caller owns event identity, freshness and the selection and transmission actions.

## LACP Current entry

Use `lacp::enter_current` once for an admitted version 1 arrival. Supply the operational Actor and Partner **before** recording the packet, the current selection and any pending need to transmit (NTT). The caller checks [global transitions](#lacp-initialize-and-portdisabled), state eligibility and packet freshness first. The existing timer operations return only the receive sample. Keep the prior inputs until the controller commits the combined result.

The two [draft §6.4.11 comparisons](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=70) use the system address and priority, key, port number and priority, and Aggregation.

* `update_selected` compares the previous Partner with the received Actor. A difference sets Unselected. A match preserves Unselected, Standby or Selected.
* `update_ntt` compares the local Actor with the received Partner and also checks Activity, Short_Timeout and Synchronization. A difference sets NTT. A match preserves the pending value.

Both actions precede [recordPDU](#recording-a-received-lacpdu) and timer reload. The solitary link exception affects only the synchronization check during recording. Selection Logic chooses an aggregator. The transmit machine owns sending and clearing NTT.

## LACP periodic transmission

`lacp::transmit` models one decision of the [draft Transmit machine, Figure 6-17](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=81). Supply current operational Actor and Partner records, the local Collector Max Delay and a clock with any newly asserted [NTT](#lacp-current-entry). Account for elapsed whole seconds first, saturating at zero. Reject an impossible remaining time before applying transitions.

| Mode | Valid seconds left | Transmission due on an enabled port |
|---|---|---|
| NoTx | 0 | NTT only. A stopped timer cannot expire |
| Fast | 0–1 | NTT or expiry |
| Slow | 0–30 | NTT, expiry or a new short timeout request from the Partner |

BEGIN, link down or two passive ends force NoTx, clearing the timer and NTT even if transmission was due. Otherwise the Partner's Short_Timeout selects [one or thirty seconds](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=61). On leaving NoTx, start that interval. A running Fast clock switches to a full Slow interval without sending only if the Partner requests long timeouts and nothing is due.

A due transmission with [txOpportunity](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=68) returns one local LACPDU, clears NTT and reloads the requested interval. Without permission a running clock retains its sample, including zero on expiry. A newly armed clock retains any pending NTT. Reevaluate the current Partner preference at each opportunity.

The caller owns the clock, resource and rate limits. Grant permission only when it can accept one packet. Commit the returned clock with that handoff and consume the grant once. The model does not schedule wall time or perform network I/O.

## LACP aggregator selection

`lacp::select_aggregator` evaluates one Unselected port after the controller has released its previous claim. Use the operational Actor and Partner from [Receive](#lacp-current-entry). This profile requires a live, detached port with Ready and Wtr_Waiting clear. It rejects same-system links. The [draft selection rules](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=75) also discuss loopback, standby and reassignment. Those cases remain outside the profile.

Supply a complete inventory of up to 255 aggregators in strictly increasing nonzero ID order. Include reservations awaiting attachment. Each row gives the local System ID including priority, operational Key, administrative enablement and occupancy. A vacant row has no claims. An exclusive row serves one solitary link. A shared row stores the Partner System ID and Key common to all its members.

1. Match the local System ID and Key. If both ends permit aggregation, prefer an existing shared row with the same Partner System ID and Key. Reject duplicate matches or a matching group still held on a disabled row. Wait for teardown before retrying.
2. Otherwise use the first enabled matching vacant row. Lowest aggregator ID is the local tie-break rule. The [draft default](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=76) assumes additional port associations. A solitary link always requires its own vacant row.
3. With no suitable row, return Unselected with Ready clear. A match returns Selected and Ready for Mux. Selection alone cannot enable forwarding.

The controller serializes decisions on fresh snapshots. Reserve the returned row and commit the port state together before selecting another port. Record an exclusive claim if either Aggregation bit is clear, otherwise a shared claim for the operational Partner. Discard stale results and wait for detachment and Ready clearance after a change. The function cannot verify completeness of the inventory or perform an attachment.

## LACP Mux binding

Run `lacp::mux_binding` on the current [assignment](#lacp-aggregator-selection) before evaluating attached states. The [draft Mux diagram](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=78) distinguishes starting attachment from completing it. This profile adds a per-port attempt counter for asynchronous controller reports.

* BEGIN or withdrawal of a Ready selection (Unselected or Standby) takes precedence over any receipt. Disable collection and distribution and detach or cancel the old binding. Clear Ready, the target ID, attached, the three Actor Mux bits and the restoration timer. Retain Wtr_Waiting only in non-revertive mode. Set NTT and preserve the attempt counter.
* An unbound port waits while Ready is clear. Selected and Ready with a nonzero ID start one attachment if Wtr_Waiting is clear. Increment the attempt without wrapping. A pending port retains its target and attempt on a poll.
* A receipt must identify the pending request by both ID and attempt. The reservation must still have the same ID, Selected and Ready. Confirmation sets attached and leaves Synchronization, Collecting and Distributing clear. An already attached port needs no further receipt.

Before attachment completes, all three Mux bits and the restoration timer must be zero. A pending or completed binding needs a nonzero attempt. A changed target, duplicate receipt, inconsistent state or exhausted counter rejects the step. Keep the last committed state on rejection. Use withdrawal to change targets.

The controller serializes steps per port, preserves the counter across BEGIN and restarts, and routes receipts to the issuing port. Commit a pending binding before dispatching Attach. Revoke the previous operation and disable forwarding before releasing its reservation on Detach. The controller must prevent delayed physical effects from superseded attempts. Link restoration and enabling traffic require separate attached-state decisions.

## LACP wait-to-restore

After [attachment](#lacp-mux-binding), `lacp::mux_restore` applies BEGIN and withdrawal first. Otherwise the same binding must still be attached, Selected and Ready. Supply the configured [wait interval](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=67) in whole seconds (0 through 32767). Keep the interval and mode fixed during recovery. An operational sample with a larger remaining timer is inconsistent.

* Every loss enters [ATTACHED_WTR](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=79). Clear Synchronization, Collecting and Distributing, reload the full interval and set Wtr_Waiting. Ignore elapsed time and release. Keep the binding and NTT.
* On return, subtract newly elapsed uptime down to zero. Revertive mode clears Wtr_Waiting at expiry. Non-revertive mode needs an explicit release from Selection Logic. An early release still leaves the timer in force. A new loss discards the release.
* Only an operational port with zero time and no hold is eligible for the next Mux decision. Recovery keeps the three bits clear even on the step that finishes waiting. An uninterrupted operational port outside recovery retains its Actor state.

The controller must report every loss, disable traffic on loss, and count each complete second of uninterrupted uptime once. It must check the entire group before granting a non-revertive release and discard stale events across losses or binding changes. The gate never enables traffic.

## LACP Mux operation

Use `lacp::mux_operate` for an attached port. It calls [wait-to-restore](#lacp-wait-to-restore) itself. Account for elapsed time once per event. Rejection, cancellation, link loss and waiting keep their existing outcomes regardless of Partner state.

The controller supplies the current operational Partner state qualified by [Receive](#lacp-current-entry) for this binding. A raw LACPDU can advertise Synchronization even when the peer has echoed the wrong system. Process expiry, selection changes and withdrawals first. For an eligible binding the following table gives the target Actor state under [draft §6.4.13](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=79).

| Partner synchronized | Partner collecting | Control | Actor synchronized | Collect | Distribute |
|---|---|---|---|---|---|
| No | Either | Either | Yes | No | No |
| Yes | No | Independent | Yes | Yes | No |
| Yes | Yes | Independent | Yes | Yes | Yes |
| Yes | Either | Coupled | Yes | Yes | Yes |

Apply the target directly, including on recovery or loss of peer synchronization. A change to any of the three Actor bits sets NTT. A stable result preserves pending NTT. Other Actor bits stay unchanged. The controller must apply the resulting permissions to the same port and attempt, including revocations, before advertising the new state. This model does not steer frames or account for failure to apply a physical change.

## LAG availability

After committing [Mux changes](#lacp-mux-operation), call `lacp::lag_operational` with the target aggregator ID, administrative enable flag and a complete snapshot of port numbers and Mux records. Following [draft §6.3.12](https://1.ieee802.org/wp-content/uploads/2019/03/802-1AX-Rev-d1-0.pdf#page=52), an enabled group is up when at least one attached port in that group can both collect and distribute. Losing the last such member takes the group down. A restored member counts only after its Mux grants both permissions again. Other groups and pending attachments cannot sustain service.

This profile accepts up to 255 rows, strictly increasing by nonzero port number, and a nonzero target ID. Validate the entire snapshot, including rows from other groups. An attached port needs a target, an attempt and a timer no greater than 32767. Distribution requires collection, collection requires synchronization, and synchronization excludes a running timer or hold. Unattached ports must be quiescent. A pending target requires an attempt and no hold. A detached port may retain its attempt and a non-revertive hold.

The controller supplies current applied states from one generation, including every loss and withdrawal. The query cannot detect omitted ports or stale snapshots. Discard an invalid decision and withhold service until a consistent snapshot is available. A valid disabled or empty group returns down. Mapping the result to a logical bridge port and choosing egress members remain separate.

## Logical LAG link

For a bridge with one logical aggregate, reserve the aggregator ID as its bridge port ID. Configure VLANs, isolation and policy on that port. Keep its physical members outside the bridge port list. The controller maps collected frames to the logical ID and handles distribution after bridge egress.

Use `bridge::update_lag` on **every** link snapshot for this profile. Supply the complete requested STP vector, current generation, next sequence and the [committed member snapshot](#lag-availability). Serialize changes to either snapshot and re-evaluate on every loss, recovery and STP change. The bridge retains only the effective vector. An ordinary `UpdateSTP` replaces it without checking LAG status.

* Check the original links against the configuration and require the target port. Reject an invalid vector, wrong generation or stale sequence without changing the state.
* An operational group retains the requested mode. A disabled, unavailable or inconsistent group forces that port to discarding, including when a malformed member follows a usable one. This is a successful snapshot update. The blocked role and all other links stay unchanged.
* Learning and forwarding still require administrative permission. Dynamic entries use the logical ID and survive a link update. A known destination on a closed aggregate produces no copies. Use the existing sequenced flush when the topology requires removing those entries.

The caller must fence traffic on loss until the new snapshot commits. A rejected or undecodable command leaves the old permissions in force. Recovery requires a fresh STP decision, including any synchronization required by RSTP. The bridge does not infer a role from LAG availability.

## RSTP election on LAG changes

Use `rstp::lag_election` for one [logical LAG link](#logical-lag-link). The controller binds a full RSTP Port ID, including priority, to the configured logical port ID. These IDs can differ. Supply the previous effective timed rows, elapsed seconds, current administrative flags for the port and aggregator, and the same committed members used for the bridge update. The controller must serialize these inputs, retain the binding within a configuration and report every availability change.

* A port is enabled only when administratively allowed and the [LAG is up](#lag-availability). Loss of one member with service intact ages the stored information normally. Last-member loss, disable or inconsistent membership clears the BPDU and its lifetime. Election then excludes this path and assigns Disabled.
* Restoration starts with no received information and a Designated role. A new BPDU is required to make the port Root again. All other rows age over the same interval before the single election. Missing targets, invalid clocks or elections, zero logical IDs and delays below one second reject the step.
* Either change in effective enablement requests Discarding under a fresh controller command generation. Hold traffic closed, cancel previous Proposal and Agreement exchanges and reject captures from before the change. Use [phase confirmation](#port-phase-confirmation) to reload the delay only after the requested role and actual discard match. Cancellation requires a fresh decision. An unchanged enabled bit issues no new command and grants no forwarding permission.

Carry outstanding commands separately across ordinary timer polls. After confirmation, use the existing synchronization and phase transitions before allowing traffic through `bridge::update_lag`. This election does not itself apply a bridge snapshot.

## LLDP mandatory TLVs

The [codec](lldp/src/lib.rt) accepts a 24-byte LLDPDU with four consecutive TLVs. Each two-byte header contains a seven-bit type and a nine-bit length. The length counts only the value.

| Type | Length | Value |
|---|---|---|
| 1 Chassis ID | 7 | Subtype 4 and six MAC octets |
| 2 Port ID | 7 | Subtype 3 and six MAC octets |
| 3 Time To Live | 2 | Unsigned seconds in network byte order, including zero |
| 0 End | 0 | Empty |

This local profile preserves identifier octets without checking address policy or uniqueness. It rejects other subtypes, optional TLVs, duplicates, reordered fields and trailing bytes. A caller must isolate the LLDPDU from the Ethernet envelope, padding and FCS. Inspection neither admits frames to the bridge nor maintains neighbor state.

## LLDP neighbor lifetime

The controller owns one ordered snapshot of up to 256 neighbors across all receiving ports. [`lldp::update`](lldp/src/lib.rt) keys each row by the positive local port ID, Chassis ID MAC and Port ID MAC. A stored TTL is the remaining lifetime in whole seconds. Duplicate keys, zero lifetimes and zero local IDs invalidate the input even if those rows would expire in this step.

Supply elapsed seconds and optionally one [decoded LLDPDU](#lldp-mandatory-tlvs) at the end of that interval. Remove every row whose lifetime has elapsed and subtract the interval from all other lifetimes. An arrival replaces any old row for its key. A zero TTL withdraws that key, including when already absent. A positive TTL appends a fresh row with its entire advertised lifetime, even at the expiry boundary. Other survivors retain their order.

The local capacity policy ignores a new key when all slots remain occupied. Aging still takes effect. Refreshes free their own slot. On success retain the returned snapshot and advance the controller clock. On rejection retain the old snapshot and account for the interval on the next valid call. The controller must serialize updates and maintain stable port bindings.

## RST BPDU profile

The [codec](rstp/src/lib.rt) handles one unpadded payload. This narrow profile follows the layout in [IEEE 802.1D-2004, 9.3.3 and Figure 9-3](https://picture.iczhiku.com/resource/eetop/SyiGpsFWqELwKVnM.pdf#page=76). A caller supplies exactly 36 octets starting with the protocol identifier. The Ethernet header, LLC, padding and FCS are outside this interface.

| Zero-based offsets | Contents |
|---|---|
| 0–3 | Protocol identifier 0, version 2, type 2 |
| 4 | Flags with the high bit clear. The other seven bits are preserved verbatim. |
| 5–12, 13–16, 17–24 | Root ID, root path cost, sender bridge ID |
| 25–26 | Full port identifier including priority |
| 27–34 | Message age, maximum age, hello time and forward delay, each a 16-bit count of 1/256-second ticks |
| 35 | Version 1 length, zero |

All multibyte fields use network byte order. The codec shares the [pinned field type](https://github.com/glebvmx/stp/blob/v0.1.0/codec/src/lib.rt) with classic STP. Use `rstp::decode` and `rstp::encode` for this profile. The classic codec applies different flag and port rules. A structurally valid payload may have expired timers, an unassigned port or inconsistent role flags. Decoding grants no forwarding permission. The test driver exposes inspection separately from the Ethernet II data path. No BPDU is generated or consumed by the bridge transition.

## RST BPDU framing

`rstp::decode_frame` and `rstp::encode_frame` wrap the 36-byte payload above in one untagged IEEE 802.3 frame. The envelope uses the [Bridge Group Address and LLC assignment in IEEE 802.1D-2004, tables 7-9 and 7-10](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038) and the [IEEE 802.3 MAC format](https://www.linecall.de/wp-content/uploads/2016/11/802.3-2015_SECTION1.pdf). The length field counts the three LLC octets and the BPDU. It excludes padding.

| Byte offsets | Contents |
|---|---|
| 0–5 | Bridge Group Address `01:80:c2:00:00:00` |
| 6–11 | Source address, preserved verbatim |
| 12–13 | Length `00 27` (39 decimal) |
| 14–16 | LLC DSAP, SSAP and UI control `42 42 03` |
| 17–52 | Complete RST BPDU subject to the payload checks above |
| 53–59 | Seven padding octets when present |

The input excludes preamble and FCS. A capture can have 53 bytes with padding stripped, or 60 bytes including the complete minimum-frame padding. No intermediate length is accepted. The encoder preserves any supplied padding so captures round trip exactly. A transmitter must supply zeroed padding or delegate padding to its MAC. The 53-byte form alone is too short for transmission on Ethernet.

This is a structural codec. The caller must check source address policy and reception context. Neither parsing nor inspection installs received information. The bridge's Ethernet II classifier still rejects length 39. No control frame is forwarded by this interface.

## Advertised roles and priority vectors

The [flag layout](https://www.cisco.com/en/US/docs/general/Test/dwerblo/broken_guide/spantree.html) uses bits 0, 1, 4, 5 and 6 for topology change, proposal, learning, forwarding and agreement. Bits 2–3 advertise the sender's role. The four codes are Unknown (0), Alternate or Backup (1), Root (2) and Designated (3). Code 1 does not distinguish the two roles. The strict profile rejects bit 7. Reading these bits never assigns a local role.

For a decoded payload `b`, `rstp::message(b, local)` adds the receiving Port ID to the four advertised priority fields. `rstp::root_path(message, cost)` adds the local cost to the advertised cost. Both costs are unsigned 32-bit values. The intermediate sum uses 64 bits and a sum above 4,294,967,295 returns `None`. This is the model's overflow policy. Zero local cost is permitted for arithmetic experiments.

The [pinned comparator](https://github.com/glebvmx/stp/blob/v0.1.0/election/src/lib.rt) prefers the lower value at the first difference in root ID, cost, sender bridge ID, sender Port ID and receiving Port ID. All priority bits are included. The [vector construction](https://picture.iczhiku.com/resource/eetop/SyiGpsFWqELwKVnM.pdf#page=156) assumes the caller supplies the receiving Port ID and applies the local metric once to received information.

## Root port selection

`rstp::select_root(bridge, ports)` takes the local Bridge ID and a controller snapshot of active, unexpired received information. The caller supplies one stored Designated advertisement per participating port, correct identifiers and local costs. It handles reception, replacement, expiry and mapping to the bridge configuration. The calculation is independent of forwarding state.

The switch profile allows 0–255 rows in strictly increasing order of receiving port **number** (low 12 bits). Both port numbers and the local cost must be positive. Each record must have the Designated role, the high flag bit clear and message age below maximum age. This last check alone cannot establish freshness.

The scan starts with `(bridge, 0, bridge, 0, 0)`. Following [IEEE 802.1D-2004 §17.21.25](https://citeseerx.ist.psu.edu/document?doi=eb4fde7545817e03272ebab621b73311a07cfd69&repid=rep1&type=pdf#page=181), it skips a validated row if the sender and local bridge share the same 48-bit address, even when their priorities differ. Each other row contributes its root path vector. Any invalid row or overflow on a contributing path rejects the entire snapshot with `None`. The minimum retains the full receiving Port ID. A zero ID denotes a win by the bridge itself, including on an empty snapshot.

## Local port roles

`rstp::select_roles(bridge, ports)` returns the root vector and one local role per port in input order. The controller supplies the full snapshot, including disabled ports, in the same 0–255 range and strict port-number order as above. Enabled ports require a positive cost. Disabled ports ignore cost and must have no stored BPDU. The function sends only stored messages into `select_root`. Any validation failure rejects the entire snapshot.

This profile models the role decision in [IEEE 802.1D-2004 §17.21.25](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038). The first matching row determines the role.

| Condition | Local role |
|---|---|
| Port disabled | Disabled |
| Enabled without current received information (aged or locally generated) | Designated |
| Receiving Port ID matches the elected root port | Root |
| Local advertisement strictly beats the stored message | Designated |
| Sender shares the bridge address and has a different port number | Backup |
| Otherwise, including an equal message from the same physical port | Alternate |

The local advertisement uses the elected root ID and cost, the local Bridge ID and the full local Port ID. Both vectors have the same receiving Port ID. The comparison uses the stored cost directly. Reflection uses the low 48 address bits and the low 12 port bits, ignoring priority. The controller is responsible for the meaning of these IDs, snapshot completeness, freshness and operational status. The function cannot authenticate a reflected sender or verify its physical attachment.

This selection neither updates stored information nor applies link states.

## Proposal synchronization

`rstp::synchronize(bridge, target, ports, obs)` handles a single outstanding Proposal on a point-to-point link. The controller supplies one coherent observation per port and the receiving Port ID for this event. The function recomputes the roles. It rejects missing, extra or reordered observations, a full ID or role mismatch, incomplete selection, or any pending information update. The target must be Root or Alternate with a stored Designated Proposal from a different bridge address.

This conservative profile follows the synchronization conditions in [IEEE 802.1D-2004 §§17.20.3, 17.21.14 and 17.29](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038). It takes no shortcuts for edge ports or earlier Agreements. Every non-Root port still learning or forwarding gets a discard request, including the target if it is Alternate. Only actual observations with no such port yield `ready`. Recheck the same outstanding event after discard completes.

The controller must invalidate stale events and observations, including after configuration changes. Matching IDs and roles cannot establish freshness. This pure calculation neither transmits Agreement nor enables forwarding. It does not implement general BPDU reception, concurrent handshakes or the full port role transition machine.

## Port timers

The RSTP model uses explicit elapsed time. `rstp::tick` advances eight countdowns and the transmit counter from [IEEE 802.1D-2004 §§17.17 and 17.22](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038). Timer durations are unsigned 32-bit values in 1/256 second units. Each elapsed second subtracts 256 units and one from `tx_count`, stopping at zero. The time conversion uses a 64-bit intermediate.

When recording a new or refreshed message, initialize `rcvd_info_while` with `rstp::info_lifetime`. Following §§17.21.13 and 17.21.23, add one second to Message Age, round to the nearest second and compare with Max Age. This profile rounds half seconds up. If the result exceeds Max Age, the lifetime is zero. Otherwise it is three times Hello Time with a one-second minimum applied to Hello Time. The calculation preserves fractional Hello Time. It does not validate the general bridge timing configuration.

`rstp::advance_time(bridge, rows, seconds)` takes a snapshot of up to 255 ports with their remaining timers. A port without a message must have zero received lifetime. Even a message about to expire must be on an enabled port, pass the received row checks and have no more than its initial lifetime remaining. The step clears every message whose timer reaches zero, including zero on entry. It then runs role selection once. Ordering and path cost overflow checks apply to the resulting snapshot, so only surviving eligible paths contribute costs. Any failure returns `None` for the whole step.

Carry the returned timed rows into the next tick. Use `rstp::snapshot` on those rows for a new Proposal check with fresh observations. For example, if two ports have 256 and 257 units left, one second later only the second message participates. A second tick removes that message too.

The caller supplies elapsed whole seconds, drives refresh and schedules other protocol actions. Batch ticks only across intervals with no intervening action. No timer is automatically reloaded, no BPDU is sent and no link is activated. The data path's FDB clock is separate.

## RSTP reception

`rstp::receive_info(row, seconds, bytes)` updates the received Designated information on one port. The controller supplies the port, elapsed whole seconds and one [capture](#rst-bpdu-framing). A zero local port number, zero cost on an enabled port or a row inconsistent with the [timer rules](#port-timers) returns `None` even if the old message would expire. A valid row advances first. A message with 256 units left is gone when a frame arrives one second later.

Only an enabled port can record a frame. This profile requires a nonzero individual source MAC, a valid frame and BPDU, the Designated role, a nonzero advertised port number, Message Age below Max Age and a positive initial lifetime. A failed check gives `Ignored` and leaves the advanced row intact. The source MAC need not match the sending Bridge ID.

For an eligible message, apply these rules in order. The comparison follows [IEEE 802.1D-2004 §§17.6 and 17.21.8](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038) for received information.

| Condition after expiry | Action |
|---|---|
| No received information remains | Recorded |
| The four advertised priority fields and all four raw timer fields match | Repeated |
| The incoming [message vector](#advertised-roles-and-priority-vectors) is better | Recorded |
| The sender has the same bridge address (low 48 bits) and port number (low 12 bits) | Recorded |
| Otherwise | Ignored |

Both Recorded and Repeated replace the stored BPDU, including flags, and reload only `rcvd_info_while`. A change of sender priority alone can therefore replace a better old vector. The model preserves raw Hello Time for comparison and clamps it only when computing lifetime.

The controller schedules events and owns the complete snapshot. It must advance other ports over the same interval, reselect roles, check path cost overflow and invalidate stale observations before acting. This step compares only received records. It does not arbitrate with locally generated information, authenticate peers, process other BPDU roles, trigger TC or Proposal actions, or enable forwarding.

## RSTP snapshot reception

`rstp::receive_frame(bridge, rows, seconds, target, bytes)` combines [one reception](#rstp-reception) with [role selection](#local-port-roles) over up to 255 timed ports. Supply the complete snapshot **before** the interval. The target must match the entire receiving Port ID, including its priority. Port numbers must be positive and strictly increasing. Every original row must satisfy the timer checks, even if it will expire.

The target consumes the interval in `receive_info`. Each other port advances by the same interval exactly once. An ignored capture still consumes time. For example, after one second a message with 256 units left expires, a neighbor with 257 units has one unit left, and a newly recorded BPDU starts with its full lifetime.

Only the resulting snapshot participates in the election. Any surviving non-reflected path with an unrepresentable cost rejects the whole step, including a losing candidate. An expired or replaced path contributes no cost. A missing target or any validation failure returns `None` without a partial snapshot. On success `ArrivalResult` carries the new timed rows, root vector, roles and target action together. Use those rows as the next input without replaying the interval.

The controller supplies elapsed time, port identity and an ordered event stream. It must refresh observations before synchronization. This calculation neither commits shared state nor activates links. A Proposal flag still present after an ignored capture cannot establish a new Proposal event.

## Fresh Proposal

`rstp::receive_proposal(bridge, rows, seconds, target, bytes, obs)` runs [snapshot reception](#rstp-snapshot-reception) once. The outer result is absent exactly when the arrival fails. A successful result includes the entire arrival and an optional [synchronization plan](#proposal-synchronization). Always carry the resulting rows forward, even if there is no plan.

An ignored capture cannot start a new round. Recorded and Repeated both replace the target flags with those of the incoming BPDU. A plan requires its Proposal bit, a remote sender and a resulting Root or Alternate role. The observations must match every port and the roles elected **after** the arrival, with selection complete and no pending updates. The calculation uses those elected roles directly.

For example, if a Root expires and the target becomes Root, observations that still describe it as Alternate suppress the plan. A present plan with `ready = false` identifies ports that must stop learning or forwarding. Use the [pending round](#pending-proposal) interface to track discard completion across timer ticks.

Freshness here ties a plan to the bytes supplied in this call. The controller must ensure point-to-point operation, observation freshness, event ordering and cancellation of obsolete rounds. Identical bytes supplied twice can represent two events. The model does not authenticate peers, send Agreement or change link state.

## Pending Proposal

`rstp::begin_round` takes the same arguments as `receive_proposal` and consumes one capture. It binds the local bridge, full receiving Port ID, resulting timed rows, roles and plan in a `ProposalRound`. Use `round_view` to inspect the state. Only a plan still requesting discard can be polled.

`poll_round(round, seconds, obs)` consumes that round, advances the timers by the additional whole seconds and reselects roles. Zero seconds allows a new observation without a tick. No new BPDU enters a poll. Applying an interval twice would double-count it.

| Result | Controller action |
|---|---|
| Plan present, ready false | Apply the new discard mask and observe again. |
| Plan present, ready true | Attempt Agreement, [wait on the transmit limit](#deferred-agreement) or end the round. Every observed non-Root port is quiet. |
| Plan absent | End the round without Agreement. Keep the resulting rows and election. |
| Outer `None` | The initial arrival failed, a poll was attempted on a terminal state or the timer step failed. No partial result is returned. |

This profile cancels conservatively on **any** role change, including a change from Alternate to Root, even with matching new observations. Expiry of the Proposal or invalid observations also cancel the plan. An unrelated message may expire without cancelling the round if the roles and offer remain valid.

`end_round` consumes the round and returns its rows, selection and optional plan. End the round on a new capture, configuration change or other intervening protocol action. The caller must invalidate obsolete plans and provide fresh observations. The model does not send Agreement, apply port states or prevent an external caller replaying the initial inputs.

## Agreement request

`rstp::take_agreement(round)` consumes a `ProposalRound` and returns its successor and an optional request. Use the returned round for all further calls. A pending or absent plan leaves the round unchanged. A ready plan produces one request, clears the plan and preserves the timed rows and election. Subsequent takes return no request and the round cannot be polled again.

The request carries the local bridge ID, full receiving Port ID and final elected root vector. For example, if a Proposal arrives on Alternate `0x8002` and the selected root port is `0xf001`, the request targets `0x8002`. The root vector retains `0xf001` in its local field.

Taking a request advances no clocks. The controller must use current observations on a point-to-point link, discard a stale round before taking and serialize events. One request per round does not prevent replaying a capture in a new round or sending a request twice outside the model.

## Agreement frame

Use `rstp::take_agreement_frame(round, tx)` when the controller needs a complete frame. It calls `take_agreement` internally. Calling the two functions in sequence would consume the request before building the frame. A successful take returns the closed round and an `RstFrame`. `encode_frame` produces 60 bytes including seven zero padding bytes and excluding FCS. Failed validation leaves the plan intact.

The field mapping follows [IEEE 802.1D-2004 §§17.21.20 and 17.21.25](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038) for a synchronized port with Agreement set and Proposal clear.

| Field | Source |
|---|---|
| Root ID and path cost | Final elected vector, with the metric already applied |
| Sender and Port ID | Local bridge and full receiving Port ID from the request |
| Source MAC | Nonzero individual address supplied by the controller |
| Role, learning and forwarding | Confirmed transmitting port. Root may forward only while learning. Alternate must be quiet. |
| TC | Positive `tc_while` on the transmitting port |
| Message Age, Max Age, Forward Delay | Elected root port's stored BPDU with one second added to age and rounded half up. A local root uses age zero and local settings. |
| Hello Time | Local setting for either election result |

The extra observation must match the port and role with selection complete and no pending update. Supply it from the same current sample. The model cannot establish observation freshness or address ownership.

This profile checks the effective advertised times in 1/256-second ticks. It allows Hello Time from 1 to 2 seconds, Max Age from 6 to 40 and Forward Delay from 4 to 30. Max Age must lie between twice (Hello Time + 1 second) and twice (Forward Delay − 1 second), inclusive. A rounded age at or above Max Age suppresses output even if reception retained the message. The frame builder alone applies no rate limit.

## Agreement transmit eligibility

Use `rstp::release_agreement(round, tx, hold)` directly for one rapid transmit decision. It calls the frame builder internally. The controller supplies the current observations and configuration for a point-to-point link in rapid mode (`sendRSTP`). A ready Agreement is the pending information (`newInfo`) in this profile.

The target is the full receiving Port ID, even when another port supplied the elected root vector. The target must have `hello_when > 0` and `tx_count < hold`, with `hold` (TxHoldCount) in 1–10. Failure of any check, including frame preparation, returns the entire round unchanged and no frame. Success consumes the plan and accounts for one frame at issue. On return to Idle the target has its count incremented by one and its Hello timer reloaded from `tx.hello` in 1/256-second ticks. All other timers and ports retain their values.

This step advances no time. A deferred ready plan remains ready and `poll_round` rejects it. Use the separate wait step below when the target's timer or counter blocks transmission.

The historical references for this profile are [IEEE 802.1D-2004](https://standards.ieee.org/ieee/802.1D/3387/) §17.26 and Table 17-1. The edition is superseded. A clause comparison against [IEEE 802.1Q-2022](https://standards.ieee.org/ieee/802.1Q/10323/) remains open.

## Deferred Agreement

`rstp::wait_agreement(round, seconds, obs, hold, hello)` consumes a ready round. Supply the same TxHoldCount (1–10) and local Hello Time (256–512 ticks) as for release. The guard determines which event can run next.

| Target before the step | Required elapsed seconds |
|---|---|
| Hello timer already zero | 0, even at the transmit limit |
| Positive Hello timer and count at or above the limit | 1 |
| Positive Hello timer and count below the limit | No wait allowed |

Any other interval, invalid configuration, missing target, closed or pending plan, or failed timer step returns outer `None`. A valid step advances all ports once and rechecks roles, the offer and the complete observation list as in discard polling. Cancellation keeps the updated rows and election. A new discard request returns a pending plan that needs `poll_round`.

Only a still-ready plan services an expired Hello timer on the target, including expiry during this step. Reloading preserves the post-tick count. For example, with limit 3, a count of 4 and 256 ticks left, one second leaves count 3 and a reloaded Hello timer. Another wait is necessary. Retry `release_agreement` on the returned round using the current sample.

This local periodic action serves an existing Agreement only. It neither schedules unrelated BPDUs nor sends packets. The controller supplies coherent samples, serializes events and ends the round on a new capture or configuration change.

## Agreement exchange

Use `rstp::begin_link_exchange` on one capture and one complete sample. Supply the operational point-to-point flag for the receiving port. A shared link still processes the capture, advances time and selects roles. The returned exchange has no discard plan and cannot emit Agreement. A point-to-point link follows the existing `begin_exchange` path. Use that older entry point only when the controller already guarantees point-to-point operation.

The opaque `Exchange` stores the round, the target observation and a fixed `ExchangeConfig` (source MAC, Max Age, Hello Time, Forward Delay and TxHoldCount). Inspect the plan with `exchange_view`. Pass each successor to the next call. A change of medium ends the exchange just like a configuration change.

| Current plan | `step_exchange` | `release_exchange` |
|---|---|---|
| Pending | Poll for discard completion | No frame |
| Ready | Wait only under the [deferred Agreement guard](#deferred-agreement) | Apply the transmit and frame checks |
| Absent | Reject the step | No frame |

Each successful step replaces the stored observation with the target's entry from that sample. A wait can require fresh discard polling. For example, if the last tick opens the transmit budget but another port has resumed learning, poll again after it stops learning. A poll that completes discard with an expired Hello timer still needs a zero-second wait to service it.

Release takes no external observation. It uses the initial sample when no step ran. A failed release preserves the exchange. A successful release charges the port and closes the exchange. Cancellation retains the last election and timed rows. A rejected step returns outer `None`. Use `end_exchange` to consume the exchange and recover its snapshot. A new capture or configuration change ends the controller's current sequence.

## Agreement receipt

The proposing side tracks one rapid point-to-point port. Call `sent_proposal(port, bytes)` with the transmitted frame and the local port snapshot. A valid Proposal opens an opaque `Outstanding`. The port must be selected as Designated with no update in progress. The full port ID, bridge ID, elected root, path cost and learning and forwarding bits must match the advertisement. The sender uses an individual source address, sets Proposal, clears Agreement and advertises [valid times](#agreement-frame) with positive information lifetime.

Thread the returned option through `receive_agreement(pending, port, captured, bytes)`. Each call returns the successor and a one-event acceptance flag. Use empty bytes for an observation without a capture.

| First applicable condition | Successor | Accepted |
|---|---|---|
| Nothing outstanding | Closed | No |
| The current epoch, port ID, bridge, root or cost changed, or the port lost eligibility | Closed | No |
| Old capture epoch, missing frame or failed reply checks | Same Proposal | No |
| Current matching reply | Closed | Yes |

Eligibility requires rapid point-to-point operation, a selected Designated role, no pending update and no forwarding without learning. A return to Designated after cancellation needs a new Proposal. For example, when epoch 8 replaces epoch 7, a queued response captured in epoch 7 cannot consume the new offer.

The role and priority checks follow [IEEE 802.1D-2004 §§17.21.8–9 and 17.27](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038). This profile accepts Root or Alternate/Backup with Agreement set, Proposal clear and a vector no better than the offer. Both vectors use the same receiving Port ID. The profile also requires the same root, an individual source address, a nonzero port number, a different sender bridge address even across priority changes, and the [transmit timer bounds](#agreement-frame). Alternate/Backup must be quiet. Root may forward only while learning. TC is independent.

The controller provides the current vector and port observations. Give each new Proposal a fresh local epoch and change it on intervening role, link or configuration changes. Tag queued frames at capture and preserve that value through processing. The wire BPDU has no epoch. An old frame first seen after a new, identical Proposal can be indistinguishable from a fresh reply. This model checks local event ordering and assumes the controller reports changes, binds captures to the receiving port and retires expired offers. It does not authenticate the peer or change forwarding state.

## Port state transitions

`rstp::port_step(bridge, rows, seconds, controls)` evaluates one non-edge port. It runs the [timer step](#port-timers) first, then looks up the observation's full Port ID in the updated snapshot. An invalid snapshot, an absent target or an effective reload delay below one second (256 units) returns `None`. Success returns the newly selected role, requested phase and next `fd_while`.

This profile uses the role and state guards in [IEEE 802.1D-2004 §§17.20.10, 17.29 and 17.30](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038). It conservatively requests Discarding and reloads the delay for any role change, incomplete selection, pending information update, synchronization request, dispute or observation of forwarding without learning. Disabled, Alternate and Backup always take this path. So does a Designated port under a re-root request while its own `rr_while` is positive.

For the remaining Root and Designated ports, an expired `fd_while` permits one step. While it is positive, acceleration requires `rapid` and the corresponding condition below.

| Role | Additional condition for acceleration |
|---|---|
| Root | Its own `rb_while` and every **other** port's `rr_while` are zero. |
| Designated | The controller confirms a current received Agreement with `agreed`. |

Discarding advances to Learning and reloads the delay. Learning advances to Forwarding and clears the delay. With neither expiry nor acceleration, these phases keep their remaining delay. A stable Forwarding port stays there with zero delay.

The controller supplies coherent observations, the effective delay, and current protocol flags. It must invalidate old Agreements and observations on topology or configuration changes. Readiness to send Agreement from `synchronize` cannot establish receipt of Agreement. To run another step, advance the original timer snapshot over the same interval once, carry the returned target delay into that result and confirm the actual state. The model does not commit port states, schedule protocol actions or modify `bridge::step`.

## Agreement and port transition

Use `rstp::agreement_step(bridge, rows, seconds, pending, input, bytes)` to check one [Agreement receipt](#agreement-receipt) and request one [port transition](#port-state-transitions). Pass the outstanding offer returned by `sent_proposal` or a previous step, or `None` for a closed exchange. Supply the original timed rows, a current observation, the delay and transition guards, link mode and both epochs. An empty capture is allowed.

The step advances all timers once. It uses the resulting election for the current root, cost and target role. A non-Designated election closes the offer even if the observation still says Designated. On a Designated port, receipt determines the only `agreed` value for this call. A missing target, invalid snapshot or delay below 256 ticks returns outer `None`.

The result holds the advanced rows and election, the remaining offer, a receipt flag and a requested change. The rows precede actuation. Carry the returned offer forward. Apply the requested delay only when confirming the transition. Do not advance the same interval again or reuse the receipt flag in a later step.

For example, suppose the Designated port is learning and has 257 ticks of delay left. After one second, a matching reply can request Forwarding. A stale capture leaves the port learning with one tick left. Starting at 256 ticks instead permits the ordinary transition on expiry. A receipt never overrides a discard guard or skips Learning. A vetoed request can still consume a valid reply. The independent Root acceleration rule remains unchanged.

## Port phase confirmation

Use `rstp::request_phase` with the [combined step](#agreement-and-port-transition) inputs and a fresh 64-bit command generation. It returns the same step and an opaque `PhaseRequest` for the full Port ID. The command generation belongs to the actuator. The Proposal epoch belongs to the BPDU exchange. Carry their pending values separately.

After dispatch, call `rstp::confirm_phase(bridge, rows, seconds, pending, sample)` with the returned rows, the interval since the preceding sample and initially `Some(request)`. The controller supplies its current generation, the generation attached to the report at its source and the observed port. Use the same bridge and advance each interval once. Always carry the returned rows and pending command forward.

Every valid sample advances the timers and runs elections before checking the report. Invalid snapshots return outer `None` without a partial result. A different bridge, current generation, missing target or changed elected role cancels the command even if the report is stale. Otherwise a report for another generation or Port ID leaves the command pending. For a matching ID and generation, a different observed role cancels it. Incomplete selection, an update in progress or a phase mismatch leaves it pending. Discarding requires neither bit, Learning requires learning alone and Forwarding requires both learning and forwarding.

Only a matching observation sets `confirmed` and consumes the command. Entering Learning and guarded Discarding reload the target delay at confirmation. Forwarding clears it. A normal hold preserves the live countdown. For example, a Learning hold issued with 512 ticks left and confirmed one second later leaves 256 ticks. A confirmed discard due to a dispute with a 512-tick reload starts at 512. Replays against a closed command only advance time.

The controller must serialize commands, keep generations unique while reports can arrive and invalidate the generation on replacement, reset, intervening role changes or other changes that invalidate a command. This includes leaving and returning to the same role between samples. The model checks reported observations. Hardware actuation, timeout policy and cancellation of in-flight writes remain external.

## Topology change signals

`rstp::tc_step(bridge, rows, seconds, input)` models rapid signalling for one port. It uses the timer and notification rules in [IEEE 802.1D-2004 §§17.21.7 and 17.31](https://device.report/m/9900713cb74a67eef5a5ba110694821442d3036daff7cc7aaf46dea918042038). It first expires timers and reselects roles exactly as `advance_time` does. The observation must match the full Port ID and resulting role, have completed selection and have no pending update. Forwarding without learning, Hello Time below 256 units, a missing port or a bad snapshot rejects the calculation.

This profile waits for **observed** forwarding. The active set consists of non-edge Root and Designated ports observed learning and forwarding. Inactive ports return no signals and a zero timer. This conservative reset and the use of confirmed state simplify the full topology change machine.

| Event on an active port | Signal to other ports | Local effect |
|---|---|---|
| Entry from inactive | Propagate | Report detection, request new information and start an idle timer |
| Fresh TC received from a peer | Propagate | Leave the countdown alone |
| Propagation from another local port | None from this event | Start an idle timer and request new information only on start |

Events in the same sample combine by union. A running `tc_while` keeps its post-tick value. Starting a timer sets it to the supplied effective Hello Time plus 256 units. For example, with a two-second Hello Time the initial countdown is 768. A propagated event one second later leaves 512. A new propagation after two more seconds starts another 768. The TC indication for transmission is a positive countdown. `new_info` is a request for this step, so the controller must preserve any pending transmission separately.

Initialize `was_active` to false for a new port. Carry the returned `active` bit and timer for the same port and generation. When evaluating multiple ports, use the same starting snapshot and elapsed interval for all queries, then update each target timer in the once-advanced snapshot. The controller supplies trusted edge status and fresh, single-use receipt and propagation events. A TC bit in stored priority information does not count as a receipt. The controller must invalidate stale events and associate local propagation with a different source port. This step does not select flush targets, clear the FDB, process legacy TCN or acknowledgments, or send BPDUs.

## Confirmed topology changes

Start a new bridge configuration with `rstp::begin_tc(bridge)`. It records all ports as initially inactive. Use `rstp::confirm_tc(history, rows, seconds, pending, sample, hello)` for [phase confirmation](#port-phase-confirmation) with local [rapid topology change detection](#topology-change-signals). The caller must use rapid non-edge commands and a stable mapping of full Port IDs for this history. Start a fresh history when replacing the bridge configuration or reusing IDs. Keep the same history across command generations and role changes within the configuration.

The result contains the phase result, the next history and an optional signal. Supply the returned rows, pending command and history to the next poll. A new command replaces the pending value only. Hello Time uses BPDU units and must be at least 256. Invalid inputs return outer `None`. A pending, cancelled or already closed command gives no signal and preserves history. Timers still advance over the interval once.

The API takes history and the pending command by value. Check inputs before handing off ownership. If a call fails, recover from the last consistent controller checkpoint and replay validated inputs up to the failed sample before continuing. Keep the rows, pending command, generations and history together. Calling `begin_tc` again mid-configuration would forget prior entries and could duplicate a notification.

On confirmation the model sets the target’s activity from its observed forwarding state and elected role. It writes the target’s `tc_while` alongside the confirmed delay. A confirmed inactive port clears its countdown and permits a later entry. A confirmed active port produces detection, propagation and a new information request only on entry. For example, with Hello Time 512, entry starts an idle timer at 768. A new command confirming Forwarding three seconds later leaves zero ticks and produces no second event.

This path handles local events only. The controller supplies accurate observations and fresh generations, serializes updates and retains history. Receipt and propagation from other ports, scheduling, frame transmission and FDB mutation are separate operations.

## Topology change targets

`rstp::tc_targets(bridge, rows, seconds, source, inputs)` returns a propagation and FDB flush mask for **one** full source Port ID. Supply one `TcInput` per timed row in the same order, including edge and disabled ports. The function expires stored messages and reselects roles once. Every sample must satisfy the [single-port checks](#topology-change-signals) against that result. A missing source, an extra or missing sample, an ID or role mismatch or any invalid sample rejects the whole request.

The source's `tc_step` determines whether to propagate. A quiet source yields a valid all-false mask. Otherwise each true bit selects a different non-edge Root or Designated port observed learning and forwarding. For example, for a Root, two Designated ports and an Alternate in that order, with the third port edge and the first three forwarding, a fresh receipt on the second port selects only the first. A propagation event by itself on the first port does not echo back.

Read the mask in snapshot order. For simultaneous sources evaluate each against the same starting snapshot and interval. Each mask excludes its own source. The controller owns event scheduling and must avoid applying the elapsed interval twice. It maps RSTP Port IDs to configured bridge IDs, checks the configuration generation and issues any [flush commands](PROOFS.md#port-flush-after-v010) separately with increasing sequence numbers. The calculation never changes the FDB, timers or links. It does not handle flushing on other transitions such as a port going down.

## Confirmed topology change targets

Call `rstp::confirm_targets` with the [local confirmation](#confirmed-topology-changes) arguments, the current snapshot stamp and a slice of `TargetPort` records. Supply a fresh stamp for the observation round and one record per port in timed row order. Each record carries its observation, edge status and stamp. The stamp identifies a controller sample across ports. A command generation identifies a single request across samples. The controller owns stamp freshness and the accuracy of observations.

The call returns the entire `TcConfirmation` and one propagation and FDB flush mask. It uses the post-confirmation rows and election directly. All stamps must match the supplied stamp. All observations must match the full IDs and elected roles, have completed selection, have no update pending and never show forwarding without learning. These checks apply even on a quiet poll. A confirmed source must also be non-edge with the same phase as the report. A stale report can disagree with the current snapshot because it cannot produce a signal.

Only a local detection in this call enables the [target rule](#topology-change-targets). Each true bit identifies another non-edge Root or Designated port observed forwarding in this round. Prior local history controls detection at the source. Recipient eligibility comes from the current observations, independently of earlier commands. A pending command, cancellation, replay or confirmation of continued activity returns an all-false mask.

Carry the returned phase and history forward. A bad snapshot returns outer `None` without partial results. Use the same checkpoint recovery procedure as for `confirm_tc`. This operation selects recipients only. Applying the mask, mapping IDs and issuing ordered flushes remain controller work.

## Confirmed TC propagation

Call `rstp::propagate_tc` with the same inputs as [confirmed target selection](#confirmed-topology-change-targets). This combined step performs confirmation, target selection and one hop of propagation. Use it once per sample. The call consumes the pending command and history and follows the same validation and recovery rules as `confirm_targets`.

The result keeps the original target mask for FDB flush planning. A second vector, `new_info`, records recipient requests in the same row order. A selected recipient with zero remaining `tc_while` starts Hello Time plus 256 ticks and requests new information. A positive remainder continues unchanged. For example, after a one-second interval, recipients starting with 256 and 257 ticks have zero and one tick left. With Hello Time 512, propagation sets the first timer to 768 and leaves the second at one. Both remain flush targets. Only the first requests new information.

Carry the rows in `confirmation.phase.rows`, the pending command and history into the next sample. The source keeps its own signal, including its own `new_info`. Propagation neither creates another source event nor records a recipient phase confirmation. A future independent local entry can still trigger detection. The controller retains pending transmission requests across samples, sends frames and performs any FDB flushes separately.

## FDB flush planning

Call `rstp::plan_flush` on the [propagation result](#confirmed-tc-propagation) before committing the sample. Read the current generation and all configured port IDs from the same bridge state. The controller supplies a generation and one `PortBinding` per timed row, in row order. Each binding pairs a full RSTP Port ID (including priority) with a configured bridge port ID. For example, rows 0x8001 and 0x9002 may map to ports 42 and 7 respectively. A mask of false, true then selects port 7.

The controller owns the physical association and keeps it fixed for the configuration's lifetime. Discard pending samples and mappings on reconfiguration, even when the IDs are unchanged. The model checks the nonzero generation independently of the phase generation and observation stamp. It requires complete coverage of 1–255 ports, increasing RSTP port numbers, exact local IDs and distinct configured destinations. All bindings participate, even on replay. A mismatch returns `None`. Recover from the pre-sample checkpoint without applying a partial result.

The plan contains the generation and the selected bridge IDs in timed row order. It uses `targets`, so a running recipient timer cannot suppress a flush. A valid quiet sample returns an empty list. Planning leaves the bridge unchanged. The controller must still check the generation at dispatch and order flushes in the same sequence space as link updates.

## Ordered flush commands

Under the single writer, pass the [plan](#fdb-flush-planning) to `bridge::flush_commands(&state, plan.generation, plan.ports.as_slice())`. The writer must keep the plan tied to its original sample and discard it after a reset or configuration change. The bridge checks the current nonzero generation even for an empty plan. An empty plan succeeds without needing a link snapshot or consuming a number.

A nonempty plan requires an accepted link snapshot and up to 255 distinct IDs present in it. The whole range must fit above the last sequence used by either UpdateSTP or FlushPort. For example, at sequence 41 a plan for ports 42 and 7 yields commands numbered 42 and 43 in that order. Any failure returns `None` without exposing a prefix.

The returned list reserves the numbers within this writer's operation. Preparation leaves the bridge unchanged. Dispatch each event through `bridge::step` with no frame bytes, keeping exclusive ownership throughout. Each command commits separately. Stop on rejection. On a lost reply, reconcile the writer checkpoint and actual bridge state before proceeding. Regenerating commands from an old plan with fresh numbers can erase entries learned later.

## Combined FDB effect

After all [ordered commands](#ordered-flush-commands) complete without intervening events, each (VID, MAC) lookup depends on the port recorded immediately before the first flush. A hit on any selected port disappears. Every other hit retains its entire entry and a miss stays absent. For example, one MAC on port 10 in VLAN 20 and port 20 in VLAN 10 loses only its VLAN 20 entry when the plan selects ports 30 and 10.

After completion, each original command is stale even if the bridge has learned the same key again. Its sequence has already been consumed or the configuration generation has changed. This guarantee applies to the original command bytes within one bridge lifetime. Discard commands across a reset.

## Static forwarding graph

Call `rstp::forwarding_forest(vid, wires)` for a single fixed VLAN (1–4094). Supply the complete undirected graph of active inter-bridge links for that VLAN. Give each bridge a distinct 64-bit identifier and include each physical wire once, in either direction. Omit blocked links. The model assumes point-to-point links, consistent VLAN classification, no hairpin forwarding and no changes during the snapshot. Isolated bridges need no records.

Each bridge initially represents its own component. For each wire, replay the prior component renamings on both endpoints. Equal representatives mean that this wire closes a cycle. Otherwise append a renaming from the first representative to the second. The scan uses linear space and quadratic time in the number of wires. It accepts disconnected forests and the empty graph.

For example, links A–B and B–C pass. Adding C–A fails. Adding a second A–B wire also fails, even if written B–A. A wire back to the same bridge fails on its own. An accepted graph certifies only the supplied snapshot. The caller is responsible for mapping port states to wires. This check neither activates ports nor predicts what happens during reconfiguration.

## Port graph projection

Use `topology::capture` once per bridge with its ID, a shared observation stamp, VID and the generation, sequence, configuration and links of one immutable bridge state. Each bridge needs an accepted configuration and a full STP snapshot in configuration order. Generations and sequence numbers are local to a bridge. The controller supplies current remote data and the complete list of physical cables. It must discard the round if a participating state changes during collection.

Pass those views and cables to `topology::project`. The bridge IDs must be unique and every view must match the requested stamp and VLAN. Each cable end identifies a bridge and a configured port. Unknown ports, repeated endpoints and hairpin on any wired port invalidate the whole request, including inactive cables. Different ports may connect the same two bridges.

A port contributes only when enabled, unblocked, forwarding and a member of the VLAN. Both ends must qualify. Two qualifying ports must agree on tagging. Access sends untagged traffic and trunk sends tagged traffic, so an active mixed pair falls outside this bidirectional model and invalidates the request. The model assumes consistent VLAN classification across the network and excludes VLAN translation. ACLs, isolation and learned destinations can further restrict delivery.

Pass the returned wires to [the static graph check](#static-forwarding-graph). A valid projection may contain a cycle. For example, two forwarding trunk cables between the same bridges yield two wires. Blocking a single endpoint of one cable leaves just one wire. The check is read-only and does not cover transitions between snapshots.

## Port graph transitions

Use `topology::envelope(start, end, vid, old, new, cables)` before changing ports on fixed wiring. Supply two coherent rounds with increasing stamps and one common cable list. Both rounds must resolve every wired endpoint. The controller owns the physical wiring, bridge identities, observation freshness and the target plan. The projection assumptions above apply throughout.

For each cable, check all four pairs of old and new endpoint states. Any invalid pair rejects the request, including an intermediate tagging mismatch. Include the cable once if any pair forwards. For example, suppose A–B and B–C forward throughout. On C–A only C forwards initially and only A forwards at the end. Enabling A before blocking C closes a temporary cycle even though C–A is absent from both snapshots.

Run `rstp::forwarding_forest` on the result. A pass covers every order in which ports switch atomically between their two supplied states. A cycle means unrestricted ordering is unsafe. A controller with a confirmed blocking phase can check each phase separately. Additional states within a port, recabling, VLAN translation and changes outside the plan require separate checks.

## Staged changes

A change between two forests can close a temporary cycle. For fixed configurations and wiring, use two ordered rounds of STP commands. For example, on a triangle block C–A and wait for confirmation before opening B–C. Reserve two consecutive sequence numbers on every participating bridge. Keep the original and target link lists fixed.

1. Call `topology::barrier` with release clear on every bridge. Check the original generation, sequence and complete ordered link list against live state. The intermediate list retains each mode and blocks every forwarding port that will stop forwarding.
2. Pass the original, intermediate and target links with their fixed configurations to `topology::staged_all`. Use increasing observation stamps and one cable list. Both [phase graphs](#port-graph-transitions) must pass for every configured VLAN. Send the intermediate lists at the first reserved sequences.
3. Collect a fresh snapshot of all bridges. Repeat both checks with release set. Only an exact match at the first reserved sequence on every bridge permits the target commands at the second sequence.
4. After dispatch, collect one complete round at the end stamp. Pass the original plan, wiring and observed states to `topology::finished`. Every bridge must report its own second reserved sequence, original generation and exact target list. The check reconstructs the blocking state and revalidates both phases across all configured VLANs.

[Opcode 38](driver/PROTOCOL.md) buffers a whole phase before returning commands. The controller owns the immutable plan, complete wiring, fresh remote observations and exclusive access through dispatch. Discard outstanding commands on a conflicting update. After an uncertain result reconcile actual bridge states before replanning. The planner is read-only and keeps no replay history. A repeated final check can confirm the same observation. It does not establish when a command ran or prove that the controller followed the dispatch order.

### VLAN coverage

An STP command affects the whole port. The planner starts with the requested VID, then adds each distinct allowed VID from every port on every participating bridge, including remote bridges. Valid configurations include each PVID in its allowed list. For each VID, the planner derives the three views from the same inputs and calls `topology::staged`. It retains one VLAN's views at a time. A failure in any VLAN cancels the entire batch.

For example, a triangle may carry VLAN 10 on two links and VLAN 20 on all three. Even a request for VLAN 10 must reject a target that forwards around the triangle in VLAN 20. If each VLAN uses only two links, their combined physical cycle does not invalidate either forest. The existing assumption of consistent classification without VLAN translation still applies.

## FDB representation after v0.1.0

The released linear table defines the order of snapshots. Development builds keep the same order and a second copy of each entry in one of 257 chains. Taking the MAC modulo 257 before adding the VID keeps the arithmetic within a 64-bit word. A lookup scans one chain and compares the full pair. All keys can collide, so the worst case remains linear.

Learning filters the ordered list and, on admission, updates the selected chain. A full miss leaves both structures unchanged. Age and port removal filter the list and all chains. These operations still take linear time in the table size plus any chain traversal. In particular a receive that learns a source can still scan the whole list.

For direct FDB users, `fdb::snapshot(&db)` returns the ordered read-only slice and `fdb::capacity(&db)` returns the configured limit. These accessors replace public field access. Indexing alone left the bridge interface unchanged. The later port flush adds opcode 7 and a new Event variant. Callers with exhaustive matches must handle it. Opcodes 0–6 retain their encoding.
