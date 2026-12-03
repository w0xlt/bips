```
  BIP: ?
  Layer: Consensus (soft fork)
  Title: EC Disabling Tripwire for P2TRv2
  Authors: w0xlt
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-3-Clause
  Discussion: 2024-12-16: https://gnusha.org/pi/bitcoindev/374d6201-fb43-48df-abbc-f01ef1944a7dn@googlegroups.com/
              2026-06-25: https://gnusha.org/pi/bitcoindev/yHRpA2LEJ2AugT4W2KiWO3ggSims4GuHBkr6rWtE-e1uVC2wh3ZqD4bUDyxXq1iEuPrezhZZeqDoG7uBLNvjbW0sk_UTorI1Pkz6LcKhXRA=@wuille.net/
              2026-07-27: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749
  Version: 0.1.0
  Requires: 340, 341
```

## Abstract

This document specifies the Tripwire, a disabling mechanism for Pay-to-Taproot v2 ([P2TRv2][p2trv2]) outputs. It puts EC
disabling into effect once someone demonstrates in the block chain that the security of secp256k1 signatures is broken.

The demonstration is an ordinary transaction. This document fixes a public key, the *tripwire key*, that was computed
from a hash and not from a secret key, so nobody has a secret key for it. A *tripwire output* is a Taproot output that
pays to this key. A spend of it normally requires a signature for the tripwire key, which nobody can produce as long as
secp256k1 is secure. Whoever can compute a secret key from a public key can. When a block contains a spend of a tripwire
output, EC disabling is in effect for every block that is at least `TRIPWIRE_DELAY` blocks above it in the same chain.

The Tripwire is not expected to trigger, and it does not protect against an attacker who keeps the ability to compute
discrete logarithms secret. Its purpose is to make the expectation of EC disabling part of the consensus rules of
P2TRv2: it codifies an upper bound on when EC is expected to be disabled in P2TRv2 outputs.

This document depends on the P2TRv2 specification, which has no BIP number yet.

## Motivation

P2TRv2 lets the owner of an output accept in advance that its elliptic curve (EC) spending paths will be disabled. Its
specification defines the rules that apply after EC disabling and leaves open when it takes effect. Deployed by itself,
P2TRv2 would be a copy of Taproot whose protection against a cryptographically relevant quantum computer (CRQC) rests on
a consensus change that has yet to be made. The plans of those who design a protocol do not bind those who use it later.
The only certainty is in the consensus rules that have been adopted. Without confidence that EC disabling will happen,
it is unclear what protection P2TRv2 offers.

EC in P2TRv2 is meant to be disabled by a soft fork before a CRQC exists. The Tripwire is not that soft fork, and it is
not a defence: someone who has a CRQC and wants to steal will not spend a tripwire output. What the Tripwire adds is a
commitment. It puts into the consensus rules, from the first day, a condition under which the EC spending paths of
P2TRv2 end without anyone's permission.

The condition should be that a CRQC exists. That is a fact about the outside world, which consensus rules cannot
observe. The Tripwire replaces it with something they can observe: the spend of an output that pays to a public key
whose secret key nobody knows. Such a spend normally contains a signature for that key. Being able to produce one proves
that the discrete logarithm problem of secp256k1 is no longer hard. That is the latest moment at which EC should stop
being used. What exactly a spend shows is stated in "Security considerations".

Making such a trigger part of the output type has three effects:

* **Disabling EC is not confiscatory.** With the Tripwire, anyone who has a CRQC can disable the EC spending paths of
  P2TRv2 for everyone, without permission. All users of the output type have to be prepared for that at all times. A
  soft fork that disables EC earlier takes nothing from them that they could count on.
* **P2TRv2 differs from Taproot in its consensus rules.** Without a trigger the two output types have the same rules,
  and the only reason to disable EC in one and not in the other would be plans that were stated earlier.
* **Wallets have a reason to get the post-quantum spending path right.** An output whose post-quantum spending path does
  not work can be lost at any time. Users and wallet developers therefore have to test the usability of that path
  seriously.

The price is some additional technical complexity. The Tripwire does not decide when EC should be disabled. It only puts
an upper bound on when that happens.

## Design

The Tripwire works in four steps:

1. Anyone can pay to the tripwire key. The result is a tripwire output, an ordinary Taproot output.
2. As long as secp256k1 is secure, the output stays unspent, because nobody can sign for the key.
3. Someone who can compute the secret key from the public key, for example with a CRQC, signs a transaction that spends
   the output. It is a valid Taproot spend under the rules that exist today.
4. Once that transaction is in a block, EC disabling takes effect `TRIPWIRE_DELAY` blocks later.

The choices behind this design are the following:

* **The proof is part of the chain.** Whether EC disabling is in effect has to be the same for every node that
  validates a block. A proof that nodes see outside the chain cannot provide that.
