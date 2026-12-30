# Paper Map: Three-Move Blind Signatures from DL

**Paper:** Rutchathon Chairattana-Apirom, Michael Reichle, and Stefano Tessaro, *Three-Move Blind Signatures from DL*  
**Source:** IACR ePrint 2026/2309, version 2026-11-12  
**PDF:** <https://opencryptology.org/2026/2309.pdf>  
**Project scope:** A faithful C++ implementation of the paper's `BS_phf` construction.

## 1. Project scope and implementation rules

The project is an implementation of `BS_phf`, not a reimplementation of the paper's formal proofs as executable code. The paper's algorithms and equations determine what the program must do; the security proofs explain why the construction should satisfy its claims and provide review obligations for the implementation.

The implementation should follow five rules:

1. **Paper fidelity comes first.** Do not replace a protocol, proof system, group assumption, challenge space, hash interface, or parameter condition with a more familiar alternative.
2. **Every protocol equation must be traceable.** Each function that evaluates a paper relation must identify its equation, figure, algorithm, or lemma. The corresponding tests must identify the same reference.
3. **Keep cryptographic distinctions explicit.** In particular, do not merge the three random oracles, the different Sigma-protocol challenge spaces, the PHF proof and SLE proof, or the two parties' session state.
4. **Do not create abstractions without a current need.** Implement the operations this construction uses. Do not build a generic transcript engine, commitment framework, proof framework, backend plugin system, or other reusable infrastructure merely because it might be useful in another project.

## 2. Paper structure and navigation

The following map uses the paper's printed page numbers.

| Paper section | Pages | Implementation relevance |
|---|---:|---|
| Abstract and introduction | 1-4 | Contribution, threat model, motivation, and comparison with prior schemes. |
| Section 2: Technical Overview | 5-7 | Conceptual construction, PHF relation in Eq. (1), nonce-authentication strategy, and security intuition. |
| Section 3: Preliminaries | 8-14 | Scheme interface, group and hardness assumptions, blindness and unforgeability games, Pedersen commitments, PHFs, Sigma-protocol properties, three-fork rewinding, and NIZK/SLE definitions. |
| Section 4: Blindable Sigma-protocols | 15-23 | Concrete `Sigma_os`, `Sigma_dl`, and `Sigma_phf` protocols; PHF blinding and statement/response translation; OR compatibility. |
| Section 5: Blind Signature from DL | 24-30 | SLE relation, randomized Fischlin construction, and complete `BS_phf` algorithms. |
| Section 6: Correctness proof (Theorem 5.3) | 31-32 | Review checklist for the composed scheme; not runtime code. |
| Section 7: OMSUF proof (Theorem 5.4) | 33-49 | Security reduction: extraction, nonce reuse/fresh-nonce cases, PHF programmability, and DL reductions. |
| Section 8: Blindness proof (Theorem 5.5) | 50-57 | Statistical blindness argument, including malicious signer public keys and partial blindness. |
| Appendix A: AI Usage | 58 | Disclosure; no protocol algorithm. |
| Appendix B: Proof of Theorem 3.11 | 58-60 | PHF programmability bound; useful when checking parameter choices. |
| Appendix C: Proof of Lemma 3.21 | 61-62 | Three-fork rewinding lemma used in the PHF analysis. |

### Important definitions, results, and figures

| Reference | Location | What it establishes / why it matters |
|---|---:|---|
| Scheme algorithms (`Setup`, `KeyGen`, `Sign1`, `U1`, `Sign2`, `U2`, `Ver`) | Section 3, p. 8; Figs. 9-10 | Defines the scheme API and the signer/user role split. |
| Fig. 1: OMUF/OMSUF game | Section 3, p. 9 | Defines one-more security; OMSUF additionally excludes a new signature pair on an already signed message. |
| Fig. 2: Blindness game | Section 3, p. 9 | Defines the two-session challenge game and what the adversarial signer sees. |
| Definitions 3.8-3.9 | Section 3, pp. 9-10 | Hiding and (strong) binding for commitments. |
| Definition 3.10 | Section 3, p. 10 | Programmable hash function definition and distribution requirements. |
| Theorem 3.11 | Section 3, p. 11; Appendix B, pp. 58-60 | Multi-generator PHF programmability guarantee used in the OMSUF reduction. |
| Lemma 3.12 | Section 3, p. 11 | `PHF.NonZeroGen` special case; primarily a proof-analysis tool. |
| Definitions 3.13-3.19 | Section 3, pp. 11-12 | Sigma-protocol correctness, special soundness, entropy, relaxed soundness, SHVZK, response uniqueness, and blinding. |
| Definition 3.20 | Section 3, pp. 12-13 | Translatable Sigma protocols, used by the PHF statement transformation. |
| Lemma 3.21 and Fig. 3 | Section 3, p. 13; Appendix C, pp. 61-62 | Three-fork rewinding lemma used in the PHF proof. |
| Definitions 3.22-3.24 | Section 3, pp. 13-14 | NIZK correctness, zero knowledge, and relaxed straight-line extractability. |
| Eq. (1) | Section 2, p. 6 | High-level PHF relation linking a nonce exponent's bit decomposition, randomized PHF evaluation, and a nonzero coefficient. |
| Eq. (2), Fig. 4 | Section 4, pp. 14-15 | Okamoto-Schnorr relation, protocol, and additive blinding. |
| Eq. (3), Fig. 5 | Section 4, pp. 14-15 | Discrete-log relation, protocol, and multiplicative challenge blinding. |
| Eqs. (4)-(5), Fig. 6 | Section 4, pp. 15-19 | PHF statement/witness relation, bitness argument, Sigma protocol, and PHF blinding. |
| Eq. (6) | Section 4, p. 17 | Extended PHF relation with an explicit commitment to the bit vector. |
| Eq. (7), Fig. 7 | Section 4, pp. 18-20 | PHF statement, nonce, and response translation. |
| Lemmas 4.1-4.4 | Section 4, pp. 18-23 | Sigma properties, PHF special soundness/blindability/translatability, and compatibility of the DL/PHF OR composition. |
| Eq. (8) | Section 4, p. 22 | Algebraic identity used in the blinded polynomial-commitment check in `Sigma_phf`. |
| Eqs. (9)-(10) | Section 4, p. 23 | Correctness of translating the PHF statement and adapting the response. |
| Eqs. (11)-(12) | Section 5.1, p. 25 | SLE witness relation and relaxed zero-map relation. |
| Eq. (13), Fig. 8 | Section 5.1, pp. 25-26 | Linear map and canonical Sigma protocol underlying the SLE NIZK. |
| Lemmas 5.1-5.2 | Section 5.1, pp. 25-26 | Sigma properties and randomized-Fischlin parameter conditions. |
| Figs. 9-10 | Section 5.2, pp. 27-28 | Complete algorithms for setup, keys, signer, user, and verification. |
| Theorems 5.3-5.5 | Section 5.3, pp. 29-30 | Correctness, OMSUF, and blindness theorem statements. |

