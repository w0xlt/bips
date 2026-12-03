```
  BIP: ?
  Layer: Consensus (soft fork)
  Title: Pay-to-Taproot v2 (P2TRv2)
  Authors: w0xlt
  Status: Draft
  Type: Specification
  Assigned: ?
  License: BSD-3-Clause
  Discussion: 2024-12-15: https://gnusha.org/pi/bitcoindev/c2684826-6c93-419b-9a96-c0f0a791c9ac@mattcorallo.com/
              2026-02-09: https://gnusha.org/pi/bitcoindev/CAEM=y+WTqe8=uqChu2vN3HruiJCvFcDMNP+JA0AwyOkaR=z0Cw@mail.gmail.com/
              2026-06-03: https://gnusha.org/pi/bitcoindev/Q8YTY1ArMzia7tRvcZ5v769WPxCMxAl_0rUy-byOBjBcTd4HXj7IB7Yt4gxLbKqk7EXFWy-PuGB6QtI28qRjE5Vob-l44UmBH6L8aXInoSk=@proton.me/
              2026-06-25: https://gnusha.org/pi/bitcoindev/yHRpA2LEJ2AugT4W2KiWO3ggSims4GuHBkr6rWtE-e1uVC2wh3ZqD4bUDyxXq1iEuPrezhZZeqDoG7uBLNvjbW0sk_UTorI1Pkz6LcKhXRA=@wuille.net/
              2026-07-27: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749
  Version: 0.1.0
  Requires: 340, 341, 342
```

## Abstract

This document specifies Pay-to-Taproot v2 (P2TRv2), a SegWit version 2 output type. Its spending rules are identical to
those of Taproot ([BIP 341][bip341]) and tapscript ([BIP 342][bip342]) until *EC disabling* takes effect. EC disabling
is a one-way change that applies only to P2TRv2 outputs. Once it is in effect, key path spending fails and scripts can
no longer validate [BIP 340][bip340] signatures, so a P2TRv2 output can only be spent through a script path that does
not rely on elliptic curve signatures.

This document defines the rules that apply after EC disabling. It does not define a mechanism that triggers EC
disabling, and it does not define a post-quantum signature scheme. Both are left to separate proposals that P2TRv2 is
meant to be deployed together with.

## Motivation

A cryptographically relevant quantum computer (CRQC) could compute the private key for any secp256k1 public key. A
Taproot output publishes such a key in its scriptPubKey, so it can be stolen from the moment a CRQC exists.

Adding post-quantum (PQ) signature opcodes to tapscript lets users commit to a PQ spending path in the script tree, but
that does not protect an output as long as its key path remains valid. The elliptic curve (EC) paths have to stop
working before a CRQC exists. For existing Taproot outputs that means making coins unspendable whose owners never
agreed to it. Not doing so would leave them to be stolen. Both options give up a property Bitcoin is valued for,
which makes this dilemma a threat to Bitcoin in itself, and a more urgent one than CRQCs.

P2TRv2 removes the dilemma for every coin that moves to it. An owner who hands out a P2TRv2 address accepts in
advance that the EC spending paths of the outputs paid to it will be disabled, so disabling them later takes nothing
from the owner that was not agreed to. Until then a P2TRv2 output is validated exactly like a Taproot output. A key
path spend has the same size and cost. Practices that depend on sharing public keys keep working: extended public
keys, descriptors, multisignature setups and protocols built on Taproot.

What a wallet has to add is a leaf with a PQ spending path in the script tree of each output. That leaf takes no
block space as long as the key path is used. It does require new wallet software and a PQ key that is generated and
backed up.

Output types that keep EC keys off the chain until they are spent, such as P2MR ([BIP 360][bip360]), can protect an
output that has an EC spending path without a later consensus change. That protection covers only keys that would
otherwise be exposed for a long time, and it holds only while each public key involved is known to nobody but the
holder of its private key. This rules out receiving again to an address that has been spent from, giving extended
public keys, or descriptors that contain public keys, to another party such as a watch-only service or a cosigner, and
protocols in which the participants work with each other's public keys, such as MuSig.