* **The proof is an ordinary transaction.** Triggering needs no new transaction format, opcode, block field or
  network message. A tripwire output is created and spent like any Taproot output, and the existing validation, relay
  and fee rules apply to it unchanged.
* **The trigger is trivial to evaluate.** A node compares the scriptPubKey of every output that a block spends with a
  constant. Every valid spend counts, whatever its witness. The node performs no cryptographic operation beyond what
  block validation requires anyway.
* **One key, generated to be as random as possible.** The Tripwire responds to the spend of an output of a single
  key that is fixed in advance. The key is derived from public data with several hash functions, by a procedure that
  leaves no room for choosing a point with a known discrete logarithm.
* **Triggering takes cooperation.** The Tripwire triggers when someone who is able to spend a tripwire output chooses
  to do so. It does not try to detect thefts.
* **A delay between the trigger and its effect.** EC disabling takes effect a fixed number of blocks after the trigger,
  which reduces what miners can gain by keeping the trigger out of the chain.
* **One way.** A trigger cannot be undone by a soft fork.
* **An upper bound, not the plan.** The Tripwire is one condition under which EC disabling is in effect. Other
  disabling mechanisms can put it into effect earlier.

## Specification

This section specifies consensus rules. It uses the terms *EC disabling*, *disabling mechanism* and *P2TRv2 output* as
defined in the [P2TRv2][p2trv2] specification, and *taproot output key* as defined in [BIP 341][bip341].

### Parameters

| Name | Value | Meaning |
|---|---|---|
| `TRIPWIRE_KEY` | `698900eba71103b78767589a03144d15764e31ec87a228c19875f0f3295955a9` | The tripwire key. It is the X coordinate of a point on secp256k1, written in 32 bytes the way [BIP 340][bip340] writes public keys. The value is specific to this document: it is computed from public data by the procedure under "The tripwire key" |
| `TRIPWIRE_DELAY` | 432 | The number of blocks from a trigger block to the first block for which EC disabling is in effect. With a trigger block at height *h*, that block is at height *h* + 432. 432 blocks take about three days |

Both values are provisional. See "Deployment".

### Tripwire outputs and tripwire spends

The *tripwire script* is the script `OP_1 <TRIPWIRE_KEY>`. It serializes as the 34 bytes `0x5120` followed by
`TRIPWIRE_KEY`, and it is the scriptPubKey of the Taproot output whose taproot output key is the tripwire key.

A *tripwire output* is a transaction output whose scriptPubKey is byte for byte equal to the tripwire script. A
*tripwire spend* is a transaction input that spends a tripwire output.

This document adds no rule for creating or spending tripwire outputs. A tripwire spend is valid exactly if it is a
valid spend of a Taproot output under the rules that apply without this document.

### Trigger blocks

A *trigger block* is a block for which this proposal is active (see "Deployment") and that contains at least one
transaction with at least one tripwire spend.

Nothing else decides whether a block is a trigger block. In particular:

* The value of the tripwire output, the witness that spends it, and the other inputs and outputs of the spending
  transaction play no role.
* The tripwire output can have been created at any earlier point of the chain: in a block for which this proposal was
  not active yet, or by an earlier transaction of the same block.
* A transaction that creates a tripwire output and spends none has no effect.
* A tripwire spend in a block for which this proposal is not active has no effect, also not once the proposal is
  active.
* A transaction that is not included in a block has no effect.

### When EC disabling is in effect

EC disabling is in effect for a block *B* if *B* has an ancestor *A* such that

* *A* is a trigger block, and
* height(*B*) − height(*A*) ≥ `TRIPWIRE_DELAY`.

It follows that if the block at height *h* is the lowest trigger block of a chain, EC disabling is in effect for the
block at height *h* + `TRIPWIRE_DELAY` of that chain and for every block above it. The trigger block itself and the
`TRIPWIRE_DELAY` − 1 blocks that follow it are not affected. Further trigger blocks change nothing. The transactions
of *B* itself play no role either, so a tripwire spend never affects the validation of the block that contains it.

The rule is a disabling mechanism in the sense of the P2TRv2 specification, and it has the properties that the
specification requires of one. Whether EC disabling is in effect for a block is determined by the ancestors of that
block. Once it is in effect for a block, it is in effect for all descendants of that block. It applies to all P2TRv2
outputs, regardless of when they were created.

This document defines one condition under which EC disabling is in effect, and it does not exclude others. If further
disabling mechanisms are deployed, EC disabling is in effect for a block if the condition of at least one of them
holds.

No rule of this document makes a transaction or a block invalid by itself. Its only effect is that the rules which
P2TRv2 specifies for the time after EC disabling apply to the blocks described above.

In the following Python code, `block.parent` is the block that `block` builds on, or `None` for the genesis block.
`is_active(block)` tells whether this proposal is active for a block, and `spent_outputs(tx)` returns the outputs
that the inputs of a transaction spend, which is an empty list for a coinbase transaction.

