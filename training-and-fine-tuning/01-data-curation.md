---
format: 2
course: training-and-fine-tuning
order: 1
slug: data-curation
title: Data curation
promise: Explain how a raw web crawl becomes a measured training mix, build and test each stage (extraction, filters, deduplication, decontamination, mixing), and compute what the weights and the epoch cap do to it.
visibility: public
video: false
minutes: 50
objectives:
  - Explain why extraction, language identification, filtering, deduplication, decontamination and mixing are separate steps with separate failure modes
  - Compute the chance that MinHash with b bands of r hashes flags a pair of documents at a given Jaccard similarity, and design a bucketed, verified dedup run for a billion documents
  - Compute how many epochs each source receives from a mix, set weights under an epoch cap, and say how much a repeated token is worth
  - Explain why a quality classifier defines "quality" by its positive examples, and compare the DCLM and FineWeb-Edu recipes
  - Run an n-gram decontamination check against an evaluation set, say what it cannot catch, and describe how post-training data is deduplicated, scored and decontaminated
prerequisites: [next-token-prediction]
sources:
  - { id: T5, title: "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (arXiv 1910.10683)", url: "https://arxiv.org/abs/1910.10683", used_for: "section 2.2 (C4 filtering rules), section 3.4 (Tables 8 and 9: filtered vs. unfiltered data, repeated data)" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.1 (web data curation, PII filters, deduplication, data mix, annealing), section 4.2.3 (post-training data processing), section 5.1.4 (contamination analysis)" }
  - { id: CS336, title: "Stanford CS336: Language Modeling from Scratch, lecture 14 (Data II) notes, lecture_14.py", url: "https://cs336.stanford.edu/", used_for: "filtering as target-vs-raw, MinHash and LSH, epoch caps in data mixing, simulated epoching" }
  - { id: CS336A4, title: "CS336 Spring 2026 Assignment 4: Data (cs336_assignment4_data.pdf)", url: "https://github.com/stanford-cs336/assignment4-data", used_for: "WARC, WET and WAT formats; the stage list; Gopher rule subset; PII masking and toxicity filters; fastText language identification; exact line deduplication; MinHash and LSH" }
  - { id: GPT3, title: "Language Models are Few-Shot Learners (arXiv 2005.14165)", url: "https://arxiv.org/abs/2005.14165", used_for: "section 2.2 and Table 2.2 (data mix), appendix A (classifier filter, fuzzy deduplication), appendix C (13-gram decontamination, the filtering bug, Table C.1)" }
  - { id: Dedup, title: "Deduplicating Training Data Makes Language Models Better (arXiv 2107.06499)", url: "https://arxiv.org/abs/2107.06499", used_for: "MinHash configuration, near-duplicate rates, memorization results" }
  - { id: C4Docs, title: "Documenting Large Webtext Corpora: A Case Study on the Colossal Clean Crawled Corpus (arXiv 2104.08758)", url: "https://arxiv.org/abs/2104.08758", used_for: "effects of blocklist filtering on C4" }
  - { id: FineWeb, title: "The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale (arXiv 2406.17557)", url: "https://arxiv.org/abs/2406.17557", used_for: "sections 3.2 to 3.4 (WARC against WET extraction, base filtering, MinHash settings, global against per-snapshot deduplication), section 4 (FineWeb-Edu), appendix E.1" }
  - { id: DCLM, title: "DataComp-LM: In search of the next generation of training sets for language models (arXiv 2406.11794)", url: "https://arxiv.org/abs/2406.11794", used_for: "sections 4.2 to 4.6 (extraction, deduplication, the fastText quality filter, decontamination)" }
  - { id: DataConstrained, title: "Scaling Data-Constrained Language Models (arXiv 2305.16264)", url: "https://arxiv.org/abs/2305.16264", used_for: "equation 5 (value of repeated tokens), the fitted R* of about 15, the 4-epoch result, section 6" }
  - { id: UniMax, title: "UniMax: Fairer and more Effective Language Sampling for Large-Scale Multilingual Pretraining (arXiv 2304.09151)", url: "https://arxiv.org/abs/2304.09151", used_for: "temperature sampling, Algorithm 1" }
  - { id: DoReMi, title: "DoReMi: Optimizing Data Mixtures Speeds Up Language Model Pretraining (arXiv 2305.10429v4)", url: "https://arxiv.org/abs/2305.10429", used_for: "proxy-model domain weights; the 280M to 8B transfer and the reported gains" }
  - { id: Phi1, title: "Textbooks Are All You Need (arXiv 2306.11644)", url: "https://arxiv.org/abs/2306.11644", used_for: "section 2.1 (classifier on annotated samples), synthetic textbook data" }
  - { id: Collapse, title: "The Curse of Recursion: Training on Generated Data Makes Models Forget (arXiv 2305.17493)", url: "https://arxiv.org/abs/2305.17493", used_for: "model collapse: the tails of the distribution disappear" }
  - { id: Tulu3, title: "Tulu 3: Pushing Frontiers in Open Language Model Post-Training (arXiv 2411.15124)", url: "https://arxiv.org/abs/2411.15124", used_for: "section 3.2 (prompt decontamination), appendix B.2 (contamination in public datasets)" }
checked: 2026-11-25
---
## In brief

Imagine a chef who is handed every box of food from every shop in a city and told to cook a menu for a million people. Most of the boxes are packaging. Some food has spoiled. Some shops sent the same dish sixty thousand times. And the shops are very different sizes: one supermarket sent a hundred times more than the bakery.

A sensible chef does a few jobs before cooking. Unpack the boxes. Throw away the spoiled and the useless. Keep one copy of each dish. Check that no dish on the menu is secretly the exam the guests will be tested on. Then decide the menu: how much of the dinner comes from the supermarket and how much from the bakery. The bakery's bread may deserve a bigger share than its size suggests, but serving the same loaf at every table does not teach anyone about food.

Training a language model starts the same way. The "food" is text from the web, and the model becomes whatever text it is fed, in the proportions it is fed. These jobs are called **data curation**. They happen before any expensive computer time is spent, so they are some of the cheapest ways to change how a model behaves, and none of them can be undone once the model is trained.

Where the analogy breaks: a chef can taste. The curation pipeline cannot. It copies someone's examples of "good" and keeps what looks like them. If the examples are narrow, the menu is narrow, and nobody tastes the result until the model is trained. That is why every stage here is tested by an experiment or by reading samples, not by trusting a rule.

## 1. What a crawl contains, and the stages

The T5 authors describe Common Crawl, a public web archive, as about 20 TB of scraped text per month, and say "the majority of the resulting text is not natural language": it is gibberish, menus, error messages and duplicate text [T5]. Common Crawl publishes three file formats [CS336A4]. A **WARC** file holds the raw crawl: the full HTML of each page plus request metadata. A **WAT** file holds metadata extracted from it (links, titles) as JSON. A **WET** file holds plain text that Common Crawl already extracted from each page. Where a pipeline starts, WARC or WET, is the first decision.

To build their **C4** corpus the T5 authors applied simple rules to one monthly snapshot (section 3 lists them). The result was about 750 GB of text. The same crawl, with the English detector applied but no other filtering, was 6.1 TB. The T5 team trained the same model on both. The filtered corpus beat the unfiltered one on every task they measured; for example 83.28 against 81.46 on the GLUE language-understanding average [T5].

![[diagram: 01-curation-funnel | Four stages turn a crawl into a training mix, and most of the crawl does not survive.]]

A modern pipeline has more stages than four. The stages in this lecture, in the order most pipelines run them, are below. Each has its own failure mode, and each is cheap to get wrong and expensive to find out.

![[diagram: 01-pipeline | Eight stages turn crawled pages into a mix; each removes something different or sets how often text is read.]]

Extraction and language identification decide what counts as text and whose. Rule filters and the PII mask remove what is trivially unusable or unsafe. A model-based filter ranks what remains. Deduplication removes copies. Decontamination removes the exam. The mix decides how often each source is read. Sections 2 to 9 teach them in this order; sections 10 and 11 cover decontamination and the data you curate after pre-training.

## 2. Extraction and language identification

**Extraction** turns the HTML of a page into the text a person would call its content. The difficulty is that the menu, the footer and the cookie banner are visible text too. The FineWeb team found that WET files "retained too much boilerplate and menu text", so they ran the open-source `trafilatura` library on the WARC files instead. In their ablation (a model trained on each, with minimal other filtering) the WARC-based text gave a clearly better model [FineWeb]. DataComp-LM compared three extractors on RefinedWeb's heuristic filters: resiliparse and trafilatura both beat WET text by at least 2.5 points on their CORE benchmark average, and resiliparse was 8 times faster to run, so it chose that one. The DCLM authors note that C4, RedPajama and Dolma v1 started from WET files [DCLM].

Here is the same effect on one small page. The first extractor keeps every visible text node. The second is `trafilatura` 2.4.0, which looks for the main content (install it with `pip install trafilatura`; ignore the urllib3 warning it may print).

```python
from html.parser import HTMLParser
import trafilatura

PAGE = b"""<html><head><title>Bread</title><script>var x = {a: 1};</script></head><body>
<nav><a href="/">Home</a> <a href="/shop">Shop</a> <a href="/login">Log in</a></nav>
<div class="cookie">We use cookies. Accept all</div>
<article><h1>How sourdough rises</h1>
<p>Sourdough rises because wild yeast and lactic acid bacteria feed on the sugars in flour.
The yeast releases carbon dioxide, which the gluten network traps as bubbles.</p>
<p>A warmer kitchen speeds both organisms up, so the same dough that needs twelve hours at
18 degrees Celsius may be ready in five at 27.</p></article>
<footer>Privacy policy | Terms | Copyright 2026 Example Bakery</footer></body></html>"""

class Strip(HTMLParser):                      # keeps every visible text node
    def __init__(self):
        super().__init__(); self.out = []; self.skip = 0
    def handle_starttag(self, tag, attrs):
        self.skip += tag in ("script", "style")
    def handle_endtag(self, tag):
        self.skip -= tag in ("script", "style")
    def handle_data(self, data):
        if not self.skip and data.strip(): self.out.append(data.strip())

s = Strip(); s.feed(PAGE.decode("utf-8"))
print("tag stripper :", len(" ".join(s.out).split()), "words, ends:", " ".join(s.out)[-47:])

t = trafilatura.extract(PAGE, include_comments=False, include_tables=False)
print("trafilatura  :", len(t.split()), "words, ends:", t[-47:].replace("\n", " "))
```

It prints 75 words ending in the footer for the stripper, and 56 words ending with the last sentence of the article for `trafilatura`. The toy page is mine; it shows the failure, not its size on the real web.

**Language identification** then decides which pages belong to which language. The standard tool is a fastText classifier (`lid.176.bin` covers 176 languages) that returns a label and a confidence [CS336A4]. The threshold is a choice with a cost on both sides. T5 kept pages rated English with probability at least 0.99 [T5]. FineWeb kept English pages with a score of at least 0.65 [FineWeb]. A high threshold throws away short or code-mixed pages that are English; a low one lets in text in related languages. Llama 3 used the same family of identifier for 176 languages, ran separate deduplication and quality filters per language, and set the multilingual share "experimentally, balancing model performance on English and multilingual benchmarks"; the final mix gives multilingual text 8% of tokens [Llama3]. These are choices, not facts of nature. A language gets a share only if someone sets a threshold, builds a quality filter for it and measures it. The CS336 handout asks the right question: how do you choose the threshold, and what do you see in the pages just on each side of it [CS336A4]?

## 3. Heuristic filters, PII and toxicity

C4's rules are the classic heuristic filter [T5]. Keep only lines that end in terminal punctuation. Drop pages with fewer than 3 sentences, and lines with fewer than 5 words. Drop any page containing a word from a list of "bad words", the phrase "lorem ipsum", or a curly bracket (a sign of code). Drop lines with boilerplate such as "privacy policy". Keep one copy of any three-sentence span that appears more than once. Every rule is a bet. "Terminal punctuation" removes every list item and heading; "curly bracket" was meant to detect code and removes every page with one.

The bad-words blocklist is the best-studied case. Dodge et al. compared what C4 kept and removed and report that blocklist filtering "disproportionately removes text from and about minority individuals" [C4Docs]. They also found patents, US military websites, machine-generated text and benchmark examples inside the corpus. That is established for the C4 version they audited, not for every later pipeline.

The Gopher paper's rules are broader, and the CS336 handout asks students to implement a subset: drop documents with fewer than 50 or more than 100,000 words, with a mean word length outside 3 to 10 characters, with more than 30% of lines ending in an ellipsis, or with fewer than 80% of words containing an alphabetic character [CS336A4]. The code below is my implementation of those four rules.

**PII masking** replaces personal data in the text with placeholders. The handout's version masks email addresses, phone numbers and IPv4 addresses with regular expressions and counts the replacements [CS336A4]. Llama 3 works one level higher: it removes domains likely to contain high volumes of personally identifiable information, and domains with adult content [Llama3]. Regexes have false positives and false negatives by design, and you should log the hit rate.

```python
import re

def gopher_subset(text):
    """The four rules from the CS336 assignment 4 handout (a subset of Gopher appendix A)."""
    words = text.split()
    lines = [l for l in text.splitlines() if l.strip()]
    if not 50 <= len(words) <= 100_000: return "length"
    if not 3 <= sum(map(len, words)) / len(words) <= 10: return "word length"
    if sum(l.rstrip().endswith("...") for l in lines) / len(lines) > 0.30: return "ellipsis lines"
    if sum(any(c.isalpha() for c in w) for w in words) / len(words) < 0.80: return "non-alphabetic"
    return "keep"

EMAIL = re.compile(r"[\w.+-]+@[\w-]+(?:\.[\w-]+)+")
PHONE = re.compile(r"(?<!\d)(?:\+?1[ .-]?)?\(?\d{3}\)?[ .-]?\d{3}[ .-]?\d{4}(?!\d)")
IPV4  = re.compile(r"(?<![\d.])(?:(?:25[0-5]|2[0-4]\d|1?\d?\d)\.){3}(?:25[0-5]|2[0-4]\d|1?\d?\d)(?![\d.])")

def mask_pii(text):
    n = 0
    for pat, tag in ((EMAIL, "|||EMAIL_ADDRESS|||"), (PHONE, "|||PHONE_NUMBER|||"), (IPV4, "|||IP_ADDRESS|||")):
        text, k = pat.subn(tag, text); n += k
    return text, n

menu = "Home\nShop\nLog in\nCart (0)\nSearch...\nContact us...\nMore...\n"
essay = ("The committee met on Tuesday to review the proposal. " * 8).strip()
print("menu page :", gopher_subset(menu))
print("essay     :", gopher_subset(essay))
print("symbols   :", gopher_subset("#### ---- ==== **** " * 30))

sample = ("Write to jane.doe@example.org or call (415) 555-0132. The server at 192.168.1.20 "
          "failed; ISBN 9780306406157 and order 4155550132999 are not phones. Version 1.2.3.4 is.")
masked, n = mask_pii(sample)
print(n, "masked:", masked)
```

It prints `menu page : length`, `essay     : keep`, `symbols   : non-alphabetic`, and four masks. The masks catch the email, the phone number and the server address, leave the ISBN and the long order number alone, and also mask "Version 1.2.3.4" as an IP address: a false positive. The essay is eight copies of one sentence and passes all four rules, which is why repetition needs its own filters and deduplication.

The same handout covers toxicity: fastText classifiers trained on the Jigsaw comments data flag "not safe for work" and toxic text, and the assignment asks which confidence threshold to use [CS336A4]. The trade-off is the one the blocklist shows: a filter that removes content about a group removes the group's own writing.

## 4. Model-based quality filters

Rules are cheap and blunt. The next step uses a small model. The recipe, as the CS336 notes state it: pick **target data** you consider good, take **raw data** you want to sift, train a fast classifier to tell them apart, and keep raw documents that look like the target [CS336]. The classifier does not know what quality is. It knows what your examples look like. Choose the examples and you have chosen the definition.

GPT-3 used curated sets (WebText, Wikipedia, books) as positive examples and unfiltered Common Crawl as negatives. A logistic regression on word features scored each document, and a stochastic rule kept it (see below). At GPT-3 scale, filtering together with deduplication took 45 TB of compressed Common Crawl text down to 570 GB, about 1.3% [GPT3]. Llama 3 reports experimenting with a fastText classifier trained to recognize text that Wikipedia would cite, and with a DistilRoBERTa classifier trained on quality labels produced by Llama 2 [Llama3].

GPT-3's classifier output a score $s \in [0, 1]$, and a document was kept iff `np.random.pareto(9) > 1 - s` [GPT3]. NumPy's `pareto(a)` draws from the Lomax distribution, where $\Pr[X > x] = (1 + x)^{-a}$, so $\Pr[\text{keep} \mid s] = (2 - s)^{-9}$. I computed it and checked it against two million random draws:

| score $s$ | 0 | 0.2 | 0.5 | 0.8 | 0.9 | 1.0 |
|---|---|---|---|---|---|---|
| $\Pr[\text{keep}]$ | 0.002 | 0.005 | 0.026 | 0.194 | 0.424 | 1.000 |

The filter is soft: a document with score 0.2 still has a 0.5% chance of staying, which keeps some text unlike the positives. The paper says $\alpha = 9$ was "chosen to match the distribution of scores from our classifier on WebText" [GPT3].

Two recent recipes show how the choice of positives is now tuned by experiment.

**DCLM** trained fastText classifiers on about 400,000 documents split equally between positives and a random sample of its RefinedWeb reproduction as negatives. It compared seven filtering approaches, found fastText best, and then varied the positives. The unusual choice, instruction-formatted data (OpenHermes 2.5 plus highly scored posts from the r/ExplainLikeImFive subreddit), gave a 3.5-point lift on its CORE average over the conventional positives (Wikipedia, OpenWebText2, books). A strict threshold that keeps the top 10% of documents beat top-15% and top-20%. The result, DCLM-Baseline, is 3.8T tokens out of a 240T-token pool [DCLM].

**FineWeb-Edu** replaced the positive set with a judge. Llama-3-70B-Instruct scored 460,000 pages from one snapshot on an additive 0 to 5 educational scale (the prompt asks for grade-school and middle-school level knowledge, so highly technical pages are not favored). A linear regression head on a frozen embedding model was trained on 410,000 of those scores, and a threshold of 3 kept 1.3T tokens. The authors chose 3 after comparing thresholds on a 1.71B model: it gave the best trade-off between knowledge-heavy benchmarks and others such as HellaSwag. The classifier reached an F1 of 82% on held-out annotations, and scoring FineWeb's 15 trillion tokens took 6,000 H100 GPU hours. At the 1.71B scale, MMLU rose from 33% to 37% and ARC from 46% to 57% [FineWeb]. Phi-1 used the same pattern for code: GPT-4 annotated about 100,000 samples for educational value and a random forest on a code model's embeddings extended the labels to 35 billion tokens [Phi1].

Both recipes have the same structure: some positives, a cheap model, a threshold chosen on a benchmark proxy. The blind spot is the same too. FineWeb-Edu's gains are on educational benchmarks, and in the authors' Paloma comparison FineWeb has lower perplexity on broad web sources while FineWeb-Edu covers Wikipedia and programming better [FineWeb]. T5 gives the narrow-domain warning from its own data: Wikipedia plus a books corpus raised SuperGLUE from 71.36 to 73.24, almost entirely from one reading-comprehension task whose passages come from fiction [T5]. A filter that favors one domain buys that domain's scores.

## 5. Exact, line-level and substring deduplication

**Exact duplicates** are mirror sites and repository forks. **Near duplicates** differ by a few tokens: a license with a different name, a product description with a different size. Lee and colleagues found that near duplicates were 3.04% of C4's training examples and 13.63% of RealNews, and a single 61-word sentence repeated more than 60,000 times in C4. Models trained on deduplicated data emitted memorized text about ten times less often and needed fewer steps to reach the same accuracy [Dedup]. The next two sections cover near duplicates. This section covers three cheaper kinds.

Exact deduplication is a group-by on a hash. The CS336 notes frame the design as three questions: what is an item (sentence, paragraph, document), how to match (exact equality, a shared sub-item, a fraction of shared sub-items), and what to do with a match (remove all copies, or all but one) [CS336]. C4 chose three-sentence spans, exact match, keep one [T5]. The hash is a trade-off: cryptographic hashes such as SHA-256 resist collisions but are slow; fast hashes such as MurmurHash are not collision resistant, which is acceptable because a collision only wrongly merges two items you can re-check [CS336]. The work is a map-reduce (hash each item, group by hash, keep one), which scales across machines with no coordination. The notes warn that removing a span from the middle of a document can leave text that no longer reads coherently.

**Line-level deduplication** removes repeated lines, such as menus and cookie banners. The CS336 assignment does it in two passes: count each line's hash across the corpus, then rewrite each document keeping only lines that appear once [CS336A4]. Llama 3 deduplicates at three levels: by URL (keeping the newest version of each page), by document with a global MinHash pass, and by line. The line pass follows ccNet: remove lines that appear more than 6 times in each bucket of 30 million documents. The count is per bucket, not global, so a line that appears 5 times in each of several buckets survives everywhere. The authors say the pass also removes frequent high-quality text, and keep it because their empirical evaluations showed strong improvements; the paper gives the values but not the ablation [Llama3].

**Substring deduplication** catches a shared paragraph inside otherwise different documents. Lee et al. built a suffix array over the corpus and removed exact repeated substrings of 50 or more tokens [Dedup]. In their numbers, generating 100,000 unprompted sequences from an XL model trained for one epoch produced text where 1.926% of tokens sat in a copied 50-token span on original C4, 0.189% after near-duplicate removal and 0.138% after exact-substring removal; perplexity was no worse despite fewer tokens seen [Dedup].

## 6. Near duplicates with MinHash

Comparing every document with every other is quadratic and impossible at trillions of tokens. The trick is to turn each document into a short **signature** such that similar documents have similar signatures.

First, represent a document as the set of its **shingles**: every run of $k$ consecutive words. The worked example below uses $k = 3$ because the pages are short. That is a choice, not the method: FineWeb uses 5-grams from an English word tokenizer [FineWeb]. Longer shingles make the sets smaller and the similarity stricter. The **Jaccard similarity** of two sets is the size of their intersection divided by the size of their union: $J = |A \cap B| / |A \cup B|$.

**MinHash** estimates $J$ cheaply. Apply a random hash function to every shingle in a document and keep the smallest value. Do this for two documents with the same hash function. Let $U = A \cup B$. If the hash behaves like a random permutation of $U$, the element of $U$ with the smallest hash is uniform over $U$. The two minima are equal exactly when that element lies in $A \cap B$, which has probability $|A \cap B| / |U| = J$. Real hash functions only approximate a random permutation, which is fine in practice. Repeat with $n$ different hash functions and the fraction of matches estimates $J$.

This is the code behind the worked example (standard library only):

```python
import hashlib

def shingles(text, k=3):
    words = text.split()
    return {" ".join(words[i:i + k]) for i in range(len(words) - k + 1)}

def h(item, seed):
    salt = seed.to_bytes(8, "little")
    return int.from_bytes(hashlib.blake2b(item.encode(), digest_size=8, salt=salt).digest(), "little")

def signature(items, n=100):
    return [min(h(x, seed) for x in items) for seed in range(n)]

def collision_probability(j, bands, rows):
    return 1 - (1 - j ** rows) ** bands

d1 = "the quick brown fox jumps over the lazy dog near the river bank today"
d2 = "the quick brown fox jumps over the lazy dog near the river bank tonight"
a, b = shingles(d1), shingles(d2)
sa, sb = signature(a), signature(b)
print("estimate:", sum(x == y for x, y in zip(sa, sb)) / 100)
print("bands matching:", sum(sa[i*5:(i+1)*5] == sb[i*5:(i+1)*5] for i in range(20)), "of 20")
print(collision_probability(11 / 13, bands=20, rows=5))
```

It prints an estimate of 0.83, 6 bands matching, and a probability of 0.99999. The code compares two signatures directly, which is fine for two documents. The next section shows what replaces it at scale.

## 7. Banding, thresholds and running it at scale

Split the $n$ minima into $b$ **bands** of $r$ values each, so $n = b \times r$. Two documents become candidates if they match in every position of at least one band:

$$P(\text{candidate}) = 1 - \left(1 - J^{r}\right)^{b}$$

Here $J$ is the similarity of the pair, $r$ is rows (hashes) per band, and $b$ is the number of bands. The curve is an S: nearly flat near 0, then a steep rise, then nearly flat at 1. The steep part sits near $t = (1/b)^{1/r}$, the similarity at which $J^r = 1/b$, so a band matches with probability $1/b$ and a pair has about one matching band on average. Pairs above it are almost certainly flagged; pairs below it almost never are.

![[diagram: 01-lsh-curve | With 20 bands of 5 hashes, similarity 0.3 is flagged 4.7% of the time and similarity 0.85 almost always.]]

Lee et al. used 9,000 hashes: 450 bands of 20 rows [Dedup]. The threshold is $(1/450)^{1/20} = 0.737$. At $J = 0.8$ the chance of flagging is $1 - (1 - 0.8^{20})^{450} = 0.9946$. At $J = 0.7$ it is 0.30, and at $J = 0.6$ only 0.016. FineWeb chose 112 hashes as 14 buckets of 8, "targeting documents that are at least 75% similar" [FineWeb]; its threshold is $(1/14)^{1/8} = 0.719$.

> **Common mistake.** The CS336 notes quote Lee et al.'s letters, `b = 20` and `r = 450`, but in the notes $b$ means bands and $r$ means rows, so they compute a threshold of $(1/20)^{1/450} = 0.993$ [CS336]. Lee et al. use the opposite letters: their appendix calls the 20 "hashes per bucket" and the 450 "buckets", and their formula is $1 - (1 - s^{b})^{r}$. Check which letter is the exponent before choosing parameters.

A production system does not compare signatures pairwise. For each band it hashes the band's tuple of values to a bucket key and groups documents by key; documents in the same bucket are candidates. That group-by is a map-reduce step, so it scales across machines. Count the storage for 10 billion documents with FineWeb's settings: signatures at 8 bytes per hash are 9.0 TB, and keeping only one 8-byte key per band plus an 8-byte document id is 2.24 TB. All pairs would be $5 \times 10^{19}$.

```python
docs = 10e9                                    # 10 billion documents
B, R = 14, 8                                   # FineWeb: 14 bands of 8 hashes
full = docs * B * R * 8                        # keep every hash as 8 bytes
keys = docs * B * (8 + 8)                      # or keep one 8-byte key per band plus an 8-byte document id
print(f"full signatures : {full / 1e12:.1f} TB")
print(f"band keys + ids : {keys / 1e12:.2f} TB")
print(f"all pairs       : {docs * (docs - 1) / 2:.1e}")
for name, b, r in (("FineWeb 14 x 8", 14, 8), ("Lee et al. 450 x 20", 450, 20)):
    thr = (1 / b) ** (1 / r)
    print(f"{name:20s} threshold {thr:.3f}", "  P(flag) at J=0.6/0.7/0.8/0.9:",
          [round(1 - (1 - j ** r) ** b, 3) for j in (0.6, 0.7, 0.8, 0.9)])
```

It prints the three storage lines above, then `FineWeb 14 x 8 threshold 0.719` with probabilities 0.211, 0.565, 0.924 and 1.0, and `Lee et al. 450 x 20 threshold 0.737` with 0.016, 0.302, 0.995 and 1.0. FineWeb's looser curve flags more pairs below its threshold (21% at $J = 0.6$ against 1.6%) and so asks more of the next step.

That step is **verification**. A candidate is only a pair that shared a band key. Lee et al. kept a pair only if its Jaccard similarity was above 0.8 and its edit similarity (one minus edit distance over the longer length) was above 0.8. FineWeb did not verify: it clustered the candidates directly [FineWeb]. Then the pairs become clusters. Duplicate clusters are connected components of the match graph, found with **union-find** (a structure that merges the sets of two items and tells whether two items are already in one set), and one document is kept per cluster. Components chain: A matches B and B matches C, so all three merge even if A and C are far apart. In C4, most of Lee's clusters were a single pair, 280 had more than 5,000 members, and one had 250,933 [Dedup]. A cluster that large is a template, not a set of copies.

I built a small experiment to see all of this at once. The corpus is generated (my own toy, seed 0): 1,500 unique documents, 400 families with 1 to 2 edited copies, one template cluster of 400 documents that differ by about 2% of their words, and 300 pairs that share only 60 words. The code uses 5-word shingles with 112 hashes in 14 bands of 8. Hashing is multiply-and-add in 64-bit arithmetic, standing in for a random hash.

```python
import zlib, random, itertools, collections, json
import numpy as np

rng = random.Random(0)
VOCAB = [f"w{i}" for i in range(5000)]
WEIGHTS = [1 / (i + 1) for i in range(5000)]                 # Zipf-like word frequencies
def doc(n): return rng.choices(VOCAB, WEIGHTS, k=n)
def edit(words, frac):
    w = list(words)
    for i in rng.sample(range(len(w)), max(1, int(frac * len(w)))): w[i] = rng.choice(VOCAB)
    return w

docs, group = [], []                                         # group[i] = id of the generating family
def add(words, g): docs.append(words); group.append(g)
g = 0
for _ in range(1500): add(doc(rng.randint(150, 300)), g); g += 1             # unique
for _ in range(400):                                                         # real near duplicates
    base = doc(rng.randint(150, 300)); add(base, g)
    for _ in range(rng.randint(1, 2)): add(edit(base, rng.uniform(0.005, 0.03)), g)
    g += 1
lic = doc(120)
for _ in range(400): add(edit(lic, 0.02), g)                                 # one template cluster
g += 1
for _ in range(300):                                                         # share a template, not a duplicate
    shared = doc(60); add(shared + doc(100), g); add(shared + doc(100), g); g += 1
print("documents:", len(docs))

K, B, R = 5, 14, 8                                            # 5-word shingles, 14 bands of 8 hashes (FineWeb's choice)
rs = np.random.RandomState(1)
A = rs.randint(1, 2**62, size=B * R, dtype=np.int64).astype(np.uint64) * 2 + 1
C = rs.randint(0, 2**62, size=B * R, dtype=np.int64).astype(np.uint64)
def shingles(w): return {" ".join(w[i:i + K]) for i in range(len(w) - K + 1)}
def signature(sh):
    x = np.array([zlib.crc32(s.encode()) for s in sh], dtype=np.uint64)
    return (A[:, None] * x[None, :] + C[:, None]).min(axis=1)  # uint64 arithmetic wraps mod 2**64

SH = [shingles(w) for w in docs]
SIG = np.array([signature(s) for s in SH])
buckets = collections.defaultdict(list)                       # the "group-by": (band, band values) -> doc ids
for i, sig in enumerate(SIG):
    for b in range(B): buckets[(b, sig[b * R:(b + 1) * R].tobytes())].append(i)

cand = set()
for ids in buckets.values():
    cand.update(itertools.combinations(ids, 2)) if len(ids) < 1000 else cand.update((ids[0], j) for j in ids[1:])
def jac(i, j): return len(SH[i] & SH[j]) / len(SH[i] | SH[j])
verified = {p for p in cand if jac(*p) >= 0.75}

def clusters(pairs, n):
    parent = list(range(n))
    def find(x):
        while parent[x] != x: parent[x] = parent[parent[x]]; x = parent[x]
        return x
    for i, j in pairs: parent[find(i)] = find(j)
    return collections.Counter(find(i) for i in range(n))
n = len(docs)
print("all pairs            :", n * (n - 1) // 2)
print("candidate pairs      :", len(cand))
print("verified (J >= 0.75) :", len(verified))
print("largest buckets      :", sorted(map(len, buckets.values()))[-3:])
for name, pairs in (("unverified", cand), ("verified", verified)):
    c = clusters(pairs, n); sizes = sorted(c.values(), reverse=True)
    print(f"{name:10s}: {sum(s > 1 for s in sizes)} multi-doc clusters, largest {sizes[0]}, would keep {len(c)} of {n}")
# recall against the families we planted (pairs in the same family with true J >= 0.75)
fam = collections.defaultdict(list)
for i, gi in enumerate(group): fam[gi].append(i)
planted = [p for ids in fam.values() if 1 < len(ids) <= 3 for p in itertools.combinations(ids, 2) if jac(*p) >= 0.75]
print("planted pairs J>=0.75:", len(planted), " found:", sum(p in cand for p in planted))
exp = sum(1 - (1 - jac(*p) ** R) ** B for p in planted)
print("expected found from the S-curve:", round(exp, 1))
J = [jac(*p) for p in cand]
print("candidates by true J: <0.5:", sum(j < .5 for j in J), " 0.5-0.75:", sum(.5 <= j < .75 for j in J), " >=0.75:", sum(j >= .75 for j in J))
```

![[diagram: 01-dedup-flow | Only documents that share a band key are compared, and verification discards most candidate pairs.]]

It prints 3,507 documents and 6,147,771 possible pairs. The bucket dictionary produced 59,361 candidate pairs, about 1% of all pairs. Verification at $J \ge 0.75$ kept 15,733 of them; the other 43,628 had a true Jaccard between 0.5 and 0.75 (none were below 0.5), most of them inside the template cluster. Of the 708 planted pairs with $J \ge 0.75$, the candidate step found 680; the S-curve predicts 679.2 from those pairs' true similarities, so the observed recall is what the theory says. Clustering gives 396 multi-document clusters unverified and 394 verified, and in both the largest is the 400-document template, chained into one cluster. The run keeps 2,526 of 3,507 documents. The largest buckets (143, 152 and 182 documents) are the template cluster again. The code expands a bucket of 1,000 or more documents into only a star of pairs around its first member instead of all pairs; that guard did not trigger here, but a real run needs one for clusters as large as the 250,933-member cluster in C4. The results are mine, on generated text, and say nothing about the web's real similarity distribution.

**Does global deduplication help?** FineWeb's answer is unusual. Deduplicating all 96 snapshots together (newest first) removed as much as 90% of the oldest snapshots' text and left 4 trillion tokens, but a model trained on a 350-billion-token sample of it barely improved on the non-deduplicated data and scored far below RefinedWeb. Looking at the 2013-48 snapshot, the 10% that survived was worse than the 90% that was removed (more ads, keyword lists and badly formatted text). Deduplicating each snapshot separately, leaving 20 trillion tokens, matched RefinedWeb. The authors' hypothesis is that deduplication's main gain is removing the huge clusters, while removing small clusters (under about 100 copies) can hurt [FineWeb]. DCLM found MinHash and its Bloom-filter variant within 0.2 CORE points of each other, and used the Bloom filter because it scales beyond 10 TB [DCLM]. So "deduplicate" is not one operation: you choose scope, threshold and tool, and you measure.

## 8. Mixing and epochs

A corpus has sources of very different size and quality. Read each in proportion to its size and the biggest and noisiest dominates. So mixes are chosen, not counted. GPT-3's training mix is the clearest published example [GPT3]. Filtered Common Crawl is 410 billion of the 499 billion tokens (82%), yet only 60% of the mix. Wikipedia is 3 billion tokens (0.6%) and gets 3%.

![[diagram: 01-mix-share | GPT-3 samples small, trusted sources far more often than their size suggests.]]

Sampling a small source more often than its size means reading it more than once. The number of passes is its **epoch** count: tokens drawn from the source, divided by tokens in the source. For a run of $T$ tokens, a source with $n_s$ tokens and weight $p_s$ has $e_s = p_s T / n_s$. GPT-3 reports that at 300 billion tokens Wikipedia is seen 3.4 times and Common Crawl 0.44 times, and describes the choice as accepting "a small amount of overfitting in exchange for higher quality training data" [GPT3].

How costly is a repeat? T5 measured it directly: a C4 slice of about 0.5B tokens repeated 64 times scored GLUE 82.87 against 83.28 for unrepeated data; repeated 1,024 times, 79.55; a slice of about 8M tokens repeated 4,096 times, 76.34 [T5]. T5 adds that the effect "may be more pronounced for larger model sizes". Muennighoff et al. ran about 400 training runs (up to 900 billion tokens and 9 billion parameters) and fitted a law. For a fixed compute budget, up to 4 epochs of repeated data changed the loss negligibly against unique data (an 8.7B-parameter model at 4 epochs, from 44 billion unique tokens, ended 0.5% above the one-epoch model that had 178 billion). Beyond that, the value of extra compute decays to zero. Their equation 5 gives the effective data as $D' = U + U R^*\left(1 - e^{-R/R^*}\right)$, where $U$ is the unique tokens, $R$ is the number of repeats (epochs minus one) and the fitted constant $R^*$ is about 15 (15.4 in the paper's fit): repeated tokens lose about $1/e$ of their value at 15 repeats (16 epochs) [DataConstrained]. The ratio $D'/D$ is the average worth of all tokens read; the worth of a token on its own $k$-th pass is the slope of $D'$ with respect to $R$, $e^{-(k-1)/R^*}$.