The protection of P2TRv2 depends on EC disabling taking effect in time, and not on how public keys are handled, so it
sets no such conditions. It is meant for any user who wants a PQ spending path, and it gives wallets an output type
they can make their default without making transactions more expensive.

## Design

* **A drop-in replacement for Taproot.** Before EC disabling, every rule of BIP 341 and BIP 342 applies unchanged. The
  only difference a signer sees is the witness version in the scriptPubKey.
* **Script rules shared with Taproot.** Script path spends follow the rules of witness version 1 script path spends,
  including later changes to them.
* **Consent that is scoped to the output type.** EC disabling affects P2TRv2 outputs and nothing else. Handing out a
  P2TRv2 address is the act by which an owner accepts it.
* **One definition of EC disabling.** The rules that apply after EC disabling are defined once, in this document, so
  that every mechanism that can trigger it has the same effect and users know in advance what they agree to.
* **No dependency on a signature scheme or on a trigger.** PQ signature opcodes and disabling mechanisms are separate
  proposals. The rules in this document refer to neither.
* **EC and PQ signature checks do not share a script.** A script that needs both an EC signature and a PQ signature
  works until EC disabling and never again afterwards. Proposals that add PQ signature checks are expected to make
  such scripts impossible to write.
* **The upgrade mechanisms of BIP 341 and BIP 342 are preserved.** Leaf versions, `OP_SUCCESSx` opcodes and public key
  types that have no rules assigned keep their meaning, before and after EC disabling. PQ signature checks are
  expected to be added through them.

## Specification

This section specifies consensus rules. It uses the terms *witness program* and *witness stack* as defined in
[BIP 141][bip141]; *annex*, *key path spending*, *script path spending*, *control block*, *leaf version*, *taproot
output key* and *taproot internal key* as defined in BIP 341; and *tapscript*, *signature opcodes*, *unknown public key
type* and `OP_SUCCESSx` as defined in BIP 342.

### P2TRv2 outputs

A *P2TRv2 output* is a native SegWit output (see BIP 141) with witness version 2 and a 32-byte witness program. Its
scriptPubKey is `OP_2 <32-byte witness program>`, which serializes as `0x5220` followed by the witness program. A
*P2TRv2 spend* is a transaction input that spends a P2TRv2 output.

The rules below apply only to P2TRv2 spends. This document assigns no rules to witness version 2 outputs whose witness
program is not exactly 32 bytes long, nor to witness version 2 programs wrapped in P2SH.

### EC signature checks

An *EC signature check* is the validation of a non-empty signature against a secp256k1 public key. The rules of
BIP 341 and BIP 342 contain two:

* the validation of the signature in key path spending (BIP 341, "Taproot key path spending signature validation");
* the validation of a signature by a signature opcode that is executed with a 32-byte public key and a non-empty
  signature (BIP 342, "Rules for signature opcodes").

A check that additionally requires a valid signature of a scheme whose security does not rely on the hardness of the
discrete logarithm problem in secp256k1 is not an EC signature check.

### EC disabling

Validation of a P2TRv2 spend depends on whether *EC disabling* is in effect for the block that contains the spending
transaction.

This document does not define when EC disabling is in effect. An implementation of this document alone treats it as
not in effect for any block. A separate consensus change, called a *disabling mechanism* here, defines the blocks for
which it is in effect. See "Requirements for companion proposals".

### Validation before EC disabling

While EC disabling is not in effect, a P2TRv2 spend is validated exactly as BIP 341 specifies for a witness version 1
output with a 32-byte witness program, with witness version 2 in place of witness version 1. Nothing else changes. In
particular:

* The script validation rules and the signature validation rules of BIP 341 apply, with the witness program as the
  taproot output key *q*. This includes the handling of the annex, key path spending, the control block and the
  verification of the taproot output key against the taproot internal key and the script tree.
* The common signature message `SigMsg()`, the tagged hashes (`TapLeaf`, `TapBranch`, `TapTweak`, `TapSighash`) and the
  sighash epoch `0x00` are unchanged. The signature message commits to the scriptPubKey of the output being spent, or
  of all outputs being spent, and therefore to the witness version.
