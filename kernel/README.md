# Kernel accounts: how CERTEN carries a payment without validators

CERTEN's validators were stopped on 2026-12-26. This page describes the system since then. The pages under `validator/` and `miner/` describe the system before that day and are kept for reference.
CERTEN runs on test networks: Ethereum Sepolia, Base Sepolia, Arbitrum Sepolia, Telcoin Adiri and Midnight Preview, with Accumulate's Kermit test network.
The page describes the four EVM networks. Midnight works differently in one point, see "Midnight" below.

## The parts

| Part | What it does | What it cannot do |
|---|---|---|
| Your identity on Accumulate | holds your key books; its rules decide who must sign | |
| Payment account (`acc://you.acme/kernel`) and control account (`acc://you.acme/control`) | payments are written to the first, changes of who may certify to the second | |
| Kernel | a contract on each chain that holds the funds and makes your calls. It has no owner and cannot be upgraded | run anything that a verifier does not confirm |
| Light client | a contract on each chain that follows Accumulate's blocks by zero-knowledge proofs | accept a block without the signatures of Accumulate's own validators |
| Adapter | the kernel's verifier: accepts a payment only with a proof that Accumulate executed your transaction | |
| Prover, relayer | make the proof and send it. Anyone may do this work | change a payment; only delay it |
| Outcome worker | reads the result from the finalized chain, writes it to Accumulate, and builds the evidence file | |

## What a payment goes through

1. Your tools write one entry with the exact calls for each chain and sign it. Nothing else can be executed later.
2. The other signers of your key book sign. Accumulate executes the transaction when its rules are met.
3. The prover makes the proof. This is most of the waiting time; it depends on how many payments are waiting.
4. The relayer sends each chain its part. The kernel checks the proof, the time window and that the payment is new, and makes the calls: all of a chain's calls, or none.
5. When the block is final, the outcome is written to Accumulate and the evidence file is ready. `certen proof verify FILE` checks it on your own machine, without asking CERTEN.

## Midnight

A Midnight contract cannot check these proofs itself today. Four attestors check them instead, each for itself, and sign; the kernel there makes the call when three of the four have signed.
An attestor signs only what a zero-knowledge proof shows, but the kernel trusts the signatures, not the proof: three attestors that work together could sign something false. All four are run by CERTEN today.
The result on Midnight is read by the same attestors, so the evidence file calls it `attested`, not `verified`.

## Limits you should know

- A payment is valid for at most 7 days. If it was not executed by then it never will be, and you can prove that.
- **Chains are independent.** The calls on one chain happen together or not at all. The parts on two chains do not: one can succeed and the other fail. You can order that a part waits for another.
- Between the signing and the end of the window, whoever sends the proof chooses the moment. For a call that depends on a price, put the worst price that you accept into the call itself.
- 1 to 16 parts in a payment, one for each kernel and chain; the entry is plain `WriteData`. Accumulate's own delays (`HoldUntil`, `Expire`), extra authorities in the header and hash locks are refused by name.
- A CONTROL (a change of the certifiers or the helper) ends every payment and approval that was signed before it and not executed.
- Who may sign is set on Accumulate only. There are no roles, levels or amounts in the contract. Spending limits belong to the approval console and the policy signer, before signing.
- The address of a kernel can differ between chains. Send nothing to it before your tools say that it exists.
- Coin sent to a kernel **together with data** (a memo, for example) is returned. A plain transfer arrives.
- The contract's event names the transaction, not the calls. The calls are in the evidence file and in the input of the chain's transaction.

## What you still trust

- Accumulate's own validators and the rules of your key books.
- The proof systems (SP1 and RISC Zero) and their verifier contracts.
- The chain on which the kernel lives, up to its finality.
- CERTEN for **speed**: if CERTEN stopped proving and relaying, a payment would wait until somebody else does it, and a light client that nobody has updated for 21 days closes for good.
  Your funds could then be moved only through another verifier that you had added before.
- **An account cannot be recovered once the light clients of all its verifiers have closed.** Nobody can open it again: not CERTEN, not Accumulate, and there is no key or administrator that could. What it holds stays there for good.
  So keep two verifiers whose light clients are both kept up to date, and look at their age from time to time.