![[diagram: 01-repeat-value | By the fitted law, the tokens read over 4 epochs count, on average, about 93% as much as fresh ones; over 64 epochs only about a quarter.]]

The code evaluates that law and compares two language-sampling rules. **Temperature sampling** gives language $l$ the weight $n_l^{1/\tau}$, normalized. At $\tau = 3.33$ (used for mT5, per the UniMax paper) a very small language is repeated many times. **UniMax** instead spreads the budget as evenly as possible, but never gives any language more than $N$ epochs: sort languages by size and, at each step, give the smallest language either an even share of what is left or $N$ epochs of its data, whichever is smaller [UniMax]. The toy sizes are mine.

```python
import math

# 1. What are repeated tokens worth?  Muennighoff et al. (2023), equation 5, with their fitted R* = 15.
R_STAR = 15.0
def effective_fraction(epochs):
    """D'/D: the AVERAGE worth, over all tokens read in `epochs` passes, relative to fresh tokens. U = unique tokens, R = repeats = epochs - 1."""
    r = epochs - 1
    return (1 + R_STAR * (1 - math.exp(-r / R_STAR))) / (1 + r)
def last_pass_value(epochs):
    """The worth of a token on its own k-th pass: the slope of D' with respect to repeats, exp(-(k - 1) / R*)."""
    return math.exp(-(epochs - 1) / R_STAR)
for e in (1, 2, 4, 8, 16, 32, 50, 64):
    print(f"{e:3d} epochs: average worth {effective_fraction(e):.3f}   pass number {e} alone {last_pass_value(e):.3f}")

# 2. Temperature sampling versus UniMax for a toy set of languages (tokens in billions).
sizes = {"en": 3000, "de": 400, "sw": 6, "yo": 0.5}
budget, cap = 1000, 4                                        # tokens to read; at most 4 epochs of any language

def temperature(sizes, tau):
    w = {k: v ** (1 / tau) for k, v in sizes.items()}; z = sum(w.values())
    return {k: v / z for k, v in w.items()}

def unimax(sizes, budget, cap):                              # Algorithm 1 of Chung et al. (2023)
    alloc, left = {}, budget
    for i, (k, v) in enumerate(sorted(sizes.items(), key=lambda kv: kv[1])):
        share = left / (len(sizes) - i)                      # even split of what is left
        alloc[k] = min(share, cap * v); left -= alloc[k]
    return {k: alloc[k] / budget for k in sizes}

for name, p in (("proportional", temperature(sizes, 1)), ("temperature 3.33", temperature(sizes, 3.33)), ("UniMax", unimax(sizes, budget, cap))):
    print(f"{name:17s}", {k: f"{p[k]:.3f} ({p[k] * budget / sizes[k]:.2f} ep)" for k in sizes})
```