The security proofs contain intermediate identities and game hops. They do not create extra runtime interfaces beyond the algorithms and relations listed here. Use proof-only derivations to understand obligations and design tests; do not turn every proof step into a production module.


## 3. Construction model and exact algorithm inventory

### 3.1 Group and hardness model

`GGen(1^lambda)` outputs a group description, a prime order `p`, and a distinguished generator `G`. The group has order `p` of `Theta(lambda)` bits. The paper uses additive notation. Algorithms receive the group description, `p`, and `G` as implicit inputs. Setup also samples/uses group elements `H` and non-identity `V`.

The security argument relies on the **discrete-logarithm (DL) assumption** in this group. The paper also defines a `Rel-DL` assumption for a relaxed relation used in the proof and shows that DL implies Rel-DL (Lemma 3.3).

The construction is designed to avoid both the algebraic group model (AGM) and generic group model (GGM). Treat the group as a black box. Protocol code needs group addition, scalar multiplication, identity/equality, and canonical encoding. It must not inspect curve coordinates or rely on an exposed algebraic representation.

Do not substitute a pairing group or silently add a DDH assumption. A concrete backend must realize the paper's prime-order black-box group interface and the required distributions.

### 3.2 Security model and claims

| Property | Paper's statement | Implementation consequence |
|---|---|---|
| Correctness | Theorem 5.3, in the random-oracle model | Honest sessions must produce signatures accepted by `Ver`. |
| One-more strong unforgeability (OMSUF) | Theorem 5.4, in the ROM under DL | Do not weaken the stated claim to ordinary OMUF. OMSUF also excludes a new message/signature pair on a previously signed message. |
| Blindness | Theorem 5.5; statistical blindness in the ROM | The signer should not be able to link issued transcripts to the later unblinded signatures under the formal game. |
| Partial blindness | Common public information `info` | The parties may agree on public metadata while `msg` remains blinded. |
| Concurrency | Security game allows concurrent sessions and arbitrary interleaving | Session state must be isolated; nonce, transcript, and role state must not cross sessions. |
| Malicious signer key | Blindness also holds against a signer choosing its public key maliciously | Do not silently narrow the theorem's adversarial setting through key handling. |
| Model | Random-oracle model, not AGM or GGM | Concrete hash instantiations are implementation choices that must be documented. |

The main result is security from DL **in the ROM**, using the SLE-NIZK and PHF properties established in the paper. Do not describe it as "DL alone in the standard model."

### 3.3 Exact scheme algorithms

The generic interface in Section 3 and concrete pseudocode in Figs. 9-10 define these algorithms.

| Algorithm | Role | Paper behavior / implementation boundary |
|---|---|---|
| `BSphf.Setup(1^lambda)` | Public setup | Receives implicit `(G,p,G)` from `GGen`; samples `G1,G2,G3,H` and nonzero `V`; sets `n = ceil(log2 p)` and `ckped = (G1,G2,G3,V)`; returns `pp = (n,G,H,ckped,V)`. |
| `BSphf.KeyGen(pp)` | Key generation | Samples `w=(w0,w1)` and `x`; computes `W=w0G+w1H`, `X=xG`; public key is `(W,X)`, secret key holds `(w,x,pk)`. |
| `BSphf.Sign1(pp,sk,info)` | Signer, first move | Derives `U=H_pb(info)`; initializes `Sigma_os` and `Sigma_dl`; samples `T_$`, nonzero `e_$`, and nonzero `c_phf`; simulates the PHF Sigma branch; returns `smsg1=(A_os,A_dl,A_phf,T_$,e_$)` and retains signer state. |
| `BSphf.U1(pp,pk,info,msg,smsg1)` | User, second move | Samples and commits OS blinding state; blinds OS and DL nonces; translates the PHF statement/nonce and blinds its nonce; creates the SLE proof; hashes the statements, transcripts, proof, and message to obtain challenges; unblinds them and returns `umsg=(c_os,c_or)` plus user state. |
| `BSphf.Sign2(umsg,stS)` | Signer, third move | Requires `c_or != 0`; computes `c_dl = c_or / c_phf`; responds to OS and DL protocols; sends `smsg2=(c_phf,z_os,z_phf,z_dl)`. |
| `BSphf.U2(smsg2,stU)` | User finalization | Reconstructs `c_dl`; verifies signer transcripts; blinds OS and DL transcripts; translates and blinds the PHF response; emits the final signature. |
| `BSphf.Ver(pp,pk,info,msg,sigma)` | Public verification | Parses the signature, reconstructs statements, verifies the three Sigma transcripts, checks the Fiat-Shamir challenge pair and nonzero challenges, and verifies the SLE NIZK. |

**The protocol has three messages:** signer -> user (`smsg1`), user -> signer (`umsg`), signer -> user (`smsg2`). The user derives the final signature locally after the third message.

### 3.4 Message and signature representations

The paper's message structures are:

- `smsg1 = (A_os, A_dl, A_phf, T_$, e_$)`
- `umsg = (c_os, c_or)`
- `smsg2 = (c_phf, z_os, z_phf, z_dl)`
- `sigma = (C_$, A_tilde_$, T_tilde_$, e_tilde_$, C_rnd, pi_sle, tau_tilde_os, tau_tilde_dl, tau_tilde_phf)`

Each blinded Sigma transcript has the structure `(A_tilde, c_tilde, z_tilde)`; the exact component types and sizes depend on the protocol.

The verifier re-derives `U=H_pb(info)`, checks `tau_os`, `tau_dl`, and `tau_phf`, checks the pair returned by `H` against `(c_tilde_os, c_tilde_dl * c_tilde_phf)`, checks the DL/PHF challenges are nonzero, and verifies `pi_sle` under `H_sle`.

Keep the signer and user as distinct protocol roles. A local end-to-end example may run both roles in one process, but the core API must preserve the message and session boundaries.