```python
TRIPWIRE_KEY = bytes.fromhex("698900eba71103b78767589a03144d15764e31ec87a228c19875f0f3295955a9")
TRIPWIRE_SCRIPT = bytes([0x51, 0x20]) + TRIPWIRE_KEY
TRIPWIRE_DELAY = 432

def is_trigger_block(block):
    return is_active(block) and any(
        output.script_pubkey == TRIPWIRE_SCRIPT
        for tx in block.transactions
        for output in spent_outputs(tx))

def ec_disabling_in_effect(block):
    ancestor = block.parent
    while ancestor is not None:
        if is_trigger_block(ancestor) and block.height - ancestor.height >= TRIPWIRE_DELAY:
            return True
        ancestor = ancestor.parent
    return False
```

### The tripwire key

`TRIPWIRE_KEY` is the X coordinate of a point on secp256k1. The consensus rules use it as a constant. It was generated
by the following procedure, which anyone can repeat to confirm that the key was not chosen freely.

1. Let *data* be the concatenation of
   * the uncompressed encoding of the secp256k1 generator *G*: the byte `0x04`, the X coordinate and the Y
     coordinate, 65 bytes in total, and
   * the genesis block of Bitcoin in its network serialization: 285 bytes, with the block hash
     `000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f`.
2. For *c* = 0, 1, 2, and so on:
   * Let *m* be *data* followed by *c* as a single byte.
   * Let *x* = SHA-256(*m*) ⊕ SHA3-256(*m*) ⊕ BLAKE2s-256(*m*), where ⊕ is the bitwise exclusive or of 32-byte strings
     and BLAKE2s-256 is BLAKE2s with a 32-byte digest and without key, salt or personalization.
   * If *x*, read as a big-endian integer, is the X coordinate of a point on the curve, which is the case if
     `lift_x(x)` of BIP 340 succeeds, then *x* is the key and the procedure ends.

The procedure ends with *c* = 0:

| | Value for *c* = 0 |
|---|---|
| SHA-256(*m*) | `1c5668060dfbcef78d1b087aeae1e39f60ab3fbc1d9a6d79d9406472dc64b90a` |
| SHA3-256(*m*) | `92a2bc65158cc23e49dbb208d7ae3961a16b46afe00367429a286d6ed18364a1` |
| BLAKE2s-256(*m*) | `e77dd488bf660f7e43a7e2e83e5b97ebb78e48ff7a3b22fadb1df9ef24be8802` |
| *x* | `698900eba71103b78767589a03144d15764e31ec87a228c19875f0f3295955a9` |

The last step of the procedure can be checked by hand. A point of secp256k1 is a pair of integers (*x*, *y*), both
smaller than *p* = 2²⁵⁶ − 2³² − 977, with *y*² = *x*³ + 7 (mod *p*). For the *x* above, the equation holds with *y* =
`3748a85bd739a3655eeeacf3fb742799b61eaf942994047af499e689cf75e464`. Inserting the two values is all it takes to verify
this, so nobody has to take on trust that *x* is the X coordinate of a point. The *y* is even, which makes (*x*, *y*)
the point that `lift_x(x)` of BIP 340 returns. The number of points of secp256k1 is prime, so every point is a multiple
of the generator, and a secret key for the tripwire key exists. This check does not show that nobody knows it. That
rests on the derivation and on the discrete logarithm problem being hard.

The tripwire script is therefore
`5120698900eba71103b78767589a03144d15764e31ec87a228c19875f0f3295955a9`.

### Implementation considerations

This section is informative.

* The only state the rule needs is the height of the lowest trigger block among the ancestors of a block. An
  implementation can record for each block whether it is a trigger block at the time it validates the block.
* Finding tripwire spends takes the scriptPubKeys of the outputs that a block spends. A node has them at hand when it
  validates a block, also when it skips the validation of scripts for blocks that it assumes to be valid, and also when
  it prunes block data afterwards.
* The state cannot be computed from block headers. A node that has accepted blocks for which this proposal is active
  with software that does not implement it has no record of their tripwire spends. It has to examine the outputs that
  those blocks spent before it can enforce the rule, which a node that has pruned them can only do by downloading the
  blocks again. An implementation should record which blocks it has examined.
* A node that does not process every block since activation, for example because it starts from a snapshot of the set of
  unspent outputs, needs the height of the lowest trigger block from a source that is authenticated like the snapshot
  itself, and should verify it once it has validated the earlier blocks. That a block is a trigger block can be shown
  with its header, the transactions involved and their Merkle branches. That a chain has no trigger block cannot be
  shown in a compact way.
* Once a trigger block is buried deeply enough, software can replace the rule by the height from which EC disabling is
  in effect, as [BIP 90][bip90] did for other deployments.

