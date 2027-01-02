<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# Managed Ethernet switch

[Qedran](https://github.com/glebvmx/qedran) · **Designed for AI. Verified by mathematics.**

AnTT results apply only to the stated properties and assumptions. Full compiler correctness remains open.

[Design](DESIGN.md) · [Linux comparison](integration/PROFILE.en.md) · [Proof obligations](PROOFS.md) · [Roadmap](ROADMAP.md)

A research project for a managed Ethernet switch in [Qedran](https://github.com/glebvmx/qedran). The central question is whether we can prove **the exact set of permitted outputs** of each input frame, including during configuration changes.

For example, suppose VLAN 20 has four ports. A frame arrives on port 1 for a MAC learned on port 2. An egress ACL denies that packet on port 2. The intended result is an empty output list. Flooding to ports 3 and 4 would expose a known destination to other hosts.

The [Qedran core](bridge/src/lib.rt) implements the switch and [AnTT](PROOFS.md) checks the forwarding relation in both directions. The [stand record](evidence/README.md) identifies the verified code and assumptions. This is research software without production assurance.

## Source package

The [v0.1.11 source release](https://github.com/glebvmx/l2-switch/releases/tag/v0.1.11) includes the switch, proofs and test sources. Place `rattler-switch-0.1.11.tar.gz` and `SHA256SUMS` in an empty directory. Check the digest against the release notes before extraction.

```sh
sha256sum --check --strict SHA256SUMS &&
    tar -xzf rattler-switch-0.1.11.tar.gz
```

Use the extracted directory as the local module path for `rattler_switch` in the [example](example/MODULE.bazel). Keep the pinned archive overrides in the consuming root module. The repository CI scripts use Git metadata and require a checkout of the exact release commit.

## Use the model

Begin with `bridge::init()`. Each call to `bridge::step(state, frame, event)` consumes the current state and returns a new state and an outcome with an acceptance flag and ordered outputs. Keep the successor even when there are no copies. A learning-only port can change the FDB without forwarding.

1. Send `ApplyConfig(0, cfg)` without frame bytes. A valid snapshot starts generation 1 with no forwarding links.
2. Send `UpdateSTP(1, 1, links)` with one ordered link per port. Only explicitly forwarding, administratively enabled and unblocked ports can transmit.
3. Send `Receive(port)` with the Ethernet II bytes excluding FCS. Each output contains its own destination port and final tagged or untagged bytes.
4. Send `AdvanceTime(tick)` to expire entries. Replacing the configuration clears both learned entries and forwarding authorizations.
5. On `main` after v0.1.0, a controller can send `FlushPort(1, 2, port)` after the snapshot above. This removes entries currently learned on that port across all VLANs. The next snapshot or flush must use a higher sequence. Blocking alone retains entries.

See the [separate Bazel consumer](example/README.md) for a minimal client using the library API.

The [stream protocol](driver/PROTOCOL.md) and [Go example test](harness/driver_test.go) exercise these operations. The [proof matrix](PROOFS.md) names assumptions, dependencies and the trusted computing base. Topology tests use supplied STP states. The [static graph check](PROOFS.md#static-forwarding-graph) detects cycles in a supplied VLAN snapshot, including parallel links. [Port graph projection](PROOFS.md#port-graph-projection) checks VLAN membership and forwarding at both ends of each cable. [Transition checks](PROOFS.md#port-graph-transitions) cover arbitrary port order between two snapshots on fixed wiring. [Staged changes](PROOFS.md#staged-changes) require confirmation of the blocking phase and check [all configured VLANs](PROOFS.md#vlan-coverage) before enabling ports. [Final confirmation](PROOFS.md#final-stp-confirmation) checks the target state on every bridge. Dispatch belongs to the controller. Integration with Qedran NOS is planned.

On `main`, FDB lookups scan one of 257 ordered chains. The [index invariant](PROOFS.md#indexed-fdb-research-after-v010) ties every chain to the snapshot order. Learning still scans the ordered table. Direct users can read `fdb::snapshot(&db)` and `fdb::capacity(&db)`. The v0.1.0 archive uses the original linear FDB.

The [RSTP code on main](rstp/src/lib.rt) handles a [strict 36-byte BPDU payload](DESIGN.md#rst-bpdu-profile). AnTT checks [both round trips](PROOFS.md#rst-bpdu-codec-after-v010), [flags and priorities](PROOFS.md#rstp-flags-and-priorities), [root port selection](PROOFS.md#rstp-root-choice), [local port roles](PROOFS.md#rstp-local-roles), [Proposal synchronization](PROOFS.md#rstp-synchronization) and [timer expiry with role reselection](PROOFS.md#rstp-timers). The [port transition model](PROOFS.md#rstp-port-state-transitions) requests one phase at a time. The controller supplies fresh observations and applies port states. [Topology change signalling](PROOFS.md#rstp-topology-change-signals) uses confirmed forwarding state and tracks `tcWhile` per port.

[Propagation and FDB flush targets](PROOFS.md#rstp-topology-change-targets) are selected from the confirmed snapshot. [Flush planning](PROOFS.md#fdb-flush-planning) checks the controller’s mapping against the current configuration. The bridge [numbers all flush commands](PROOFS.md#ordered-flush-commands) before the controller dispatches them in order. [Replaying a completed command](PROOFS.md#combined-fdb-effect) preserves entries learned later.

After v0.1.11, [IEEE 802.3 and LLC framing](PROOFS.md#rst-bpdu-framing) on `main` handles both 53-byte and 60-byte RST BPDU captures without FCS. [Reception](PROOFS.md#rstp-reception) expires old information before deciding whether to record, refresh or ignore a Designated advertisement on one port. [Snapshot reception](PROOFS.md#rstp-snapshot-reception) advances all ports once and returns new rows and roles together. A [new Proposal round](PROOFS.md#fresh-proposal) requires an accepted capture and observations matching those roles. [Pending rounds](PROOFS.md#pending-proposal) recheck discard completion as timers advance and cancel on role changes. A ready round yields at most one [Agreement request](PROOFS.md#agreement-request) for the receiving port. The [Agreement frame](PROOFS.md#agreement-frame) builder consumes that request and prepares a padded BPDU. [Transmit eligibility](PROOFS.md#agreement-transmit-eligibility) checks the Hello timer and the hold limit before charging the transmitting port. A [deferred Agreement](PROOFS.md#deferred-agreement) requires a fresh check of the offer and roles before the model reloads an expired Hello timer. The [Agreement exchange](PROOFS.md#agreement-exchange) combines polls and waits and takes the transmitting port state from the last sample. On the proposing side, [Agreement receipt](PROOFS.md#agreement-receipt) checks the current Designated port and consumes the outstanding Proposal once. The [combined step](PROOFS.md#agreement-and-port-transition) uses one election for receipt and the requested phase. [Phase confirmation](PROOFS.md#port-phase-confirmation) checks the current role and command generation before applying the delay to that port. [Local topology change detection](PROOFS.md#confirmed-topology-changes) remembers each port’s confirmed activity across commands. [Confirmed targets](PROOFS.md#confirmed-topology-change-targets) use the same election and a single round of port observations. [One hop of propagation](PROOFS.md#confirmed-tc-propagation) starts idle TC timers and flags recipients that need new information. The controller supplies epochs, generations and observations, applies link states and handles transmission.

## Experiments

- [1,000 generated traces](sim/trace_test.go) compare every outcome and FDB snapshot to an independent Go implementation. [Fixed topologies](sim/topology_test.go) cover pairs, a chain, triangle, ring, diamond, parallel links and recovery.
- [Linux bridge and TAP](integration/EVIDENCE.md) run entirely inside a disposable QEMU guest with no host network attachment.
- [Ryzen results](benchmarks/README.md) include input PPS, round-trip latency and memory for 64, 1,024 and 16,384 learned MACs. The [paired runs](benchmarks/index.md) compare sequential keys and single-chain collisions.


## Check a revision

From a clean checkout on Linux, run

```sh
EXPECTED_SHA=$(git rev-parse HEAD) bash ci/portable.sh
```

This checks the tree and its manifests. GitHub Actions also runs Go format, vet and portable tests. Follow the [stand instructions](evidence/README.md#reproduce) for proof verification and the VM comparison. The stand and independent review must refer to the same PR head.

See the [source release procedure](RELEASE.md).

Licensed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE).