## 4. Cryptographic components that must be implemented

This section describes the mathematical components required by the construction. Their presence here does **not** mean each needs its own software subsystem.

### 4.1 Three distinct random-oracle interfaces

The paper models three independent random oracles. They are not interchangeable.

| Oracle | Interface | Role | Implementation location |
|---|---|---|---|
| `H` | `{0,1}* -> Z_p x Z_p^×` | Produces the Fiat-Shamir challenge pair `(c_os,c_or)`. Its input binds the OS, DL, and PHF statements, blinded nonces, SLE statement and proof, and message. | Shared hashing/encoding utilities. |
| `H_pb` | `{0,1}* -> G^(n+1)` | Derives PHF key `U=(U0,...,Un)` from common information `info`. | Same hashing/encoding utilities, with a distinct typed interface. |
| `H_sle` | Random oracle used inside `Pi_sle`; Fischlin maps oracle outputs to `b`-bit strings. | Supports the randomized Fischlin proof's zero-knowledge and straight-line-extractability analysis. | Same hashing/encoding utilities, with a distinct typed interface. |

Implementation requirements:

1. Keep separate typed functions and separate test fixtures for `H`, `H_pb`, and `H_sle`.
2. Preserve their different output spaces: a scalar pair, `n+1` group elements, and the Fischlin transform's `b`-bit outputs.
3. Define a canonical, unambiguous encoding for every tuple passed to `H`. The tuple order must match Fig. 9 / `Ver` and Fig. 10 / `U1`.
4. Preserve oracle separation at the byte level using documented domain separation and encodings. The fact that the paper models independent oracles must survive the concrete adapters.
5. The paper does not select SHA-256, SHA-512, SHA-3, or a particular hash-to-group standard. Dealers choice.

A separate transcript subsystem is unnecessary. Put the canonical encoding functions alongside the hashing implementation or reuse the project's one serialization implementation. The important requirement is canonical, consistent encoding-not a dedicated framework.

### 4.2 Multi-generator programmable hash function

The paper uses the standard multi-generator PHF of Waters with a trapdoor generation strategy by Hofheinz and Kiltz.

- Input space: `{0,1}^ell`.
- Key: `K=(H0,...,Hell)`, consisting of group elements.
- Evaluation: `H^MG_K(mu) = H0 + sum_i mu_i H_i`.
- `PHF.TrapGen` and `PHF.TrapEval` provide the trapdoor representation `a_mu G + b_mu V` used by the security reduction.
- `PHF.NonZeroGen` is a related setup variant with a guaranteed nonzero first coefficient; Lemma 3.12 records its property.
- The scheme's online key is `U=H_pb(info)`, where `n=ceil(log2 p)` and `U` is in `G^(n+1)`.

**Important distinction:** trapdoor generation/evaluation belongs to the programmability analysis; it is not an online signer/user call in Figs. 9-10. The production protocol does not receive a PHF trapdoor. Keep any helper needed to inspect the reduction out of the online scheme API. Do not build a large PHF framework: implement the key representation and evaluation operations the scheme actually uses, plus any isolated test/research helper that is genuinely needed.

The multi-generator PHF evaluation primitive and the specialized PHF Sigma proof are related but different responsibilities. The latter belongs in `proofs/sigma_phf.*`.

### 4.3 Pedersen commitments

Pedersen commitments are required by the construction. They should be implemented as a small set of explicit operations, not as a generic commitment framework.

- General vector form: for `ck=(G1,...,Gm,V)`, message vector `m in Z_p^m`, and randomness `r in Z_p`,
  `Commit(ck,m;r) = rV + sum_i m_i G_i`.
- Setup uses `ckped=(G1,G2,G3,V)` to commit to the three OS blinding factors `stros=(alpha1,alpha2,gamma)` in `C_rnd`.
- The PHF Sigma protocol commits to the bit vector `mu` and polynomial coefficients used to establish bitness. Its scalar two-base commitments use `(G,V)`; do not conflate these with the three-coordinate `C_rnd` commitment.
- `C_$` commits to the PHF/nonce blinding scalar `nu` with randomness `r_$`.

The paper relies on perfect hiding and computational binding under DL. Tests can check openings and algebraic identities; they cannot prove hiding or binding.

Implementation scope: provide the scalar/vector commitment operations and opening checks required by the paper. Avoid designing a generic commitment interface for schemes or commitment families that this project does not use.

### 4.4 Sigma protocols and their composition

| Protocol | Relation / challenge space | Paper-provided properties | Required implementation behavior |
|---|---|---|---|
| `Sigma_os` | Okamoto-Schnorr relation `W=w0G+w1H`; challenge `Z_p` | Correct, SHVZK, 2-special sound, relaxed unique responses, strongly blindable (Lemma 4.2). | Fig. 4: `Init`, `Resp`, `Ver`, `BlindNonce`, `BlindChal`, inverse challenge transform, and response transform. Challenge blinding is additive. |
| `Sigma_dl` | Discrete-log relation `X=xG`; challenge `Z_p^×` | Correct, SHVZK, 2-special sound, unique responses, strongly blindable (Lemma 4.1). | Fig. 5. Challenge blinding is multiplicative; nonzero challenges matter for OR compatibility. |
| `Sigma_phf` | Nonzero PHF evaluation relation, Eqs. (4)-(5); challenge `Z_p^×` | Correct, SHVZK, 3-special sound for the paper's relaxed relation, relaxed unique responses, strongly blindable and translatable (Lemma 4.3). | Specialized bit-decomposition and polynomial-commitment proof; Figs. 6-7. This is not a generic Schnorr proof. |
| `Sigma_sle` | Canonical Sigma protocol for linear map `Phi_sle`, Eq. (13); challenge `Z_p` | Correct, SHVZK, 2-special sound, high-min-entropy, relaxed strong 2-special soundness for `Rhat_sle` (Lemma 5.1). | Fig. 8; this is the Sigma protocol to which the randomized Fischlin transform is applied. |

The protocol combines `Sigma_dl` and `Sigma_phf` into an **OR proof** following Cramer-Damgård-Schoenmakers (CDS94). The signer executes the DL branch honestly and simulates the PHF branch. The user challenge `c_or` is split multiplicatively so `c_or = c_dl * c_phf`. Lemma 4.4 establishes compatibility of the multiplicative blinding operations. `Sigma_os` is a separate proof, not one of the OR branches.