The first part prints, for 1, 2, 4, 8, 16, 32, 50 and 64 epochs, the average worth of the tokens read: 1.000, 0.984, 0.930, 0.824, 0.655, 0.441, 0.309 and 0.246. This is an average over every pass, the fresh first one included. The worth of a token on its own pass is smaller: $e^{-(k-1)/R^*}$, which is 0.819 for the fourth pass, 0.368 for the sixteenth and 0.015 for the 64th. The second part shows temperature 3.33 reading Swahili 14.5 times and Yoruba 82.7 times over, while UniMax stops both at 4 epochs and gives the rest to English and German (0.16 and 1.22 epochs). That is the reason the UniMax authors cap repeats. The fit is for the models and data they trained; it is not a law that holds for every model, and it underestimates the loss of failing runs, such as those at 44 epochs, where loss rose midway through training [DataConstrained].

Llama 3's final mix has roughly 50% general knowledge, 25% mathematical and reasoning tokens, 17% code and 8% multilingual. They chose it by training small models on candidate mixes and extrapolating with scaling laws [Llama3]. DoReMi automates the small-model step: a 280M-parameter proxy trained with a worst-case objective produces domain weights, and an 8B model (30 times larger) trained on them reached the default-weights baseline accuracy in 2.6 times fewer steps, with a 6.5-point average few-shot gain on The Pile [DoReMi]. Weights found with small models do not transfer for free: the CS336 notes give the example of a 10B-token trusted source that a 10B-token run might weight at 90%, which a 1T-token run would read 90 times. Their fix, **simulated epoching**, shrinks every source by the ratio of small-run to large-run tokens (here 0.01) in small experiments, so small runs repeat as much as the big run will [CS336]. Regression-based mixing fits a model from weights to small-run loss and optimizes on the fit; the notes frame two hopes behind it, that the fit is accurate near its minimum and that the optimum transfers [CS336]. Those are hopes.

