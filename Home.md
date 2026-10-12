Welcome to the pythagorean-isotropy-lean wiki!

Independently Verifying the Lean Proof
Welcome to the wiki for pythagorean-isotropy-lean, a Lean 4/Mathlib formalization accompanying The Coordinate Pythagorean Theorem from Planar Isotropy: An Axiomatic Derivation with Lie-Theoretic Extensions.
The purpose of this page is to explain how anyone can inspect and independently rerun the proof verification. No knowledge of Lean or software installation is needed merely to inspect the public build results.
Published, fixed version: GitHub release v0.1.0 · Zenodo DOI: 10.5281/zenodo.23326197. The Wiki may be updated independently; its current instructions do not alter the archived release or DOI.
1. Inspect a completed verification (no GitHub account required)
Open the Lean proof verification workflow.
Select a run with a green check mark. A representative successful verification with kernel axiom audit is also available.
Open the lean job and expand Verify proof and display Lean kernel axiom dependencies. This runs the Lean compiler on the project's proof file.
Expand Reject admissions or missing audit output to see the extra check for unexpected logical axioms and admitted proofs.
Consult the job summary and, when available, download the lean-kernel-axiom-audit artifact containing the detailed Lean log and a concise axiom report. GitHub may require sign-in to download artifacts, and old artifacts may expire even though run logs remain accessible.
A successful run means Lean accepted the formal proof terms for the formal statements and explicit hypotheses in the source code. It does not show that the hypotheses are minimal, historically novel, or consequences of more basic geometry.
2. Run the verification yourself through GitHub Actions
If you have write access to the original repository
Open Actions → Lean proof verification.
Choose Run workflow, select the appropriate branch (typically main), and confirm.
Wait for the workflow to finish, then inspect the job logs and axiom report as described above.
If you are an outside reader (no write access)
Open the repository and select Fork to create a copy under your GitHub account.
Open the Actions tab of your fork. If GitHub asks you to enable workflows for a forked repository, review the workflow code and enable Actions.
Select Lean proof verification and Run workflow on your fork's default branch.
Examine the Lean compilation, reported axioms, and audit result.
The workflow resolves the project's specified Lean toolchain and Mathlib dependency, then checks the proof file. The fork's run is independent of the original repository's previous successes. Running Actions may consume your account's GitHub Actions allowance.
Version note: A new workflow run on main verifies that current branch, not necessarily the immutable v0.1.0 release. To verify exactly the archived release, use the local instructions below and check out tag v0.1.0.
3. Verify the exact published release locally
Install Git, Lean through elan, and ensure lake is on your command path. Then run:
git clone https://github.com/alexodas/pythagorean-isotropy-lean.git
cd pythagorean-isotropy-lean
git checkout v0.1.0
lake update
lake exe cache get
lake env lean PythagoreanIsotropy.lean
The last command compiles the Lean proof and prints its kernel-level axiom dependencies. The first run may take time while downloading Lean and Mathlib dependencies.
4. What does #print axioms verify?
The Lean file executes these commands:
#print axioms PythagoreanIsotropy.primitive_quarter_turn_is_J
#print axioms PythagoreanIsotropy.determinant_one_from_primitive_rigidity
#print axioms PythagoreanIsotropy.infinitesimal_J_from_primitive_quarter_turn
#print axioms PythagoreanIsotropy.pythagoras_from_metric_free_quarter_turn
In the verified public build, each selected theorem reported only the standard logical axioms:
propext (propositional extensionality)
Classical.choice (classical choice)
Quot.sound (quotient soundness)
The CI script checks the four reported dependency sets and rejects unexpected global axiom dependencies, including sorryAx from admitted proofs. Read the complete axiom and hypothesis audit and the Lean source code.
Important: These kernel-level logical axioms are not the geometric assumptions in the main theorem's signature. The latter are ordinary explicit Lean hypotheses, not unreported or hidden uses of Pythagoras.
5. Which geometric hypotheses are assumed?
The theorem PythagoreanIsotropy.pythagoras_from_metric_free_quarter_turn assumes a primitive length function L, a linear action F, an oriented quarter-turn Q, and eight named hypotheses:
Hypothesis
What it states
hAction
Additive composition law for F.
hQ
Q(1,0) = (0,1) and the half-turn law Q² = −I.
hMember
The quarter-turn belongs to the family F.
hAxis
Axial length calibration `L(z,0) =
hMirror
Reflection symmetry L(x,−y) = L(x,y).
hRigid
Every F(t) preserves the primitive length.
hToAxis
The chosen vector (a,b) can be sent to (z,0) for some z ≥ 0.
hc
The hypotenuse length is identified by c = L(a,b).
From these assumptions, Lean verifies a² + b² = c². Crucially, L is not defined using sqrt(a²+b²). The coordinate formula for the quarter-turn, the normal form of the action, and the constraint on its coefficients are derived rather than postulated. On the other hand, the existence of a suitable action and axis reachability remain assumptions; the project does not establish that these hypotheses are minimal or independent.
For the exact formal statements, see AXIOMS.md at the published v0.1.0 tag.
6. Manuscript, attribution, and scientific scope
Mathematical manuscript (PDF), published release
Archived release at Zenodo
Formal Lean proof, version v0.1.0
The initiating research question was posed by Alessandro Odasso, asking whether ChatGPT could find an original proof of the Pythagorean theorem. The original mathematical manuscript was generated by ChatGPT (GPT-6, High thinking effort); its revisions and the Lean development were AI-assisted. The project makes no verified claim of historical priority or mathematical novelty.
Feedback and independent review
Constructive criticism is welcome, particularly on the interpretation and independence of the geometric assumptions, possible precedents in the mathematics literature, and alignment between the mathematical exposition and the formal statements. You can raise a question or propose a correction using GitHub Issues.
This Wiki is explanatory and may evolve. For an exact, citable, unchanging software snapshot, use the v0.1.0 tag and the Zenodo record.