Do not unify the challenge arithmetic behind an untyped scalar API. `Sigma_os` uses an additive challenge in `Z_p`; `Sigma_dl` and `Sigma_phf` use nonzero multiplicative challenges in `Z_p^×`.

### 4.5 Why `Sigma_phf` must remain specialized

`Sigma_phf` proves knowledge of the PHF witness, including a bit decomposition `mu in {0,1}^n`. The relation contains the commitment `C_$`, blinded nonce `A_$`, blinded PHF evaluation `T_$`, and nonzero scalar `e_$`. The verifier checks the linear PHF relation and a polynomial-commitment identity that forces each coordinate of `mu` to be a bit.

The paper extends the PHF relation with an explicit commitment `C_mu` (Eq. (6)) so the prover can construct the auxiliary commitments needed for the blinded polynomial check before the challenge and response are known. This is central to the protocol's blindability. The exact algorithms are in Fig. 6; translation is in Fig. 7.

Do not replace this with a generic Schnorr proof over an inferred relation. Reproduce the vector dimensions, coefficient ordering, nonzero challenge checks, commitment bases, and translation steps from the equations and figures.

The statement transformation, nonce transformation, and response transformation are all part of the PHF proof's implementation. They do not need a separate `phf_translation` package; keep them as methods or closely related functions within the `Sigma_phf` implementation.

### 4.6 SLE relation and randomized Fischlin NIZK

The paper defines `R_sle` (Eq. (11)) to link:

- `C_$`, committing to `nu`;
- `C_rnd`, committing to the OS blinding tuple;
- `A_tilde_$`, the PHF-side nonce commitment;
- `A_tilde_os`, the blinded OS nonce.

The witness is `w_sle=(nu,r_$,stros,r_rnd)` with six scalar components. Equation (13) gives the linear map `Phi_sle`; Fig. 8 gives its canonical Sigma protocol.

The NIZK is not merely a proof of `R_sle`. The paper defines the relaxed knowledge relation `Rhat_sle = R_sle union R_zero` (Eq. (12)), where `R_zero` consists of nonzero witnesses mapped to zero by `Phi_sle`. The randomized Fischlin transform `RFisch_{k,b,r,t}[Sigma_sle]` produces `Pi_sle`, using `H_sle`. The parameter constraints are in Lemma 5.2.

Keep the following proof roles separate:

- The PHF proof uses the 3-special-sound extraction argument in Section 4 / Lemma 4.3.
- The SLE extractor applies to `Pi_sle` and obtains a witness for `R_sle` or the relaxed `R_zero` relation.

These are not the same extractor and must not be combined conceptually or in code.

The SLE relation, its underlying Sigma protocol, and the Fischlin transformation can live together under the `proofs` layer. A separate `nizk/` architecture tier is not needed for this one construction.

## 5. Equation-to-code traceability

Every implementation function that evaluates a paper relation must carry a source reference in its code comment. The corresponding test name or test metadata must carry the same reference. This is the central paper-fidelity mechanism; a large module hierarchy is not.

| Eq. | Page / section | Mathematical purpose | C++ mapping | Required test / review |
|---|---|---|---|---|
| (1) | p. 6, Section 2 | High-level nonce-exponent bit decomposition and PHF relation with nonzero first coefficient. | `phf::evaluate`, PHF statement construction, relation fixtures. | Rebuild `mu` from bits; compare PHF evaluation and statement components with the equation. |
| (2) | pp. 14-15, Section 4 | `R_os`: `W = w0 G + w1 H`. | `SigmaOs` statement/witness and verifier. | Honest proof verifies; changed witness or public statement fails. |
| (3) | pp. 14-15, Section 4 | `R_dl`: `X = xG`. | `SigmaDl` statement/witness and verifier. | Honest proof verifies; altered `X`, challenge, or response fails. |
| (4) | p. 15, Section 4 | PHF statement/witness types and dimensions: `x_phf` and `w_phf=(alpha,beta,nu,rho,r_$,mu)`. | `PhfStatement`, `PhfWitness`; typed scalar and vector fields. | Dimension assertions; encoding tests; `mu` has `n` bits. |
| (5) | pp. 15-16, Section 4 | PHF linear relation mapping the witness to `(C_$,A_$,T_$-U0,e_$G)`. | PHF relation evaluation and `SigmaPhf` verification. | Evaluate each row independently; relation round-trip and tampering tests. |
| (6) | p. 17, Section 4 | Extended PHF relation includes `C_mu=mu G+r_mu V` with the original PHF map. | PHF prover/verifier and Pedersen vector-commitment operation. | Check commitment opening and extended relation; verify consistency with Eq. (5). |
| (7) | p. 18, Section 4 | Randomizes the PHF statement by adjusting `C_$`, `A_$`, `T_$`, and nonzero `e_$`. | `SigmaPhf` statement translation. | Translation preserves the relation and nonzero condition; compare pre/post transcript validity. |
| (8) | p. 22, Section 4 | Algebraic identity for the blinded polynomial-commitment verification equation. | Internal helper in `sigma_phf.cpp`. | Test the exact `D0/D1/t` identity for valid transcripts and blinding coins. |
| (9) | p. 23, Section 4 | Main matrix/linear-map identity establishing the translated PHF transcript relation. | `SigmaPhf` response translation and verification. | Translate a valid proof and verify against the translated statement; test each transformed component. |
| (10) | p. 23, Section 4 | Final-component identity compensating for the change from `T_$` to translated `T_tilde_$`. | Same `SigmaPhf` response-translation implementation. | Isolated test of the final `alpha/beta` response equation after translation. |
| (11) | p. 25, Section 5.1 | Defines `R_sle` and its public statement/witness linkage. | `SleStatement`, `SleWitness`, relation check. | Honest witness satisfies all linked conditions; tampering with a linked field is rejected. |
| (12) | p. 25, Section 5.1 | Defines relaxed zero-map relation `R_zero` used by SLE extraction. | SLE knowledge-relation logic and test fixtures. | Test valid nonzero kernel witnesses as relaxed witnesses; do not treat them as ordinary `R_sle` members. |
| (13) | p. 25, Section 5.1 | Explicit linear map `Phi_sle` for the canonical Sigma protocol. | SLE map evaluation and `SigmaSle`. | Compare map output against `(C_$,C_rnd,A_tilde_os-A_tilde_$)`. |