## 9. Measuring a data decision

No one can read 15 trillion tokens, so data decisions are tested by experiment. Every study in this lecture follows the same pattern: train a model of one fixed size on each variant for the same number of tokens, then compare on a fixed set of benchmarks. FineWeb's ablations used 1.71B-parameter models, mostly on about 28 billion tokens, with 350-billion-token runs to confirm the larger choices [FineWeb]. DCLM fixed a model size and token budget per scale and changed only the data [DCLM]. Llama 3 judged small, high-quality datasets by **annealing**: take a half-trained 8B model, decay its learning rate to zero over 40B tokens in which 30% comes from the new dataset, and see whether benchmarks move. It found annealing cheaper than running a scaling-law experiment for each small dataset [Llama3].

An annealing result measures the value of a small dataset to a nearly finished model, with the learning rate falling to zero. That is not the same as its value early in training. Llama 3 reports an experiment that put the GSM8k and MATH training sets into the annealing data: the 8B model's scores on those benchmarks' validation sets rose by 24.0% and 6.4% (the paper does not say whether these are points or relative gains), and the gain on the 405B model was negligible, "suggesting that our flagship model has strong in-context learning and reasoning capabilities". The data used for the released model left benchmark training sets out [Llama3].

A difference between two data variants is only real if it exceeds the noise of the benchmark. On a benchmark with $n$ questions and accuracy near $p$, one score has a 95% half-width of about $1.96\sqrt{p(1-p)/n}$: 3.0 points at $p = 0.6$ and $n = 1{,}000$, and 1.0 point at $n = 10{,}000$. A paired comparison on the same questions is tighter, and training noise between seeds adds to it; to measure that noise train the same variant twice with different seeds and read the gap. A 1-point gain on a 1,000-question benchmark from one run is not evidence. The method of how to size a comparison is in the agent-evaluation lecture of the agents course, which is where this site teaches paired error bars.