## Relay, mining and wallets

This section is not part of the consensus rules.

**Triggering.** A tripwire output is a standard Taproot output and a key path spend of it is a standard transaction.
The transactions that trigger the Tripwire are therefore relayed and mined by nodes as they exist today. Whoever
wants to trigger it can create the tripwire output themselves, with any value that nodes relay.

**Mempool.** Whether EC disabling is in effect for the next block is known from the current chain, so a node can apply
it to its mempool. EC disabling differs from earlier soft forks in that it makes transactions invalid that were valid
and standard before. A node therefore has to do two things when EC disabling is in effect for the next block: refuse the
P2TRv2 spends that it makes invalid, and remove those that are already in its mempool. A reorganization that removes the
trigger block makes such spends valid again.

**Mining.** Tripwire spends need no special treatment. They pay fees and compete for block space like other
transactions.

**Wallets and protocols.** A trigger block announces, `TRIPWIRE_DELAY` blocks ahead, the height from which EC is
disabled. Software that manages P2TRv2 outputs is expected to watch for it and to stop using EC spending paths in
time. Protocols with time-sensitive spending paths have the delay as their notice period. Software that shows the
state to users can distinguish three states of a chain: no trigger block, a trigger block whose delay has not passed,
and EC disabling in effect.

## Rationale

**Why does P2TRv2 need a trigger in its consensus rules?** A P2TRv2 output has its public key on chain, so its
protection depends on EC disabling taking effect in time. A proposal that removes its own spending paths at a later time
should include at least one mechanism that does so, in its initial deployment, to set a clear expectation
([discussion][delving2749-23]). A tripwire suits that role because it cannot be gamed: only a serious problem with EC
cryptography, or a bug in an implementation, can trigger it prematurely. Mechanisms that depend on a judgement of the
threat are more contentious and can be [added later][delving2749-2].

**Why does the proof have to be in a block?** A signature for the tripwire key convinces whoever sees it, and a node
could react to seeing one anywhere ([suggestion][conduition0626]). But the nodes that enforce EC disabling have to agree
on the blocks to which it applies. Nothing guarantees that all nodes see a proof outside the chain at the same time
relative to the blocks, and a difference between them would lead to a fork. The proof therefore has to be part of the
chain.

**Why is the proof a spend of an output, and not a dedicated message?** The proof can take several forms: a spend of an
output that is known to pay to a point with unknown discrete logarithm, the discrete logarithm in an `OP_RETURN` output,
a proof in the coinbase transaction that nodes relay with a new message, the latter two with a proof format that covers
thefts, or a published signature for the point. This document specifies the first. It needs no infrastructure and raises
no concern about denial of service, because the proof is a normal transaction. All existing block and transaction
validation logic is reused, and the trigger adds a trivial check to it.

Having nodes check every 32-byte `OP_RETURN` output for the discrete logarithm would allow anyone to put the proof into
a transaction ([proposal][conduition0819]). That costs a curve multiplication for each such output, and something has to
bound the cost, whereas the cost of a spend is accounted for already. That is not a strong argument against it. The
choice is one of simplicity and not of necessity.

The coinbase variant ([proposal][towns0627], [implementation][sjors121]) requires only the coinbase transaction to be
inspected, and it floods the proof to peers with a new message. Its weakness is testability: relay of a message that is
never sent in normal operation cannot be exercised without supporting fake proofs. An implementation can supply them in
its tests with a replacement key whose discrete logarithm is known ([discussion][sjors0704]).

**Why does a theft not serve as proof?** A proof format can be built so that anyone can assemble a proof from a key path
spend of a Taproot output whose internal key is the point *H* suggested in BIP 341 ([proposal][towns0627]). The victim
of such a theft could then trigger the Tripwire, in addition to someone who has a CRQC. This needs a dedicated proof
format and is tied to *H*. The more important question is whether the Tripwire should cater to proofs that are
constructed from the actions of an adversary. This document does not. If thefts are happening, it is too late for a
trigger to help. And an attacker with a CRQC is unlikely to go after Taproot outputs first, not least because of such a
rule. What speaks for the variant is that it might discourage thefts from Taproot outputs.

**Why not the point *H* of BIP 341?** *H* is the internal key of Taproot outputs that are meant to have no key path, so
whoever learns its discrete logarithm can spend those of them whose script tree is known. Breaking it would steal coins
directly ([objection][waxwing0815]). A proof in the form of a signature does not reveal the discrete logarithm, which
removes the technical problem. A second problem remains: an organization that computes the discrete logarithm of *H* in
order to trigger the Tripwire would hold a secret that it has to destroy, and everyone else would have to trust that it
did ([discussion][waxwing0819]). Since thefts do not serve as proof, there is no reason to use *H* in particular. The
discrete logarithm of a key that serves no other purpose is of no use to anyone except for triggering.