**Equation discipline:** if a code path uses an identity that cannot be linked to a paper equation, named algorithm, or figure, stop and resolve the mismatch before implementing it. Proof-only algebra does not authorize an implementer to invent a runtime equation.

## 6. repository architecture

The codebase should have four implementation layers: **algebra, primitives, proofs, and scheme**. Public headers expose only the types and operations required by users of the library. The internal layers stay separate enough to make dependencies understandable, but they do not need a subsystem for every mathematical concept.

### 6.1 Recommended starting structure

```text
three-move-blind-signatures/
├── CMakeLists.txt
├── README.md
├── docs/
│   ├── paper-map.md
│   ├── protocol.md
│   ├── parameters.md
│   └── implementation-notes.md
├── include/tmbsdl/
│   ├── scheme.hpp
│   ├── types.hpp
│   └── serialization.hpp
├── src/
│   ├── algebra/
│   │   ├── scalar.hpp
│   │   ├── group.hpp
│   │   └── backend.cpp
│   ├── primitives/
│   │   ├── hashing.hpp
│   │   ├── pedersen.hpp
│   │   └── phf.hpp
│   ├── proofs/
│   │   ├── sigma_os.hpp
│   │   ├── sigma_dl.hpp
│   │   ├── sigma_phf.hpp
│   │   ├── or_composition.hpp
│   │   ├── sle.hpp
│   │   └── fischlin.hpp
│   └── scheme/
│       ├── setup.cpp
│       ├── keygen.cpp
│       ├── signer.cpp
│       ├── user.cpp
│       └── verify.cpp
├── tests/
│   ├── primitives/
│   ├── proofs/
│   ├── scheme/
│   └── fixtures/
└── examples/
    └── issue_and_verify.cpp
```

This is a starting organization, not a requirement to create every listed file immediately. Split a file when it becomes difficult to navigate or test; combine small, tightly related implementation details when separate files add no value. The four layers are the important boundary.

A small internal header for signer/user session state may be shared by the scheme implementation if needed. Do not create a separate protocol-types framework just to hold a few structs: put a type next to the code that owns it, or in `types.hpp` when it is genuinely shared.

### 6.2 What belongs in each layer

| Layer | Responsibilities | Keep out of it |
|---|---|---|
| `algebra` | Scalar and group types; one concrete backend adapter; secure random generation or the minimal interface needed to inject test randomness. | Scheme-specific equations and proof logic. |
| `primitives` | Three typed hash/oracle adapters and their canonical encoding; Pedersen operations; multi-generator PHF key/evaluation operations. | PHF Sigma proof translation, OR logic, signer/user state. |
| `proofs` | `Sigma_os`, `Sigma_dl`, specialized `Sigma_phf`, DL/PHF OR composition, SLE relation and Sigma protocol, randomized Fischlin transform. | Public scheme orchestration and backend-specific point internals. |
| `scheme` | `Setup`, `KeyGen`, `Sign1`, `U1`, `Sign2`, `U2`, and `Ver`; role-specific session state and assembly of the proof components. | New mathematical primitives or backend-specific arithmetic. |

### 6.3 Explicitly avoid these extra abstractions

| Do not build | Use instead | Why |
|---|---|---|
| A standalone transcript subsystem | One canonical encoding implementation reused by hashing and serialization. | Canonical encoding is necessary; a separate transcript framework is not. |
| A separate PHF translation package | Statement, nonce, and response translation inside `Sigma_phf`. | These transformations are part of that specialized proof. |
| A generic commitment framework | The exact scalar/vector Pedersen operations used by this construction. | The paper requires Pedersen commitments, not a reusable commitment library. |
| A generic protocol-types subsystem | Types alongside their implementation, with only genuinely shared public types in `types.hpp`. | Avoids indirection and unnecessary shared abstractions. |
| A separate `nizk/` architectural tier | `sle.hpp` and `fischlin.hpp` under `proofs/`. | There is one SLE-NIZK construction here; another layer does not clarify the dependency. |
| A backend plugin/registry framework | One selected and validated group backend. | Multiple interchangeable backends are not a project requirement. |
| A mandatory benchmark framework | Add a small benchmark executable after the scheme works, if measurements are useful. | Benchmarking is useful but not a prerequisite for a faithful implementation. |
| A file for every small helper/type | Keep related implementation details together until a file has a real reason to split. | Mathematical traceability comes from references and tests, not file count. |

**Do not remove the mathematical components in order to remove the abstractions.** Pedersen commitments, the three hash interfaces, the PHF evaluation, all four Sigma-protocol roles (`Sigma_os`, `Sigma_dl`, `Sigma_phf`, `Sigma_sle`), OR composition, SLE, and Fischlin remain necessary.

### 6.4 Dependency direction

```text
algebra ───────┐
               ├──> primitives ───> proofs ───> scheme ───> public API
encoding ──────┘                                      └────> example
```

The diagram is intentionally simple. `primitives` and the encoding utilities depend on algebraic types; `proofs` depend on algebra and primitives; `scheme` composes the proofs; the public API presents the scheme. No lower-level layer may depend on `scheme`.

The public headers should not expose PHF proof internals, Sigma ephemeral state, Fischlin internals, or backend-specific point representations.

### 6.5 Public API target

The following is an engineering sketch, not paper pseudocode. Names and wrappers can change, but the role split and three-message boundary must remain.

```cpp
namespace tmbsdl {

struct PublicParameters;
struct PublicKey;
class SecretKey;  // owns secret material; controlled copying and erasure

struct SignerFirstMessage;
struct UserMessage;
struct SignerSecondMessage;
struct Signature;

class SignerSession;  // move-only, signer-side ephemeral state
class UserSession;    // move-only, user-side ephemeral state

PublicParameters setup(const SecurityParameters& params);
KeyPair keygen(const PublicParameters& pp, RandomSource& rng);

SignerStartResult signer_start(
    const PublicParameters& pp,
    const SecretKey& sk,
    const CommonInfo& info,
    RandomSource& rng);

UserStartResult user_respond(
    const PublicParameters& pp,
    const PublicKey& pk,
    const CommonInfo& info,
    const Message& msg,
    const SignerFirstMessage& first,
    RandomSource& rng);

SignerSecondMessage signer_finish(
    const UserMessage& user_msg,
    SignerSession&& session);

Signature user_finalize(
    const SignerSecondMessage& second,
    UserSession&& session);

bool verify(
    const PublicParameters& pp,
    const PublicKey& pk,
    const CommonInfo& info,
    const Message& msg,
    const Signature& signature);

} // namespace tmbsdl
```