## 10. Contamination and decontamination

Training data contains test sets. Lee et al. found that train-test overlap affects over 4% of the validation sets of standard language-modeling datasets [Dedup]. Dodge et al. found evaluation examples from other NLP benchmarks inside C4 [C4Docs]. **Decontamination** is the procedure that finds and removes them. The standard method is n-gram matching. How contamination figures are measured and what a clean-subset score does and does not establish are taught in lecture 8 of How Language Models Work (what model scores establish); this section covers the procedure on the training side.

GPT-3's appendix gives the most detailed public procedure [GPT3]. A "gram" is a lowercase, whitespace-delimited word with punctuation removed. The authors searched for 13-gram overlaps between all test and development sets and the training data, and removed the colliding 13-gram plus a 200-character window around it, splitting the document. Pieces under 200 characters were discarded, and a document split into more than 10 pieces was removed entirely. They ignored 13-grams that matched more than 10 training documents, because most were common phrases and legal boilerplate. For the analysis after training, they chose $N$ per dataset as the 5th percentile of example length in words, with a minimum of 8 (below that, collisions were spurious) and a maximum of 13, and called an example "dirty" on any collision. A bug made the removal only partial on long documents such as books, and retraining was too costly, so they evaluated on "clean" subsets instead. PIQA had 29% of examples flagged and a 3-point drop on the clean subset.