* A script path spend with leaf version `0xc0` is validated as specified in BIP 342. BIP 342 limits itself to taproot
  spends with witness version 1. For the purposes of this document a P2TRv2 spend meets that condition, and all of
  BIP 342 applies unchanged: script execution, the rules for signature opcodes, the common signature message extension
  and the resource limits.
* For a script path spend with any other leaf version, no script rules apply. The spend is valid once the control
  block has been verified, as in BIP 341.
* Script rules are shared with witness version 1. A consensus change to the validation of script path spends of
  witness version 1 outputs applies in the same way to P2TRv2 spends, unless that change specifies otherwise. Examples
  are a change that assigns rules to a leaf version, redefines an `OP_SUCCESSx` opcode or defines a public key type.

### Validation after EC disabling

While EC disabling is in effect, a P2TRv2 spend is validated as described in the previous section, except that every
EC signature check fails. For the rules of BIP 341 and BIP 342 this amounts to two modifications:

1. **Key path spending fails.** In the script validation rules of BIP 341, the rule "If there is exactly one element
   left in the witness stack, key path spending is used" is replaced by: if there is exactly one element left in the
   witness stack, fail.
2. **Signature opcodes fail for 32-byte public keys.** In the rules for signature opcodes of BIP 342, the rule for
   public keys of 32 bytes is replaced by: if the public key size is 32 bytes and the signature is not the empty
   vector, the script MUST fail and terminate immediately. The signature is not validated.

An EC signature check that a later consensus change adds to the validation of P2TRv2 spends fails in the same way:
where the signature would be validated, the script MUST fail and terminate immediately. This holds whether the check
is added through a public key type, an opcode or a leaf version.

All other rules are unchanged. In particular:

* A signature opcode that is executed with an empty signature behaves as specified in BIP 342, also for a 32-byte
  public key. No signature is validated in that case.
* A signature opcode in a branch that is not executed has no effect.
* Public key types, `OP_SUCCESSx` opcodes and leaf versions that have no rules assigned keep the behavior they have
  before EC disabling.
* The control block is still verified against the witness program, including the check that the taproot internal key
  is a valid point.

The following table is informative. It summarizes the validity of P2TRv2 spends under the rules of BIP 341 and
BIP 342.

| P2TRv2 spend | Before EC disabling | After EC disabling |
|---|---|---|
| Key path spend | As in BIP 341 | Invalid |
| Script path spend, leaf version `0xc0`, that executes a signature opcode with a non-empty signature for a 32-byte public key | As in BIP 342 | Invalid |
| Any other script path spend with leaf version `0xc0` | As in BIP 342 | Unchanged |
| Script path spend with a leaf version that has no rules | Valid without running the script, if the control block proves the leaf is part of the output | Unchanged |

The last row describes leaf versions as they are today. A later soft fork can give a leaf version its rules, for
example to check PQ signatures. From then on, a spend of such a leaf runs its script, and it works the same before and
after EC disabling. In scripts, EC disabling removes EC signature checks and nothing else, whatever the leaf version.

### Requirements for companion proposals

This document relies on the following properties of a disabling mechanism:

* Whether EC disabling is in effect for a block is determined by the ancestors of that block, so that all validating
  nodes agree on it.
* Once EC disabling is in effect for a block, it is in effect for all descendants of that block.
* EC disabling applies to all P2TRv2 outputs, regardless of when they were created.

A proposal that adds a signature check to the validation of P2TRv2 spends, directly or through the rules shared with
witness version 1, is expected to state whether that check is an EC signature check.

A proposal that adds a signature check that is not an EC signature check is expected to keep it apart from EC signature
checks: a script in which such a check can be executed must not be able to execute an EC signature check. One way to
achieve this is a leaf version whose scripts have no opcode that performs an EC signature check.

## Addresses and wallets

This section is not part of the consensus rules.

P2TRv2 outputs use the Bech32m address format of [BIP 350][bip350], which already covers witness version 2. Mainnet
addresses start with `bc1z`. For example, the P2TRv2 output with witness program
`53a1f6e454df1aa2776a2814a721372d6258050de330b3c6d10ee8f4e0dda343` has the address
`bc1z2wsldez5mud2yam29q22wgfh9439spgduvct83k3pm50fcxa5dpsucw6vl`.