API notes:

- These operations map to `Setup`, `KeyGen`, `Sign1`, `U1`, `Sign2`, `U2`, and `Ver`.
- Do not collapse the two parties into one `issue_signature()` operation as the only API. The message and session boundary is part of the protocol.
- `SignerSession` and `UserSession` should be move-only and session-scoped. Their state must not be reused, serialized, or copied accidentally.
- Secret scalars and nonce state need controlled lifetimes and explicit zeroization. Ordinary C++ destructors and `std::vector` do not guarantee secure erasure. Use a reviewed zeroization primitive and minimize secret copies.
- Use production CSPRNG-backed randomness. Tests may inject deterministic randomness, but deterministic fixtures must never become production defaults.
- Keep message and signature types independent of the concrete backend's internal representation. Serialization uses canonical encodings.

## 7. Parameters, backend, and hash instantiation

### 7.1 What the paper fixes

- A prime-order group generated by `GGen`, with order `p` and additive notation.
- `n=ceil(log2 p)` for the bit decomposition in the PHF proof.
- `G1`, `G2`, `G3`, and `H` sampled from the group; `V` sampled nonzero in setup.
- Security parameter `lambda` and randomized-Fischlin parameter tuple `(k,b,r,t)` satisfying Lemma 5.2.
- Three independent random-oracle interfaces in the ROM.

### 7.2 Concrete example in the paper

For `lambda=128` and `log2(p)=256`, the paper gives `r=8` and `b=16` as an example aiming at 128-bit security while ignoring some loss factors. It estimates approximately **58 KB of signer communication** and **43 KB signature size** for that example.

These are paper estimates, not measurements from an implementation. The transform parameters must satisfy the full conditions in Lemma 5.2. Do not infer that `r=8,b=16` alone specifies the complete tuple `(k,b,r,t)`.

### 7.3 Backend choice remains open

The paper specifies a black-box prime-order group; it does not mandate Ristretto255, Ed25519, secp256k1, or a particular curve. Ristretto255 was previously considered as a possible engineering candidate, not as a paper requirement.

Before selecting a backend, document and verify:

1. Exact prime subgroup order and scalar arithmetic modulo `p`.
2. Group addition, scalar multiplication, identity, and equality semantics.
3. Canonical point encoding and strict decoding.
4. Generation of appropriately distributed random group elements, including non-identity `V`.
5. A compatible hash-to-group procedure for `H_pb(info)` producing `n+1` group elements with the intended distribution.
6. Constant-time behavior of secret-scalar operations to the extent claimed by the chosen library.
7. The library API and version guarantees for every operation actually used.

Do not assume Ed25519 and Ristretto APIs are interchangeable. Do not claim that libsodium or OpenSSL supplies a needed scalar or hash-to-group primitive until the current official documentation and actual API behavior have been checked. If a backend cannot realize the paper's group and oracle interfaces without changing distributions or assumptions, it is not compatible by default.

Choose one backend after this review. Do not design a plugin architecture for hypothetical future backends.

### 7.4 Hash instantiation remains open

The paper models `H`, `H_pb`, and `H_sle` as independent random oracles. A concrete implementation must choose hash and output-derivation procedures for each output space. Document and review:

- unbiased scalar sampling in `Z_p` and nonzero scalar sampling in `Z_p^×`;
- hash-to-group output distribution for `G^(n+1)`;
- byte-level domain separation and tuple encoding;
- Fischlin's `b`-bit oracle output and exact bit-ordering/counter encoding.

No hash family, domain label, serialization format, or scalar-reduction method is fixed by this map. Resolve these choices before implementing the concrete oracle adapters.

---

## 8. Implementation milestones

The earlier fine-grained sequence can be grouped into six milestones. This changes project management, not the order required by technical dependencies.

### Milestone 1 - Source ledger and foundation

**Work:**

- Establish the build with CMake and C++17.
- Implement the minimal scalar/group interface and one backend candidate after the compatibility review.
- Add secure production randomness and a test-only deterministic source.
- Record the exact notation, dimensions, and source references for Eqs. (1)-(13) and Figs. 4-10.

**Done when:**

- Scalar arithmetic, group identity, addition/negation, scalar multiplication, equality, canonical encoding/decoding, and range validation are tested.
- Backend compatibility assumptions are documented.
- Every planned protocol function has a paper reference; no formula has been inferred from a generic Schnorr pattern.

### Milestone 2 - Cryptographic primitives

**Work:**

- Implement separate typed adapters for `H`, `H_pb`, and `H_sle`.
- Implement the canonical encoding those adapters use.
- Implement the scalar/vector Pedersen operations required by the paper.
- Implement multi-generator PHF key representation and evaluation.

**Done when:**

- Test fixtures reproduce deterministically.
- Production randomness is CSPRNG-backed.
- Encodings are canonical and unambiguous.
- Each oracle has documented input/output spaces and domain separation.
- Pedersen openings and PHF evaluation match the paper's equations.
- `TrapGen`/`TrapEval` are not exposed as online scheme operations.

### Milestone 3 - Blindable Sigma protocols

**Work:**

- Reproduce `Sigma_os` and `Sigma_dl` from Figs. 4-5.
- Reproduce specialized `Sigma_phf` from Eqs. (4)-(10) and Figs. 6-7, including the extended relation, polynomial bitness check, blinding, and translation.

**Done when:**

- Completeness and invalid-transcript tests pass.
- OS additive and DL multiplicative challenge transforms remain distinct.
- PHF dimensions, coefficient order, nonzero checks, blinded-proof validity, and statement/nonce/response translation match the paper.
- Three-fork extraction fixtures reflect Lemma 4.3. This is the highest-risk implementation milestone.

### Milestone 4 - Proof composition and SLE NIZK

**Work:**

- Compose `Sigma_dl` and `Sigma_phf` using the specified OR construction.
- Implement `R_sle`, `Phi_sle`, `Sigma_sle`, and the randomized Fischlin transform.
- Derive a complete parameter tuple satisfying Lemma 5.2.

**Done when:**

- OR challenge splitting and transcript validity are tested.
- The SLE relation and map match Eqs. (11)-(13).
- Fischlin proof completeness and supported extractor fixtures pass.
- The code and documentation do not claim that these tests prove SLE security.

