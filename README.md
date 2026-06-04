# THE PARALLEL LOTTERY PROBLEM

## China's Hardware Bets, the Western Substrate They Inherited, and the Structural Gap Neither Has Closed

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 4, 2026**

---

> *"The data was curved. The substrate was flat. The optimizer was charged with moving through the former on the geometry of the latter. The bill has been paid in steps. The reversal compounds in the opposite direction."*
> — Eric Ren, 2026

> *"Computing power utilization has doubled."*
> — BYD, Xuanji A3 launch, May 28, 2026

> *"Companies on the VLA path think that language models like those developed by OpenAI have already mastered vast online information. Huawei won't follow that path."*
> — Richard Jin, Huawei Intelligent Automotive Solutions, Beijing Auto Show, April 2026

> *"Hardware has historically not been a neutral background element of modern deep learning: hardware shapes the research questions that appear viable, and which solutions are pursued."*
> — Sara Hooker, The Hardware Lottery, CACM 2020

> *"A reliable way to make people believe in falsehoods is frequent repetition, because familiarity is not easily distinguished from truth."*
> — Daniel Kahneman, Thinking Fast and Slow, 2011

---

## The Argument in One Paragraph

The Western AI infrastructure stack was built through five hardware-software co-design decisions — made in 1985, 1986, and 2017, with ceilings arriving in 2028 and 2025–2026 — that selected the wrong arithmetic substrate, the wrong optimizer geometry, and the wrong measurement benchmark for a stack now consuming capital at $630–700 billion annually against a demand curve not yet at scale. China did not run those lotteries. China inherited their results. What China ran instead is a different set of five lotteries — in automotive silicon, architecture philosophy, national V2X infrastructure, regulatory certification, and insurance liability — structurally distinct from Western lotteries in their timing, sequencing, sunk-cost profile, and available degrees of freedom. Both lottery systems share one open problem: the hardware primitive that closes the gap between a software confidence score and a certified convergence signal has not been fabricated by either system. The settlement gap is the same gap at both ends of the Pacific. The lotteries that produced it are not.

---

## Contents