P2TRv2 outputs are constructed and spent as described in "Constructing and spending Taproot outputs" in BIP 341, with
one exception. BIP 341 recommends that an output without script spending conditions commit to an unspendable script
path. Such an output cannot be spent after EC disabling. A wallet SHOULD give every P2TRv2 output at least one script
path that remains valid after EC disabling and that only the owner can satisfy. In practice this is a leaf with a PQ
signature check, which requires a PQ signature opcode to be deployed.

A leaf that is meant to be used after EC disabling MUST NOT require an EC signature. In particular, such a leaf MUST
NOT require both an EC signature and a PQ signature, as a multisignature script with keys of both kinds would. A leaf
of that kind becomes unspendable when EC disabling takes effect. Spending conditions that differ in the kind of
signature belong in separate leaves.

A leaf that uses an `OP_SUCCESSx` opcode, a leaf version or a public key type before rules are assigned to it can be
spent by anyone who learns of it. Such a leaf MUST NOT be used as a stand-in for a PQ spending path.

Signers must compute the signature message from the actual scriptPubKey of the output being spent. A signer that
assumes witness version 1 produces a signature that is invalid for a P2TRv2 output.

Relay policy for P2TRv2 spends is expected to mirror the policy for Taproot spends, including for the annex,
`OP_SUCCESSx` opcodes, unknown leaf versions and unknown public key types.

The derivation and backup of PQ keys, output script descriptors and PSBT fields for P2TRv2 are out of scope for this
document. They are a substantial part of the work of adopting the output type.

## Rationale

**Why a new witness version instead of adding PQ signature opcodes to Taproot?** Disabling the key path of existing
Taproot outputs would destroy coins whose owners did not agree to it. A separate output type turns that into a choice
made by each owner: its version number signals that the owner consents to a later disabling of the EC spending paths
([1][corallo2024], [2][nick2026]). Output types can be [classified][wuille0616] by when EC is expected to be disabled
in them: never, as in P2MR; later, as in P2TRv2; or from the start, as in an output type without EC. In a type of the
first kind, disabling EC after all [would be confiscatory][wuille0610], because its users were told to expect the
opposite. A type of the third kind gives up the efficiency of EC signatures from the first day. The type in between
avoids both: its users agree to the disabling in advance, and they keep the efficiency of EC signatures until it takes
effect.

**Why not an output type that uses PQ signatures from the start?** P2TRv2 needs a PQ signature scheme anyway, so an
output type could also use that scheme alone and leave EC out. Its outputs would have no EC key for a CRQC to attack,
so they would be safe without EC ever being disabled. P2TRv2 cannot offer that. The price is that every spend needs a
PQ signature, from the first day. In the two PQ signature standards that NIST published in 2024, a public key and a
signature together take at least 3,732 bytes with ML-DSA ([FIPS 204][fips204]) and at least 7,888 bytes with SLH-DSA
([FIPS 205][fips205]), against 96 bytes for BIP 340. Neither standard specifies a way to derive public keys without the
private key, to aggregate keys, or to produce threshold or adaptor signatures, all of which exist for BIP 340 keys. In
P2TRv2 the PQ spending path is a leaf that takes no block space until it is used, so its owner pays that price only
when the leaf is used, and nobody has to use it before EC is disabled. An output type without EC can exist alongside
this one.

**Why are the rules identical to Taproot?** The purpose is to minimize what stands in the way of adoption. A key path
spend costs the same 64-byte signature as in Taproot. The [comparison of output types][delving2749-1] lists 128 bytes
for the same spend from P2MR and 96 bytes with public key recovery. Unlike variants that hash the output key or
recover it from the signature, P2TRv2 uses BIP 340 unmodified, keeps batch verification possible, and
[keeps constructions][delving2603-27] that work with the public key in the output, such as ring signatures for proofs
of reserves. The price is paid after EC disabling, when every spend still reveals a 32-byte taproot internal key that
an output type without a key path would not need. This document optimizes for the time before EC disabling. An output
type optimized for the time after it [can be added separately][wuille0616].