Llama 3 scored examples by 8-gram overlap with its pre-training corpus and called an example contaminated if a ratio $T_D$ of its tokens was in an 8-gram found in the corpus, choosing $T_D$ per dataset to give the largest significant performance gain. PIQA and HellaSwag had both high contamination and a high estimated gain; Natural Questions, at 52% estimated contamination, showed virtually none; for MBPP, HumanEval, MMLU and MMLU-Pro the 8-gram method gave such high contamination that no gain could be estimated [Llama3]. DCLM's version flags pages that contain a test question plus one of its answer options, and found that removing the overlaps for MMLU and HellaSwag did not lower scores (51.8 to 52.7 and 77.9 to 78.4 at the 7B-2x scale) [DCLM].

Here is a procedure in miniature (my toy, with made-up eval items). It builds the set of 8-grams of each eval item once, then scans each training document and reports the share of the item's 8-grams that the document contains. A document above 50% is dropped, a simplification of the Tulu 3 rule (below).

```python
import re, collections

def words(t): return re.sub(r"[^\w\s]", " ", t.lower()).split()          # lowercase, no punctuation (GPT-3's "gram")
def ngrams(w, n): return {tuple(w[i:i + n]) for i in range(len(w) - n + 1)}

EVAL = {
 "q1": "A train leaves the station at 3 pm and travels 240 miles at 60 miles per hour. At what time does it arrive?",
 "q2": "Maria buys 7 notebooks at 3 dollars each and a pen for 2 dollars. How much change does she get from 30 dollars?",
 "q3": "Which of the following gases makes up most of the Earth's atmosphere by volume?",
}
TRAIN = {
 "verbatim blog":  "Homework help thread. A train leaves the station at 3 pm and travels 240 miles at 60 miles per hour. At what time does it arrive? Answer below.",
 "case and punct": "A TRAIN LEAVES THE STATION AT 3 PM -- AND TRAVELS 240 MILES AT 60 MILES PER HOUR; AT WHAT TIME DOES IT ARRIVE",
 "number changed": "Maria buys 9 notebooks at 3 dollars each and a pen for 2 dollars. How much change does she get from 40 dollars? Show your work.",
 "paraphrase":     "Starting at three in the afternoon, a locomotive covers two hundred forty miles going sixty an hour; when does it get there?",
 "unrelated":      "Nitrogen is the most abundant element in dry air, followed by oxygen, which together account for about ninety-nine percent.",
}
N, FLAG_ABOVE = 8, 0.5
eval_grams = {qid: ngrams(words(q), N) for qid, q in EVAL.items()}        # built once, then every document is scanned

for name, text in TRAIN.items():
    doc_grams = ngrams(words(text), N)
    cover = {qid: len(g & doc_grams) / len(g) for qid, g in eval_grams.items()}   # share of the eval item's n-grams found
    hits = {qid: round(c, 2) for qid, c in cover.items() if c > 0}
    print(f"{name:15s} cover={str(hits or '-'):20s} -> {'DROP' if any(c > FLAG_ABOVE for c in cover.values()) else 'keep'}")
```

The verbatim copy and the shouted copy with different punctuation both cover 100% of q1 and are dropped. The math problem with two numbers changed still covers 69% of q2 and is dropped: n-gram matching, as the Tulu 3 authors found, catches "a math problem where only the numbers differ". The paraphrase covers nothing and is kept, and so is the unrelated text. That is the limit of the method: it finds surface overlap, not meaning. The Tulu 3 team tried full-string, n-gram and embedding-based matching, and found n-gram most useful because embeddings could not separate paraphrase from mere topical similarity [Tulu3].

What to do with a hit is a policy. GPT-3 cut the window out of the document. Tulu 3 counted a test instance as having significant overlap with a training instance if more than 50% of its tokens were in shared 8-grams, called a training set contaminated if instances overlapped with more than 2% of an evaluation's instances, and either removed the whole set or only the matching instances [Tulu3]. Whichever you use, run it against every evaluation you will report, including your own held-out set, and rerun it when either side changes.

## 11. Curating post-training data

Everything above was about web text, but the data you are most likely to curate is the data for fine-tuning: instruction pairs, chats, preference pairs, many of them generated by models. The same four steps apply (score, filter, deduplicate, decontaminate) with different tools. Lecture 4 applies them to SFT specifically and lecture 8 covers how to evaluate the result. Here is the machinery.

Llama 3's post-training data is mostly model-generated, so it "requires careful cleaning and quality control" [Llama3]. They use rule-based removal and edits (excess emoji or exclamation points, overly apologetic phrases such as "I'm sorry" balanced down) and four model-based steps. A topic classifier (a fine-tuned Llama 3 8B) labels each example at coarse and fine granularity. A quality score combines two signals: the top quartile of reward-model scores, and a Llama rating on a three-point scale for general data or a two-point scale for code. The two signals disagree often, so the final rule keeps examples marked high quality by either. A difficulty score uses Instag (the number of intentions in the prompt) and a Llama rating, to prioritize examples that are hard for the model. Finally, semantic deduplication clusters complete dialogs with RoBERTa, sorts each cluster by quality times difficulty, and keeps an example only if its maximum cosine similarity to those already kept in the cluster is below a threshold [Llama3]. That is the greedy version of the MinHash idea with embeddings in place of shingles. Llama 3 also decontaminates post-training data by exact match on benchmark prompts [Llama3]; Tulu 3 matched on prompts only, since completions are often regenerated, and found ShareGPT, WildChat and LMSYS-Chat especially likely to overlap with evaluation sets [Tulu3].

**Synthetic data** is the other new source. Phi-1 trained a 1.3B code model on about 6B filtered web tokens plus 1B tokens of textbook-style content and exercises generated with GPT-3.5, and reports 50.6% on HumanEval [Phi1]. That shows model-written data can teach, when it is prompted for diversity and quality. The risk is repeated training on generated data: Shumailov and colleagues show that it causes "irreversible defects" in which the tails of the original distribution disappear, an effect they call model collapse [Collapse]. Treat synthetic data as a controlled addition to a mix with a measured effect, not as a replacement for real data.

## Worked example

**Part A: are these two pages near duplicates?** Take two 14-word pages that differ only in the last word.

- Page 1: `the quick brown fox jumps over the lazy dog near the river bank today`
- Page 2: the same, but ending `tonight`.

Each has 14 words, so 12 three-word shingles. They share 11. The union has 12 + 12 − 11 = 13 shingles.