**Why is the key derived this way?** The derivation is meant to be as conservative as possible: a selection of hash
functions, each of them fed with as much input as possible, and their results combined.

* *The generator.* *H* is the hash of *G*, which ensures that it cannot predate *G*. The same holds for the tripwire
  key.
* *The genesis block.* It is newer than the curve, and nobody could predict it ([suggestion][conduition0815]). The whole
  block is used instead of its hash, to feed in as much input as possible.
* *Three hash functions.* SHA-256, SHA3-256 and BLAKE2s are structurally different designs. Combining them with XOR is
  meant to keep the result unpredictable even if one or two of them have a weakness that is not known today.
* *The counter.* About half of all 32-byte strings are X coordinates of a point. The counter makes the procedure work
  for any input. For the input above, the first value of the counter succeeds.
* *No block from the time of deployment.* A block hash from the time the parameters are decided would show that nobody
  could know the key before that time. It cannot be part of a draft. See "Deployment". The hash of the block in which
  the proposal goes live would show the same, but it would put the derivation into the consensus rules, including the
  mapping of a hash to a point of the curve.

With inputs that are fixed, the selection of the hash functions, the way their results are combined and the order of the
inputs matter little. They matter once a block hash is added, over which the miner of that block has some influence.

If the result of the derivation is modelled as a random point, the tripwire key is as hard a target as any: the discrete
logarithm problem is random self-reducible, so whoever can solve it for a random point with non-negligible probability
can solve it for every point. This assumes hash functions without structure that matches the curve, an assumption that
is not easy to state precisely ([discussion][waxwing0815]).

**Why a single key?** An alternative is a script that hashes a value from the witness into a public key, so that a
signature for any point obtained from a hash is a proof ([proposal][dryja2025]). With many targets, generic attacks
become easier, whereas a single target is less likely to be triggered early or by mistake and is more tightly equivalent
to the discrete logarithm problem ([analysis][conduition0814]). Shor's algorithm is [not known][conduition0815] to
benefit from multiple targets, so supporting them adds little. And since thefts do not serve as proof, nothing calls for
more than one target.

**Why a Taproot output?** An alternative is a bare script that checks a signature for the key, `<key> OP_CHECKSIG`.
Both forms contain the key itself and not a hash of it, both are standard today, and both are enforced by every node.
They differ in two respects. A spend of the bare script is an ECDSA signature, whereas a key path spend of the Taproot
output is a BIP 340 signature: the scheme that P2TRv2 uses and that EC disabling is about. In return, a Taproot output
can in principle also be spent through a script path, which a bare script does not have. See "What a trigger proves" in
"Security considerations".

**Why does every spend count, and not only a key path spend?** Because it keeps the trigger a comparison of scripts.
Nodes do not have to look at witnesses, and the rule also works for a node that does not validate the scripts of old
blocks. A script path spend of a tripwire output would need an internal key and a script tree to which the tripwire key
happens to commit. See "Security considerations".

**Why does a signature for the tripwire key have no effect elsewhere?** A successful signature check for the tripwire
key in any other script would be a proof as well. Recognizing it would tie the trigger to script execution in every
script version. One form of proof is sufficient, because whoever can sign for the key can also create and spend a
tripwire output.

**Why a delay?** A delay can look wrong: if EC is broken, it should be disabled at once. But immediate effect would
protect outputs only in a case that the Tripwire does not cover. Someone who wants to steal does not spend a tripwire
output, so there is no trigger at all. A trigger comes from someone who chose to prove the break instead of using it.
What needs protection at that moment is the trigger itself. If EC were disabled as of the block after the trigger, a
trigger at a time when the mempool is full of valuable EC spends would encourage miners not to include it, and others to
reorganize a block that does. With a delay in the order of days between the trigger and its enforcement, including a
tripwire spend takes nothing from the blocks that follow, and transactions that are waiting for confirmation still have
time to confirm. The trigger block is also buried under many blocks before it has any effect. The value of 432 blocks,
about three days, is a placeholder. The delay is counted in blocks and not in time, which makes the first affected
height known exactly from the trigger block on.

**Why do tripwire spends before activation not count?** Because a node should be able to compute the state from the
blocks it validates with these rules. Counting earlier spends would require every implementation to scan for them from
some earlier, fixed height. Someone who can spend a tripwire output before activation can spend another one afterwards.