**Why do script path spends follow the rules of witness version 1?** A new output type that reuses the script tree of
BIP 341 has to say which script rules apply, because BIP 342 by its own terms applies only to witness version 1. The
[same question][delving2170-8] arose for BIP 360. This document answers it by taking over the semantics of the script
tree as a whole: the rules of BIP 342 for leaves of version `0xc0`, and any script semantics that are added later.
BIP 341 likewise notes that leaf versions should be shared amongst witness versions. Sharing the rules keeps a leaf
from being protected by a signature in a Taproot output and spendable by anyone in a P2TRv2 output. It also means that
EC signature checks may be added to P2TRv2 by proposals that do not mention it. [BIP 118][bip118] would define public
key types that are validated with BIP 340, and [BIP 348][bip348] an opcode that validates BIP 340 signatures. The
definition of an EC signature check covers such additions.

**Why is EC disabling defined here, without a mechanism that triggers it?** An expectation alone is weak. Without
confidence that EC disabling will happen, it is unclear what protection the output type offers, and a proposal that
removes its own spending paths at a later time should come with at least one mechanism that does so
([objection][sjors0626]). This document does not dispute that: it is not meant to be deployed without a mechanism (see
"Deployment"). It separates the documents for two reasons. The effect of EC disabling has to be the same whatever
triggers it, be it a tripwire, a lockdown by miners or a later soft fork, so it is defined once, in the document that
specifies the output type. And the mechanisms have open design questions of their own. Some of them can be
[introduced later][delving2749-2], as long as [at least one][delving2749-23] is part of the initial deployment.

**Why are signature checks in scripts disabled, and not only the key path?** Because public keys used in scripts can be
shared and reused just like key path keys. A leaf that checks a signature for a known EC public key is as exposed to a
CRQC as the key path. If only the key path were disabled, owners would have to keep the keys in their scripts secret,
and the goal of letting users keep sharing public keys would be missed. EC disabling therefore
[covers all use of EC][wuille0626] within the output type: key path spending, and every execution of a signature opcode
with a non-empty signature for an EC public key.

**Why does a script fail when it checks an EC signature and a PQ signature with separate opcodes?** The rule of this
document is that no EC signature check passes after EC disabling, without exception. An [alternative][conduition0626]
is to fail only those spends that execute EC signature checks without any PQ signature check, so that a script which
requires both kinds of signature stays spendable. Such a script would keep working, but not as its author intended.
Once discrete logarithms can be computed, its EC signature can be forged and only the PQ signature still protects the
output. A script in which two parties have to sign, one with each kind of key, has then become a script in which one
party signs. A rule that keeps the script alive keeps the appearance of a property that is gone. It would also make the
effect of EC disabling depend on what else a script executes, and on the definition of a PQ signature check. The rule
chosen here depends on neither. Where a combination of EC and PQ security is wanted, it belongs in a single opcode, so
that the level of security is a property of the consensus rules and not of individual scripts.

**Why are PQ signature checks expected to stay out of scripts that check EC signatures?** Under the rule above, a
script that requires an EC signature and a PQ signature can be spent until EC disabling and never afterwards. Nothing
warns its author, because the script passes every test that is run before EC disabling. A script that only offers the
two as alternatives, in branches or in a threshold, stays spendable, but it is easy to get wrong: a spend fails as soon
as it executes one EC signature check with a non-empty signature, whatever else it checks. The hazard is gone if such
scripts cannot be written, which is what this document asks of proposals that add PQ signature checks (see
"Requirements for companion proposals"). A leaf version of its own for scripts with PQ signature checks, without
opcodes that check EC signatures, achieves it. The price is that a condition that accepts either an EC key or a PQ
key cannot be written in one script. It is written as two leaves. BIP 341 calls that generally preferable to
conditionals, and it reveals only the leaf that is used.

**Why is a hybrid check in a single opcode not an EC signature check?** Such a check cannot be satisfied by someone
who can compute discrete logarithms but cannot forge the PQ signature, so it does not need to be disabled. Excluding it
keeps outputs that use it spendable after EC disabling.

