> **Unverified report of a ChatGPT agent** (thread `prior-art-a167809`, sent 2026-11-29T09:43:11Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll read the OEIS entry first, then search under additive-basis terminology and Catalan-related vocabulary, trace the relevant references, and distinguish verified prior art from incomplete leads.

Checked the counting argument

I found a potentially decisive 2006 paper by Mauro Torelli. It gives a Catalan-counted family of Goldbach sequences using the same prefix-density argument. I’m checking the index shift and definitions to establish whether it is exactly the lab’s construction.

The definitions and offsets match: after adjoining zero and translating by one, the lab’s admissible sets become Torelli’s Goldbach sequences. His Table 3 also gives both numerical fingerprints side by side. I’m now checking the 1996 preprint trail and the other literature for earlier occurrences.

# **Independent prior-art search report**

****Athanor lab — A167809, Chu's conjecture of 16 May 2022****

| Field | Result |
| --- | --- |
| Search date | 29 November 2026 |
| Claim investigated | $a(n)\geq C_n$, for every $n\geq1$ |
| Verdict | `known-present` |
| Confidence in the prior-art identification | High |
| Earliest verified proof | Mauro Torelli, 2006 |
| Possible earlier occurrence | Torelli's 1996 preprint |
| Novelty of the proposed proof | The mathematical construction is already published |
| Recommended submission | A link to Torelli's original paper |

****Principal discovery:**** Mauro Torelli's 2006 paper **Increasing integer sequences and Goldbach's conjecture** establishes the claimed inequality using essentially the same construction as the lab's proposed proof. It identifies the Catalan-enumerated subclass of the relevant additive bases, proves its admissibility using a binary-prefix argument, and tabulates both numerical fingerprints side by side.

The paper is already linked in OEIS A008932, which enumerates the same objects as A167809. However, the inspected version of A167809 still presents the inequality as Chu's conjecture.

[Read Torelli's original paper — open-access PDF](https://www.numdam.org/article/ITA_2006__40_2_107_0.pdf)

The decisive passages are on ****pages 113, 116 and 118****. ![](https://www.google.com/s2/favicons?domain=https://www.numdam.org&sz=32)numdam.org+4

## **Vocabulary**

### **English mathematical terminology**

| Concept | Names and search variants |
| --- | --- |
| Principal object | Admissible basis, admissible additive basis, admissible 2-basis, admissible prefix |
| Older terminology | Increasing basis, increasing integer sequence, Goldbach sequence, Goldbach-type sequence |
| Finite additive number theory | Finite additive 2-basis, additive basis of order two, segment basis, interval basis, $h$-basis |
| Recreational mathematics | Postage stamp problem, denomination sets, two-stamp bases |
| Catalan-enumerated subclass | Binomial sequences, ballot-type sequences, Dyck words, Dyck paths |
| Binary encoding | Binary indicator vector, characteristic sequence, ballot sequence, eager bit-string |
| Density property | Prefix majority, prefix density, Schnirelmann density |
| Proof technique | Pigeonhole principle, reflected sets, binary convolution, sumset coverage |
| Neighbouring problems | Restricted additive bases, numerical sets, numerical sets with no small atoms, MSTD sets, bidirectional ballot sequences |
| Related counting parameters | Cardinality, length, number of denominations, maximum element, range |

The decisive alternative terminology was ****Goldbach sequences**** for the complete class and ****binomial sequences**** for its Catalan-enumerated subclass. Both occur in Torelli's paper.

### **Non-English vocabulary**

| Language | Search terms |
| --- | --- |
| French | base additive, problème des timbres, suites de Goldbach, nombres de Catalan, chemins de Dyck, scrutin |
| German | additive Basis, Abschnittsbasen, Briefmarkenproblem, Goldbach-Folgen, Catalan-Zahlen, Dyck-Pfade |
| Russian | аддитивный базис, задача о почтовых марках, последовательности Гольдбаха, числа Каталана, пути Дика |
| Italian | basi additive, problema dei francobolli, successioni di Goldbach, numeri di Catalan |
| Chinese | 加法基, 邮票问题, 卡特兰数, 戴克路径 |

### **Numerical and symbolic fingerprints**

- A167809: `1, 2, 5, 17, 65, 292`
- Extended fingerprint: `1434, 7875, 47098, 305226, 2122983, 15752080`
- Zero-indexed variant: `1, 1, 2, 5, 17, 65, 292`
- Middle run: `292, 1434, 7875, 47098`
- First differences: `1, 3, 12, 48, 227, 1142`
- Catalan fingerprint: `1, 2, 5, 14, 42, 132`
- Equivalent inequalities: $b_i\leq 2i-1$ and, under Torelli's notation, $a_i\leq2i$.
- Sumset formulation: $[0,\max A]\subseteq A+A$, with $0\in A$.

## **Search log**

### **Recording conventions**

The search was conducted through public web indexes, accessible mathematical full texts, bibliographic records and indexed OEIS pages.

The search interfaces did not consistently expose total hit counts or separate counts for individual queries in a batch. Accordingly:

- ****NR**** means that the number was not reported or could not be reliably reconstructed.
- ****FT**** means that the relevant passage was inspected in full text.
- ****S**** means that an indexed page, search extract or bibliographic summary was inspected.
- ****Blocked**** means that direct retrieval failed.
- ****0 relevant**** means no relevant independent result was identified among the returned material, not that the database necessarily contains none.

Related queries are grouped into rows. Exact search expressions are retained; record counts are not fabricated. This is a reconstructed search log rather than an exhaustive machine-generated audit trail.

### **OEIS and initial literature discovery**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A167809` | Blocked | Indexed version subsequently read | F2 |
| 2 | OEIS / web | `OEIS A167809 "Conjecture" "Michael Chu"` | NR | Entry text | F2 |
| 3 | OEIS / web | `OEIS A167809 additive basis sets 1 2 5 17 65 292` | NR | Entry text and related results | F2 |
| 4 | OEIS | `site:oeis.org A008932 increasing basis Catalan` | NR | A008932 | F3 |
| 5 | OEIS | `site:oeis.org "1, 2, 5, 17, 65, 292"` | NR | Matching entries | F2, F3 |
| 6 | OEIS | `site:oeis.org "292, 1434, 7875, 47098"` | NR | Matching entries | F2, F3 |
| 7 | OEIS | `site:oeis.org "1, 3, 12, 48, 227, 1142"` | NR | Indexed results | 0 new |
| 8 | OEIS | `site:oeis.org A167809 A167810 A167811 A167812 A167813 A167814` | NR | Five neighbouring parameter entries | No additional proof |
| 9 | OEIS | `site:oeis.org A052539 A123166 A262449 A346506 A362967` | NR | Available indexed extracts | Near-matches; no additional proof |
| 10 | OEIS | `site:oeis.org "binomial sequences" Torelli Catalan` | NR | Indexed results | F1, F3 |
| 11 | OEIS | `site:oeis.org A008932 "increasing basis" "Torelli"` | NR | A008932 | F3 |
| 12 | OEIS | `https://oeis.org/A167809/history`; `https://oeis.org/history?seq=A167809`; `https://oeis.org/draft/A167809` | Blocked | 0 history or draft records | Not determined |
| 13 | OEIS | `site:oeis.org A167809 history draft` | NR | Indexed results | No accessible pending draft |
| 14 | OEIS | `https://oeis.org/A167809/b167809.txt` | Blocked | Published terms available elsewhere | F2 |
| 15 | OEIS | `site:oeis.org/A000108 Catalan Dyck` | NR | Catalan entry | Standard Dyck interpretation |
| 16 | OEIS | `A123509 OEIS`; `site:oeis.org "A123509" "increasing basis"` | NR | Indexed extracts | Maximum-element problem, not the claim |
| 17 | General full-text index | `("admissible bases" OR "additive 2-bases" OR "postage stamp problem" OR "increasing bases") ("Catalan" OR "Dyck" OR "ballot")` | NR | Relevant results screened | F1 |
| 18 | General full-text index | `("additive basis" OR "sumset" OR "postage stamp") ("Catalan numbers" OR "Dyck paths" OR "ballot sequences") density` | NR | Relevant results screened | F1, F8 |
| 19 | General full-text index | `("A167809" OR "A008932") (Catalan OR Dyck OR proof OR conjecture)` | NR | Relevant results screened | F1–F3 |
| 20 | General full-text index | `Torelli "Increasing integer sequences" Goldbach "Catalan"` | NR | 1 principal FT, metadata | F1 |
| 21 | General full-text index | `Torelli increasing integer sequences Goldbach conjecture full text` | NR | Full paper and publisher record | F1 |
| 22 | General full-text index | `"Goldbach sequences" "binomial sequences" -site:oeis.org` | NR | Relevant results screened | F1 |
| 23 | General full-text index | `"increasing bases" ("Catalan" OR "density" OR "2n")` | NR | Relevant results screened | No additional exact proof |
| 24 | General full-text index | `("Schnirelmann" OR "Schnirelman" OR "Shnirelman") "Catalan" basis` | NR | Density-related records | Classical proof background |

### **Bibliographic databases, preprints and citation chasing**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 25 | zbMATH Open | `site:zbmath.org "Increasing integer sequences" Torelli` | NR | Indexed results | No additional verified work |
| 26 | zbMATH Open | `site:zbmath.org ("Goldbach sequences" OR "postage stamp problem" OR "admissible bases") Catalan` | NR | Indexed results | 0 new |
| 27 | zbMATH Open | Title search for `"Increasing integer sequences and Goldbach"` through native interface | Blocked | 0 native records | Not determined |
| 28 | arXiv, all years | `site:arxiv.org ("Goldbach sequences" OR "increasing bases" OR "admissible bases" OR "postage stamp problem") ("Catalan" OR "Dyck" OR "ballot")` | NR | Relevant abstracts and texts | Related literature |
| 29 | arXiv, all years | `https://arxiv.org/search/?query=%22Goldbach+sequences%22&searchtype=all` | 1 | 1 abstract | 0 relevant |
| 30 | arXiv, all years | `site:arxiv.org "A167809" -Athanor` | NR | 2 principal FT | F6, F7 |
| 31 | arXiv, last 24 months | `site:arxiv.org ("Goldbach sequences" OR "admissible bases" OR "postage stamp problem") ("Catalan" OR "Dyck" OR "ballot")` — 730-day filter | NR | Relevant results screened | No exact new proof |
| 32 | arXiv, last 24 months | `site:arxiv.org "Goldbach sequences"` — 730-day filter | NR | Indexed results | 0 exact |
| 33 | arXiv, last 24 months | `site:arxiv.org "admissible bases" "Catalan"` — 730-day filter | NR | Indexed results | 0 exact |
| 34 | Google Scholar | `"Increasing integer sequences and Goldbach"` | Blocked | 0 native records | Not determined |
| 35 | Semantic Scholar | `site:semanticscholar.org "Increasing integer sequences and Goldbach" Torelli` | NR | Indexed bibliographic results | No additional verified proof |
| 36 | OpenAlex | `site:openalex.org "Increasing integer sequences and Goldbach"` | NR | Indexed results | No additional verified proof |
| 37 | Crossref API | `https://api.crossref.org/works/10.1051/ita:2006017` | Blocked | 0 native records | See row 38 |
| 38 | Cambridge Core / Crossref | Torelli article, publisher's References and Cited By sections | 21 references; 1 displayed citing work | Reference list; citing work FT | F5, F9 |
| 39 | Forward citation search | `"Increasing integer sequences and Goldbach" -Torelli` | NR | Relevant results screened | No earlier proof |
| 40 | Backward citation search | `"Increasing integer sequences and Goldbach" Torelli 1996 Cook Kleber` | NR | 1 FT and OEIS references | F4, F5 |
| 41 | Backward citation search | `"Increasing integer sequences and Goldbach" "1996" Torelli preprint` | NR | Secondary citations | F4 |
| 42 | Backward citation search | `"Some remarks on ballot-type sequences of positive integers" Carlitz Roselle Scoville full text` | NR | Bibliographic records | F13; full text not obtained |
| 43 | Literature | `"On the Erdős–Turán conjecture" Grekos Haddad Helou Pihko pdf` | NR | 1 FT | F10 |
| 44 | Literature | `"Tournament sequences and Meeussen sequences" Cook Kleber Torelli` | NR | 1 FT | F5 |
| 45 | Literature | `"Counting numerical sets with no small atoms" Marzuola Miller` | NR | 1 FT | F9 |
| 46 | A-number citations | `"A167809" "admissible" bases -site:oeis.org -Athanor -Kudriashov` | NR | 2 FT | F6, F7 |
| 47 | A-number citations | `"A008932" "Goldbach" -site:oeis.org` | NR | Relevant results screened | F1 and secondary literature |
| 48 | A-number citations | `("A008932" OR "A167809") -site:oeis.org -Athanor -Kudriashov` | NR | Relevant results screened | F6, F7 |
| 49 | arXiv / citation chasing | `https://arxiv.org/html/2605.26425` | 1 | 1 FT | F11 |
| 50 | arXiv / citation chasing | `https://arxiv.org/html/2605.19449` | 1 | 1 FT | F12 |
| 51 | arXiv / AI-assisted mathematics | `https://arxiv.org/html/2610.19470` | 1 | 1 FT | F14 |

### **Mathematical communities, repositories and specialist resources**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 52 | MathOverflow | `site:mathoverflow.net ("Goldbach sequences" OR "additive 2-bases" OR "postage stamp") ("Catalan" OR "ballot" OR "Dyck")` | NR | Indexed results | No exact proof |
| 53 | Mathematics Stack Exchange | `site:math.stackexchange.com ("Goldbach sequences" OR "additive 2-bases" OR "postage stamp") ("Catalan" OR "ballot" OR "Dyck")` | NR | Relevant post FT | F15 |
| 54 | Author search | `"Michael Chu" ("Catalan" OR "A167809" OR "Goldbach sequences") -Athanor` | NR | OEIS and related post | F2, F15 |
| 55 | SeqFan | `site:list.seqfan.eu ("A167809" OR "A008932" OR "Goldbach sequences")` | NR | Indexed results | 0 relevant |
| 56 | Wikipedia | `site:en.wikipedia.org ("postage stamp problem" OR "Goldbach sequences" OR "Schnirelmann density")` | NR | Background records | No exact proof |
| 57 | MathWorld | `site:mathworld.wolfram.com ("Postage Stamp Problem" OR "Schnirelmann Density" OR "Additive Basis")` | NR | Background records | No exact proof |
| 58 | Erdős Problems | `site:erdosproblems.com ("postage stamp" OR "additive basis" OR "Schnirelmann")` | NR | Indexed results; direct access restricted | No exact proof |
| 59 | Erdős Problems | `https://www.erdosproblems.com/791` | Blocked | Citation only | Related problem |
| 60 | GitHub | `site:github.com ("A167809" OR "A008932" OR "Goldbach sequences") -Athanor -Kudriashov -iwasborninbali` | NR | Indexed results | 0 independent exact |
| 61 | GitHub | `site:github.com ("A167809" OR "Goldbach sequences" OR "admissible bases") (Catalan OR Dyck) -iwasborninbali -Athanor` | NR | Indexed results | 0 independent exact |
| 62 | Zenodo | `site:zenodo.org ("A167809" OR "A008932" OR "Goldbach sequences") -Athanor -Kudriashov` | NR | Indexed results | 0 independent exact |
| 63 | Numdam | `https://www.numdam.org/article/ITA_2006__40_2_107_0.pdf` | 1 | 1 FT, relevant pages visually inspected | F1 |
| 64 | Numdam | `https://numdam.org/articles/10.1051/ita:2006017/` | 1 | Bibliographic record | F1 |
| 65 | Additive combinatorics | `"Constructing MSTD sets using bidirectional ballot sequences" Zhao` | NR | 1 FT | F8 |

### **Unlabelled fingerprints and multilingual searches**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 66 | General web | `"1, 2, 5, 17, 65, 292"` | NR | Matching records | F2, F3, F10 |
| 67 | General web | `"292, 1434, 7875, 47098"` | NR | Matching records | F10 |
| 68 | General web | `"1, 1, 2, 5, 17, 65, 292"` | NR | Matching records | F3, F10 |
| 69 | General web | `"1, 3, 12, 48, 227, 1142"` | NR | Returned results screened | 0 new |
| 70 | General web | `"1, 2, 5, 14, 42, 132" "1, 2, 5, 17, 65, 292"` | NR | Returned results screened | No new independent proof |
| 71 | French web | `("base additive" OR "problème des timbres" OR "suites de Goldbach") ("Catalan" OR "Dyck" OR "scrutin")` | NR | Returned results screened | 0 new |
| 72 | German web | `("additive Basis" OR "Briefmarkenproblem" OR "Goldbach-Folgen") ("Catalan-Zahlen" OR "Dyck-Pfade")` | NR | Returned results screened | 0 new |
| 73 | German web | `"Abschnittsbasen" ("Catalan" OR "Ballot" OR "Anzahl") Rohrbach Stöhr` | NR | Bibliographic leads | No verified earlier proof |
| 74 | Russian web | `("аддитивный базис" OR "задача о почтовых марках" OR "последовательности Гольдбаха") ("числа Каталана" OR "пути Дика")` | NR | Returned results screened | 0 new |
| 75 | Italian web | `("basi additive" OR "problema dei francobolli" OR "successioni di Goldbach") ("numeri di Catalan" OR "Dyck")` | NR | Returned results screened | 0 new |
| 76 | Chinese web | `("加法基" OR "邮票问题") ("卡特兰数" OR "戴克路径")` | NR | Returned results screened | 0 new |

Laboratory-associated material was excluded from the prior-art assessment. No posting, registration, correspondence or modification of an external resource was performed.

## **Findings**

### **F1 — Decisive prior art: Torelli's Catalan-counted Goldbach sequences**

Exact mathematical match

****Bibliographic record****

Mauro Torelli. **Increasing integer sequences and Goldbach's conjecture**. RAIRO – Theoretical Informatics and Applications, ****40****(2), 107–121, 2006.

- DOI: [10.1051/ita:2006017](https://numdam.org/articles/10.1051/ita:2006017/)
- [Original full-text PDF](https://www.numdam.org/article/ITA_2006__40_2_107_0.pdf)
- Journal issue: April 2006.
- Publisher's recorded online publication date: 20 July 2006.
- Search log: rows 17–22, 38, 63–64.
- Status: `read in full text`.
- Relation: ****the same statement and the same underlying construction****.

![](https://www.google.com/s2/favicons?domain=https://www.numdam.org&sz=32)numdam.org+1

#### **Exact location of the result**

| Page | Location | Mathematical content |
| --- | --- | --- |
| 108 | Definitions 1–2 | Increasing integer sequences and the Goldbach property |
| 113 | Paragraph preceding Definition 10 | Strict binary-prefix majority implies the Goldbach property |
| 113 | Definition 10 | Binomial sequences satisfy $a_i\leq2i$ |
| 116 | Paragraph following Theorem 4 | Enumeration of binomial sequences by length gives Catalan numbers |
| 118 | Table 3 | Numerical comparison of binomial and Goldbach sequences |

Two decisive quotations, within the quotation limit:

Page 113:

> then the convolution must be positive, and the sequence is Goldbach.

Page 116:

> yields in fact Catalan numbers

The second passage gives the formula

$$
\frac{1}{r+1}\binom{2r}{r}.
$$

![](https://www.google.com/s2/favicons?domain=https://www.numdam.org&sz=32)numdam.org+1

#### **Reproduction of the relevant data from Table 3**

Torelli (2006), p. 118 — relevant columns

Enumeration by sequence length, not maximum element

| Length | Binomial | Goldbach |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 2 | 2 |
| 3 | 5 | 5 |
| 4 | 14 | 17 |
| 5 | 42 | 65 |
| 6 | 132 | 292 |
| 7 | 429 | 1434 |
| 8 | 1430 | 7875 |

Binomial — Catalan numbersGoldbach — A167809

n=4

14

17

n=5

42

65

n=6

132

292

n=7

429

1,434

n=8

1,430

7,875

Bars normalized separately within each length to show the relative sizes of the two classes.

Both fingerprints in the claim sheet appear in Torelli's table, without disagreement. The first two values are supplied in the table caption. ![](https://www.google.com/s2/favicons?domain=https://www.numdam.org&sz=32)numdam.org

#### **Definition and offset comparison**

This comparison is essential: a numerical coincidence alone would not establish prior art.

Let the lab's admissible set be

$$
B=\{1=b_1<b_2<\cdots<b_n\}.
$$

Adjoin zero and translate:

$$
A=\{0\}\cup B,\qquad
T=1+A.
$$

Thus Torelli's sequence has elements

$$
t_0=1,\qquad t_i=b_i+1
\quad(1\leq i\leq n).
$$

Torelli calls this a sequence of ****length** $n$**, although it contains $n+1$ elements.

The lab's admissibility condition is equivalent to

$$
[0,b_n]\subseteq A+A.
$$

Since $0\in A$ and $b_n\in A$, the endpoint $b_n$ is automatically represented.

Torelli's Goldbach condition is

$$
[2,t_n]\subseteq T+T.
$$

But

$$
T+T=2+(A+A).
$$

Consequently,

$$
\begin{aligned}
[2,t_n]\subseteq T+T
&\iff [0,b_n-1]\subseteq A+A\\
&\iff [0,b_n]\subseteq A+A.
\end{aligned}
$$

This gives a bijection between the objects counted in the two formulations.

There is no difference in counting labelled versus unlabelled objects, no quotient by reflection or translation, and no maximum-range or extremality requirement.

#### **Comparison with the lab's Dyck-word proof**

The positions $b_1,\ldots,b_n$ of the up-steps of a Dyck word of semilength $n$ are characterized exactly by

$$
1=b_1<b_2<\cdots<b_n,
\qquad b_i\leq2i-1.
$$

Under the translation above, this condition becomes

$$
t_i=b_i+1\leq2i.
$$

This is precisely Torelli's Definition 10.

### **The two constructions are equivalent**

Illustration with semilength 4![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%20140%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2220%22%20x2%3D%22300%22%20y1%3D%22105%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Cline%20x1%3D%2220%22%20x2%3D%22300%22%20y1%3D%2280%22%20y2%3D%2280%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Cline%20x1%3D%2220%22%20x2%3D%22300%22%20y1%3D%2255%22%20y2%3D%2255%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Cline%20x1%3D%2220%22%20x2%3D%22300%22%20y1%3D%2230%22%20y2%3D%2230%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Cline%20x1%3D%2220%22%20x2%3D%2220%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%2220%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2255%22%20x2%3D%2255%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%2255%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E1%3C%2Ftext%3E%3Cline%20x1%3D%2290%22%20x2%3D%2290%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%2290%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E2%3C%2Ftext%3E%3Cline%20x1%3D%22125%22%20x2%3D%22125%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22125%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E3%3C%2Ftext%3E%3Cline%20x1%3D%22160%22%20x2%3D%22160%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22160%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E4%3C%2Ftext%3E%3Cline%20x1%3D%22195%22%20x2%3D%22195%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22195%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E5%3C%2Ftext%3E%3Cline%20x1%3D%22230%22%20x2%3D%22230%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22230%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E6%3C%2Ftext%3E%3Cline%20x1%3D%22265%22%20x2%3D%22265%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22265%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E7%3C%2Ftext%3E%3Cline%20x1%3D%22300%22%20x2%3D%22300%22%20y1%3D%2220%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22300%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E8%3C%2Ftext%3E%3Cline%20x1%3D%2220%22%20y1%3D%22105%22%20x2%3D%22300%22%20y2%3D%22105%22%20stroke%3D%22currentColor%22%20opacity%3D%22.45%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%22105%22%20x2%3D%2255%22%20y2%3D%2280%22%20stroke%3D%22%2327866c%22%20stroke-width%3D%223.5%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2255%22%20y1%3D%2280%22%20x2%3D%2290%22%20y2%3D%2255%22%20stroke%3D%22%2327866c%22%20stroke-width%3D%223.5%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22125%22%20y1%3D%2280%22%20x2%3D%22160%22%20y2%3D%2255%22%20stroke%3D%22%2327866c%22%20stroke-width%3D%223.5%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22195%22%20y1%3D%2280%22%20x2%3D%22230%22%20y2%3D%2255%22%20stroke%3D%22%2327866c%22%20stroke-width%3D%223.5%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%2290%22%20y1%3D%2255%22%20x2%3D%22125%22%20y2%3D%2280%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%223%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22160%22%20y1%3D%2255%22%20x2%3D%22195%22%20y2%3D%2280%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%223%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22230%22%20y1%3D%2255%22%20x2%3D%22265%22%20y2%3D%2280%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%223%22%20stroke-linecap%3D%22round%22%2F%3E%3Cline%20x1%3D%22265%22%20y1%3D%2280%22%20x2%3D%22300%22%20y2%3D%22105%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%223%22%20stroke-linecap%3D%22round%22%2F%3E%3Ccircle%20cx%3D%2255%22%20cy%3D%22105%22%20r%3D%223.5%22%20fill%3D%22%2327866c%22%2F%3E%3Ccircle%20cx%3D%2290%22%20cy%3D%22105%22%20r%3D%223.5%22%20fill%3D%22%2327866c%22%2F%3E%3Ccircle%20cx%3D%22160%22%20cy%3D%22105%22%20r%3D%223.5%22%20fill%3D%22%2327866c%22%2F%3E%3Ccircle%20cx%3D%22230%22%20cy%3D%22105%22%20r%3D%223.5%22%20fill%3D%22%2327866c%22%2F%3E%3C%2Fsvg%3E)

U U D U D U D D

Lab's up-step positions

$$
B=\{1,2,4,6\}
$$

Adjoin zero and translate by oneTorelli's binomial sequence

$$
T=\{1,2,3,5,7\}
$$

The identical index constraints describe the identical Catalan-counted family.

Torelli proves that these sequences are Goldbach by considering the binary indicator vector. If a prefix has strictly more ones than zeros, its convolution with its reversal has a positive term.

In the lab's notation, this is the following elementary argument. For every integer $x$ with $1\leq x\leq b_n$, the Dyck prefix property gives

$$
|A\cap[0,x]|
\geq 1+\left\lceil\frac{x}{2}\right\rceil
>\frac{x+1}{2}.
$$

Put $S=A\cap[0,x]$. Both $S$ and $x-S$ are subsets of the same $(x+1)$-element interval and both contain more than half of its elements. They must intersect. Hence $x=u+v$ for some $u,v\in A$.

Removing any occurrence of zero converts this into a representation by at most two elements of $B$.

This is Torelli's binary-convolution argument expressed using sets and Dyck words.

****Finding F1 therefore establishes more than an earlier occurrence of the numerical inequality: it establishes earlier publication of the particular Catalan injection proposed by the lab.****

### **F2 — OEIS A167809: the conjecture remains recorded as such**

****Bibliographic record:**** Yogy Namara, OEIS A167809, **Number of admissible bases in the postage stamp problem for n denominations and h = 2 stamps**, submitted 12 November 2009.

Source: [OEIS A167809](https://oeis.org/A167809), inspected through its indexed entry text because direct retrieval returned an access error.

- Location: COMMENTS.
- Search log: rows 1–3, 5–6, 12–14, 54.
- Status: `read in full text` — indexed entry version.
- Relation: same statement, recorded as a conjecture rather than a proved result.
- First public date of the relevant comment: 16 May 2022, according to its attribution.

Quotation:

> Conjecture: a(n) >= A000108(n). - Michael Chu, May 16 2022

The inspected entry also explicitly cross-references A008932. Torelli's 2006 article is not among the direct links in the inspected A167809 entry.

The indexed entry is marked approved. The current edit history and pending draft could not be inspected. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **F3 — OEIS A008932: an equivalent enumeration already links the proof**

****Bibliographic record:**** Mauro Torelli, OEIS A008932, **Number of increasing sequences of Goldbach type of length n; a(0) = 1 by convention**.

Source: [A008932 internal-format entry](https://oeis.org/A008932/internal).

- Locations: definition, COMMENTS, REFERENCES and LINKS; particularly internal lines 25–64.
- Search log: rows 4–6, 10–11, 16, 19, 47.
- Status: `read in full text`.
- Relation: same counting sequence, with an additional $n=0$ term, and an existing link to the decisive proof.
- Earliest date of the original OEIS submission: not established.
- Relevant comments: David S. Newman, 17 February 2009; correction attributed to Martin Fuller, 28 April 2025.

Quotation from the corrected equivalence:

> A Goldbach sequence is then an increasing basis with each element increased by 1.

The entry's reference list identifies Torelli's 1996 preprint, and its LINKS section contains the 2006 publication.

The terms of A008932 coincide with A167809 at every displayed common index, from $n=1$ through $n=19$.

The correspondence is not merely conjectural. The bijection given under F1 proves it directly.

****Consequence:**** the mathematical result is already available through an existing OEIS reference, even though its relevance to Chu's conjecture is not explicitly explained in A167809. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **F4 — Possible earlier priority: Torelli's 1996 preprint**

****Bibliographic record:**** Mauro Torelli. **Increasing integer sequences and Goldbach's conjecture**. Preprint, 1996.

- Stable record inspected: [OEIS A008932 internal format](https://oeis.org/A008932/internal), REFERENCES.
- Independent bibliographic attestation: Cook and Kleber, 2000, reference [10], discussed in F5.
- Search log: rows 40–41.
- Status: `known from a citation`.
- Relation: potentially the same result; contents not verified.
- Reported date: 1996.

Bibliographic quotation:

> M. Torelli, Increasing integer sequences and Goldbach's conjecture, preprint, 1996.

The agreement of the author and title makes the preprint a particularly strong candidate for an earlier version of F1.

Nevertheless, ****I did not obtain the actual 1996 manuscript****. It is not established by this search that the Catalan argument was already present in that version. Nor was its precise public circulation date determined.

The earliest verified date for the proof remains 2006. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

### **F5 — Independent evidence of the preprint's existence before 2000**

****Bibliographic record:**** Matthew Cook and Michael Kleber. **Tournament Sequences and Meeussen Sequences**. Electronic Journal of Combinatorics, ****7**** (2000), Research Paper 44.

Full text: [arXiv:math/0002220](https://arxiv.org/html/math/0002220).

- Locations: introductory discussion and reference [10].
- Search log: rows 38, 40, 44.
- Status: `read in full text`.
- Relation: related only; independent evidence for the earlier Torelli manuscript.
- First public date: February 2000.

Reference [10] identifies:

> Mauro Torelli, Increasing integer sequences and Goldbach's conjecture

Cook and Kleber study increasing sequences subject to additive representation constraints. Their principal Meeussen-sequence problem concerns subset-sum representation properties rather than the precise order-two admissibility condition of A167809.

I did not identify an independent statement of the target Catalan lower bound in their paper.

Its importance for this investigation is chronological: it corroborates the existence of the Torelli preprint years before the 2006 journal publication. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F6 — Kohonen, 2014: admissible bases and A167809**

****Bibliographic record:**** Jukka Kohonen. **A meet-in-the-middle algorithm for finding extremal restricted additive 2-bases**. Journal of Integer Sequences, ****17**** (2014), Article 14.6.8.

Full text: [arXiv:1403.5945](https://arxiv.org/html/1403.5945).

- Locations: Section 3, Lemma 3; computational examples in Section 5.
- Search log: rows 30, 46 and the links of A167809.
- Status: `read in full text`.
- Relation: same admissible objects; related enumeration and algorithmic results.
- First public date: 24 March 2014, arXiv.

Quotation, Lemma 3:

> the partial basis $A_i$ is admissible

Kohonen establishes the hereditary prefix condition and uses admissible prefixes to enumerate restricted additive bases efficiently.

The paper refers to A167809 and agrees with its enumeration. It does not provide an earlier occurrence of the Catalan construction identified in F1.

A restricted additive basis covers the full interval up to twice its maximum. An admissible basis need only cover the interval up to its maximum. The paper distinguishes these notions. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F7 — Kohonen, 2015: independent computational confirmation**

****Bibliographic record:**** Jukka Kohonen. **Early Pruning in the Restricted Postage Stamp Problem**. Preprint, 2015.

Full text: [arXiv:1503.03416](https://arxiv.org/html/1503.03416).

- Location: Section 3, example following Figure 1.
- Search log: rows 30, 46 and the links of A167809.
- Status: `read in full text`.
- Relation: same enumeration; computational and algorithmic results.
- First public date: 11 March 2015.

Quotation:

> there are $9\,041\,908\,204$ admissible $15$-prefixes

This matches

$$
a(15)=9\,041\,908\,204.
$$

The paper is concerned with pruning searches for restricted bases, not with the Catalan lower bound.

No numerical contradiction was found. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F8 — Zhao, 2009: the ballot-sequence argument in additive combinatorics**

****Bibliographic record:**** Yufei Zhao. **Constructing MSTD sets using bidirectional ballot sequences**. Journal of Number Theory, ****130****(5), 1212–1220, 2010.

Full text: [arXiv:0908.4442](https://arxiv.org/html/0908.4442).

- Locations: Section 2, Lemma 2.1 and its proof; Section 3, Definition 3.1 and Theorem 3.3.
- Search log: rows 18, 53, 65.
- Status: `read in full text`.
- Relation: same local mathematical mechanism, applied to a different additive-basis problem.
- First public date: 31 August 2009.

Zhao considers a set $M\subseteq[1,m]$ satisfying strict majority conditions in every prefix and every suffix.

His Lemma 2.1 concludes

$$
M+M=[2,2m].
$$

Quotation from the proof:

> by the pigeonhole principle, there is some $y$ so that $y,x-y\in M$

The prefix half of Zhao's argument alone gives the lower-interval sumset property needed for admissibility.

The additional suffix condition supplies upper-interval coverage, which is not required in the Athanor claim.

Zhao also explicitly invokes classical ballot-sequence enumeration. Thus the relevant sumset argument and ballot terminology were independently present together in the literature by 2009.

I did not find the explicit A167809 cardinality-indexed Catalan lower bound in Zhao's article. Torelli's publication is earlier and more directly applicable. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F9 — Numerical sets: a different enumeration of finite additive bases**

****Bibliographic record:**** Jeremy Marzuola and Andy Miller. **Counting numerical sets with no small atoms**. Journal of Combinatorial Theory, Series A, ****117****(6), 650–667, 2010.

Full text: [arXiv:0805.3493](https://arxiv.org/html/0805.3493).

- Locations: discussion following Theorem 19 and preceding Corollary 20; references [GN] and [T].
- Search log: rows 38, 45.
- Status: `read in full text`.
- Relation: related only; different counting parameter.
- First public date: 22 May 2008.

Quotation concerning Torelli's terminology:

> a finite additive 2-basis is called a (finite) 'Goldbach sequence'

The authors relate finite additive bases to numerical sets and obtain asymptotic enumeration results. They cite Torelli's 2006 paper and associate the fixed-maximum enumeration with OEIS A008929.

Their counting parameter concerns the size of the interval being covered, not a prescribed number of denominations.

Consequently, their exponential asymptotic result is not directly the inequality investigated here.

This work provides independent confirmation that Goldbach-sequence terminology was recognized in additive-basis research. It also supplies an additional vocabulary route through numerical sets and numerical semigroups. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F10 — Grekos et al., 2003: the same numerical sequence before A167809**

****Bibliographic record:**** Georges Grekos, Labib Haddad, Charles Helou and Jukka Pihko. **On the Erdős–Turán conjecture**. Journal of Number Theory, ****102****(2), 339–352, 2003.

Full-text copy: [On the Erdős–Turán conjecture](https://www.academia.edu/95519848/On_the_Erd%C5%91s_Tur%C3%A1n_conjecture).

- Locations: Section 3, definitions of the basis families; Section 6.2, Bases count.
- Search log: rows 43, 66–68.
- Status: `read in full text`.
- Relation: same enumeration, but not a verified proof of the Catalan lower bound.
- First verified public date: 2003.

The numerical passage in Section 6.2 gives the cardinality-indexed counts

$$
1,1,2,5,17,65,292,1434,7875,47098.
$$

Quotation introducing the relevant passage:

> 6.2. Bases count.

The zero-containing basis convention accounts for the leading additional $1$.

| Cardinality including zero | Grekos et al. | A167809 index |
| --- | --- | --- |
| 2 | 1 | 1 |
| 3 | 2 | 2 |
| 4 | 5 | 3 |
| 5 | 17 | 4 |
| 6 | 65 | 5 |
| 7 | 292 | 6 |
| 8 | 1434 | 7 |
| 9 | 7875 | 8 |
| 10 | 47098 | 9 |

The authors report these as computational results obtained using Maple.

I found no explicit Catalan argument in the inspected full text. This paper nevertheless independently establishes the earlier existence of the enumeration, including the complete numerical fingerprint supplied in the claim sheet. ![](https://www.google.com/s2/favicons?domain=https://www.academia.edu&sz=32)Academia.edu

### **F11 — Recent work: Nathanson's 2026 research programme**

****Bibliographic record:**** Melvyn B. Nathanson. **Problems in additive number theory, VII: The structure of additive h-bases for n**. Preprint, 2026.

Full text: [arXiv:2605.26425](https://arxiv.org/html/2605.26425).

- Locations: Sections 1–4 and Section 8, Notes.
- Search log: row 49.
- Status: `read in full text`.
- Relation: related only.
- First public date: 26 May 2026, according to arXiv submission metadata.
- Latest recorded revision: 8 June 2026.

Quotation from the abstract:

> The problems are designed, in part, to be susceptible to solution by AI.

The article develops new questions concerning additive $h$-bases, segment bases, interval bases and their structural properties.

Section 4 discusses the enumeration of subsets of a prescribed interval and explicitly references OEIS A066062. Its reference list connects the topic with older German research on Abschnittsbasen and recent work on the enumeration of finite additive bases.

No explicit Catalan lower bound for A167809 was identified in the full text.

This is evidence of current activity in the surrounding field, including research deliberately formulated for AI-assisted mathematical discovery. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

### **F12 — Recent enumeration result: Weltge and Zyhalko, 2026**

****Bibliographic record:**** Stefan Weltge and Konrad Zyhalko. **On the number of finite additive 2-bases**. Preprint, 2026.

Full text: [arXiv:2605.19449](https://arxiv.org/html/2605.19449).

- Locations: Section 1, definition of $\Gamma(n)$, and Theorem 1.1.
- Search log: row 50; backward citation chasing from F11.
- Status: `read in full text`.
- Relation: related only; substantial result for a different counting parameter.
- First public date: 19 May 2026.
- Revised: 21 May 2026.

Their family is

$$
\Gamma(n)=
\{X\subseteq[0,n]:[0,n]\subseteq X+X\}.
$$

Theorem 1.1 states that there exists an absolute constant $\alpha>0$ such that

$$
|\Gamma(n)|\geq\alpha\,2^{n+1}
$$

for every nonnegative integer $n$.

The authors cite Marzuola and Miller's earlier asymptotic work and give a short elementary probabilistic proof.

Quotation describing their objective:

> the number of additive 2-bases for $n$ grows exponentially

The distinction from the Athanor claim is important:

- Their $n$ specifies the interval endpoint.
- A167809's $n$ specifies the cardinality of the positive denomination set.

The result cannot be identified directly with the Catalan inequality without additional analysis of the cardinality distribution.

The arXiv version history reports a minor correction to the proof of Theorem 1.1. It is not a correction or contradiction of the Athanor claim. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F13 — Earlier ballot-sequence enumeration literature**

****Bibliographic record:**** Leonard Carlitz, D. P. Roselle and R. A. Scoville. **Some remarks on ballot-type sequences of positive integers**. Journal of Combinatorial Theory, Series A, ****11**** (1971), 258–271.

- Bibliographic record inspected in Torelli's publisher reference list, reference [2].
- Search log: rows 38, 42.
- Status: `known from a citation`.
- Relation: earlier enumeration machinery; exact relationship to additive admissibility not verified.
- Publication date: 1971.

Torelli expressly credits an adaptation of Theorem 1 of this paper in his own Theorem 4.

This is a relevant earlier source for the Catalan and constrained-increasing-sequence enumeration component.

However, I did not obtain and inspect the original theorem in full text. I therefore cannot conclude that Carlitz, Roselle and Scoville already established the additive-basis property.

No quotation of their mathematical statement is supplied because the original text was not read. ![](https://www.google.com/s2/favicons?domain=https://www.cambridge.org&sz=32)Cambridge Core+1

### **F14 — Recent AI-assisted additive-basis work**

****Bibliographic record:**** Wouter van Doorn, Pietro Monticone and Melvyn B. Nathanson. **Positivity and negativity for h-bases for n**. Preprint, 2026.

Full text: [arXiv:2610.19470](https://arxiv.org/html/2610.19470).

- Locations: abstract, Section 1 and Section 6, AI usage.
- Search log: row 51; forward investigation of F11.
- Status: `read in full text`.
- Relation: related only.
- First public date: 14 October 2026.
- Latest recorded revision: 8 November 2026.

Quotation from the abstract:

> autonomously discovered and formally verified in Lean by Aristotle

The results address the effect of allowing negative elements in finite additive bases and compare corresponding extremal range functions.

They do not concern the cardinality-indexed enumeration of admissible positive bases or a Catalan injection.

This is a concrete independent example of AI-assisted mathematical research in the neighbouring problem class within the requested 24-month period. It is not competing prior art for the exact claim. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F15 — Michael Chu's earlier question about ballot sequences and additive bases**

****Bibliographic record:**** Michael Chu. **Generating restricted finite additive 2-bases from doubly-eager bit-strings**. Mathematics Stack Exchange, 27 October 2021.

Full text: [Mathematics Stack Exchange question 4289439](https://math.stackexchange.com/questions/4289439/generating-restricted-finite-additive-2-bases-from-doubly-eager-bit-strings).

- Locations: definitions of left-eager, right-eager and doubly-eager strings; main conjecture; update of 26 October 2023.
- Search log: rows 53–54.
- Status: `read in full text`.
- Relation: related conjecture, with a different and stronger sumset coverage requirement.
- First public date: 27 October 2021.

Quotation:

> I conjecture that the set of nonnegative integers associated with any doubly-eager string is a restricted finite additive $2$-basis.

Chu's construction takes positions of ones in a binary string satisfying strict majority conditions from both ends.

The post predates his May 2022 A167809 comment. It establishes that the author was already investigating the relationship between ballot-like strings and additive bases.

It does not explicitly state the Catalan lower bound under investigation.

The conjecture in this separate post is covered by Zhao's Lemma 2.1 from 2009, after translating between zero-based and one-based indexing. Chu's 2023 update identifies the established terminology as bidirectional ballot sequences.

This finding does not establish whether Chu was aware of Torelli's article when he submitted his 2022 OEIS comment. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

## **Answers**

### **Q1. Is the statement, or a stronger one, already established? Where, by whom, when?**

****Yes. Confidence: high.****

Mauro Torelli established the same result in his 2006 paper **Increasing integer sequences and Goldbach's conjecture**.

He proved that increasing sequences satisfying $a_i\leq2i$ have the Goldbach property and established that their enumeration by length gives the Catalan numbers.

The lab's Dyck-word construction corresponds bijectively to these binomial sequences under adjoining zero and translating by one.

This is not merely an application of an unrelated general theorem discovered during the present search. The earlier publication contains the same sufficient condition, the same prefix argument, the same Catalan enumeration and both numerical fingerprints.

A 1996 preprint of the same title is independently attested, but its proof contents remain unverified.

****Findings:**** F1, F4, F5, F8, F13.

### **Q2. Is the result already in the OEIS?**

****Yes, indirectly as a proof reference. Confidence: high for published indexed entries; low for pending drafts.****

The inspected A167809 entry contains:

- Chu's conjecture dated 16 May 2022;
- the correct numerical sequence;
- a cross-reference to A008932.

A008932 contains the equivalent Goldbach-sequence enumeration, the 1996 Torelli preprint reference, and a direct link to Torelli's 2006 paper.

In particular,

$$
\boxed{A167809(n)=A008932(n)\quad(n\geq1).}
$$

A008932 additionally defines its zeroth term as $1$.

I did not find an explicit acknowledgement of Torelli's Catalan proof in A167809 itself. The pending draft and complete modification history were inaccessible.

****Findings:**** F1–F4.

### **Q3. Is the statement contradicted anywhere?**

****No. Confidence: high.****

No counterexample or conflicting numerical value for an identically defined object was found.

The numerical comparison is consistent across the independent 2003 computational results, the 2006 publication, the two OEIS entries and Kohonen's later computational work.

More decisively, the construction is mathematically valid. A counterexample to the universal inequality is ruled out by the proof itself.

Apparent differences in related sources arise from:

- including or excluding the initial zero;
- counting by maximum element instead of cardinality;
- imposing full restricted-basis coverage rather than admissibility;
- optimizing range instead of enumerating all admissible sets.

These differences do not constitute contradictions.

****Findings:**** F1–F3, F6–F10, F12.

### **Q4. Is the object known under another name or in another field?**

****Yes. Confidence: high.****

The most consequential alternative terminology is:

| Lab terminology | Established alternative |
| --- | --- |
| Admissible positive additive 2-basis | Goldbach sequence |
| Admissible prefix | Prefix of an increasing basis |
| Dyck-generated admissible set | Binomial sequence, after translation |
| Dyck prefix condition | Binary-prefix majority or ballot property |
| Admissibility proof | Positive reflected convolution or sumset pigeonhole argument |

The exact result was found under this alternative vocabulary rather than solely by searching the A-number.

Other connected fields include numerical-set enumeration, additive combinatorics, the postage stamp problem and research on more-sums-than-differences sets.

Repeating Q1–Q3 under the Goldbach-sequence and binomial-sequence vocabulary gives affirmative prior art in Torelli, an existing OEIS reference in A008932, and no contradiction.

****Findings:**** F1, F3, F8, F9, F10, F15.

### **Q5. Is someone working on it now?**

****No current independent work on the exact claim was identified. Confidence: medium to low.****

The surrounding field is demonstrably active.

May

# **19**

2026

****Weltge and Zyhalko****

Exponential lower bounds on the number of finite additive 2-bases, indexed by interval endpoint.

[arXiv:2605.19449](https://arxiv.org/abs/2605.19449) — F12

May

# **26**

2026

****Nathanson****

Research programme on finite additive bases, explicitly including problems suitable for AI-assisted solution.

[arXiv:2605.26425](https://arxiv.org/abs/2605.26425) — F11

Oct

# **14**

2026

****Van Doorn, Monticone and Nathanson****

Additive-basis extremal problems with AI-discovered and Lean-verified proofs.

[arXiv:2610.19470](https://arxiv.org/abs/2610.19470) — F14

None of these publications establishes a newly discovered solution to Chu's exact conjecture. The independent GitHub, Zenodo and recent-preprint searches likewise revealed no verified competing claim.

This negative conclusion is necessarily weaker than the positive identification of Torelli's prior art because repositories, recent conference talks and unindexed manuscripts were not exhaustively covered.

****Findings:**** F11, F12, F14.

## **Verdict**

# **known-present**

Exact construction previously published; proof source already linked in an equivalent OEIS entry.

The claimed inequality and its proposed Dyck-word proof are mathematically equivalent to the Catalan enumeration of binomial Goldbach sequences established by Mauro Torelli in 2006. The original paper is already linked in A008932, which counts the same objects as A167809. I therefore classify the result as `known-present`, taking the requested OEIS scope to include equivalent entries and their references. The explicit resolution of Chu's conjecture is still missing from the inspected A167809 entry, so the proposed OEIS edit remains useful as a bibliographic correction, but not as the announcement of a new mathematical result.

### **Recommended OEIS submission**

Since the lab intends to submit a link line rather than a comment, the appropriate source is the original publication:

****Suggested LINKS entry****

Mauro Torelli, [Increasing integer sequences and Goldbach's conjecture](https://www.numdam.org/article/ITA_2006__40_2_107_0.pdf), RAIRO Theor. Inform. Appl. 40 (2006), 107–121, pp. 113, 116 and 118 (proof of Chu's conjecture).

The lab's independently obtained proof could still be documented as an independent rediscovery or an exposition in modern Dyck-word terminology, with appropriate attribution to Torelli.

I would not recommend submitting a new counting sequence or representing the injection itself as original research.

## **Not covered**

The following limitations prevent this report from being described as a completely exhaustive literature search under every requirement of `LITERATURE-SEARCH.md`.

| Source or requirement | Limitation |
| --- | --- |
| Torelli's 1996 preprint | Original manuscript not located. Its mathematical contents and exact circulation date remain unverified. |
| OEIS live access | Direct retrieval of A167809 and several related resources returned access errors. Indexed entry texts were used instead. |
| OEIS history | Complete revision history not obtained. |
| OEIS pending drafts | Not accessible; no conclusion about unpublished edits. |
| OEIS native sequence search | Full native search of the terms, shifted terms and differences could not be completed. Indexed web searches were substituted. |
| OEIS cross-references | The principal explicit cross-references and Catalan entry were investigated. All contextual and recursively linked entries were not read in full. |
| zbMATH Open | Native bibliographic search did not return an accessible result set. Only indexed searches were possible. |
| Google Scholar | Native search and citing-document lists were inaccessible. |
| OpenAlex and Semantic Scholar | Indexed searches were performed, but complete native citation graphs were not obtained. |
| Crossref | Direct API access failed. The publisher's Crossref-based citing list was inspected instead. |
| Citation-chasing saturation | Several backward and forward branches were followed. Exhaustive iteration until a demonstrable zero-new-record round was not achieved. |
| Older postage-stamp literature | Alter and Barnett (1980), Challis (1993), Lunnon (1969), Mossige (1981), and Guy's section C12 were not all obtained and read in full. |
| Classical German literature | Rohrbach, Stöhr, Hofmeister and related Abschnittsbasen publications were not systematically inspected in original full text. |
| Carlitz–Roselle–Scoville (1971) | Original full text not obtained. |
| SeqFan | Indexed archive search performed; complete historical archive not downloaded or examined message by message. |
| Erdős Problems | Indexed searches performed; direct access to relevant pages was restricted. |
| GitHub and Zenodo | Public indexed searches performed; exhaustive repository code search, commit history inspection and unindexed deposits not covered. |
| Recent talks and contests | No exhaustive survey of seminar recordings, slides, conference abstracts or contest archives. |
| AI-agent result collections | Public indexed searches and related 2026 publications examined; no exhaustive inventory of all public agent-result collections. |
| Languages | English, French, German, Russian, Italian and Chinese queries used. Dedicated searches in Japanese, Polish, Hungarian, Spanish and other languages were not undertaken. |
| Search record counts | Exact hit totals and total numbers of screened snippets could not consistently be reconstructed; NR was recorded rather than estimated. |

These limitations matter principally for establishing ****absolute earliest priority****, the current draft status of A167809, and the completeness of the recent-work survey.

They do not materially weaken the decisive finding. The 2006 primary source was obtained and inspected, the relevant mathematical statements were located, the definitions and offsets were reconciled, and the two numerical fingerprints were verified against its published table.

****Final assessment:**** the Athanor proof is valid, but its mathematical content is not new. Torelli's 2006 article is sufficient to resolve Chu's 2022 conjecture and should receive the primary attribution.