**Why not a canary on a weaker curve?** A key on a smaller curve or in a smaller group would be broken earlier and could
give advance warning. The variants include a 192-bit curve, a subgroup of a curve over the same field, and a
[construction][delving2498] that ties a secp256k1 key to a weaker curve ([discussion][waxwing0812]). A canary of that
kind is a signal for people, and the Tripwire is an automatic rule. The two differ in kind: the Tripwire is not meant to
be predictive. Its purpose is to set a codified upper bound on when EC is expected to be disabled in P2TRv2. A broken
canary is a good reason for alarm. But people can see it and react to it themselves, by moving their coins or by
agreeing on a soft fork that disables EC. Nodes do not have to detect it for that, so it does not have to be in the
consensus rules. A broken canary also leaves room for doubt about what it means for secp256k1, whereas a spend of a
tripwire output leaves none. A second curve in the consensus rules would moreover be a large piece of engineering.
Canaries remain useful and are compatible with this document. They are not part of it.

**Why can a trigger not be undone?** Because undoing it is not a soft fork. Making the disabled spending paths valid
again is a hard fork, which no node that implements the Tripwire accepts. A majority of miners can therefore not bring
them back with another soft fork ([discussion][riard0628]). Scripts with undefined `OP_SUCCESSx` opcodes are no escape
hatch either ([discussion][riard0705]): under the P2TRv2 rules a script with such an opcode can be spent by anyone,
before and after EC disabling. A trigger that is not caused by a quantum computer still means that the security of
Taproot outputs is broken. See "Security considerations". Should the EC spending paths be wanted again, a new output
type can be added that starts out in the state before disabling.

**Why is Miner Lockdown not part of this document?** Miner Lockdown lets a hashrate majority trigger EC disabling. It
belongs to the same [plan][delving2749-2] as the Tripwire: a P2TRv2 output type with Tripwire and Miner Lockdown, and
with a hash-based PQ signature opcode. In that plan EC disabling is expected to come about through a decision of the
community, put into effect through Miner Lockdown or otherwise, and not through the Tripwire. Miner Lockdown is more
open to dispute than the Tripwire, starting with the question whether it gives too much power to miners, and it has
parameters of its own. It can be introduced later, when the threat is closer, and is left to a separate document for
these reasons. Both mechanisms put the same rules into effect, so one can be added to the other.

**Can miners prevent the trigger?** Yes. This is the main objection to the Tripwire ([1][riard0705],
[2][conduition0819]). A hashrate majority can leave tripwire spends out of blocks, or reorganize a trigger block away,
and whoever has a CRQC can pay miners to do so. Binding the proof to an output with a known script makes it easy to
recognize and thus easy to censor. What suppressing the trigger keeps within reach are P2TRv2 outputs. Outputs of other
types are not affected by the Tripwire either way.

This document does not remove the objection. Three things limit its weight:

* Miners decide the order of events as far as consensus rules are concerned. That inevitably includes the time at which
  a trigger happens.
* A tripwire spend that has been broadcast is public. Miners that keep it out of the chain are actively blocking a
  security mechanism, which is a situation that calls for a soft fork activated by users.
* A tripwire that miners can suppress is [not worse][waxwing0812] than no tripwire.

Letting users put the proof into their own transactions, so that censoring it costs miners fees, would need support in
all software that builds transactions, including protocols in which several parties build one together. It would also
have an effect only at a time when fees are substantial. Counting a block that contains the proof as extra proof of work
([proposal][riard0819]) would be a hard fork. The delay reduces the incentive to suppress a trigger at the time it
happens.

**Does the Tripwire trigger when it matters?** Not if the first CRQC belongs to an attacker, for whom spending a
tripwire output is the last thing to do. As a defence the Tripwire necessarily disables EC too late, and the delay makes
it later still. Without another disabling mechanism it binds nobody, and its effect is at most psychological: it helps
to establish the common reliance on EC being disabled eventually ([1][delving2749-32], [2][delving2749-39]). This
document does not disagree. The Tripwire is not a security feature by itself and is not expected to trigger. It sets an
unambiguous expectation, for those who consider using the output type, that EC is to be disabled by the time a CRQC
exists. A rule that is not expected to fire still changes what a P2TRv2 output is. By the rules, its EC spending paths
can end at any time, so an output without a working post-quantum spending path is at risk from the first day, and a soft
fork that disables EC earlier takes nothing from its owner. And if a proof does become public, EC in P2TRv2 ends
`TRIPWIRE_DELAY` blocks after the proof is in a block, without the coordination that a soft fork takes. The danger is
that users take it for a solid defence ([discussion][waxwing0812]). See "Security considerations".

**Why would anyone trigger it?** The reason to build a CRQC is either adversarial, or to prove that one can be built
before one is in adversarial hands. Spending a tripwire output is such a proof. Whether someone who has built one would
bother is open. A reward can be attached: tripwire outputs can carry any value, and whoever spends them collects it
([original suggestion][dryja2024]). This document neither requires nor provides a reward. None is strictly needed, since
the Tripwire assumes a cooperative trigger in any case.

