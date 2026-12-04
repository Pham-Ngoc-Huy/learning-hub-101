To see how OpenAI’s construction saves operations compared to a textbook FFT, look at how it changes the "building block" of the calculation.
Instead of breaking the problem down 2 elements at a time (like a standard radix-2 butterfly), OpenAI's preprint ("The logarithmic exponent of finite Fourier transforms", Nov 24, 2026) groups dimensions into super-blocks of size \(2^{\sqrt{\log N}}\) and uses pre-baked scalar multipliers inside two-input linear gates (\(\alpha u + \beta v\)). [1] (https://binaryverseai.com/fft-complexity-openai-proof/), [2] (https://www.youtube.com/shorts/zNTWJuF4ya8), [3] (https://www.youtube.com/watch?v=KPOGHF9ifFw)
Here is a concrete walkthrough of how the calculation works on a specific example, \(N = 2^{16} = 65,536\) inputs:

1. How Classical Cooley–Tukey Calculates \(N = 65,536\)

In a standard radix-2 FFT, you factor \(N = 2 \times 2 \times \dots \times 2\) (16 times).
• Step-by-step calculation: Every sample goes through 16 sequential butterfly stages (\(\log_2(65,536) = 16\)).
• In each stage, pairs of numbers are combined using:
\(y_{0}=u+\omega v,\quad y_{1}=u-\omega v\)
• Because you must do this across all 16 stages, each sample is touched 16 times (total work \(\propto 16 \cdot N\)).

2. How OpenAI’s New Calculation Works on \(N = 65,536\)

Instead of 16 stages of size 2, OpenAI chooses a block exponent \(b = \sqrt{\log_2 N} = \sqrt{16} = 4\). This factors the \(65,536\)-point transform into 4 super-stages of size \(B = 2^4 = 16\) (\(16 \times 16 \times 16 \times 16 = 65,536\)):
1. Tensor / Multi-Dimensional Reshape:
The 1D input vector of length \(65,536\) is treated as a 4-dimensional tensor of shape \(16 \times 16 \times 16 \times 16\), and the DFT matrix is factored into 4 tensor stages plus twiddle-factor diagonals.
2. Compressed Local Block Mixing (The Key Trick):
Normally, multiplying a \(16 \times 16\) DFT matrix takes \(16 \log_2 16 = 64\) butterfly operations. However, in the binary linear circuit model, OpenAI’s compiler precomputes arbitrary constants \(\alpha, \beta\) for every gate \(g = \alpha u + \beta v\) and routes intermediate wires non-locally across the \(16\)-element block (and across independent copies/batches simultaneously).
	• By exploiting algebraic cancellations and shared sub-expressions across the block, the effective depth per element drops from \(\log_2 N = 16\) down to roughly \(\sqrt{\log_2 N} = 4\) (specifically \(N (\log N)^{1/2 + o(1)}\) gates total). [1] (https://www.youtube.com/watch?v=KPOGHF9ifFw), [2] (https://www.facebook.com/groups/mojolang/posts/2102808967035751/), [3] (https://binaryverseai.com/fft-complexity-openai-proof/), [4] (https://www.youtube.com/shorts/zNTWJuF4ya8)
3. Example of a Single Gate Calculation:
Instead of computing \(u + e^{-i2\pi k/N}v\) with standard unit-magnitude twiddle factors, a gate in OpenAI’s circuit looks like:
\(w_{1}=\alpha _{1}x_{0}+\beta _{1}x_{5}\)
\(w_{2}=\alpha _{2}w_{1}+\beta _{2}x_{11}\)
where \(\alpha_i, \beta_i\) are massive or tiny precomputed field scalars (not necessarily on the unit circle) chosen so that multiple DFT outputs cancel out redundant additions at once. [1] (https://www.emergentmind.com/openai-math-explorer/results/130), [2] (https://www.youtube.com/watch?v=KPOGHF9ifFw)

Why This Calculation Breaks on a Real CPU

Independent checks on OpenAI's Fourier circuit constructions show the exact mathematical catch: [1] (https://community.openai.com/t/first-look-at-mathematics-manuscripts-from-an-internal-frontier-model-at-openai/1403886/12)
• Because those precomputed \(\alpha, \beta\) scalars are unconstrained (some are huge, some are near-zero), floating-point rounding errors explode. On a standard 64-bit float (float64), relative error in small test circuits was measured reaching \(8.1 \times 10^{23}\). [1] (https://community.openai.com/t/first-look-at-mathematics-manuscripts-from-an-internal-frontier-model-at-openai/1403886/12), [2] (https://www.youtube.com/watch?v=KPOGHF9ifFw), [3] (https://www.emergentmind.com/openai-math-explorer/results/130)
• The calculation works 100% exactly over finite fields or infinite-precision exact arithmetic, which is why it proves a monumental theorem in theoretical computer science without replacing standard floating-point FFT libraries. [1] (https://community.openai.com/t/first-look-at-mathematics-manuscripts-from-an-internal-frontier-model-at-openai/1403886/12), [2] (https://www.facebook.com/groups/mojolang/posts/2102808967035751/), [3] (https://dev.to/frankchu/ffts-log-exponent-just-halved-447x-fewer-gates-at-n220-5l1)
Would you like to:
See a tiny 4-point (\(N=4\)) matrix factoring example showing how arbitrary scalars \(\alpha, \beta\) save gates compared to a standard butterflyExplore how Lean formal verification was used to prove this circuit works without human checking

No—OpenAI did come up with a complete, rigorous mathematical formulation and constructive algorithm, not just an existence proof.
What makes it different from Cooley–Tukey isn't a lack of math, but a completely different type of math:
• Cooley–Tukey's math (Algebraic Recursion): Uses clean, uniform symmetry—splitting a polynomial into even and odd indices over and over. You can write it down as a neat, repeating formula in 10 lines of code.
• OpenAI's math (Combinatorial & Linear-Algebraic Construction): Explicitly constructs a directed acyclic graph (DAG) of linear operations using base-conversion / mixed-radix decompositions (roughly grouping dimensions into blocks of size \(2^{\sqrt{\log N}}\) rather than 2) combined with precomputed dense linear combinations inside those blocks.

Why It Looks Less Like a "Simple Formula"

1. Explicit Construction (Upper Bound): They provide an exact mathematical recipe to build the circuit. However, instead of multiplying by neat roots of unity (\(\omega _{N}^{k}\)) one pair at a time, each gate computes \(\alpha u + \beta v\) using specific, precomputed scalar multipliers (\(\alpha, \beta\)) derived from factoring the DFT matrix across carefully chosen block sizes.
2. Information-Flow Proof (Lower Bound): Alongside the construction, they provide a strict mathematical proof (using entropy/volume bounds on linear maps) proving that no mathematical formula or circuit using 2-input linear gates can ever use fewer than \(\Omega(N\sqrt{\log N})\) gates.
In short: Cooley–Tukey is a simple recursive formula designed for human readability and hardware caches; OpenAI’s result is a mathematically explicit, non-uniform circuit construction designed to hit the absolute theoretical minimum number of linear gates.
Would you like to see:
How the block-size trick (\(2^{\sqrt{\log N}}\)) mathematically compresses \(\log N\) down to \(\sqrt{\log N}\)Why precomputed scalar weights (\(\alpha, \beta\)) make the math valid in theory but impractical on real CPUs

