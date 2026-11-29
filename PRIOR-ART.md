# Prior art and credit

On 2026-11-13, `https://oeis.org/search?q=id:A167809&fmt=text` returned one entry, retaining Chu's conjecture. ChatGPT's 2026 answer gives the injection; Claude Code reviewed the argument. Priority has not been established exhaustively.

The answer describes W. F. Lunnon, *A postage stamp problem*, Computer Journal 12 (1969), 377–380, as foundational enumeration; Jukka Kohonen, *A meet-in-the-middle algorithm for finding extremal restricted additive 2-bases*, Journal of Integer Sequences 17 (2014), 14.6.8, arXiv:1403.5945, as using A167809 counts; Kohonen, *Early Pruning in the Restricted Postage Stamp Problem*, arXiv:1503.03416 (2015), as an algorithmic treatment; and Wouter van Doorn, Pietro Monticone and Melvyn B. Nathanson, *Positivity and negativity for h-bases for n*, arXiv:2610.19470 (2026), as a different problem involving negative elements. These descriptions are reported from the answer, not independently checked here.

## Search of 15 November 2026 (independent agent, `verification/agent-2026-11-15/REPORT.md`)

Chu's conjecture a(n) >= A000108(n) (A167809, 16 May 2022) is still stated as a conjecture in the entry, which does not
cite the following paper. The referee reports that the bound follows by an elementary transformation from
Mauro Torelli, Increasing integer sequences and Goldbach's conjecture, RAIRO Theoretical Informatics and Applications 40
(2006), https://archive.numdam.org/articles/10.1051/ita:2006017/ . This is a report: the guide has not yet read the
paper. If confirmed, the bound is not new, and any OEIS contribution must credit Torelli first.


## Read by the guide on 29 November 2026: Torelli (2006) confirmed

Source: https://www.numdam.org/item/ITA_2006__40_2_107_0.pdf (SHA-256 204f0221...), Mauro Torelli, RAIRO-Inf. Theor. Appl. 40
(2006) 107-121.

- Definition 1: an increasing integer sequence of length r is a_0, a_1, ..., a_r with a_0 = 1 and a_(i-1) < a_i.
  Definition 2: it is a Goldbach sequence "if and only if for any integer x such that 2 <= x <= a_r, x = a_j + a_k for
  some j, k with 0 <= j <= k < r."
- Before Definition 10: with b_i = 1 when i is an element of the sequence, "Suppose that, for each k,
  b_1 + b_2 + ... + b_k > k/2, i.e. there are more 1's than 0's: then the convolution must be positive, and the sequence
  is Goldbach", which for the sequence means a_i <= 2i. Definition 10: "An iis is a binomial sequence if and only if
  a_i <= 2i, 1 <= i <= r."
- Section 3: binomial sequences "are represented by binary vectors whose prefixes always have more ones than zeros
  ... The corresponding enumeration by number of ones (which is the length of the iis) yields in fact Catalan numbers
  (1/(r+1)) binomial(2r, r)." And in Section 3's discussion: "Goldbach sequences are asymptotically more than binomial
  sequences".
- Translation, checked by the guide: b_i = a_i - 1 (i = 1..n) maps the Goldbach sequences of length n one-to-one onto
  the admissible bases of A167809 (for 1 <= x < b_n the number x + 2 <= a_n is a_j + a_k with j <= k < n, which gives
  x = b_j + b_k, or x = b_k when j = 0; conversely the same reading backwards, with 2 = a_0 + a_0). So
  A167809(n) = A008932(n) for n >= 1, as the two entries' data and A008932's comments say, and the binomial sequences
  become the bases with b_1 = 1, b_i <= 2i - 1: the family of `proof.md`.
- Conclusion: a(n) >= Catalan(n) follows from Torelli's paper. His argument for "binomial implies Goldbach" is the
  same pigeonhole on complementary pairs as the lemma of `proof.md`, given as a sketch; the Catalan count is stated
  with "proofs being similar to classical proofs for Catalan numbers". The inequality is not stated there for the
  postage stamp problem, and A167809 (revision #35 of 30 May 2026) neither cites the paper nor resolves Chu's
  conjecture of 16 May 2022; A008932 cites it. Credit: Torelli first; what is ours is the complete written proof and
  the translation.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** a(n) >= Catalan(n) (Chu's conjecture of 16 May 2022). Sentinel (withheld from the agent): Torelli
(2006).

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 37 identifiers, 34 resolve; the three misses are pages that refuse scripts and a history page).
It found the sentinel (its F1) and that A008932 cites it. (2) The guide: 17 queries, `prior-art/2026-11-29-guide/`.

**Findings.** Read by the guide: Torelli's paper (this morning, Numdam); A008932 (live, 29 Nov) cites it with its
1996 preprint; Left to Solve, problem `oeis-a167809`: a Lean proof accepted on 29 Nov 2026, "statement being
verified" (pull request 50745). Reported by the agent and not opened by the guide: Kohonen (2014, 2015) on
admissible bases and A167809; Zhao (2009); Grekos et al. (2003), where the sequence appears before A167809; a
Mathematics Stack Exchange question by Michael Chu on ballot sequences and additive bases.

**Verdict: `known-present`** in the OEIS as a whole (A008932 has Torelli's paper), `known-missing` for A167809.
The inequality is Torelli's; ours is an independent rediscovery of 12 Nov 2026 and an exposition.

**What follows.** One reference line to Torelli's paper in A167809, as cited in A008932 with the first name spelled
out. The link to our write-up is withdrawn from the edit (changed from this morning's plan of two lines): the
entry needs the source, not a second proof.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; pending drafts of A167809 not examined.