**Related work.** The idea of a proof of a quantum computer in the chain that changes consensus rules is Tadge Dryja's
([2024][dryja2024], [2025][dryja2025]). The Tripwire, its name and its combination with Miner Lockdown were proposed by
Pieter Wuille ([proposal][wuille0625], [overview][delving2749-1]), Miner Lockdown on a suggestion by Sjors Provoost.
[Sjors Provoost's demo][sjors121] implements the coinbase variant for Bitcoin Core, with Anthony Towns's proof format
that covers thefts. [QCAP][delving2498] is a canary on a weaker curve that needs no consensus change.

## Backward compatibility

This proposal is a soft fork. The Tripwire adds no restriction of its own. It determines the blocks to which the
rules of P2TRv2 for the time after EC disabling apply, and those rules only make spends invalid that are valid
without them.

Nodes that implement P2TRv2 without the Tripwire do not enforce EC disabling when the Tripwire triggers. They accept
blocks that enforcing nodes reject. This is the reason to deploy the two together.

Tripwire outputs are Taproot outputs, and nodes and wallets that know nothing of this proposal handle them as such.
The tripwire key is published with this document for the first time.

Most soft forks restrict what is valid from their activation on. With the Tripwire, the restriction starts at a time
that is not known in advance and that may be years after activation. Its enforcement then depends on the nodes and
miners that run software with these rules at that time.

## Security considerations

**The Tripwire does not prevent theft.** Someone who can compute discrete logarithms and wants to steal has no reason
to spend a tripwire output. Until EC disabling is in effect, a P2TRv2 output can be spent through its key path by
anyone who can compute the secret key, exactly like a Taproot output. The presence of the Tripwire must not be
presented to users as protection.

**What a trigger proves.** A tripwire output can be spent in two ways. The key path requires a BIP 340 signature for
the tripwire key. Producing one means computing the discrete logarithm of the key, or forging BIP 340 signatures in
another way. The script path requires an internal key and a script tree to which the tripwire key commits. Finding
them means breaking the commitment of BIP 341, which rests on the hash function and not on the discrete logarithm
problem. A flaw in the software that validates Taproot spends could allow a spend as well. The Tripwire cannot tell
these cases apart and triggers in all of them. In each of them the security of Taproot outputs is broken in general.

**The tripwire key.** Someone who knew the discrete logarithm of the tripwire key could trigger EC disabling at will.
They could not steal anything with it, but they could make every P2TRv2 output without a post-quantum spending path
unspendable. The derivation of the key is given so that everyone can check that the key was not constructed from a
known secret.

**Miners.** Miners decide whether and when a tripwire spend enters the chain, and a majority of them can keep it out.
See "Can miners prevent the trigger?" in the Rationale. The Tripwire is only as dependable as the willingness of
miners to include a valid, fee-paying transaction.

**The delay is a window.** After a trigger block there is public evidence that the security of secp256k1 signatures is
broken, and the EC spending paths of P2TRv2 outputs stay valid for another `TRIPWIRE_DELAY` − 1 blocks. Owners of
outputs that have no other spending path can use that time to move them. So can whoever spent the tripwire output, and
anyone else who is able to compute secret keys. For them a trigger also sets a deadline. A longer delay protects the
trigger better against miners and protects outputs worse. See also the objection that the Tripwire disables EC too late,
under "Does the Tripwire trigger when it matters?".

**Disabling can come at any time.** P2TRv2 outputs without a spending path that survives EC disabling become
unspendable when it takes effect. With the Tripwire this needs no further consensus change and no warning beyond the
delay. Everyone who uses P2TRv2 has to be prepared for it from the start, which is the intention.

**A trigger is final.** EC disabling cannot be reversed by a soft fork, also not if a trigger was caused by something
other than a quantum computer.

**Funds in tripwire outputs.** A tripwire output can only be spent in the ways described under "What a trigger
proves". Sending funds to the tripwire script puts them out of reach for everyone else, permanently if nobody ever
triggers the Tripwire. The key in this draft is provisional, so nothing should be sent to it.

**Other output types.** The Tripwire affects P2TRv2 outputs only. A trigger shows that Taproot outputs and all other
outputs with exposed public keys can be stolen, and this document does nothing for them.

**Later changes to Taproot.** Tripwire outputs are ordinary Taproot outputs. A later consensus change that restricts the
spending of Taproot outputs, for example one that disables EC in them as well, has to exempt tripwire outputs. Otherwise
the Tripwire can no longer trigger. The [original suggestion][dryja2024] of such a trigger contains an exemption of this
kind.

## Deployment

This proposal is to be deployed by a soft fork, in the same deployment as P2TRv2, so that it is active for the same
blocks. It has no meaning without P2TRv2. The activation mechanism and its parameters are to be determined.

Both parameters are provisional:

* **`TRIPWIRE_KEY`.** The key is to be fixed when the deployment parameters are decided. At that time the derivation can
  be extended with the hash of a recent block.
* **`TRIPWIRE_DELAY`.** The delay is meant to be in the order of days. Its value is to be determined.

Networks that exist for testing can use a tripwire key with a known secret key, so that the mechanism and the rules
that apply after EC disabling can be exercised. The parameters for the test networks are to be determined.

## Changelog

* __0.1.0__ (2026-12-02):
    * Initial draft.

## Acknowledgements

The Tripwire was proposed by Pieter Wuille, based on a suggestion by Tadge Dryja. This document follows Wuille's
statements on the form of the proof, the choice of the key, the delay and the purpose of the mechanism. It draws on
the public discussion of the proposal by conduition, Anthony Towns, Sjors Provoost, waxwing (AdamISZ), Antoine Riard,
Antoine Poinsot and Boris Nagaev. None of them has reviewed or endorsed this document.

## Copyright

This document is licensed under the 3-clause BSD license.

[p2trv2]: https://github.com/w0xlt/bips/blob/bip-p2trv2/bip-p2trv2.md
[bip90]: https://github.com/bitcoin/bips/blob/master/bip-0090.mediawiki
[bip340]: https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki
[bip341]: https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki
[dryja2024]: https://gnusha.org/pi/bitcoindev/374d6201-fb43-48df-abbc-f01ef1944a7dn@googlegroups.com/
[dryja2025]: https://gnusha.org/pi/bitcoindev/cc2f8908-f6fa-45aa-93d7-6f926f9ba627n@googlegroups.com/
[wuille0625]: https://gnusha.org/pi/bitcoindev/yHRpA2LEJ2AugT4W2KiWO3ggSims4GuHBkr6rWtE-e1uVC2wh3ZqD4bUDyxXq1iEuPrezhZZeqDoG7uBLNvjbW0sk_UTorI1Pkz6LcKhXRA=@wuille.net/
[conduition0626]: https://gnusha.org/pi/bitcoindev/Jj-Ozzq4OMo2XaP_Drftu_n7gmEHWC_Dw2bToW9hI8vId-BN3y4hmQSaHh5JY1xTonTyBWKa17vzNH4GMYTkM-CiFw5ZNwRFATdc3OE_lLk=@proton.me/
[towns0627]: https://gnusha.org/pi/bitcoindev/aj9SkwXqdRbuVZxH@erisian.com.au/
[riard0628]: https://gnusha.org/pi/bitcoindev/5f59804c-6a3b-41e7-9733-6c253353847an@googlegroups.com/
[sjors0704]: https://gnusha.org/pi/bitcoindev/002f2395-7d5d-4cb6-852c-e991aa1f0eb3@app.fastmail.com/
[riard0705]: https://gnusha.org/pi/bitcoindev/CALZpt+FMHG3yoOCXPfMhS=KFF9bn+rCi9NL836GDRp1CKTBXRA@mail.gmail.com/
[waxwing0812]: https://gnusha.org/pi/bitcoindev/f6d78499-d551-45ea-89b1-2b9cbd52f5can@googlegroups.com/
[conduition0814]: https://gnusha.org/pi/bitcoindev/wftCzgJs2k7H-4R22EOqdOhhXYdFPFhSZhsYHvlzejpJ5emoze0ACgL3rrYiTP-X5QQMpThdRW1cO7mr9IQvs2C4MHxSD2eu_gPFGv-yZs8=@proton.me/
[waxwing0815]: https://gnusha.org/pi/bitcoindev/fd947d7c-86fd-407c-98aa-0a63b8be28fan@googlegroups.com/
[conduition0815]: https://gnusha.org/pi/bitcoindev/irB0rm4rUG6GyaLnf1vUsNFW8BBJXAuh8-FIJ_s75xjgFgbOuTdaEGQ30PYzjtawVv5UVIC5xs7Uq_Cm9BPSyC73A-xGwT5J2oYsKE8QiPE=@proton.me/
[conduition0819]: https://gnusha.org/pi/bitcoindev/FhcVTVM6flM4OpPCZpaGbC3msQG9kG48uvyz6T4qdNv8iAq-clhoMmNmRWSSWs78hug3KZSsKG3Mi2lZIzo5PFY-WvbvxdA0Ssj-G2HCz2o=@proton.me/
[waxwing0819]: https://gnusha.org/pi/bitcoindev/baff534c-a392-4af7-8264-998c3390fe84n@googlegroups.com/
[riard0819]: https://gnusha.org/pi/bitcoindev/CALZpt+HRNFdtWUpg4v2aj9CRMamS7eG9Nem3mdxJq4sZEtOL6w@mail.gmail.com/
[delving2498]: https://delvingbitcoin.org/t/qcap-a-bitcoin-native-quantum-canary-alert/2498
[delving2749-1]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/1
[delving2749-2]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/2
[delving2749-23]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/23
[delving2749-32]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/32
[delving2749-39]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/39
[sjors121]: https://github.com/Sjors/bitcoin/pull/121