**Why is a signature opcode with an empty signature not affected?** Because an empty signature is not a signature. In
BIP 342 a signature opcode that is given the empty vector in place of a signature validates nothing and reports that
the key did not sign: `OP_CHECKSIG` pushes an empty vector, `OP_CHECKSIGADD` leaves its counter unchanged and
`OP_CHECKSIGVERIFY` fails. An `OP_CHECKSIGADD` threshold uses this for the keys that do not sign. There is no other way
to leave a signature out, because a signature for a 32-byte public key that is neither empty nor valid makes the whole
script fail. EC disabling is needed because a CRQC can produce a valid signature for a known public key. An empty
signature gives an attacker nothing: anyone can supply one for any key, with or without a CRQC, and the spend is then
valid only if the script is satisfied without that key. Nothing in that case relies on elliptic curve security, so
there is nothing to disable, and the rules of BIP 342 for it stay as they are.

**Why are public key types, `OP_SUCCESSx` opcodes and leaf versions without rules unaffected?** They are the upgrade
mechanisms through which PQ signature checks are expected to be added, and they perform no elliptic curve check.

**Why is the control block still verified after EC disabling?** Script path spending reveals the taproot internal key
and checks that the witness program commits to it and to the script. That check is the opening of a commitment, not a
signature. Its binding property rests on the hash function and [holds against quantum attackers][ruffing2025], which
is what makes it sound to disable the key path and keep the script path.

**Why is the signature message unchanged?** Reusing it lets signers treat P2TRv2 exactly like Taproot. Signatures
cannot be replayed between an output of witness version 1 and one of witness version 2 with the same key, because the
signature message always commits to the scriptPubKey of the output being spent.

**Why does this document not define a PQ signature opcode?** P2TRv2 needs one to be of use. It is left to a separate
document because a PQ signature opcode is needed [whichever output type is chosen][corallo0410], because it can be
reviewed independently, and because [BIP 3][bip3] recommends splitting proposals into components. P2TRv2 is not meant
to be activated without one; see "Deployment".

**Why no other new features, such as cross-input signature aggregation?** A feature that makes the output type
attractive for reasons other than PQ migration invites its use without a PQ spending path, which would undermine the
expectation of EC disabling ([1][delving2749-32], [2][delving2749-37]). Features that change key path spending need
[their own output type][delving2749-25] in any case.

**Why witness version 2?** It is the next witness version after Taproot's. [BIP 360][bip360] and [BIP 460][bip460]
also specify witness version 2 with a 32-byte witness program, so the number is provisional; see "Backward
compatibility" and "Deployment".

**Is an output type acceptable whose protection depends on a later consensus change?** This is the main objection to
P2TRv2 ([1][delving2603-32], [2][heilman0212]). Its protection rests on EC being disabled in time, which is a decision
that the network has yet to make and not a property of cryptography. An output type that hides its keys asks for no
such trust. This document does not remove the objection. What can be said in reply is that all continued use of EC,
while a CRQC becomes more probable, depends on someone judging when EC is to be considered vulnerable
([discussion][delving2749-2]). With an output type that hides its keys the owner can make that judgement, under the
restrictions described in "Motivation". With P2TRv2 the owner leaves it to the network. Those who want to make it
themselves are served by an output type that hides its keys, which can exist alongside this one.

**Related work.** [BIP 360][bip360] specifies P2MR, which removes the key path. [BIP 460][bip460] specifies signature
aggregation for witness version 2 key path spends. [P2Q][p2q], a draft by Casey Rodarmor that has not been submitted
to the BIPs repository, specifies a Taproot copy on witness version 3 with a future disabling of key path spends only.

## Backward compatibility

Nodes that do not implement this proposal treat witness version 2 outputs as anyone-can-spend, as specified in BIP 141
for unknown witness versions. Every spend that is invalid under this proposal is valid for such nodes, so the proposal
can be deployed as a soft fork. Depending on their policy settings, such nodes might not relay transactions that
spend witness version 2 outputs or include them in blocks. The rules that apply after EC disabling only make spends
invalid that are valid before it, so a disabling mechanism can be deployed as a soft fork as well.

The rules apply to all witness version 2 outputs with a 32-byte witness program, including any that were created
before deployment.