$$J = \frac{11}{13} = 0.846$$

MinHash with 100 hash functions (the code in section 6) gave 83 matches out of 100: an estimate of 0.83. Now band the 100 minima into $b = 20$ bands of $r = 5$. Six of the 20 bands matched completely, so the pair is a candidate. The formula agrees: $J^5 = 0.4338$, $(1 - 0.4338)^{20} \approx 1 \times 10^{-5}$, so $P = 0.99999$. A pair of pages that share a template and have $J = 0.3$ gives $0.3^5 = 0.00243$ and $P = 1 - (1 - 0.00243)^{20} = 0.047$. Near duplicates are caught; pages that merely share some boilerplate mostly are not.

**Part B: how many times is each source read?** One source has 10 trillion tokens of ordinary text. Another has 10 billion tokens of text you trust. You will train on 1 trillion tokens.

- Weights 50/50: ordinary text gets 500B tokens, so $500\text{B}/10\text{T} = 0.05$ epochs. Trusted text gets 500B, so $500\text{B}/10\text{B} = 50$ epochs.
- Fifty passes is far past where repeated data behaves like fresh data. By the data-constrained fit in section 8, only 31% of the tokens read in 50 epochs still count like fresh ones (0.309), and the authors saw loss rise midway through training at 44 epochs. T5's own numbers do not call 50 passes harmful (64 repeats cost 0.41 GLUE points); its harm shows at 1,024 repeats and above, for a model of a different size. The evidence that matters is the data-constrained one: a few epochs are nearly free, and many are not.
- Cap trusted text at 4 epochs, where the fit says the tokens read still count, on average, about 0.93 of fresh ones: $4 \times 10\text{B} = 40\text{B}$ tokens, which is 4% of the run. The other 96% goes to ordinary text: $960\text{B}/10\text{T} = 0.096$ epochs.

**Part C: check a published table.** Multiply each GPT-3 weight by 300B tokens and divide by the source size. Common Crawl gives 0.44 (printed: 0.44), Books2 0.436 (0.43), Books1 2.0 (1.9), WebText2 3.5 (printed: 2.9), Wikipedia 3.0 (printed: 3.4). The printed weights add up to 101%, so they are rounded, and so are the token counts. Rounding explains every gap except one. A Wikipedia of 2.65 billion tokens would still be printed as "3 billion" and would give 3.4 epochs. But no weight that rounds to 22% and no size that rounds to 19 billion gives WebText2 fewer than 3.3 epochs, so its printed 2.9 does not follow from the rest of the table. The paper does not explain it, so treat the printed column as the authors' number and your recomputation as an approximation.

**Part D: decontaminate against an eval set.** The code in section 10 builds 8-gram sets for three eval questions and scans five training documents. The verbatim and shouted copies of q1 each cover 100% of its 8-grams (dropped), the number-changed q2 covers 69% (dropped), the paraphrase and the unrelated text cover 0% (kept). Whatever a check like this keeps, it has proven only that no 8 consecutive words match; a paraphrase of the test set survives.

## Limits and open questions

**What is established.** Filtered C4 beat unfiltered C4 on every task T5 measured. Deduplication reduced memorized output about ten-fold in Lee et al.'s setup. MinHash banding does what its formula says, as the toy experiment confirms. Up to about 4 epochs of repeated data cost almost nothing at the scales Muennighoff et al. trained.

**What is one group's claim.** Global deduplication hurting (FineWeb) is one team's result on one pipeline, and the "small clusters hurt" explanation is a hypothesis the authors state as such. DCLM's 3.5-point fastText gain is on DCLM's own CORE benchmark. FineWeb-Edu's gains are on benchmarks that resemble its positives. The CS336 notes show a figure claiming that the best filtering threshold depends on training length, with longer training preferring more, lower-quality data [CS336]. I did not reproduce it and it comes from lecture slides, not a paper I opened; treat it as a claim.

**What is not known.** No paper I opened gives a rule that predicts the harm of $k$ repeats for a given model size; the data-constrained law is a fit to specific runs. Stage-by-stage retention for modern pipelines is mostly undisclosed (Llama 3 reports the filters but not the tokens removed by each). The effect of each heuristic in isolation is rarely ablated: T5 ablated one coarse switch (all its filtering rules on or off together). How much any published score is inflated by contamination is unknown, because it depends on what the model memorized, which the score does not reveal; and n-gram methods miss paraphrase. Whether synthetic data can replace scarce human text, and how much, is an active question beyond these sources.

**Filters are bets.** Model-based filters inherit the preferences of their positives. WebText used Reddit posts with a score of at least 3; T5's reproduction, "WebText-like", came out 40 times smaller than C4 despite being drawn from 12 times more crawl [T5]. Llama 3's line deduplication is a case where the authors say aloud that a filter removes good text and keep it because it measured better [Llama3], which also shows that the evidence for a filter is an ablation on benchmarks, a narrow instrument. Almost every claim in this lecture rests on a benchmark, and benchmarks reward text that resembles their own sources. When two pipelines differ you often cannot say which produced the better model in general, only which scored better on the chosen measures. The CS336 notes warn about overfitting a mix to benchmarks: "careful not to overfit!" [CS336].

**Consent, licensing and privacy** are real constraints on corpora. Llama 3 removes domains with large amounts of personal information, but the technical papers here do not settle the legal questions. Mixing also changes during a run: Llama 3 added non-English data, math and recent web data late in training and downsampled subsets later found to be low quality, so its published 50/25/17/8 split is a summary, not a recipe [Llama3].

## In practice

**Keep a retention table with every dataset version.** For each stage, record documents and tokens in and out, so you can see, for example, that language ID removed 31% of the documents and the quality filter 62% of what was left. If a stage's retention changes between versions, you want to know before you train, not after.

**Read samples at every stage.** Pull 50 random kept and 50 random removed documents from each stage and read them. Choose a dedup threshold by reading pairs in each similarity band (0.5 to 0.6, 0.6 to 0.7, and so on) and finding where the pairs stop being copies for your purpose. Log the PII hit rate and a few false positives, such as "Version 1.2.3.4".

**Make decontamination a test.** Build the n-gram index of every eval set you report, including your own held-out set, and run it in CI against every training set you add. Fail the build on a hit. Keep the index when evals change.

**Write the epoch table before the run.** For each source, tokens in the run divided by tokens available. Anything over 4 is a decision you can defend with an ablation; anything over 16 needs a reason.

**Run a small ablation before changing a mix.** A proxy run answers one question: did this change move the number more than the noise? Say what the noise is (section 9). When two variants are within noise, pick the cheaper or the better-documented one.

**What to look for in a review.** A quality filter with no statement of its positives. A dedup threshold with no sample of pairs. An eval score with no contamination check. A mix described only as weights, with no epoch counts. A pipeline step that was changed without rerunning the retention table.

A concrete example: a stage log line (the numbers are invented to show the shape).

```text
stage=lang_id  version=2  docs_in=4,120,331  docs_out=2,848,090  tokens_out=3.91B  removed=30.9%  sample=ok
stage=minhash  version=1  docs_in=2,848,090  docs_out=2,611,404  clusters=187,320  largest=41,206  removed=8.3%
```

The "largest" field is the one that catches a template cluster before it becomes a loss spike or a memorized license.

> **Common mistake.** Trusting a benchmark gain from a data change without a contamination check. A filter that selects "educational" or "textbook" text also selects text that resembles benchmark questions.

## Explain it back

<details><summary>Prompt: Explain to a colleague why a quality classifier does not measure quality, and what you would do about it.</summary>

A good explanation covers:
- The classifier is trained to separate positives from negatives, so it scores resemblance to the positives; choosing the positives defines "quality".
- Examples: GPT-3's WebText and Wikipedia, DCLM's instruction data and ELI5 posts, FineWeb-Edu's LLM-labeled educational scale.
- The blind spot: informal, dialect or niche text that does not resemble the positives; T5's Wikipedia plus books gain came almost entirely from one fiction-based task.
- The remedy is experimental: pick a threshold with a proxy training run, check several benchmarks, read kept and removed samples.
- The cost is what it removes, which the model never sees.
</details>

<details><summary>Prompt: Walk through how MinHash with banding finds near duplicates, including why it scales.</summary>

A good explanation covers:
- Shingles, Jaccard similarity, and the probability that two minima match equals $J$.
- Signatures of $n = b \times r$ minima, bands of $r$ values, candidates when any band matches, and the S-curve with its threshold near $(1/b)^{1/r}$.
- Scaling: hash each band to a bucket key and group by key, so only documents sharing a key are compared; show the storage and all-pairs numbers.
- Verification of candidates and union-find clustering, and the chaining risk with templates.
- The choice of parameters: Lee et al.'s 450 x 20 against FineWeb's 14 x 8.
</details>