### Milestone 5 - Complete `BS_phf` protocol

**Work:**

- Implement `Setup`, `KeyGen`, `Sign1`, `U1`, `Sign2`, `U2`, and `Ver` from Figs. 9-10.
- Maintain separate signer/user session state.

**Done when:**

- Three-message issuance and local user finalization produce a signature accepted by verification.
- Fiat-Shamir challenge inputs and tuple order exactly match the paper.
- Malformed, modified, cross-session, and replayed state is rejected or handled exactly as the API contract specifies.

### Milestone 6 - Validation and reproducibility

**Work:**

- Complete the test matrix in Section 9.
- Record test vectors, paper-to-code references, parameter set, build environment, performance measurements, and limitations.
- Add a small benchmark executable only if measuring the implementation is part of the immediate project goal.

**Done when:**

- A clean checkout builds and all tests pass.
- The example works.
- Test vectors and measurements are reproducible.
- Any reported timing/size numbers are clearly identified as measurements, not copied from the paper.

### Paper-fidelity rule

**No guessed protocol formulas and no silent substitution.** Do not replace the proof system, group, hash, parameter, challenge space, encoding, or security notion. Record every discrepancy and resolve it against the paper or author clarification before merging protocol code.

## 9. Verification and test matrix

These tests exercise the paper's algebra and protocol behavior. They are not formal security proofs.

| Layer | Test | Expected result | Paper reference |
|---|---|---|---|
| Algebra | Scalar arithmetic, zero/nonzero checks, field boundaries | Correct arithmetic modulo `p`; reject noncanonical or out-of-range encodings. | Section 3.1; group setup. |
| Algebra | Group addition, scalar multiplication, identity, equality | Algebraic relations hold for generated fixtures. | Section 3.1; black-box group model. |
| Encoding | Point/scalar encode-decode round trips | Canonical representation only; malformed encodings rejected. | Backend decision record. |
| RNG | Production RNG and test-only deterministic fixture | Production defaults to CSPRNG; test vectors reproduce only with test fixture. | `Init` algorithms in Figs. 4-8. |
| Hash | `H` output pair and nonzero second component | Correct output types and canonical tuple binding. | Fig. 9; `Ver`. |
| Hash | `H_pb` output length and group validity | Exactly `n+1` valid group elements. | Figs. 9-10; PHF setup. |
| Hash | `H_sle` bit output and Fischlin counters | Correct `b`-bit representation and counter encoding. | Section 5.1; Lemma 5.2. |
| Commitment | `C_rnd` opens to `(alpha1,alpha2,gamma)` | Commitment equation is satisfied. | Eqs. (11), (13); Fig. 10. |
| Commitment | PHF scalar/vector commitments | Openings and homomorphic combinations satisfy PHF proof equations. | Eqs. (5)-(6); Fig. 6. |
| `Sigma_os` | Honest proof and verifier | Accepts; altered statement, challenge, or response rejects. | Eq. (2); Fig. 4. |
| `Sigma_os` | Blind/unblind transcript validity | Blinded transcript remains valid; inverse challenge transform restores the original challenge. | Fig. 4; Lemma 4.2. |
| `Sigma_dl` | Honest proof and verifier | Accepts; invalid transcript rejects. | Eq. (3); Fig. 5. |
| `Sigma_dl` | Multiplicative challenge blind/unblind | Validity preserved for nonzero challenges. | Fig. 5; Lemma 4.1. |
| `Sigma_phf` | Honest relation and proof verification | All PHF rows and polynomial-commitment identity pass. | Eqs. (4)-(6); Fig. 6. |
| `Sigma_phf` | Bitness check | A non-bit `mu` fixture cannot pass the full verifier relation. | Fig. 6; Lemma 4.3. |
| `Sigma_phf` | Blinded transcript | Blinded response components and polynomial-commitment equation verify. | Fig. 6; Eq. (8). |
| `Sigma_phf` | Statement/nonce/response translation | Translated transcript verifies against translated statement. | Eqs. (7), (9), (10); Fig. 7. |
| `Sigma_phf` | Three-fork extraction fixture | Three valid same-nonce transcripts with pairwise distinct challenges support the paper's 3-special-sound extraction argument. | Lemma 4.3, pp. 20-21. |
| OR composition | DL/PHF challenge split | `c_or = c_dl*c_phf`; composition and blinding commute as required. | Lemma 4.4; Figs. 9-10. |
| SLE relation | Witness and linear-map consistency | `R_sle` witness satisfies Eq. (11); map agrees with Eq. (13). | Eqs. (11)-(13); Fig. 8. |
| SLE relation | Relaxed zero-map witness fixtures | Distinguish `R_sle` from `R_zero`; account for the defined relaxed relation. | Eq. (12); Lemma 5.1. |
| Fischlin NIZK | Honest prove/verify | Accepts with configured completeness error. | Lemma 5.2; Theorem 5.3. |
| Protocol | Complete signing round trip | `Ver(pp,pk,info,msg,sigma)=1`. | Figs. 9-10; Theorem 5.3. |
| Protocol | Tamper with `msg`, `info`, public key, signature component, proof, or challenge | Verification rejects. | Fig. 9; Theorem 5.3. |
| Protocol | Malformed encodings, wrong vector lengths, zero PHF challenge | Reject safely without out-of-bounds access or undefined behavior. | Figs. 6, 9, 10. |
| Protocol | Concurrent/interleaved sessions | No state or randomness crosses session boundaries. | Fig. 1; Section 1 security discussion. |
| Protocol | Reuse/replay of session state | Prevent accidental repeated use of consumed role state; behavior is explicit and tested. | Scheme API and OMSUF threat model. |
| Performance | End-to-end and selected component timing | Reproducible measurements, clearly separated from paper estimates. | Section 5.2, pp. 28-29. |

### What these tests do not establish

- They do not prove 2- or 3-special soundness for all statements and transcripts.
- They do not prove statistical hiding, commitment binding, blindness, OMSUF, or SLE security.
- They do not prove constant-time behavior or the absence of cache, timing, or power leakage.
- They do not validate the random-oracle model or the paper's reductions.


## 10. Risks and open decisions