Wallets that accept Bech32m addresses of every witness version, as BIP 350 recommends, can send to P2TRv2 addresses
without changes. Software that accepts only witness versions 0 and 1 needs an update to send to them. Wallets need to
be updated to receive to and spend from P2TRv2 outputs.

BIP 360 and BIP 460 assign different rules to the same outputs, namely witness version 2 with a 32-byte witness
program. At most one of the three proposals can be deployed on that witness version. A key path spend that opts out
of aggregation in BIP 460 is identical to a P2TRv2 key path spend before EC disabling, but BIP 460 defines no EC
disabling.

## Security considerations

**A P2TRv2 output is not protected by its type alone.** Its public key is on chain from the moment the output is
created. Until EC disabling is in effect, a CRQC can spend it through the key path. The protection P2TRv2 offers
depends on EC disabling taking effect before a CRQC exists, and this document provides no mechanism for that.

**Outputs without a suitable script path become unspendable.** After EC disabling, an output can only be spent through
a leaf that executes no EC signature check. An output without such a leaf is unspendable for good, and using the
output type that way is incorrect. Tapscript currently has no means other than BIP 340 signatures to bind a spend to
a transaction, so until a PQ signature opcode exists no such leaf offers the protection of a signature.

**A leaf that requires both kinds of signature does not survive EC disabling.** A leaf that requires an EC signature
and a PQ signature can be spent until EC disabling takes effect and never afterwards, and tests that are run before EC
disabling do not show it. An output whose only script paths are of this kind is lost like an output without a script
path. This document asks proposals that add PQ signature checks to make such leaves impossible to write. Whether a
proposal does so is to be verified before its signature checks are used in P2TRv2 outputs.

**Upgrade mechanisms are not placeholders.** A leaf that relies on an `OP_SUCCESSx` opcode, a leaf version or a public
key type without assigned rules is spendable by anyone who learns the leaf, before and after EC disabling. Committing
to such a leaf in the hope that rules will be assigned later puts the output at risk.

**Scripts and protocols that depend on EC signatures stop working.** Multisignature leaves, key aggregation, adaptor
signatures and contract protocols that rely on BIP 340 signatures have no spending path after EC disabling unless they
also provide one that satisfies the rules above. Protocols with time-sensitive spending paths need to account for EC
disabling taking effect while a contract is open.

**Outputs that the recipient did not ask for.** Anyone can create a P2TRv2 output for any 32-byte witness program,
including the taproot output key behind someone's Taproot address. Such an output is subject to EC disabling like any
other, although its recipient never handed out a P2TRv2 address.

**EC disabling never makes a spend valid.** It only removes spending paths. A leaf that anyone can satisfy before EC
disabling, such as a hash lock without a signature, can still be satisfied by anyone afterwards.

**Privacy.** P2TRv2 outputs are distinguishable from Taproot outputs and form a separate anonymity set. Among P2TRv2
outputs, key path spends remain indistinguishable from each other, as in Taproot.

**The annex.** The warning of BIP 341 against using the annex applies unchanged.

## Deployment

This proposal is to be deployed by a soft fork. The activation mechanism and its parameters are to be determined.

This proposal is not meant to be deployed alone. Without a PQ signature opcode, P2TRv2 outputs gain nothing over
Taproot outputs and cannot be given a signature-protected spending path that survives EC disabling. It is meant to be
deployed together with a specification of PQ signature checks for script path spends that meets the requirements of
this document, and with at least one disabling mechanism, so that the expectation of EC disabling is part of the
consensus rules from the start. The [Tripwire][tripwire], which is specified in a separate document, is meant to be
that mechanism.

Because other proposals also specify witness version 2, the witness version is to be settled before deployment. Witness
versions are [expected][bips2212] to be used in the order in which proposals are deployed, so this proposal may end up
on witness version 2 or on the next unencumbered version available when it is deployed.

## Changelog

* __0.1.0__ (2026-12-02):
    * Initial draft.

## Acknowledgements