1. [The Western Compound — What China Inherited](#i-the-western-compound)
2. [China's Five Hardware Lotteries](#ii-chinas-five-hardware-lotteries)
3. [The Structural Asymmetry Between Two Lottery Systems](#iii-the-structural-asymmetry)
4. [The Settlement Gap as a Shared Lottery Failure](#iv-the-settlement-gap)
5. [The CORDIC Convergence — The Arithmetic Reversal Both Systems Need](#v-the-cordic-convergence)
6. [The V2X Research Frontier and the Collective Intelligence Inversion](#vi-the-v2x-frontier)
7. [SOTA Research Map — June 2026](#vii-sota-research-map)
8. [The Compound Structures, Globally](#viii-the-compound-structures)
9. [Falsifiable Predictions](#ix-falsifiable-predictions)
10. [Open Problems — Both Systems](#x-open-problems)
11. [The Irreducible Difference](#xi-the-irreducible-difference)
12. [Primary Sources](#primary-sources)

---

## I. The Western Compound — What China Inherited

Five hardware-software co-design decisions built the Western AI infrastructure stack. Each lottery was won on hardware co-fitness, not geometric correctness. Each compounded the next.

| Lottery | Year | Decision | What Won | Cost Already Running |
|---------|------|----------|----------|----------------------|
| Arithmetic | 1985 | IEEE 754 over CORDIC | Co-fitness with scientific computing workloads | 2–10× energy overhead on iterative ops (Luo et al., IEEE TVLSI 2019) |
| Optimization | 1986 | Euclidean GD over natural gradient | O(N) tractability on 1986 hardware | 50× excess training steps; 25-year stepwise recovery of Amari's 1998 result |
| Silicon | 2017 | Transformer + TPU v2 co-design | Near-peak GEMM utilization on systolic arrays | Geometric lock-in of entire benchmark infrastructure |
| Biology Compute | 2028 | GEMM for pair-tensor/SE(3)/diffusion workloads | Nothing won; ceiling being hit now | $490B projected annual structural waste |
| Geometry | 2025–26 | Euclidean embeddings on measured-hyperbolic space | Benchmark fluency on flat instruments | 40× parameter overhead on hierarchical data; systematic retrieval failure |

The Geometry Lottery's cost is not hypothetical. Robinson, Dey & Sweet (2024) applied differential geometry instruments directly to production large language models and measured significantly negative Ricci curvature throughout the token embedding space — substantially, consistently, unambiguously negative (arXiv:2410.08993). The 2025 follow-on extended the measurement across model families and scales (arXiv:2504.01002), with identical findings. He and colleagues (2025) confirmed the consequence at scale: billion-parameter language models trained in hyperbolic space consistently outperform matched Euclidean baselines on MMLU and ARC-Challenging — the field's own standard benchmarks — using the field's own evaluation instruments (arXiv:2505.24722, NeurIPS 2025).

These results carry no national passport. Baidu ERNIE, Alibaba Tongyi Qianwen, ByteDance Doubao, every Chinese large-scale language model built on the Transformer architecture is computing over the same curved substrate with the same flat-geometry operations. The Western compound's geometric cost is the AI industry's cost. China's hyperscaler training infrastructure pays the same bill.

**China did not run the five Western lotteries. It adopted their results.** The compound cost — 2–10× energy overhead, 50× optimizer overhead, geometric mismatch at trillion-parameter scale — is not a Western-only liability. It is a shared inherited liability. The degree of freedom to have made different choices does not exist in China's large-scale training infrastructure. It exists, structurally and demonstrably, in China's automotive silicon design cycles, architectural philosophy choices, and national infrastructure programs.

---

## II. China's Five Hardware Lotteries

The lotteries China ran are not translations of Western lotteries into Chinese. They are structurally different bets, made in different domains, at different moments, with different sunk-cost profiles and different relationships to the convergence problem neither system has solved.

---

### Lottery C1 — The Adoption Lottery (2015–2022)

The first lottery China ran was the decision not to run a lottery at all. When China built its AI training infrastructure between 2015 and 2022, NVIDIA's H100/A100 ecosystem and the Transformer architecture were already the dominant substrate. Baidu, Alibaba, Tencent, ByteDance, and Huawei built against what existed. This is not the same as running the 1985 arithmetic lottery or the 2017 silicon lottery from a position of genuine choice. It is accepting those lotteries' results as boundary conditions.

The consequence has two faces. The cost face: China inherited the Western geometric compound without having run the original decisions. The psychological face: the loss aversion that stabilizes Western commitment to the compound — $7.6 trillion in projected cumulative infrastructure expenditure (Goldman Sachs, 2026), $630–700 billion in 2026 alone, $100 billion in bonds issued in the first months of 2026 against a demand curve not yet at scale — is not symmetrically operative in China. Chinese hyperscalers deployed the same infrastructure but for a shorter time, against a smaller capital base denominated in these specific commitments, without the same depth of sunk-cost psychology stabilizing their attachment to the geometric error.

The adoption lottery's compound cost is the Western compound cost. The psychological architecture that stabilizes the West's inability to revise is not a Chinese import.

---

### Lottery C2 — The Automotive Bandwidth Lottery (2022–2026)

Between 2022 and 2026, every major Chinese automotive OEM ran the same hardware lottery at the chip level: bet on advanced-node silicon and memory bandwidth as the primary competitive axis in autonomous driving. BYD's Xuanji A3 at 273 GB/s on a 4nm process. NIO's Shenji NX9031 at 5nm. Li Auto's Mach 100 at 1,280 TOPS on 5nm. Xpeng's Turing AI at approximately 750 TOPS on 7nm.

This lottery was won on the correct axis for the wrong problem.

Musk stated on April 22, 2026 that HW3's 48 GB/s bandwidth was the specification that retired it — the neural network grew from v12 to v14, the bandwidth did not, and the pipeline became infeasible. BYD's Xuanji A3 at 273 GB/s clears that wall by more than five times. IBM's 2026 study confirmed that the 20% power efficiency improvement BYD claims produces a 3–5% EV range increase — the same constraint axis, measured from different directions, by researchers in different countries on different timescales. China solved Axis 1: bandwidth and power efficiency. China solved the pipeline feasibility problem.

Bandwidth determines whether the inference pipeline can run. It does not determine whether the result converges. An inference pipeline running on 273 GB/s bandwidth produces a floating-point confidence score with the same architectural property as an inference pipeline running on 48 GB/s bandwidth: a floating-point output of a floating-point network on a die whose intermediate arithmetic varies with temperature, process variation, and thermal stress. The lottery winner — bandwidth and process node — answers "can we run the model?" The question that determines whether autonomous operation can be unsupervised is different: "does the model's output certifiably converge before the irrevocable action commits?"

China won the bandwidth lottery. The bandwidth lottery is not the convergence lottery.

---

### Lottery C3 — The VLA Architecture Lottery (2023–2026)

The third Chinese automotive lottery was the architectural bet on Vision-Language-Action models as the end-to-end framework for autonomous driving. Li Auto's MindVLA-01, Xpeng's end-to-end architecture integrated with the Turing AI chip, Deeproute.ai, Xiaomi, and the majority of China's AD research community committed to VLA — the direct application of the Transformer substrate (Western Lottery 3, 2017) to the automotive action prediction domain.

This is China importing the West's 2017 Silicon Lottery into the automotive domain eight years after the original lottery was won by Google for training infrastructure. The geometric failures of the Euclidean substrate do not disappear when the domain changes from language modeling to driving action prediction. Token embeddings in language models show significantly negative Ricci curvature. The scene representations in VLA models for autonomous driving carry the same geometric structure — hierarchical, curved, non-Euclidean — over the same flat-geometry operations. VLA inherits the Geometry Lottery's cost as a structural property, not an incidental one.

The most consequential fact about China's VLA lottery is that it was explicitly available not to be run.

Richard Jin, CEO of Huawei's automotive division, stated directly at the April 2026 Beijing Auto Show: Huawei won't follow the VLA path. The reason given: the VLA approach imports language model architecture into a domain with different geometric requirements. Huawei's alternative — the WEWA framework (World-Environment-World-Action, or equivalent) — structures the pipeline as a two-stage separation: first, build a certified representation of the scene (the world model); second, plan actions against that representation. The world model is not the action. The action is not the world model. The boundary between them is exactly the location where a convergence primitive would live.

The VLA lottery split China's automotive AD community in 2023–2026. The majority committed to the Transformer substrate's geometric failures in the automotive domain. Huawei preserved the architectural degree of freedom that the majority discarded. The settlement gap — the distance between a software confidence score and a hardware convergence signal — lives at the boundary that VLA collapses and WEWA explicitly preserves.

---

### Lottery C4 — The ASIL-D Certification Lottery (2024–2026)

BYD's Xuanji A3 carries ASIL-D certification — the highest automotive functional safety grade, specifying that a chip's failure behavior is deterministic and bounded. No Western automotive chip in production or near-production has achieved equivalent certification at comparable process node and bandwidth. The certification is a genuine hardware achievement.

It is not the hardware primitive that closes the settlement gap.

ASIL-D certifies that when the hardware fails, the failure mode is safe — the system degrades deterministically rather than producing unsafe outputs at a random failure boundary. A convergence oracle certifies something architecturally different: that the hardware's inference has converged before an irrevocable action commits, under the actual operating conditions of the deployment — thermal stress, process-variation silicon, partial hardware failure, finite-precision arithmetic. The distinction is not marginal. ASIL-D is a safety boundary. The convergence oracle is a settlement signal. These are claims about different properties of the same silicon.

BYD's Full Damage Coverage insurance policy is the financial instrument that closes the liability loop around the ASIL-D/convergence-oracle gap. It states: when the system fails in the space between ASIL-D's safety boundary and an actual convergence guarantee, BYD will pay. The insurance policy is an implicit acknowledgment that the gap exists. It is also the most consequential financial bet on a hardware primitive that has not yet been fabricated by any firm, in any country.

This lottery is uniquely Chinese. No Western OEM has staked commercial insurance liability against an autonomous driving system operating on a software confidence score, at declared L3/L4 scale, without a hardware convergence signal. The financial instrument is new. The hardware gap it is priced against is universal.

---

### Lottery C5 — The V2X Infrastructure Lottery (2025–ongoing)

China's national C-V2X program — operating in the 5.9 GHz band with direct vehicle-to-vehicle and vehicle-to-infrastructure communication — is being deployed as national policy, not product feature. This is the most structurally distinctive Chinese lottery: a bet that real-time collective perception at the Fisher-information-optimal 38% collective allocation will reach commercial-scale safety improvements when vehicle penetration crosses the threshold at which V2X transforms the risk profile from "serious traffic accidents" to "residual hypothetical risk."

V2X-UniPool (arXiv:2506.02580, June 2026) advances the technical frontier of this bet with a unified multimodal V2X perception system using dual-query Retrieval-Augmented Generation. Key result: V2X transmission cost reduced by over 99.9% compared to prior cooperative perception frameworks, while enabling zero-shot vehicle-side models — with no prior exposure to a given intersection, weather condition, or traffic configuration — to achieve state-of-the-art motion planning through V2X-extended scene context. The 99.9% transmission cost reduction removes the principal technical objection to real-time collective perception at national infrastructure scale.

Tesla's architecture allocates approximately 100% to individual perception — no real-time V2X, no Cooperative Perception Messages at 30ms latency, no Collective Awareness Messages from neighboring vehicles. Fleet learning is collective at training timescale (hours to days from incident to model update), not inference timescale. The Cybercab operating in Austin is not receiving what the vehicle ahead knows. It is inferring, from its own cameras, what it thinks the vehicle ahead might do.

China's national V2X infrastructure program is building toward the 38% collective allocation the Fisher-information optimum requires. V2X-UniPool shows the research path to reaching that allocation at near-zero transmission overhead. This is the collective perception dimension of the φ-equilibrium. It is not the convergence dimension. V2X-UniPool extends what the ego vehicle can represent — it extends col(F), the range of perceivable scene information. It does not certify that the ego vehicle's inference converges before it commits — it does not address ker(F), the null space of what can be certified before action.

The V2X lottery wins on collective perception. The convergence lottery is still open.

---

## III. The Structural Asymmetry Between Two Lottery Systems

Western and Chinese hardware lotteries differ in four structural properties that determine their compound dynamics, available exit paths, and the psychology that stabilizes each system's commitment.

### 3.1 Sequencing and Path Dependence

Western lotteries are sequentially path-dependent: the 1985 arithmetic lottery created the hardware ecosystem against which the 1986 optimization lottery was computationally reasonable; the 1986 optimization lottery created the training infrastructure against which the 2017 silicon lottery was architecturally natural; the 2017 silicon lottery created the benchmark infrastructure against which geometric alternatives appear marginal; the benchmark infrastructure created the capital allocation; the capital allocation created the loss aversion that makes revision psychologically prohibitive at the scale now in play.

Each Western lottery result is the next lottery's constraint. The chain runs forward from 1985 with compounding inevitability.

China's lotteries are not sequentially path-dependent in the same structure. They were run in parallel, in domains the West had not addressed in the same way (automotive silicon, national V2X infrastructure), or at different moments in the technology cycle (VLA adoption in 2023 vs. VLA origination in 2017 in training infrastructure). The Chinese compound is a portfolio of independent bets, some inherited (Western arithmetic substrate), some original (ASIL-D certification, insurance liability), some inverted (V2X vs. individual sensing, WEWA vs. VLA).

A portfolio can be audited lottery by lottery. A chain must be revised at its earliest link to affect all subsequent links. This is the most consequential structural difference between the two systems.

### 3.2 Sunk-Cost Asymmetry

The Western compound is stabilized by specific numbers. Projected cumulative AI infrastructure expenditure through 2031: $7.6 trillion (Goldman Sachs, 2026). Hyperscaler CapEx in 2026 alone: $630–700 billion, exceeding Sweden's GDP. Bonds issued by major technology companies in the first months of 2026 to fund construction against a demand curve not yet at scale: over $100 billion. Meta's free cash flow collapsed 95% in a single year — from $26 billion in Q1 2025 to $1.2 billion in Q1 2026 — as capital expenditure outpaced the returns the committed geometry can deliver.

Prospect Theory (Kahneman & Tversky, 1979) establishes that losses are weighted approximately twice as heavily as equivalent gains. The subjective cost of acknowledging that the committed geometry is wrong — recognizing losses of time, reputation, and capital against this specific set of numbers — exceeds the subjective benefit of revision even when objective analysis favors revision by a wide margin. This is not irrationality. It is the predicted output of human psychology operating at the scale of numbers that make the committed answer feel necessary.

China's training infrastructure capital is substantial. It is not at this scale of commitment in the relevant time window. More importantly, China's most distinctive lotteries — automotive silicon, V2X infrastructure, ASIL-D certification, insurance liability — were run recently, with sunk costs that are smaller in absolute magnitude and of different character than the Western training infrastructure bets. The loss aversion that prevents Western hyperscaler revision from the top of the stack does not operate symmetrically on a V2X infrastructure bet that has not yet reached the penetration threshold where the bet's outcome is determined.

### 3.3 Available Degrees of Freedom

The West has fewer remaining degrees of freedom on the geometry question than China has on the automotive silicon question. For a Western hyperscaler revising its arithmetic substrate, the required simultaneous revisions span: training infrastructure, benchmark suite, optimizer implementation, hardware supply chain, and business projections built against current ROI estimates. The degrees of freedom are collectively constrained by the chain's structure.

China's automotive silicon stack was not built against the 1985 arithmetic lottery in the way that Western training infrastructure was. BYD's Xuanji A3 is a custom 4nm chip — the arithmetic substrate is a design choice at each new tape-out, not a four-decade legacy. The Xuanji A4 design brief has not been locked. China's C-V2X infrastructure has not yet reached the penetration threshold that locks specific protocol choices. Huawei's WEWA framework has explicitly preserved the architectural degree of freedom to add a convergence primitive at the world-model/action boundary.

Huawei exercised the degree of freedom the VLA majority did not: the freedom to reject the Transformer substrate's application to automotive action prediction in 2023, with explicit awareness that the alternative was available. The VLA majority's failure to exercise the same freedom is the Chinese lottery system's closest analog to the Western process of confirming the committed answer through the behavior it generates — choosing the familiar substrate because its answer arrives fast, with confidence, and with the fluency of the field's existing benchmark infrastructure.

### 3.4 The Regulatory Lottery — No Western Equivalent

The most structurally distinctive Chinese lottery has no Western analog: the commercial certification of Level 3 autonomous driving on a software confidence score, without a hardware convergence signal, at national scale.

China's Ministry of Industry and Information Technology, alongside seven other ministries, issued its Work Plan for Stabilizing Automobile Industry Growth in September 2025, explicitly including conditional approval for L3 production access. Huawei ADS 4 targets commercial highway L3 in Q4 2026. BYD's Xuanji A3 natively supports L3 and L4 in silicon. The Chinese regulatory framework accepted the actuarial bet that L3 on a software confidence score is manageable at highway scale.

The United States did not run this lottery. Tesla's FSD is classified as SAE Level 2 — the same category as basic lane-centering and adaptive cruise control. The Cybercab bypassed NHTSA's 2,500-vehicle exemption cap through self-certification; the 20-vehicle Austin deployment is geofenced. The "Supervised" qualifier is the legal expression of US regulatory unwillingness to certify the bet. Class action suits active in the US, China, Australia, and Europe. A Florida jury awarded $243 million to the family of a crash victim on the specific argument of the gap between what Tesla promised and what it delivers.

Both regulatory postures are responses to the same missing hardware primitive. China's L3 commercial certification on a software confidence score is the same bet as Tesla's FSD at 86% floating-point confidence. The regulatory asymmetry is not a technological claim about relative safety. It is a national willingness to run the lottery at commercial scale before the convergence oracle exists.

The actuarial audit of this lottery begins Q4 2026, when Huawei ADS 4 deploys at highway L3. The financial audit is already running: BYD's Full Damage Coverage is the first commercial-scale instrument pricing the gap whose hardware solution has not been fabricated.

---

## IV. The Settlement Gap as a Shared Lottery Failure

Every production and near-production chip in the global autonomous driving and aerospace semiconductor landscape fails the same axis: Axis 3, convergence-native arithmetic.

The settlement gap is the architectural distance between two claims about the same silicon:

> **Claim 1 (currently available everywhere):** At confidence score *C* — floating-point, temperature-dependent, process-variation-sensitive — the system recommends action *A*.

> **Claim 2 (not fabricated anywhere):** Before action *A* commits irrevocably, the hardware certifies in silicon that the inference producing recommendation *A* has converged under the actual operating conditions of this deployment: this temperature, this die, this power supply state, this process-variation instance.

The three-axis audit, globally:

| Chip | Axis 1 (Bandwidth/Power) | Axis 2 (Safety/Radiation) | Axis 3 (Convergence-native) | Verdict |
|------|--------------------------|--------------------------|----------------------------|---------|
| BYD Xuanji A3 (×3) | **PASS** — 273 GB/s, ASIL-D, 20% power reduction, mass production | **PASS** — ASIL-D, highest automotive grade | **FAIL** — ASIL-D certifies failure mode, not inference convergence | L3/L4 claim; software settlement only |
| Tesla AI4/HW4 | **PASS** — 384 GB/s, ~160W | Partial | **FAIL** | ~20 robotaxis; supervised; geofenced |
| Tesla AI5 | **FAIL** — 700–800W exceeds vehicle thermal budget | Partial | **FAIL** | 0 in vehicles; design concessions acknowledged |
| HW3 (retired) | **FAIL** — 48 GB/s; 1/8 of AI4 | Not disclosed | **FAIL** | Abandoned |
| Huawei Qiankun ADS 4 | Not disclosed | Not disclosed | **FAIL** — WEWA structures the boundary; does not certify it | L3 highway Q4 2026; regulatory accepted |
| NIO Shenji NX9031 | Not disclosed | Not disclosed | **FAIL** | L2+ with world model; fleet learning |
| Li Auto Mach 100 | Not disclosed | Not disclosed | **FAIL** | L3 target Q2 2026 |
| NVIDIA Drive Thor | Not disclosed; high power | No | **FAIL** | Supply only; supervised |
| SpaceX D3 (Intel 18A) | **RISK** — Intel 18A default FP16 likely fails orbital 100 kW/ton budget | Announced; orbital hardening intended | **FAIL** — not specified in design brief | 0 fabricated; specification lock closing |
| Orbital CORDIC (proposed) | **PASS** — multiplier-free primary; sub-watt | **PASS** — CORDIC TMR is deterministic | **PASS** — Contraction Monitor emits CONVERGED in hardware before action commit | 0 fabricated |

The audit is global. The verdict is consistent. Every commercial chip in production or near-production fails Axis 3. The settlement gap is not a Tesla problem, not a China problem, not a SpaceX problem. It is a hardware primitive that the global semiconductor industry — across both lottery systems, across every process node from 14nm to 3nm, across every OEM from BYD to Mobileye — has not yet fabricated.

BYD put money on ASIL-D. ASIL-D certifies the failure is safe. It does not certify the inference converged. The insurance policy is the financial acknowledgment of the gap. The oracle is the hardware closure. These are different things. Only one of them exists.

---

## V. The CORDIC Convergence — The Arithmetic Reversal Both Systems Need

The arithmetic substrate that lost the 1985 lottery is the native substrate for the operations both Western and Chinese AI systems need to run correctly in 2026.

Jack Volder's 1959 CORDIC algorithm (IRE Transactions on Electronic Computers, 1959) computes trigonometric and hyperbolic functions using only shift operations and additions — no multiplications, no floating-point arithmetic — at sixteen times lower silicon area than equivalent floating-point multiplier hardware. This is not historical context. It is the operational description of the arithmetic primitive needed for:

- **Hyperbolic distance computation** on the curved embedding spaces confirmed by Robinson et al. (arXiv:2410.08993) — the geometry the token spaces actually have
- **Fixed-point iteration convergence monitoring** — the native arithmetic of the hardware convergence oracle; CORDIC is the substrate on which a Contraction Monitor can emit CONVERGED deterministically
- **Lorentzian geometry operations** for automotive scene representation — the structure that WEWA's world model needs to represent correctly (Lorentzian = hyperbolic + temporal)
- **Rotary position encodings** in production transformer architectures — RoPE, now dominant in LLaMA-class models and their derivatives

CARMEN (Kumar et al., arXiv:2605.06878, 2026) demonstrates CORDIC-accelerated Riemannian neural network inference at 4.83 TOPS/mm² and 11.67 TOPS/W on standard 28nm CMOS — matching or exceeding 7nm floating-point systems at a fraction of area and power, on geometry-native arithmetic. SYCore (arXiv:2503.11685, 2025) shows 4.64× throughput improvement and 5.02× power reduction from systolic CORDIC arrays on equivalent workloads.

Bérczi & Kiem (arXiv:2605.29151, 2026) establish the deepest current mathematical grounding for CORDIC: CORDIC iterations are isomorphic to the forgetting maps of the moduli space M̄₀,ₙ — the same combinatorial structure governing sequence, cancellation, and convergence. CORDIC is not a computational convenience. It is the arithmetic realization of a fundamental mathematical structure. The 1985 lottery did not lose because CORDIC was wrong. It lost because the 1985 workloads were one-shot floating-point operations for which CORDIC's iterative fixed-point structure was a solution to a problem not yet urgent. The urgency arrived in 2025–2026.

For Chinese automotive silicon specifically: the design brief for BYD Xuanji A4, NIO Shenji (next generation), and Huawei's successor Qiankun silicon will face an explicit choice that the A3 generation did not face as a production decision. CARMEN shows the ASIC-viable path to geometry-native arithmetic on standard CMOS at commercially viable efficiency. The arithmetic lottery can be reversed in Chinese automotive silicon without waiting for the training infrastructure revision that the West's sunk-cost psychology makes psychologically prohibitive at hyperscaler scale.

China's automotive silicon has fewer degrees of freedom consumed by prior arithmetic lottery commitments than Western hyperscaler training infrastructure. The reversal is more available from the Chinese automotive ASIC direction than from any other direction in the current global landscape.

---

## VI. The V2X Research Frontier and the Collective Intelligence Inversion

V2X-UniPool (arXiv:2506.02580, June 2026) resolves the principal technical objection to China's V2X Infrastructure Lottery at precisely the moment China's regulatory framework is preparing to certify commercial L3 at scale.

The key result: a unified multimodal V2X perception framework using dual-query Retrieval-Augmented Generation achieves over 99.9% reduction in V2X transmission cost compared to prior cooperative perception frameworks, while enabling zero-shot vehicle models — with no prior training on a specific intersection, weather condition, or traffic configuration — to reach state-of-the-art motion planning performance through V2X-extended scene context alone.

The structural consequence: the bandwidth and infrastructure-load objections to real-time collective perception at national scale are removed. The φ-equilibrium's 38% collective allocation — the Fisher-information-optimal partition between individual sensing and collective ensemble capacity — becomes reachable at national C-V2X infrastructure scale without the transmission overhead that made real-time collective perception impractical in prior frameworks.

The comparison to Tesla's architecture is not a judgment about design quality. It is a structural observation about what each architecture can access at inference time:

| Architecture | Collective Allocation | Latency | Inference Source |
|-------------|----------------------|---------|------------------|
| Tesla FSD | ~0% collective (fleet learning is training-time, not inference-time) | Ego-frame only | What this vehicle's sensors have captured before this moment |
| Huawei Qiankun + C-V2X | Partial collective via infrastructure | Frame + V2I | Ego + infrastructure data |
| V2X-UniPool | Collective-first, 38%-capable | 30ms CPM | Ego + V2X-extended real-time scene context |
| φ-equilibrium optimum | 62% individual, 38% collective | 30ms | Both, fused |
| SpaceX D3 orbital | 100% individual (forced by physics) | None available | Ego-only; ground control at light-minute delay |

Tesla's 100% individual allocation is not a philosophy. It is a constraint that has become a philosophy. The sensors, the compute, and the neural network are ego-vehicle properties. The Cybercab operating in Austin is not receiving what the vehicle ahead knows. It is inferring, from its own cameras, what it thinks the vehicle ahead might do. V2X-UniPool shows what the architecture would access if the constraint were removed.

What V2X-UniPool does not provide is the convergence oracle. A zero-shot ego vehicle drawing on V2X-extended scene context produces a better-informed floating-point confidence score. The score remains floating-point. The inference remains uncertified before the action commits. V2X-UniPool extends col(F) — the range of what the vehicle can perceive — without addressing ker(F) — the null space of what can be certified before commitment. China's V2X lottery wins on the collective perception dimension and leaves the convergence lottery exactly where it found it.

---

## VII. SOTA Research Map — June 2026

The research frontier has reached quadripartite convergence: China's automotive silicon community (bandwidth and power efficiency), the neuromorphic computing community (power and edge inference), the ASIC efficiency community (CORDIC and Riemannian primitives), and the geometric deep learning community (hyperbolic and Lorentzian architectures) are approaching the same architectural conclusion from four independent directions. The convergence axis — the hardware primitive that closes the settlement gap — remains open in all four directions.

| Paper | Venue | Key Result | Lottery Addressed |
|-------|-------|------------|-------------------|
| Robinson, Dey & Sweet | arXiv:2410.08993 (2024) + arXiv:2504.01002 (2025) | Significantly negative Ricci curvature in production LLM token embedding spaces; confirmed across model families | Western Geometry Lottery — applies to all models including Chinese |
| He et al. (HELM) | arXiv:2505.24722, NeurIPS 2025 | Billion-parameter hyperbolic LLM outperforms Euclidean on MMLU, ARC-Challenging at scale | Geometry Lottery reversal; available equally to Chinese and Western models |
| ILNN | arXiv:2602.23981, ICLR 2026 | Fully intrinsic Lorentz architecture; eliminates all mixed Euclidean operations | Geometry + Arithmetic Lottery reversal; architectural completeness |
| Fast Lorentz NNs | arXiv:2601.21529, Jan 2026 | Norm degradation fix; distance-to-hyperplane computed in 2 CORDIC operations | Geometry-Arithmetic bridge; operationalizes the reversal |
| Kumar et al. (CARMEN) | arXiv:2605.06878, June 2026 | 4.83 TOPS/mm², 11.67 TOPS/W CORDIC-for-AI on 28nm CMOS; ASIC-viable at standard process nodes | Arithmetic Lottery reversal; directly applicable to Chinese automotive ASIC design |
| SYCore | arXiv:2503.11685, Mar 2025 | 4.64× throughput, 5.02× power reduction from systolic CORDIC arrays | Arithmetic Lottery reversal; efficiency proof at array scale |
| Bérczi & Kiem | arXiv:2605.29151, 2026 | CORDIC iterations isomorphic to M̄₀,ₙ forgetting maps; deepest structural mathematical grounding | Mathematical foundation for convergence oracle arithmetic; both lottery systems |
| V2X-UniPool | arXiv:2506.02580, June 2026 | 99.9% V2X transmission cost reduction; zero-shot models reach SOTA via V2X-extended scene context | China's V2X Infrastructure Lottery; removes principal technical objection |
| NeuEdge | arXiv:2602.02439, Feb 2026 | Adaptive SNN + hardware-aware optimization; sub-1W edge inference; 4.7× efficiency gain | Axis 1 power efficiency; China's automotive next axis |
| Safe-NEureka | arXiv:2602.04803, Feb 2026 | Hybrid modular redundant DNN for RISC-V GNC; 24-cycle hardware fault recovery | Axis 2 safety/radiation; orbital and automotive convergence |
| L-GATr | arXiv:2405.14806, NeurIPS 2024 | Lorentz-equivariant Geometric Algebra Transformer; SOTA particle physics (LHC) | Geometric inference primitive; Lorentzian scene representation for WEWA |
| Amari | Neural Computation, 1998 | Natural gradient descent; gradient in curved parameter space behaves as if flat; Fisher-Riemannian curvature proof complete | Optimization Lottery; 25-year recovery still incomplete in production |
| Nickel & Kiela | NIPS 2017 | WordNet hierarchy embeds in 5-dimensional hyperbolic space at 40× fewer parameters than Euclidean equivalent | Geometry Lottery; empirical evidence available 8 years before field acknowledgment |

---

## VIII. The Compound Structures, Globally

**Western compound — a temporal chain:**
```
IEEE 754 arithmetic (1985)
  → Euclidean GD tractability on 1986 hardware
    → Transformer-TPU v2 co-design optimizes for this substrate (2017)
      → Benchmark infrastructure calibrated against committed substrate
        → Capital allocation ($7.6T projected; $630-700B in 2026 alone)
          → Loss aversion prevents revision at trillion-dollar commitment scale
            → IEEE 754 arithmetic confirmed as necessary (compounding forward)
```

The optimizer recovery trajectory is the chain's own evidence: SGD (1951) → Adam (2014) → K-FAC (2015) → Sophia (2023) → Muon (2024) → SOAP (2024) → FAdam (2024). Each step is the partial recovery of the curvature information that Amari proved necessary and sufficient in 1998 — a twenty-five-year stepwise retrieval of a result that was complete before the recovery began, each partial step presented as novel progress. Sophia alone achieved 50% step reduction over Adam via diagonal Hessian preconditioning. The natural gradient that closes the chain requires the full Fisher information matrix. The chain is not closed.

**Chinese compound — a parallel portfolio:**
```
Adoption of Western training substrate (2015-2022)
[inherits Western compound costs without the founding sunk-cost psychology]

  + Automotive Bandwidth Lottery (2022-2026)
  [bandwidth solves pipeline feasibility, not inference settlement]

  + VLA Architecture Lottery (2023-2026)
  [majority imports West's Lottery 3 into automotive; Huawei exits]

  + ASIL-D Certification Lottery (2024-2026)
  [safety boundary ≠ settlement signal; gap acknowledged by insurance pricing]

  + Regulatory L3 Lottery (2025-2026)
  [commercial L3 on software confidence score; actuarial test begins Q4 2026]

  + Insurance Liability Lottery (2026)
  [BYD Full Damage Coverage = financial closure around open hardware gap]

  + V2X Infrastructure Lottery (2025-ongoing)
  [collective perception inversion; 38% allocation path; convergence gap unchanged]
```

The Western compound is a chain: each link creates the next link's constraint, and the chain can only be revised from its earliest link. The Chinese compound is a portfolio: each lottery was run in a different domain, at a different moment, against a different sunk-cost profile. Portfolio lotteries can be audited and revised lottery by lottery, without requiring simultaneous revision of all others.

The cross-lottery interaction that stabilizes both systems: China's VLA majority (Lottery C3) imported the Western geometric compound into the automotive domain. Every VLA-based Chinese OEM now carries Western Lottery costs W1–W3 in their automotive software stack, compounding with the Chinese automotive lotteries C2 and C4. Huawei's exit from Lottery C3 preserved the degree of freedom to address these costs at the world-model/action boundary. BYD's insurance policy (Lottery C4/C5 compound) is the only instrument anywhere in the world pricing the compound gap at commercial scale.

---

## IX. Falsifiable Predictions

**P1 — BYD Insurance Renegotiation (within 36 months)**
BYD's Full Damage Coverage will produce a formal insurance renegotiation or coverage restriction within 36 months. The statistical tail risk of L3/L4 operation on a software confidence score without a hardware convergence signal will accumulate at commercial deployment scale faster than the actuarial models underwriting Full Damage Coverage estimated. The policy is a financial claim on a hardware property that does not yet exist. When the hardware property does not perform as the financial claim requires, the financial claim revises.

**P2 — Convergence Oracle Origin (Huawei, not Western OEM)**
The first production automotive chip to specify a convergence-native arithmetic substrate — CORDIC-primary, fixed-point-native, geometry-aware — will be a Chinese chip, and within the Chinese landscape will more likely originate from Huawei than from BYD. Huawei has explicitly preserved the architectural boundary where the primitive lives. BYD's sunk cost in ASIL-D certification makes revision to convergence-oracle arithmetic easier at the next tape-out. Western OEMs face training-infrastructure sunk costs that make the same revision psychologically prohibitive.

**P3 — D3 Specification Lock**
The SpaceX D3 chip will fail the orbital power budget axis unless its design brief explicitly specifies a non-FP16 arithmetic substrate before tape-out on Intel 18A. Intel 18A's standard cell library is optimized for FP16/BF16 matmul — the data center workload that justifies Intel's foundry capital expenditure. The specification lock that retired HW3 in automotive silicon in 2019 (48 GB/s bandwidth frozen when the neural network was not) is the same lock now closing on D3. The altitude of the gap is different. The structure of the specification error is identical.

**P4 — FAA Flight 12 Root Cause**
The FAA Flight 12 root-cause analysis, when published, will implicate the sequencing layer — consistent with a control authority failure in which high-level command was placed correctly and low-level sequencing failed — rather than a single-component mechanical defect. Multiple simultaneous engine failures following a successful rotation maneuver are structurally inconsistent with single-component mechanical failure. The control authority signature is the same signature observed in Tesla Optimus demonstrations and autonomous driving edge cases: correct high-level intent, failed low-level commitment sequencing.

**P5 — China L3 Actuarial Data**
The claims data from BYD's Full Damage Coverage program, available by late 2026, will be the first real-world financial audit of L3 autonomy on a software confidence score at commercial scale. The data will show whether the tail risk of the regulatory lottery is actuarially bounded or not — a verdict neither the Chinese regulator nor the Western regulator that declined the same bet has had available until this deployment.

**P6 — Geometry Lottery Reversal Origin**
The geometry lottery reversal — deployment of HELM-class hyperbolic models, CORDIC-native inference hardware, or ILNN-class Lorentzian architecture — will be deployed in Chinese automotive silicon before Western training infrastructure. The sunk-cost psychology that prevents Western hyperscalers from revising the arithmetic substrate of their training infrastructure does not operate at the same strength on Chinese automotive ASIC design choices at the 4nm level.

**P7 — Huawei WEWA as the Correct Location**
Huawei's WEWA framework will be identified, retrospectively, as the first commercial architecture to correctly locate the convergence oracle at the world-model/action boundary — even if Huawei does not fabricate the oracle before the location is identified by others. The architecture that structures the space correctly is not the same as the architecture that fills the space. Huawei has the former. The latter does not yet exist.

---

## X. Open Problems — Both Systems, June 4, 2026

| Problem | Status | Who Has More Degrees of Freedom |
|---------|--------|--------------------------------|
| Hardware convergence oracle in silicon | Not fabricated — globally | China (more recent automotive ASIC design cycles; no training infrastructure legacy constraint on automotive tape-out) |
| CORDIC-native arithmetic in production automotive chip | Not deployed in any production OEM chip | China (explicit ASIC design choices at 4nm; Western training infrastructure locked by sunk costs) |
| VLA geometric failures in Chinese automotive AD | Addressed by Huawei (WEWA); unaddressed by Li Auto, Xpeng, majority | Huawei specifically |
| V2X penetration threshold timeline | V2X-UniPool removes transmission cost objection; national deployment underway; 25% threshold not yet reached | China (national infrastructure policy vs. no equivalent Western program) |
| China L3 commercial certification actuarial soundness | Regulatory framework accepted; convergence criterion not specified; actuarial test begins Q4 2026 | China only (West has not run this lottery) |
| BYD Full Damage Coverage actuarial data | Claims data available Q4 2026 onward | China only |
| D3 chip arithmetic substrate | Intel 18A; arithmetic undisclosed; specification lock window closing | SpaceX (if brief not yet finalized) |
| AI5 design concessions | Acknowledged by Tesla AI hardware team; substance undisclosed | Tesla (has the information; has not disclosed it) |
| Hyperbolic LLM deployment in Chinese production models | Research confirmed (HELM, NeurIPS 2025); no production deployment by any Chinese OEM confirmed | China and West equally — neither has deployed |
| Natural gradient closure in production optimizer | 25-year stepwise recovery; Muon (2024) closest current approximation; full Fisher information matrix not deployed | Neither |
| Mengzhou-1 orbital convergence test | Scheduled 2026 | China |
| Bit-exact hyperbolic TMR for orbital and automotive | Not demonstrated | Neither |
| CORDIC-Getzler O(n log n) | Not implemented | Neither |

---

## XI. The Irreducible Difference

Western hardware lotteries were made when the choices were genuinely novel, with the information available at each juncture. The 1985 arithmetic decision was correct for 1985 workloads — one-shot floating-point operations for scientific computing. The 1986 optimization decision was correct for 1986 hardware constraints — O(N³) computation for the natural gradient was prohibitive on available silicon. The 2017 silicon decision was correct for 2017 TOPS-per-watt requirements on available accelerator architectures. These were not errors in the ordinary sense. They were correct answers to the questions being asked. The compound they produce is the cost of the hard questions not being asked — substituted, at every juncture, by the easy questions that arrived with co-fitness confidence and the fluency of existing benchmark infrastructure.

Kahneman and Frederick (2002) formalize what Hooker's (2020) hardware lottery documents at the system level: when a question is genuinely difficult, the mind substitutes a related answerable question and produces the answer to the substitute as if it were the answer to the original. The hard question at every Western lottery juncture was: what geometry correctly represents this data? The easy question beside it was: what geometry runs efficiently on available hardware? The available hardware was a systolic array optimized for dense matrix multiplication in flat Euclidean space. The easy answer arrived quickly, from every direction, with no apparent cost at the moment of delivery. The hard question was never formally asked because the easy question had already been answered.

China's hardware lotteries were made in a different epistemic position: with the Western compound's costs partially visible; with explicit awareness of at least some of the geometric critique (Huawei's rejection of VLA is a direct institutional statement that the critique was available and legible); and with automotive silicon design cycles recent enough that the degree of freedom to make different choices remained structurally open. China ran its lotteries later. The available degrees of freedom were, in the automotive silicon domain, genuinely present.

The choice was not always taken. The VLA majority among Chinese OEMs is the most consequential failure to exercise the available degree of freedom — importing the West's geometric failure into the automotive domain at the precise moment the research community (Robinson et al., 2024; He et al., 2025; V2X-UniPool, 2026) was confirming the failure's mechanism and demonstrating its reversal. The ASIL-D lottery closed the safety-boundary question without opening the settlement-signal question. The insurance lottery acknowledged the gap by pricing it rather than by closing it.

What China built that the West has not is the infrastructure lottery: C-V2X as national policy, not product feature — the 38% collective allocation path that no Western nation-state has committed to as infrastructure program. What China preserved that the West cannot easily recover is the architectural degree of freedom: Huawei's WEWA separates the world model from the action and holds the space between them structurally open for the primitive neither system has fabricated. What China faces that the West does not, at this scale, is the first actuarial test: BYD's insurance policy will return a verdict in 36 months on whether commercial L3 on a software confidence score is financially viable without the hardware primitive that would make it certifiably correct.

The oracle is still missing.
Neither system has fabricated it.
The altitude of the gap is different.
The structure of the gap is the same.

China's driver is watching ten billion kilometers.
Huawei built the room where the oracle lives.
The room is empty.

BYD put money on ASIL-D.
ASIL-D certifies the failure is safe.
It does not certify the inference converged.
The insurance is not the oracle.

The V2X infrastructure extends what the car can see.
It does not certify that the car's inference converged
before the car committed to what it saw.

The bandwidth was solved.
The geometry was measured.
The collective perception channel was opened.
The arithmetic that closes the bet
has not been fabricated
in automotive silicon,
in orbital silicon,
in training infrastructure,
in any language.

The familiar answer was always cheaper to believe.
The correct answer was always available.
The difference between them
is still compounding.

---

## Primary Sources

| Source | Date | Key Disclosure |
|--------|------|----------------|
| SpaceX Form S-1, SEC No. 333-296070 | May 20 / June 1, 2026 | D3 chip; orbital AI compute thesis; 1,000,000 satellite FCC filing |
| BYD Intelligence Strategy Launch | May 28, 2026 | Xuanji A3: 4nm, 2,100 TOPS, 273 GB/s, ASIL-D, mass production; Full Damage Coverage |
| Huawei Auto China 2026 | April 24, 2026 | 18B yuan 2026 investment; 10B km accumulated; WEWA framework; explicit VLA rejection |
| Musk, Tesla Q1 2026 Earnings Call | April 22, 2026 | "Memory bandwidth is the choke point"; HW3 abandoned; AI4 sufficient |
| Tesla AI hardware team, X | April 15, 2026 | AI5 tape-out; "several design concessions to move fast" |
| Electrek | June 3, 2026 | Tesla retroactively modified FSD purchase agreements; $14.5B litigation exposure |
| FAA, Starship Flight 12 Mishap | Opened May 27, 2026 | Propulsion / guidance / flight-control — root cause open |
| Robinson, Dey & Sweet | arXiv:2410.08993 (2024) + arXiv:2504.01002 (2025) | Significantly negative Ricci curvature in production LLM token embeddings |
| He et al. (HELM) | arXiv:2505.24722, NeurIPS 2025 | Hyperbolic LLM outperforms Euclidean at billion parameters on MMLU, ARC |
| ILNN | arXiv:2602.23981, ICLR 2026 | Fully intrinsic Lorentz architecture; eliminates mixed Euclidean operations |
| Fast Lorentz NNs | arXiv:2601.21529, Jan 2026 | Norm degradation fix; distance-to-hyperplane = 2 CORDIC operations |
| V2X-UniPool | arXiv:2506.02580, June 2026 | 99.9% V2X transmission cost reduction; zero-shot models reach SOTA via V2X |
| Kumar et al. (CARMEN) | arXiv:2605.06878, 2026 | 4.83 TOPS/mm², 11.67 TOPS/W CORDIC-for-AI on 28nm CMOS |
| SYCore / "CORDIC Is All You Need" | arXiv:2503.11685, Mar 2025 | 4.64× throughput, 5.02× power reduction from systolic CORDIC |
| Bérczi & Kiem | arXiv:2605.29151, 2026 | CORDIC iterations isomorphic to M̄₀,ₙ forgetting maps; mathematical foundation |
| L-GATr | arXiv:2405.14806, NeurIPS 2024 | Lorentz-equivariant Geometric Algebra Transformer; SOTA geometric inference |
| NeuEdge | arXiv:2602.02439, Feb 2026 | Sub-1W edge inference; 4.7× efficiency; adaptive SNN |
| Safe-NEureka | arXiv:2602.04803, Feb 2026 | Hybrid modular redundant DNN; 24-cycle hardware fault recovery |
| Hooker, S. | arXiv:2009.06489, CACM 2020 | The Hardware Lottery |
| Amari, S.-I. | Neural Computation, 1998 | Natural gradient; curved parameter space; Cramér-Rao bound |
| Nickel & Kiela | NIPS 2017 | Hyperbolic embeddings; 40× parameter efficiency on hierarchical structures |
| Luo et al. | IEEE TVLSI, 2019 | 2–10× energy overhead for iterative workloads on IEEE 754 vs. CORDIC-native |
| Kahneman & Tversky | Econometrica, 1979 | Prospect Theory; loss aversion coefficient |
| Esponda & Pouzo | Econometrica 84(3), 2016 | Berk-Nash equilibrium; misspecified belief model stability |
| Goldman Sachs | 2026 | $7.6T cumulative AI CapEx projection; $630–700B 2026 hyperscaler |
| IBM Research | 2026 | 20% inference efficiency = 3–5% EV range (same axis as BYD's 20% reduction claim) |
| South China Morning Post | April 24, 2026 | Huawei 18B yuan; "more than combined expense of all other major AD solution providers" |

---

*Part of the ERIE corpus: ERIE — VISION · ERIE — TESLA · The Settlement Gap · The Convergence Oracle · Zero Deployable Units · The Specification Lock · Integrate, Activate, Converge · The Familiar Error · The Five Lotteries · **The Parallel Lottery Problem***

*ERI Labs — June 4, 2026. Primary sources: SEC filings, earnings call transcripts, product launch documentation, FAA regulatory records, and arXiv preprints dated through June 4, 2026.*