<details><summary>Prompt: A teammate wants to give a trusted 10-billion-token source 50% of a 1-trillion-token run. Say what is wrong and what you would do instead.</summary>

A good explanation covers:
- The arithmetic: 500B tokens over 10B is 50 epochs.
- The evidence: up to 4 epochs of repeated data cost almost nothing (0.5% loss at 8.7B parameters), the value of a repeat decays with a constant near 15 repeats, and loss rose at 44 epochs; T5's smaller-model numbers are milder, so the threshold depends on scale.
- A cap: 4 epochs gives 40B tokens, 4% of the run; the rest goes to the abundant source.
- Test the weights with simulated epoching on small runs, and verify with an ablation, not a hope.
</details>

<details><summary>Prompt: Explain how you would check that a benchmark score is not inflated by training data, and what the check cannot see.</summary>

A good explanation covers:
- Index the n-grams of each eval item, scan the corpus, and report the overlap (GPT-3's 13-grams, Llama 3's and Tulu 3's 8-grams).
- Policies: drop the document, cut a window, drop a dataset; ignore very common n-grams that match many documents.
- Estimate the effect by evaluating on the clean subset against the whole set.
- Limits: paraphrase survives, high contamination makes the clean subset unrepresentative, and the check must be rerun when data or evals change.
</details>

## Interview questions

<details><summary>Question: Walk me through a pretraining data pipeline from a WARC file to tokens.</summary>

Model answer. Extract text from the HTML (trafilatura or resiliparse, not WET text, since FineWeb and DCLM both measured WET as worse). Identify the language with fastText and choose a threshold. Apply rule filters (length, symbol ratios, repeated lines) and mask or filter PII and toxic content. Score with a model-based quality filter and keep the top share. Deduplicate: exact and line level, then MinHash, choosing scope per snapshot or global by experiment. Remove benchmark overlap by n-gram matching. Set mix weights under an epoch cap, then tokenize. At each stage keep a retention table and read samples.

Weak answer: "Download Common Crawl, filter bad pages, remove duplicates, tokenize." It names no stage's mechanism or failure, and treats WET text as given.

Follow-up: Why extract from WARC instead of using WET? WET retained too much boilerplate; ablation models trained on trafilatura output from WARC scored better in FineWeb, and DCLM found a gap of at least 2.5 CORE points.
</details>

<details><summary>Question: You must near-deduplicate 10 billion documents. Design it.</summary>

Model answer. Shingle each document (5-grams are common), compute a signature of $n = b \times r$ MinHashes, and choose $b$ and $r$ from the target threshold with $t = (1/b)^{1/r}$ (FineWeb: 14 x 8 for about 75%). Storing 112 8-byte hashes per document is 9.0 TB; instead store one 8-byte key per band and the document id, 2.24 TB. Group by band key (map-reduce) to get candidates; all pairs would be about $5 \times 10^{19}$. Verify candidates with true Jaccard if the budget allows. Cluster with union-find and keep one per cluster. Watch the largest buckets and clusters: a template can chain hundreds of thousands of documents (250,933 in C4).

Weak answer: "Compute MinHash and compare all signatures." That is the quadratic step the method exists to avoid.

Follow-up: Should you dedupe globally or per crawl? FineWeb found per-snapshot deduplication matched RefinedWeb and global deduplication did not; the choice is an experiment, not a default.
</details>

<details><summary>Question: How do you build a quality classifier, and how do you know it worked?</summary>

Model answer. Choose positives (what you want more of) and negatives (raw crawl), train a fast classifier (fastText, or a regression head on embeddings, as FineWeb-Edu did with LLM-labeled data), and choose a threshold. Validate on held-out labels, but that only says it separates your two sets. The real test is training: compare models on data filtered at several thresholds (FineWeb-Edu compared thresholds on a 1.71B model; DCLM found top 10% beat top 15% and 20%) on several benchmarks, and read the removed documents.

Weak answer: "Train a classifier on good and bad pages and keep the good ones." It never says who defines good, or how the threshold is tested.

Follow-up: What does the classifier under-select? Whatever does not resemble the positives: informal or dialect text, niche domains; the gain shows only on benchmarks that resemble the positives.
</details>

<details><summary>Question: How do you decontaminate a training set against your benchmarks?</summary>

Model answer. Normalize text (lowercase, no punctuation), build n-gram sets for every eval item (GPT-3: 13-grams; Llama 3 and Tulu 3: 8-grams), scan the training data, and compute overlap. Decide the policy: drop the document, cut the matching window, or drop a whole dataset if more than a share of the eval overlaps (Tulu 3: 2%). Ignore n-grams that match many documents. Run it against every eval you report and your own held-out set. Then evaluate on the clean subset to estimate the effect.

Weak answer: "Remove duplicates of the test set." Exact duplicate removal misses the near copies (changed numbers, punctuation) that n-gram overlap catches.

Follow-up: What does n-gram matching miss? Paraphrases and translations; embeddings can find similar text but could not separate paraphrase from topical similarity in Tulu 3's trial.
</details>

<details><summary>Question: Set mixture weights for five sources under an epoch cap. What changes for 50 languages?</summary>

Model answer. Compute epochs $e_s = p_s T / n_s$ for each source, cap them at $C$ (4 is nearly free by Muennighoff et al.), which gives $p_s \le C n_s / T$; fill the small trusted sources up to their caps and put the rest on the abundant sources. For many languages, temperature sampling repeats tiny languages enormously (82.7 epochs for the toy Yoruba at $\tau = 3.33$); UniMax spreads the budget evenly but never exceeds $N$ epochs. Then test the mix with small runs, scaling down source sizes with simulated epoching.

Weak answer: "Weight good sources higher." It does not check how many times the source is then read.

Follow-up: What do small-run weights miss? Repetition at the target scale, unless sizes are scaled down by the token ratio; and the optimum may not transfer (the notes call both hopes).
</details>

<details><summary>Question: Your model regurgitates email addresses and license text. Which stages failed?</summary>

Model answer. License text is a template cluster: deduplication either did not run on that scope or the largest clusters were not handled (Lee et al.: memorization fell about ten-fold after dedup; a 61-word sentence appeared over 60,000 times). Email addresses mean the PII mask or domain filter missed them or was not run; regexes have false negatives, and Llama 3 filters whole domains too. Check the retention table, the largest-cluster log and the PII hit rate to see which stage did not cut.

Weak answer: "The model is overfitting." Repetition in the data is the cause, and training longer or shorter does not fix it.

Follow-up: How would you test the fix? Generate unprompted samples and measure the fraction of tokens in copied spans, as Lee et al. did (1.926% to 0.189%).
</details>

## Check yourself

<details><summary>Why does the chance that two MinHash minima are equal equal the Jaccard similarity?</summary>The smallest hash over the union of both shingle sets is equally likely to belong to any shingle in the union. The two minima agree exactly when that shingle is in both sets, that is, in the intersection. The probability is the intersection size over the union size, which is $J$.</details>

<details><summary>You raise the rows per band from 5 to 10 and keep 20 bands. What happens to the curve?</summary>Matching a whole band becomes harder, so the S-curve shifts right and the threshold $(1/b)^{1/r}$ rises (from 0.55 to 0.74). Fewer borderline pairs are flagged, and pairs have to be more alike to collide.</details>

<details><summary>A source has 2B tokens and you want 10% of a 500B-token run to come from it. How many epochs is that, and what does the evidence say about it?</summary>Ten percent is 50B tokens, so 50B / 2B = 25 epochs. That is past the roughly 4 epochs that Muennighoff et al. found nearly free, and past their fitted decay constant of about 15 repeats, where a repeated token has lost about $1/e$ of its value. T5's smaller-model numbers (a 0.41-point GLUE loss at 64 repeats) are milder, but T5 warns that larger models may overfit sooner. Cap it, or accept that the extra passes are worth little.</details>

<details><summary>A quality classifier is trained with Wikipedia-cited pages as positives. What kind of page will it under-select?</summary>Anything that does not look like text Wikipedia cites: informal writing, dialects, forum answers, or niche technical writing. The classifier measures resemblance to the positives, not quality, so your choice of positives sets the blind spots.</details>

<details><summary>A 13-gram check finds no overlap between your training data and a benchmark. Does that prove the model has not seen the test items?</summary>No. It shows that no 13 consecutive normalized words match. A paraphrase, a translation or a version with changed numbers can survive (the lecture's toy kept the paraphrase; a shorter n such as 8 caught the changed numbers). GPT-3's own check also failed on long documents because of a bug, so the check itself needs testing.</details>

## References
