# Roadmap

## v0.1.0

Work proceeds in dependency order. [Proof status](PROOFS.md) tracks the evidence separately.

1. Pin the compiler and published dependencies. Exercise a linked program and a false contract.
2. Define the state transition. Verify Ethernet II, VLAN handling and atomic configuration.
3. Implement bounded learning, aging, MAC moves and destination selection.
4. Integrate isolation, STP state and two-sided ACLs. Prove the composition and trace properties.
5. Replay at least 1,000 generated traces and test topologies. Compare against Linux bridge inside a disposable VM.
6. Measure packet rate, latency and memory across frame and FDB sizes. Audit the source package in an independent consumer before release.

## Standards audit

The [conformance matrix](CONFORMANCE.md) tracks the pinned catalog separately from model proofs. [Timer boundaries](CONFORMANCE.md#rstp-timers), [role elections](CONFORMANCE.md#rstp-roles), [Agreement on both link types](CONFORMANCE.md#rstp-handshake) and [Ethernet, VLAN and FDB](CONFORMANCE.md#ethernet-vlan-and-fdb) have replayable traces. Clause review remains open. The [Linux comparison](integration/EVIDENCE.md#endpoint-vlans-and-maximum-payload) includes both endpoint VIDs and full-size frames. The [STP and MSTP probes](CONFORMANCE.md#stp-and-mstp-interoperability) check rejection and timer progress. Migration and multiple spanning trees remain separate work. The [LACP Receive cycle](CONFORMANCE.md#lacp-receive) covers recovery from Defaulted.

The [RFC index](CONFORMANCE.md#rfc-index) separates explicit review topics, document relationships and title matches. The [strict IPv4 ACL comparison](CONFORMANCE.md#strict-ipv4-acl) separates UDP options from UDP data and Ethernet padding. An option-aware policy remains separate work.

## Later work

- [Indexed FDB](PROOFS.md#indexed-fdb-research-after-v010) implemented with proved collision handling and ordered snapshots. [Paired measurements](benchmarks/index.md) show the cost of concentrating all keys in one chain.
- RSTP and topology changes. The [per-port FDB flush](PROOFS.md#port-flush-after-v010) is verified for a controller-selected port and [compared with Linux](integration/EVIDENCE.md#port-flush-comparison). The [version 2 payload codec](PROOFS.md#rst-bpdu-codec-after-v010), [advertised flags and priority comparisons](PROOFS.md#rstp-flags-and-priorities) have checked contracts.
  - [Root port selection](PROOFS.md#rstp-root-choice) is verified on ordered snapshots of current received information. [Local role selection](PROOFS.md#rstp-local-roles) now covers the full port snapshot.
  - [Proposal synchronization](PROOFS.md#rstp-synchronization) checks observed port states. [Port timers](PROOFS.md#rstp-timers) expire stored messages before reelection.
  - [Port state transitions](PROOFS.md#rstp-port-state-transitions) model one request after expiry and role selection. [Topology change signals](PROOFS.md#rstp-topology-change-signals) cover detection, receipt, propagation and `tcWhile` on one confirmed port.
  - [Propagation and FDB flush targets](PROOFS.md#rstp-topology-change-targets) are selected per source from a coherent snapshot. Execution remains with the controller.
  - [IEEE 802.3 and LLC framing](PROOFS.md#rst-bpdu-framing) preserves the RST BPDU and capture padding. [Reception](PROOFS.md#rstp-reception) handles expiry, replacement and refresh on one port.
  - [Snapshot reception](PROOFS.md#rstp-snapshot-reception) advances every port once, processes one capture and returns the resulting rows and roles atomically.
  - [Fresh Proposal](PROOFS.md#fresh-proposal) ties a synchronization plan to an accepted capture and the resulting roles. An ignored frame cannot start a new round.
  - [Pending Proposal](PROOFS.md#pending-proposal) tracks discard completion without replaying the arrival. Timer expiry and role changes can cancel the round.
  - [Agreement requests](PROOFS.md#agreement-request) consume a ready plan once and identify the receiving port and final elected root vector.
  - [Agreement frames](PROOFS.md#agreement-frame) bind the advertised fields and timers to the selected root and confirmed transmitting port. The padded frame round trips through the codec.
  - [Agreement transmit eligibility](PROOFS.md#agreement-transmit-eligibility) checks the Hello timer and transmit hold count. Deferral preserves the plan. Success updates only the transmitting port.
  - [Deferred Agreement](PROOFS.md#deferred-agreement) rechecks the offer, roles and observations on each wait and services Hello expiry on the target before a retry.
  - [Agreement exchange](PROOFS.md#agreement-exchange) combines discard polls and transmit waits. Release uses the last target observation. Cancellation and successful release close the exchange permanently.
  - [Agreement receipt](PROOFS.md#agreement-receipt) binds a reply to one outstanding Designated Proposal. A role change closes it. Queued replies from earlier exchanges leave a newer Proposal intact.
  - [Agreement and port transition](PROOFS.md#agreement-and-port-transition) use one timer snapshot and election. A stale or cancelled exchange gives the ordinary transition without Agreement.
  - [Port phase confirmation](PROOFS.md#port-phase-confirmation) tracks one command across samples. Only a matching confirmation can apply the requested delay. A role or generation change closes the command.
  - [Confirmed topology changes](PROOFS.md#confirmed-topology-changes) carry activity by full Port ID across commands. Only confirmed entry generates a local event. Replays and stale reports leave history intact.
  - [Confirmed topology change targets](PROOFS.md#confirmed-topology-change-targets) select propagation and FDB flush recipients from one stamped observation round. The mask excludes the source and is empty on replay.
  - [Confirmed TC propagation](PROOFS.md#confirmed-tc-propagation) starts idle recipient timers and requests new information on the same snapshot. Running timers keep their remaining time. Propagation cannot echo back.
  - [FDB flush planning](PROOFS.md#fdb-flush-planning) maps the confirmed target mask to configured bridge ports. A stale generation, missing port or duplicate binding invalidates the entire plan.
  - [Ordered flush commands](PROOFS.md#ordered-flush-commands) recheck the generation and link snapshot, then allocate a contiguous sequence range for the entire plan before dispatch.
  - [Combined FDB effect](PROOFS.md#combined-fdb-effect) covers all VLANs. Ordered flushes remove exactly the entries on selected ports. Replaying an original command preserves entries learned later.
  - [Static forwarding graph](PROOFS.md#static-forwarding-graph) checks a supplied one-VLAN snapshot for cycles. Each active wire counts separately, including parallel links.
  - [Port graph projection](PROOFS.md#port-graph-projection) derives active wires from paired bridge ports for one VLAN and observation round. It checks both endpoints and rejects ambiguous wiring and hairpin ports.
  - [Port graph transitions](PROOFS.md#port-graph-transitions) check arbitrary endpoint order on fixed wiring, including cables active only during a change.
  - [Staged changes](PROOFS.md#staged-changes) separate blocking and enabling on fixed configurations. Release requires exact intermediate snapshots from every bridge.
  - [VLAN coverage](PROOFS.md#vlan-coverage) checks both phases of the same plan across all configured VLANs before returning port-wide commands.
  - [Final STP confirmation](PROOFS.md#final-stp-confirmation) checks the complete target round against both phases and the exact state of every bridge.
  - [Staged change E2E](PROOFS.md#staged-change-e2e) dispatches the returned commands to three bridge processes. Partial application blocks release and completion in every delivery order.
  - [Tagged broadcast relay](PROOFS.md#tagged-broadcast-relay) checks forwarding paths and unique host delivery across all three processes on both VLANs after every command.
  - [Learned unicast during a staged change](PROOFS.md#learned-unicast-during-a-staged-change) checks stale FDB hits, port flushes and independent relearning on both VLANs.
  - [Interrupted flush dispatch](PROOFS.md#interrupted-flush-dispatch) checks missing commands and replies after final confirmation, then rejects replay after relearning.
- LACP. The [version 1 payload codec](PROOFS.md#lacp-version-1-payload) reads Actor, Partner and Collector fields and emits canonical bytes.
  - [State bits](PROOFS.md#lacp-state-bits) preserve all eight flags in both directions for Actor and Partner.
  - [Partner synchronization](PROOFS.md#lacp-partner-synchronization) checks the local Actor against the received Partner, active maintenance and the solitary link exception.
  - [Recording a received LACPDU](PROOFS.md#recording-a-received-lacpdu) updates the operational Partner, clears local Defaulted and Expired and selects the receive timeout.
  - [Current expiry](PROOFS.md#lacp-current-expiry) handles timeout and two passive ends, giving a decoded arrival priority at the expiry boundary.
  - [Expired recovery and defaults](PROOFS.md#lacp-expired-recovery-and-defaults) restore Current on receipt or apply administrative defaults at the second timeout.
  - [Defaulted recovery](PROOFS.md#lacp-defaulted-recovery) closes the Current → Expired → Defaulted → Current sequence.
  - [Initialize and PortDisabled](PROOFS.md#lacp-initialize-and-portdisabled) distinguish BEGIN and effective Aggregation changes from physical link loss.
  - [Link restoration](PROOFS.md#lacp-link-restoration) starts a fresh Expired interval on the operational edge.
  - [Current entry](PROOFS.md#lacp-current-entry) applies updateSelected and updateNTT before recording the sender.
  - [Periodic transmission](PROOFS.md#lacp-periodic-transmission) uses Partner timeout, pending NTT and a controller grant to emit one LACPDU.
  - [Aggregator selection](PROOFS.md#lacp-aggregator-selection) reuses a matching LAG or selects an enabled vacancy for a detached port.
  - [Mux binding](PROOFS.md#lacp-mux-binding) separates attachment requests from confirmation and clears forwarding on detachment.
  - [Wait-to-restore](PROOFS.md#lacp-wait-to-restore) gates recovery after attached link loss.
  - [Mux operation](PROOFS.md#lacp-mux-operation) governs Synchronization, Collecting and Distributing under independent and coupled control.
  - [LAG availability](PROOFS.md#lag-availability) follows committed Mux states through member loss, last-member loss and recovery.
  - [Logical LAG link](PROOFS.md#logical-lag-link) gates one port in a complete STP snapshot and keeps VLAN and FDB decisions on its logical ID.
  - [RSTP election on LAG changes](PROOFS.md#rstp-election-on-lag-changes) retires stale paths and requests confirmed discard on loss and recovery.
  - [LAG recovery E2E](PROOFS.md#lag-recovery-e2e) follows Mux replies through RSTP failover, synchronization and phase confirmation to tagged traffic on the logical bridge.
- LLDP. The [mandatory TLV codec](PROOFS.md#lldp-mandatory-tlvs) checks MAC identifiers, TTL and End in a minimal LLDPDU.
  - [Neighbor lifetime](PROOFS.md#lldp-neighbor-lifetime) handles refresh, expiry and zero-TTL withdrawal per receiving port.
  - Next, check Ethernet framing and padding for the minimal LLDPDU before updating neighbors.
- IGMP snooping and QinQ, each with its own packet and state model.
- Once the switch API works independently, evaluate a Qedran NOS adapter. Replay port events and compare the predicted output frames before enabling transmission.