The idea of an output type that opts in to a later disabling of its elliptic curve spending paths is due to Matt
Corallo, who attributes most of it to not_nothingmuch. This document follows Pieter Wuille's characterization of
P2TRv2, his classification of output types by when EC is disabled, and his statement of the scope of EC disabling. The
Tripwire and Miner Lockdown proposals that complement it are his as well, building on suggestions by Tadge Dryja and
Sjors Provoost. This document also draws on public discussion by Jonas Nick, Antoine Poinsot, conduition, Ethan
Heilman, Anthony Towns, Antoine Riard and Fabian Jahr, and on a draft by Casey Rodarmor. None of them has reviewed or
endorsed this document.

## Copyright

This document is licensed under the 3-clause BSD license.

[tripwire]: https://github.com/w0xlt/bips/blob/bip-p2trv2-tripwire/bip-p2trv2-tripwire.md
[bip3]: https://github.com/bitcoin/bips/blob/master/bip-0003.md
[bip118]: https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki
[bip141]: https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
[bip340]: https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki
[bip341]: https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki
[bip342]: https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
[bip348]: https://github.com/bitcoin/bips/blob/master/bip-0348.md
[bip350]: https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki
[bip360]: https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki
[bip460]: https://github.com/bitcoin/bips/blob/master/bip-0460.mediawiki
[fips204]: https://doi.org/10.6028/NIST.FIPS.204
[fips205]: https://doi.org/10.6028/NIST.FIPS.205
[corallo2024]: https://gnusha.org/pi/bitcoindev/c2684826-6c93-419b-9a96-c0f0a791c9ac@mattcorallo.com/
[nick2026]: https://gnusha.org/pi/bitcoindev/ea3a12db-e3fd-44b2-a22c-b960ed7ec6d3@gmail.com/
[heilman0212]: https://gnusha.org/pi/bitcoindev/CAEM=y+U673Q1U09Z_xrumiBjU9q9xKGnMOE3OC41Qt651g2ROw@mail.gmail.com/
[corallo0410]: https://gnusha.org/pi/bitcoindev/765490aa-5df3-4619-86cc-17570b6d3e99@mattcorallo.com/
[wuille0610]: https://gnusha.org/pi/bitcoindev/_z6_JUmphCkUYvI6gemSFMD9Sb_rDL03IQbtZQCNlk6pmioGEQBir_gMyZCfticFa8Ttfc0xoFHdxR07_MNuAfBu8do_h5IDf2apVk1w1BM=@wuille.net/
[wuille0616]: https://gnusha.org/pi/bitcoindev/81QWqov2xqthGLjORSKtR2jDDosHG7gjK91LNQ61iIBNRQaJPsu6wTA63d3KjVdROO2VZy5zr3Buo5A8UXb3Ue5E4zc2qWYn65gRxmmFLKg=@wuille.net/
[wuille0626]: https://gnusha.org/pi/bitcoindev/A54QKCjvV0Tnk26mHFZrbAKPHdYh6Ol1XWTetB3y1skuSaoLtBZnvNlYD2hSqQtp6oYt85rqvK4w-JMsDJOm3nPrYgkN94E9jlxxCPZsKZw=@wuille.net/
[conduition0626]: https://gnusha.org/pi/bitcoindev/Jj-Ozzq4OMo2XaP_Drftu_n7gmEHWC_Dw2bToW9hI8vId-BN3y4hmQSaHh5JY1xTonTyBWKa17vzNH4GMYTkM-CiFw5ZNwRFATdc3OE_lLk=@proton.me/
[sjors0626]: https://gnusha.org/pi/bitcoindev/3BB9E83D-086E-4F6A-BE15-677D8589EA1E@sprovoost.nl/
[delving2170-8]: https://delvingbitcoin.org/t/major-bip-360-update/2170/8
[delving2603-27]: https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603/27
[delving2603-32]: https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603/32
[delving2749-1]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/1
[delving2749-2]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/2
[delving2749-23]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/23
[delving2749-25]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/25
[delving2749-32]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/32
[delving2749-37]: https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/37
[ruffing2025]: https://eprint.iacr.org/2025/1307
[bips2212]: https://github.com/bitcoin/bips/pull/2212#issuecomment-5039464997
[p2q]: https://github.com/casey/bips/blob/280fb529b27949b42721bfbf5f255e67b9a1103b/bip-p2q.md