| ID | Issue | Impact | Why it matters | Resolution |
|---|---|---|---|---|
| R1 | Concrete prime-order group backend | **High - blocks protocol implementation** | The paper intentionally abstracts `GGen` and requires black-box group operations. The backend must also support the required `H_pb` mapping and scalar field. | Prepare a compatibility report for a candidate group/library; verify official documentation and concrete API semantics before committing. |
| R2 | `H_pb` hash-to-group instantiation | **High - blocks PHF protocol** | `H_pb` outputs `G^(n+1)`; hash-to-scalar is insufficient. | Select and document a compatible hash-to-group construction/oracle adapter with the required distribution and domain encoding. |
| R3 | `H` and `H_sle` concrete adapters | **High** | They have different output types and protocol uses; incorrect encoding or reduction changes the construction. | Specify scalar-pair generation, nonzero sampling, Fischlin bit/counter formatting, and domain separation. |
| R4 | Fischlin parameters `(k,b,r,t)` | **High - blocks NIZK** | Lemma 5.2 imposes coupled conditions; the paper's example calls out `r=8,b=16` while ignoring some losses. | Derive a complete tuple from Lemma 5.2 for the chosen `p`, `lambda`, and oracle-query limits; record the arithmetic. |
| R5 | Overloaded `beta` notation in PHF proof | **Resolved with naming discipline** | `beta` is a scalar witness coordinate in Eqs. (4)-(5), while the proof also uses `beta` for a vector offset `z_mu-c_phf*mu`. | Use distinct code names such as `phf_witness_beta` and `mu_response_offset`. |
| R6 | Earlier concern about PHF beta extraction | **Resolved** | Lemma 4.3's PHF proof is 3-special sound. It uses three transcripts with the same nonce and distinct challenges; the vector offset is invariant, and the polynomial coefficient forces `mu_i(mu_i-1)=0`. This is not the SLE extractor. | Implement the paper's PHF relation and three-fork fixture exactly; review Lemma 4.3 before coding. |
| R7 | PHF dimensions and coefficient order | **High** | `n=ceil(log2 p)`; witness, response, nonce, and commitment vectors have different lengths. Incorrect indexing is a correctness risk. | Use named types and explicit vector lengths; transcribe Fig. 6/7 with index comments and per-block tests. |
| R8 | OR composition challenge semantics | **High** | `Sigma_dl` and `Sigma_phf` use multiplicative challenges in `Z_p^×`; `Sigma_os` uses additive `Z_p`. | Keep challenge types and operations distinct; test Lemma 4.4 and the product split in `Sign2`, `U1`, `U2`, and `Ver`. |
| R9 | Constant-time and secure erasure properties | **High** | Secret keys, nonce state, and scalar operations must not leak; C++ RAII alone does not wipe memory. | Review backend guarantees; use explicit zeroization and minimize copies; do not make unsupported constant-time claims. |
| R10 | No matching public reference implementation found in the initial search | **Medium** | The initial search did not find a directly corresponding public implementation. This does not prove no private, unindexed, or differently named implementation exists. | Recheck authors' official pages and repositories before making novelty claims. Do not claim "first implementation" based only on the search. |
| R11 | Formal security proof reproduction | **Medium** | Sections 6-8 are long proofs and are not equivalent to a test suite. | Maintain a security-claims checklist and cite the theorem/lemma supporting each claim in the README. |
| R12 | Serialized protocol format | **Medium** | The paper specifies mathematical tuples, not necessarily an interoperable binary wire format. | Define a canonical, versioned serialization as an engineering choice; label it as an implementation format, not a paper requirement. |

### PHF beta-extraction issue: exact resolution

The PHF witness in Eq. (4) includes a **scalar** coordinate named `beta`, used in the final row of the PHF relation in Eq. (5) and in the PHF response/translation algorithms. Separately, the proof of Lemma 4.3 uses the same Greek letter for a **vector** offset formed from the bit-decomposition response (written as `z_mu-c_phf*mu`). It proves that this offset is equal across three valid transcripts with the same first message and pairwise distinct challenges, unless the extractor can compute the discrete logarithm of `V`. With that invariant, the polynomial argument yields `mu_i(mu_i-1)=0`, so each coordinate is a bit.

The earlier "where does beta come from?" concern is therefore a notation/summary issue, not a missing step in the paper. The PHF soundness property is **3-special soundness** (Lemma 4.3), not ordinary 2-special soundness. The separate SLE extractor applies to `Pi_sle` and extracts an `R_sle` / relaxed `R_zero` witness; it does not extract the PHF beta coordinate. Use separate names and separate proof logic.

---

## 11. Implementation readiness checklist

### Verified from the paper

- [x] Correct paper identity and version: ePrint 2026/2309, version 2026-11-12.
- [x] Full 62-page PDF inspected, including Appendices A-C.
- [x] Complete scheme API and message flow identified (Figs. 9-10).
- [x] Three distinct hash interfaces and output spaces identified.
- [x] Pedersen commitments confirmed and their scheme uses identified.
- [x] `Sigma_os`, `Sigma_dl`, `Sigma_phf`, OR composition, `Sigma_sle`, and randomized Fischlin roles identified.
- [x] Numbered equations (1)-(13) mapped to implementation components.
- [x] PHF beta notation and 3-special-sound extraction issue resolved.
- [x] Formal claims and security-proof sections identified.

### Still open before full protocol implementation

- [ ] Choose and document a concrete group backend compatible with the prime-order black-box model.
- [ ] Verify canonical scalar/point encoding and required arithmetic APIs.
- [ ] Specify and test `H_pb` hash-to-group generation for `G^(n+1)`.
- [ ] Specify `H` scalar-pair generation and `H_sle` Fischlin-oracle instantiation.
- [ ] Select a complete valid `(k,b,r,t)` parameter set from Lemma 5.2 for the target security/query bounds.
- [ ] Transcribe Eqs. (1)-(13) and Figs. 4-10 into implementation tasks with independent review.
- [ ] Complete primitive and proof tests before wiring the whole scheme.

### Rule for every implementation change

Any change to protocol code must identify:

1. the exact paper algorithm, equation, figure, or lemma;
2. the corresponding code function;
3. the test covering that relation; and
4. any engineering deviation from the paper.

Unreferenced protocol algebra is a stop-ship issue.

## 12. Source references

Primary source (all page references in this map refer to this version):

- Chairattana-Apirom, R., Reichle, M., & Tessaro, S. *Three-Move Blind Signatures from DL*. IACR ePrint 2026/2309, version 2026-11-12. <https://opencryptology.org/2026/2309.pdf>
- Official paper record and version metadata: <https://opencryptology.org/2026/2309>
