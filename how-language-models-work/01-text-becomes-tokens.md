---
format: 2
course: how-language-models-work
order: 1
slug: text-becomes-tokens
title: Text becomes tokens
promise: Predict how a tokenizer will split a piece of text, say how each tokenizer family learns and encodes, and explain what the split costs and hides, including the chat template that wraps every request.
visibility: public
video: false
minutes: 44
objectives:
  - Run byte pair encoding by hand on a small corpus, list the merges in order, and encode a new word by replaying them by rank.
  - Compare BPE, WordPiece and Unigram on how each is trained and how each encodes, and say which one gives several segmentations of one string.
  - Explain byte-level tokenization and byte fallback, and why decoding one token at a time can fail.
  - Predict which of two strings will use more tokens, and say why, including digit splitting and the three costs that move with vocabulary size.
  - Explain why a model cannot read the letters inside a token, and why a chat template mismatch fails silently.
prerequisites: []
sources:
  - { id: BPE, title: "Neural Machine Translation of Rare Words with Subword Units (arXiv 1508.07909)", url: "https://arxiv.org/abs/1508.07909", used_for: "section 3.2 (the BPE algorithm and Algorithm 1), Table 1 (tokens and vocabulary sizes for one corpus)" }
  - { id: SentencePiece, title: "SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing (arXiv 1808.06226)", url: "https://arxiv.org/abs/1808.06226", used_for: "sections 2-3 (lossless tokenization, vocabulary ids, normalization, subword sampling)" }
  - { id: Unigram, title: "Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates (Kudo, arXiv 1804.10959v1, 29 Apr 2018)", url: "https://arxiv.org/abs/1804.10959", used_for: "section 3.2 (the unigram language model, the seed-vocabulary and pruning loop), section 3.3 (sampling), section 3.4 (BPE against unigram), Table 1 (several segmentations of one sentence), section 5.2 (BLEU)" }
  - { id: GNMT, title: "Google's Neural Machine Translation System (Wu et al., arXiv 1609.08144)", url: "https://arxiv.org/abs/1609.08144", used_for: "section 4.1 (the wordpiece model: likelihood-driven, word-start marker, 8k to 32k vocabulary)" }
  - { id: HFTokenizers, title: "Hugging Face LLM Course, chapter 6: WordPiece tokenization and Unigram tokenization (read 25 Nov 2026)", url: "https://huggingface.co/learn/llm-course/en/chapter6/6", used_for: "BERT-style WordPiece: the pair score, the ## prefix, greedy longest-match encoding, whole-word unknown" }
  - { id: ByteBPE, title: "Neural Machine Translation with Byte-Level Subwords (arXiv 1909.03341)", url: "https://arxiv.org/abs/1909.03341", used_for: "abstract and introduction (byte-level BPE has no out-of-vocabulary tokens)" }
  - { id: GPT2Enc, title: "openai/gpt-2, src/encoder.py (read 25 Nov 2026)", url: "https://github.com/openai/gpt-2/blob/master/src/encoder.py", used_for: "bytes_to_unicode, the pre-tokenizer regex, the rank-based merge loop" }
  - { id: LLaMA, title: "LLaMA: Open and Efficient Foundation Language Models (arXiv 2302.13971)", url: "https://arxiv.org/abs/2302.13971", used_for: "section 2.1: BPE from SentencePiece, numbers split into digits, byte fallback" }
  - { id: Llama3, title: "The Llama 3 Herd of Models (arXiv 2407.21783)", url: "https://arxiv.org/abs/2407.21783", used_for: "section 3.2 and Table 3 (128K vocabulary, 3.17 to 3.94 characters per token)" }
  - { id: Llama3Format, title: "Meta Llama 3 model card: prompt format (read 25 Nov 2026)", url: "https://www.llama.com/docs/model-cards-and-prompt-formats/meta-llama-3/", used_for: "the special tokens and the layout of a Llama 3 chat prompt" }
  - { id: ChatTemplates, title: "Hugging Face Transformers documentation, Chat templates (v5.24.1, read 25 Nov 2026)", url: "https://huggingface.co/docs/transformers/en/chat_templating", used_for: "a chat is a token sequence with control tokens; add_generation_prompt; duplicated special tokens; formats differ between models of one base" }
  - { id: TokenCounts, title: "Tokenization counts: the impact of tokenization on arithmetic in frontier LLMs (Singh and Strouse, arXiv 2402.14903)", url: "https://arxiv.org/abs/2402.14903", used_for: "left-to-right against right-to-left digit grouping in GPT-3.5 and GPT-4 (March 2023 models); single-digit tokenizers in LLaMA and PaLM" }
  - { id: ByT5, title: "ByT5: Towards a token-free future with pre-trained byte-to-byte models (arXiv 2105.13626)", url: "https://arxiv.org/abs/2105.13626", used_for: "measured inference slowdown of a byte-level model against mT5 (Table 10 discussion)" }
  - { id: Petrov, title: "Language Model Tokenizers Introduce Unfairness Between Languages (arXiv 2305.15425)", url: "https://arxiv.org/abs/2305.15425", used_for: "abstract and introduction (token-count disparity across languages)" }
  - { id: Magikarp, title: "Fishing for Magikarp: Automatically Detecting Under-trained Tokens in Large Language Models (arXiv 2405.05417)", url: "https://arxiv.org/abs/2405.05417", used_for: "abstract and introduction (under-trained tokens, recommendations, byte-level models)" }
  - { id: Tiktoken, title: "tiktoken: a fast BPE tokeniser (0.14.0)", url: "https://github.com/openai/tiktoken", used_for: "README (about 4 bytes per token on average); running the cl100k_base vocabulary for every cl100k count in this lecture" }
  - { id: CS336, title: "Stanford CS336: Language Modeling from Scratch (Spring 2026)", url: "https://cs336.stanford.edu/", used_for: "scope check: lecture 1 of the course covers tokenization" }
checked: 2026-11-25
---
## In brief

A language model does not read letters or words. It reads pieces, and each piece is a number from a fixed list. A program called the tokenizer turns your text into those numbers before the model sees anything, and turns the model's numbers back into text afterward.

Think of a clerk who has read a mountain of text and kept a numbered list of rewrite rules. The clerk found the most common pair of neighboring symbols, invented one new symbol for that pair, and rewrote the whole mountain with it. Then the clerk did it again, and again, until the list was long enough. Rule 1 was the commonest pair. Rule 2 was the commonest pair after rule 1 was applied. To write down new text, you start from single symbols and apply the clerk's rules in order, rule 1 first. You do not hunt for the shortest spelling. You follow the list.

Three things follow. You pay in pieces, not words, and the limit on how much a model can read is counted in pieces too: the same sentence takes more pieces in some languages than in others. The model cannot look inside a piece, so counting the letters in "strawberry" is something it learned, not something it sees. And small changes to the text change the pieces: `hello`, ` hello` with a space in front, and `HELLO` are different pieces.

Where the analogy breaks: the clerk's rules are chosen by counting, not by meaning, so a piece can be a useless fragment, such as half of a character. And the "rules in order" encoding belongs to one family, byte pair encoding. Other families, WordPiece and Unigram, learn their lists differently and encode differently, and this lecture shows all three. The last section shows the wrapper that turns a conversation into tokens, which is where working engineers meet the tokenizer most often.

## 1. Why not words, and why not letters

There are two obvious ways to cut text: into words, or into characters. Both fail, in opposite directions. [BPE] measured this on a German training corpus of about 100 million words:

| Split into | Tokens in corpus | Distinct symbols |
|---|---|---|
| Whole words | 100 million | 1,750,000 |
| Characters | 550 million | 3,000 |
| BPE subwords | 112 million | 63,000 |

Words need a huge vocabulary, and new words keep arriving: names, compounds, typos. Any word outside the list becomes an "unknown" symbol and its content is lost. Characters need a tiny vocabulary and never fail, but every text becomes 5.5 times longer. A model must carry information across all those extra positions, and as later lectures show, longer sequences cost more.

Subwords sit between the two. BPE reached nearly the word-level length (112 million against 100 million) with a vocabulary 28 times smaller, and with zero unknown tokens in the paper's test set. It is no surprise that tokenization is the first topic in Stanford's CS336, a course on building a language model from scratch [CS336]. Every later step works on its output.

![[diagram: 01-vocab-tradeoff | The same corpus cut three ways. Subwords keep the sequence short without a giant vocabulary.]]

One word before the details. The model also needs a **vocabulary**: the fixed list of pieces, each with an integer id. A **tokenizer** is the program that converts text to those ids and back. The ids index rows of a learned table, which lecture 3 calls the embedding table; for now it is enough to know that each id selects one row of numbers the model has learned. A different tokenizer means different ids and different rows, so a model and its tokenizer travel together.

## 2. Learning a BPE vocabulary

**Byte pair encoding (BPE)** is a compression idea that [BPE] adapted to cut words into pieces. Learning a vocabulary takes four steps:

1. Start with every word written as single symbols, plus an end-of-word mark.
2. Count every pair of neighboring symbols across the corpus, weighted by how often each word occurs.
3. Merge the most frequent pair into one new symbol, everywhere.
4. Repeat until you have the vocabulary size you want.

The number of merges is the only setting. The final vocabulary is the starting symbols plus one new symbol per merge [BPE]. The merges are recorded in order. That ordered list is the tokenizer.

![[diagram: 01-bpe-merges | Ten merges on a four-word corpus. The word ending "est" forms first because it is shared by two common words.]]

### Worked example: ten merges by hand

Run the algorithm on four words with these counts: `low` ×5, `lower` ×2, `newest` ×6, `widest` ×3. Write `·` for the end-of-word mark in the prose and `</w>` in the code.

**Start.** Every word is single symbols, such as `n e w e s t ·`.

**Count pairs.** `e s` appears in `newest` (6) and `widest` (3): 9 times. `s t` is 9. `t ·` is 9. `w e` is 2 + 6 = 8. `l o` is 5 + 2 = 7. `o w` is 7. `n e` is 6.

**Merge 1.** Three pairs tie at 9. The code takes the first one it saw: `e` + `s` becomes `es`. A tie rule is an implementation choice that the algorithm itself does not fix; the paper's Algorithm 1 uses the same `max` call and so keeps the first pair seen. Two libraries with different tie rules can learn different merge lists from the same text.

**Merge 2.** `es` + `t` becomes `est` (9). **Merge 3.** `est` + `·` becomes `est·` (9). Now the ending is one symbol.

**Merges 4 to 10.** `l`+`o` (7), `lo`+`w` (7), `n`+`e` (6), `ne`+`w` (6), `new`+`est·` (6), `low`+`·` (5), `w`+`i` (3).

After 10 merges, the corpus is `low·` ×5, `low e r ·` ×2, `newest·` ×6, `wi d est·` ×3. The code below is adapted from [BPE] Algorithm 1. It keeps the order in which each merge was learned, in `ranks`, and the next section uses it.

```python
import re, collections

def get_stats(vocab):
    pairs = collections.defaultdict(int)
    for word, freq in vocab.items():
        symbols = word.split()
        for i in range(len(symbols) - 1):
            pairs[symbols[i], symbols[i + 1]] += freq
    return pairs

def merge_vocab(pair, v_in):
    p = re.compile(r'(?<!\S)' + re.escape(' '.join(pair)) + r'(?!\S)')
    return {p.sub(''.join(pair), w): f for w, f in v_in.items()}

vocab = {'l o w </w>': 5, 'l o w e r </w>': 2,
         'n e w e s t </w>': 6, 'w i d e s t </w>': 3}
ranks = {}                                   # (left, right) -> the order in which the merge was learned
for i in range(10):
    pairs = get_stats(vocab)
    best = max(pairs, key=pairs.get)         # on a tie, max() keeps the pair seen first
    vocab = merge_vocab(best, vocab)
    ranks[best] = i
    print(i + 1, best, pairs[best])
print(list(vocab))
```

It prints the ten merges with their counts (`1 ('e', 's') 9`, `2 ('es', 't') 9`, `3 ('est', '</w>') 9`, `4 ('l', 'o') 7`, `5 ('lo', 'w') 7`, `6 ('n', 'e') 6`, `7 ('ne', 'w') 6`, `8 ('new', 'est</w>') 6`, `9 ('low', '</w>') 5`, `10 ('w', 'i') 3`) and then the final corpus `['low</w>', 'low e r </w>', 'newest</w>', 'wi d est</w>']`.

Training cost matters at real scale. Counting all pairs again after every merge is wasteful, so real trainers keep an index of where each pair occurs and update only the counts around each merge [BPE]. The experiment in section 8 uses that trick.

## 3. Encoding is a replay by rank

To encode new text, split each word into single symbols and apply merges **by rank**: the rank of a merge is the order in which it was learned, and a lower rank was learned earlier. Repeatedly find, among all adjacent pairs in the word, the pair with the lowest rank, and merge it. Stop when no adjacent pair is in the list. This is one rule. "Replay the merges in order" and "apply the lowest-rank pair present" mean the same thing, and the second wording is the one to code.

```python
def bpe_encode(word, ranks):                 # ranks: {(a, b): order learned}
    symbols = list(word) + ['</w>']
    while len(symbols) > 1:
        pairs = [(ranks.get((a, b), 10**9), i)
                 for i, (a, b) in enumerate(zip(symbols, symbols[1:]))]
        rank, i = min(pairs)
        if rank == 10**9:
            break                            # nothing left to merge
        symbols[i:i + 2] = [symbols[i] + symbols[i + 1]]
    return symbols

for w in ['lowest', 'lower', 'slowest', 'wider', 'lowz']:
    print(w, bpe_encode(w, ranks))
```

Run after the training block, it prints:

| Word | Pieces | Why |
|---|---|---|
| `lowest` | `low` `est·` | merges 1 to 5 apply |
| `lower` | `low` `e` `r` `·` | no merge ever joined `e` and `r` |
| `slowest` | `s` `low` `est·` | `s` is a known symbol, left alone |
| `wider` | `wi` `d` `e` `r` `·` | merge 10 applies |
| `lowz` | `low` `z` `·` | `z` was never merged, and no symbol exists for it |

The last row is why production tokenizers start from bytes (section 5): with 256 byte symbols, `z` always has a symbol.

A trained BPE tokenizer is not asked "what is the fewest pieces that spell this word?" It is asked "which learned merges apply, earliest first?" The two questions often agree and sometimes do not, and the second is the one the code answers. This is also why the encoded result depends on the order of the list, not only on its contents.

The naive loop scans every pair on every step, which is quadratic in the word length. [SentencePiece] notes that scanning pairs naively costs O(N²) for a sentence of length N, and uses a priority queue to bring segmentation to O(N log N). For words of normal length the difference is small. It matters when the input is one huge unbroken string, such as a long run of the same character. GPT-2's own reference code runs the same rank loop with a cache of words already encoded [GPT2Enc].

## 4. BPE, WordPiece and Unigram

BPE is one of three families you meet. They differ in how the list is learned and, more importantly for debugging, in how a new word is encoded.

![[diagram: 01-tokenizer-families | Three ways to learn and use a subword vocabulary, and one word cut by each.]]

**WordPiece.** Google's wordpiece model was developed for Japanese and Korean speech recognition and then used in the GNMT translation system [GNMT]. [GNMT] describes it as data-driven and aimed at maximizing the language-model likelihood of the training data, with a special mark on pieces that begin a word, and a vocabulary of 8,000 to 32,000 pieces. [Unigram] calls it a variant of BPE that uses a likelihood instead of frequency. The BERT-style version, as the Hugging Face course describes it [HFTokenizers], works like this. Every word starts as single characters, and every character except the first carries a `##` prefix, so `word` is `w ##o ##r ##d`. Pairs are scored, and the pair with the best score is merged:

$$\text{score}(a,b)=\frac{\text{count}(ab)}{\text{count}(a)\times\text{count}(b)}$$

Here $\text{count}(ab)$ is how often the two pieces occur next to each other, and $\text{count}(a)$ and $\text{count}(b)$ are how often each occurs at all. Dividing by the counts of the parts favors pairs whose parts are rare elsewhere: a pair like `hu` + `##gging` merges before `un` + `##able`, even if `un` + `##able` is more frequent, because `un` and `##able` appear in many other words [HFTokenizers]. The result of training is a vocabulary, not a merge list. To encode, WordPiece finds the longest piece in the vocabulary that starts at the current position, cuts there, and continues with the rest. If no piece fits, the whole word becomes `[UNK]`, not just the bad character [HFTokenizers].

I ran this on the four-word corpus of section 2 with my own 25-line trainer (`code/l01_wordpiece.py`). The first merge is `w` + `##i`, not a pair with count 9: `w` as a word start appears only in `widest` (3 times) and `##i` also only there, so the score is 3 / (3 × 3) = 0.33, tied for the highest on the board, while `##s` + `##t` has count 9 but a score of 9 / (9 × 9) = 0.11. After 10 merges, `lowest` encodes as `low` `##e` `##st`, where BPE gave `low` `est·`. `lower` becomes the single piece `lower`. `slowest` becomes `[UNK]` because `s` never occurs at a word start in this corpus. Same corpus, different lists, different cuts.

**Unigram.** The unigram language model of [Unigram] works the other way around. BPE starts small and merges up. Unigram starts with a very large seed vocabulary, for example all frequent substrings plus all characters, and prunes down. The model says each piece occurs independently, so the probability of a segmentation is the product of its pieces' probabilities, $P(\mathbf{x})=\prod_i p(x_i)$. The training loop in [Unigram] section 3.2 is:

1. Make a reasonably big seed vocabulary from the corpus.
2. Fix the vocabulary and estimate every $p(x)$ with the EM algorithm (expectation-maximization: guess how often each piece is used across all segmentations of the corpus, re-estimate the probabilities from those expected counts, repeat).
3. For each piece, compute how much the corpus likelihood would drop if the piece were removed.
4. Keep the best share of pieces, for example 80%, and always keep every single character so that nothing is out of vocabulary.
5. Repeat from step 2 until the vocabulary reaches the wanted size.

To encode, Unigram picks the segmentation with the highest probability, found by the Viterbi algorithm (dynamic programming over the lattice of all possible cuts). Because every segmentation has a probability, it can also return the second best, or sample one. That is **subword regularization**: during training of the downstream model, feed it varied segmentations of the same text so that it is robust to the exact cut. [Unigram] Table 1 shows five segmentations of "Hello World" with different id sequences, and its experiments report gains of about 1 to 2 BLEU points on most language pairs, larger in low-resource settings, with BPE and non-sampled unigram "almost comparable" [Unigram]. Sampling needs the tokenizer to run during training, not once beforehand, which is one reason SentencePiece ships a library API [SentencePiece].

I trained BPE and Unigram with the real SentencePiece library, and WordPiece with the Hugging Face `tokenizers` library, on the same text and with the same vocabulary size (`code/l01_sentencepiece.py`, `code/l01_wordpiece_real.py`). The text is the first 80% of the Python documentation in `pydoc_data.topics`, 2,000 pieces each, scored on the last 20%. These are my runs, on one small corpus.

| Word | BPE | Unigram | WordPiece |
|---|---|---|---|
| `tokenization` | `▁to` `ke` `n` `ization` | `▁to` `k` `e` `n` `ization` | `to` `##ke` `##n` `##ization` |
| `serialization` | `▁s` `er` `ial` `ization` | `▁` `s` `er` `i` `al` `ization` | `se` `##ri` `##al` `##ization` |
| `underperformance` | `▁under` `per` `for` `man` `ce` | `▁under` `p` `er` `for` `m` `ance` | `under` `##per` `##form` `##an` `##ce` |

On held-out text, BPE reached 4.35 bytes per token and Unigram 4.42. The difference is small, consistent with [Unigram]'s finding that the two are comparable. Unigram also returns different cuts of one word on different calls when sampling is on: in 200 samples with `alpha=0.2`, `tokenization` came out in more than one segmentation.

Which does a modern model use? GPT-2, the cl100k vocabulary and LLaMA use BPE [GPT2Enc][LLaMA]; BERT uses WordPiece [HFTokenizers]. The families are close in compression; the practical difference for an engineer is the encoding rule, because it decides what a rare word becomes and whether a library can sample segmentations.

## 5. From characters to bytes

Characters are not a safe floor either. Unicode has a very large number of characters, and a rare one can still fall outside the vocabulary. The fix is to start from bytes. Text in UTF-8 is a sequence of bytes, and there are only 256 possible byte values. **Byte-level BPE** starts from those 256 symbols, so it has no out-of-vocabulary tokens at all [ByteBPE]. The cost is that one character can take up to four bytes, so some text starts out longer. A Japanese sentence of 15 characters is 45 bytes.

### A character can be several tokens

The `cl100k_base` vocabulary tokenizes the single character 猫 as three tokens: ids 163, 234 and 104. Their bytes are `0xE7`, `0x8C` and `0xAB`, which are the three UTF-8 bytes of that one character. The same split happens to the emoji 😀: two tokens, bytes `F0 9F 98` and `80`.

![[diagram: 01-partial-bytes | One Japanese character becomes three byte-level tokens. No single token is valid text on its own.]]

The consequences are practical. Decoding one token on its own can fail or give a replacement character. A streaming application that prints each token as it arrives must buffer bytes until they form a complete character. Python's incremental decoder does this:

```python
import codecs, tiktoken

enc = tiktoken.get_encoding("cl100k_base")
ids = enc.encode("猫")                                   # [163, 234, 104]: three byte-level tokens for one character
print([enc.decode([i]) for i in ids])                    # decoding each token alone gives replacement characters
dec = codecs.getincrementaldecoder("utf-8")()            # buffers bytes until they form a whole character
print([dec.decode(enc.decode_single_token_bytes(i)) for i in ids])
```

It prints `['�', '�', '�']` and then `['', '', '猫']`: the decoder returns nothing until the third byte completes the character. Count tokens, not characters, when you slice text for a limit: slicing in the middle of a character's bytes produces invalid text.

### GPT-2's byte alphabet and the `Ġ` you see in vocabulary files

GPT-2 made byte-level BPE work with a trick that still shows in vocabulary files. Its merges are stored as strings, and many control bytes and the space would be awkward to store. `bytes_to_unicode` in GPT-2's `encoder.py` [GPT2Enc] maps each of the 256 byte values to a printable Unicode character: 188 printable bytes map to themselves, and the other 68 map to characters from U+0100 up. The space byte (0x20) becomes `Ġ`, the newline becomes `Ċ`, and byte 0xE7 stays `ç`. When you open GPT-2's vocabulary and see `Ġhello`, that is the token ` hello` with its leading space. `code/l01_gpt2_bytes.py` prints this map and the Hugging Face tokenization `['Ġhello', 'Ġworld']`, ids 23748 and 995. It is a display convention, not a different tokenizer.

### Byte fallback is a different design

LLaMA took another route. Its tokenizer is BPE from the SentencePiece library, and the paper states that it splits "all numbers into individual digits, and fallback to bytes to decompose unknown UTF-8 characters" [LLaMA]. In **byte fallback**, the vocabulary is built from characters, as in the earlier sections. The 256 byte values are added as extra pieces, written `<0x00>` to `<0xFF>`, and used only when a character is not in the vocabulary.

I trained a small SentencePiece BPE with `byte_fallback=True` on the Python docs, 2,000 pieces, of which exactly 256 were byte pieces. It encodes 猫, which the training text never contains, as `▁` `<0xE7>` `<0x8C>` `<0xAB>`. A copy trained without byte fallback maps 猫 to the unknown id 0. The two designs agree on one point: nothing is out of vocabulary. They differ in where the bytes sit. In byte-level BPE (GPT-2, cl100k) the bytes are the alphabet and every character is built by merging. With byte fallback, common characters are single base symbols and bytes are the rarely used emergency path, at a cost of 256 vocabulary slots.

## 6. The pre-tokenizer decides what can merge

[BPE] does not allow pairs to cross word boundaries. It splits the text into words first and only merges inside words. The paper gives efficiency as the reason. That choice moves a lot of tokenizer behavior out of the learned merges and into a hand-written rule.

Production tokenizers keep this idea with a regular expression. The `cl100k_base` vocabulary ships with a pattern that splits text into runs of letters (with an optional leading non-letter such as a space), runs of one to three digits, runs of punctuation, and runs of whitespace [Tiktoken]. I ran it on `don't  stop 12345`:

```
['don', "'t", ' ', ' stop', ' ', '123', '45']
```

Three things in that output come from the pattern rather than from the merges. The contraction `'t` is split off. The double space becomes a lone space token followed by ` stop`. The digits are cut into groups of at most three, from the left. GPT-2's pattern [GPT2Enc] has `?\p{N}+` for numbers, so it puts no cap on the length of a digit run: the cut inside a number is left to the merges.

[SentencePiece] takes the other route. It does not assume words. It treats the whole input as one stream of Unicode characters, escapes the space as `▁` (U+2581), and learns subwords directly from raw sentences. This is why it works for Chinese, Japanese and other text with no spaces between words, where a word-splitting step would itself need a language-specific tool. It also makes tokenization **lossless**: decoding the ids gives back the normalized input with no language-specific rules about where spaces go. (Section 7 says what "normalized" means.)

### Spaces and case belong to the token

A tokenizer does not throw away spaces and then add them back. The space is part of the data. In `cl100k_base`:

| Text | Tokens |
|---|---|
| `hello` | `hello` (1) |
| ` hello` (with a leading space) | ` hello` (1, a different id) |
| `Hello` | `Hello` (1) |
| `HELLO` | `HEL` `LO` (2) |
| `Hello world.` | `Hello` ` world` `.` (3) |

![[diagram: 01-three-views | One sentence as characters, tokens and ids. The model receives only the ids.]]

"hello" and " hello" are different tokens with different ids. A word in the middle of a sentence is usually the version with the space.

### Numbers: a rule that differs between tokenizers

Digit handling is a design choice, and tokenizers make it differently. In `cl100k_base` the regex cuts a number into groups of at most three digits from the left: `123456` is `123`, `456`, and `1234567` is `123`, `456`, `7`. The ones digit is alone, and the first token no longer means "hundred thousands". `1000000` is `100`, `000`, `0`. GPT-2's tokenizer has no such cap, so its cut is learned: I ran it, and it gives `123` `45` `67` for `1234567`, and `20` `24` for `2024` where cl100k gives `202` `4`. LLaMA splits every number into single digits [LLaMA]; so did PaLM, according to [TokenCounts].

Why would it matter? Arithmetic is easier when digits that share a place value land in the same position. [TokenCounts] tested GPT-3.5 and GPT-4 (the March 2023 models) on addition. The models use separate tokens for 1-, 2- and 3-digit numbers, grouped left to right. Forcing right-to-left grouping, by writing the numbers with commas (`8,302,080`), raised accuracy from 75.6% to 97.8% for GPT-3.5 and from 84.4% to 98.9% for GPT-4 [TokenCounts]. The paper also reports that the gap shrinks as models get larger. That is one group's evidence on one task. It shows that grouping matters for those models, not that single digits fix arithmetic.

Code has its own cost. In `cl100k_base`, a four-space indent followed by `return x` becomes `   ` (three spaces), ` return`, ` x`: the indent is cut as three spaces plus one space glued to the next word. A Python function of 31 characters, `def add(a, b):` plus a newline and `    return a + b`, took 11 tokens. Heavy indentation or long runs of whitespace add tokens that carry no meaning.

## 7. What a tokenizer file contains

A tokenizer is more than a merge list. From [SentencePiece]:

- A normalizer. By default it applies Unicode NFKC normalization, so that, for example, full-width Latin letters map to plain ASCII. Custom rules can be supplied as a table.
- Reserved ids for control symbols: unknown (`<unk>`), beginning of sequence (`<s>`), end of sequence (`</s>`) and padding (`<pad>`). You can also define custom symbols, such as the language markers `<2ja>` and `<2de>` used in multilingual translation.
- The vocabulary size, set directly with a flag, not as a number of merges, because merges are specific to BPE and SentencePiece also supports the unigram method.

The model file bundles all of it. The paper's design goal is that behavior depends only on the model file, so that a tokenizer can ship with a model and reproduce the same ids [SentencePiece]. A model trained with one tokenizer cannot be used with another: the ids would point at different rows of its learned tables.

### Normalization decides what "lossless" means

[SentencePiece] defines lossless tokenization as `Decode(Encode(Normalize(text))) = Normalize(text)`. The identity holds after normalization, not before. By default the normalizer applies Unicode NFKC, which maps visually distinct characters to one canonical form. I ran it on the full-width letters `Ｈｅｌｌｏ`: NFKC turns them into the ASCII `Hello`. The `cl100k_base` tokenizer applies no such step. It needs 10 tokens for the full-width string and 1 for `Hello`. Two tokenizers, two behaviors for the same input.

The paper adds two cautions that show how implementations drift from the spec. NFKC results can differ between Unicode versions. And SentencePiece implements only a subset of NFKC, because full combining-class reordering is hard to express in the finite-state machine it uses [SentencePiece]. Its answer is to compile the normalization rules into the model file, so a given file always behaves the same way.

### Special tokens are inserted by the application

The `cl100k_base` vocabulary has 100,256 ranked entries (the 256 bytes plus 100,000 merges) and five special tokens, such as an end-of-text marker. Special tokens are never produced by merging; they are inserted by the application, and they are strings with reserved ids. If a user types that literal string, should it become the control token? The `tiktoken` library says no by default. I ran it: encoding `<|endoftext|>` raised a `ValueError` about a disallowed special token. With special-token checking turned off (`disallowed_special=()`), the same string became 7 ordinary tokens. With special tokens allowed, it became the single id 100257.

The safe default is to treat user text as text. An application that builds prompts by pasting strings together, and then switches the checks off, lets its users write control tokens. I did not find a documented incident in the sources opened here, so treat this as a design hazard, not a reported attack.

## 8. Choosing a vocabulary size

Three costs move with the vocabulary size $V$:

- **Sequence length.** A larger $V$ means longer pieces and fewer tokens. Llama 3's move to 128,000 tokens raised English compression from 3.17 to 3.94 characters per token, which is $3.94 / 3.17 = 1.24$ times, or about one fifth fewer tokens for the same text.
- **Parameters.** The model holds one learned vector per token. With the size of Llama 3 8B, a vocabulary of 128,000 and a model dimension of 4,096 [Llama3], one such table is $128{,}000 \times 4{,}096 = 524{,}288{,}000$ numbers. Doubling $V$ doubles that table. The output layer, which scores every piece at every step, grows the same way; lecture 2 counts that cost.
- **Sparsity.** A larger $V$ includes rarer tokens. A token that appears a few times in training gets a poorly trained vector. [BPE] reports exactly this effect for rare words: subword units are less sparse than words, and translation of rare words improved with them.

Llama 3's report adds a note that is easy to miss: adding 28,000 non-English tokens to the 100,000 tokens of the tiktoken tokenizer improved compression and downstream results for those languages with no effect on English tokenization [Llama3]. The vocabulary is a design decision about whom the model is built for.

### Compression has diminishing returns

I trained a small BPE tokenizer to see the shape of the trade. The text was the 516,254 characters of English technical writing in the `pydoc_data.topics` module that ships with Python 3.12. I trained on the first 80% and measured bytes per token on the last 20% (103,447 bytes), so every number is on text the tokenizer never saw. A pre-tokenizer split the text into words with an optional leading space, as in section 6. This is the code, which prints the rows of the table:

```python
import re, collections, pydoc_data.topics as T

text = "\n".join(T.topics.values())            # about 516,000 characters of English technical text
cut = int(len(text) * 0.8)
train, test = text[:cut], text[cut:]
split = re.compile(r" ?[A-Za-z]+| ?\d+| ?[^\sA-Za-z\d]+|\s+").findall   # words with a leading space

word_count = collections.Counter(split(train))
symbols = {w: list(w.encode()) for w in word_count}          # start from bytes
pair_count, where = collections.Counter(), collections.defaultdict(set)
for w, s in symbols.items():
    for pair in zip(s, s[1:]):
        pair_count[pair] += word_count[w]; where[pair].add(w)

merges, rank, next_id = [], {}, 256
for step in range(1, 4001):
    best = pair_count.most_common(1)[0][0]
    merges.append((*best, next_id)); rank[best] = len(merges) - 1
    for w in list(where[best]):                               # update only the words that contain the pair
        s, c = symbols[w], word_count[w]
        for pair in zip(s, s[1:]):
            pair_count[pair] -= c
            if pair_count[pair] <= 0: del pair_count[pair]
        out, i = [], 0
        while i < len(s):
            if i < len(s) - 1 and (s[i], s[i + 1]) == best: out.append(next_id); i += 2
            else: out.append(s[i]); i += 1
        symbols[w] = out
        for pair in zip(out, out[1:]): pair_count[pair] += c; where[pair].add(w)
    where[best] = set(); next_id += 1
    if step in (50, 100, 250, 500, 1000, 2000, 4000):
        def encode(w):
            s = list(w.encode())
            while len(s) > 1:
                cand = [(rank[p], i) for i, p in enumerate(zip(s, s[1:])) if p in rank]
                if not cand: break
                r, i = min(cand); s[i:i + 2] = [merges[r][2]]
            return s
        tokens = sum(len(encode(w)) * c for w, c in collections.Counter(split(test)).items())
        print(step, 256 + step, round(len(test.encode()) / tokens, 2))
```

| Merges | Vocabulary size | Bytes per token |
|---:|---:|---:|
| 0 | 256 | 1.00 |
| 50 | 306 | 1.72 |
| 100 | 356 | 1.98 |
| 250 | 506 | 2.49 |
| 500 | 756 | 2.98 |
| 1,000 | 1,256 | 3.51 |
| 2,000 | 2,256 | 4.02 |
| 4,000 | 4,256 | 4.44 |

![[diagram: 01-compression-curve | Bytes per token against vocabulary size on held-out text. Each doubling of the vocabulary buys less than the one before.]]

The first 250 merges lift compression from 1.00 to 2.49. The next 3,750 merges add only about 1.95 more. Each merge takes the currently most frequent pair, so each later merge covers fewer occurrences than the one before. At some point an extra merge costs more, in table size and rarely trained tokens, than it saves in sequence length. This is one likely reason real vocabularies are in the tens or hundreds of thousands, such as the 128,000 of Llama 3 [Llama3], and not in the millions. That reason is my inference, not a result of the sources.

Treat the values with care. This is one narrow domain and a small corpus. A general tokenizer faces far more varied text. The shape of the curve transfers; the numbers do not.

## 9. The same meaning, a different bill

Tokenizers are trained on a mix of text, and the merges favor what that mix contains most. English usually wins. The library's own documentation says a token averages about 4 bytes in practice [Tiktoken]. That figure is for English-heavy text, and the table below shows how far it moves. I tokenized one short sentence about a cat on a sofa in six languages with `tiktoken.get_encoding("cl100k_base").encode(sentence)`:

![[diagram: 01-tokens-per-language | One sentence, six languages, same meaning. The English version needs 8 tokens and the Hindi version needs 30.]]

| Language | Sentence | Characters | UTF-8 bytes | Tokens |
|---|---|---:|---:|---:|
| English | The cat sleeps on the warm sofa. | 32 | 32 | 8 |
| German | Die Katze schläft auf dem warmen Sofa. | 38 | 39 | 12 |
| Spanish | El gato duerme en el sofá cálido. | 33 | 35 | 13 |
| Japanese | 猫は暖かいソファで寝ています。 | 15 | 45 | 18 |
| Arabic | القطة تنام على الأريكة الدافئة. | 31 | 57 | 22 |
| Hindi | बिल्ली गर्म सोफे पर सो रही है। | 30 | 78 | 30 |

The English sentence, 32 bytes in 8 tokens, matches the 4-byte rule exactly. The Hindi sentence is 2.6 bytes per token.

The cost shows up three ways: the price of an API call, the time to generate, and how much text fits in the context window. [Petrov] separates two things. The first is measured: the same content can differ by up to 15 times in token count between languages, even for tokenizers built for many languages, and byte-level and character-level models can still differ by more than 4 times for some pairs. The second is argued: that this produces unfair cost, latency and usable context for speakers of some languages. The cost, latency and context effects follow directly from counting in tokens. Whether it also lowers answer quality depends on a separate question that token counts cannot settle.

My own table has the same limits. It uses one sentence, translated by me, and one tokenizer from one vendor. It supports the direction, not a ratio and not a ranking of languages. A fair comparison would use many aligned sentences, measured on the traffic you actually serve.

## 10. What the model cannot see

The model receives the id for a token, not the letters inside it. `cl100k_base` splits "strawberry" into `str`, `aw`, `berry`. To the model, `berry` is one id. Whatever it knows about the spelling of `berry`, it learned from training text. It cannot look. This is why questions about letters, character counts and digit alignment test something different from what they appear to test.

The deeper point is that anything that cuts text at a different place than training did hands the model a sequence it saw less often. A prompt template, a changed casing, or a trailing space does it. The text `Hello world ` with a trailing space encodes as `Hello`, ` world`, ` ` (id 220). The same text without the trailing space has no third token. A prompt that ends in a space therefore puts a lone space token in front of the model, where training text would normally have attached the space to the next word. I did not measure the effect on output quality. It is a plausible risk, not an established one. The tokenization difference itself is exact.

## 11. From tokens to a chat

A chat model is still a model that continues a sequence of tokens. [ChatTemplates] puts it plainly: all causal language models, chat-trained or not, continue a sequence of tokens, and the list of role-and-content messages you pass is converted into one token sequence, often with control tokens such as `<|user|>` or `<|end_of_message|>` that let the model see the chat structure. A **chat template** is the recipe that does this conversion. It ships with the tokenizer.

Here is the Llama 3 layout, from the model's prompt-format page [Llama3Format]. `<|begin_of_text|>` marks the start of the prompt. Each message is `<|start_header_id|>` and the role (`system`, `user` or `assistant`) and `<|end_header_id|>`, then a blank line, the text, and `<|eot_id|>`, which ends the turn. The prompt for a reply ends with an open assistant header, and the model completes it and signals the end of its message by generating `<|eot_id|>` itself [Llama3Format]. `<|end_of_text|>` is the end-of-sequence token, and on generating it the model stops.

![[diagram: 01-chat-template | A chat rendered by a template. The control tokens are added by the template; the text is the message.]]

Formats differ even between models fine-tuned from one base. [ChatTemplates] shows Mistral-7B-Instruct using `[INST]` and `[/INST]` where Zephyr-7B uses `<|user|>` and `<|assistant|>`, and states that with the wrong control tokens these models would have drastically worse performance. That is the docs' statement, not a measurement of mine. What I can show is that a mismatch raises no error. The script `code/l01_chat_template.py` uses the GPT-2 tokenizer, lends it control tokens, and renders one conversation with two templates: my template in the Llama 3 layout, and one in the ChatML style (`<|im_start|>`). The first gives 35 tokens, the second 31, and the id sequences differ. Both are legal inputs. Nothing fails. The model just receives a layout it was not trained on.

Four mistakes recur:

- **Rendering twice.** Many tokenizers add a beginning-of-sequence token on their own, and many templates already write one. [ChatTemplates] says that when you render with `tokenize=False` and tokenize later, set `add_special_tokens=False`, or the special tokens are duplicated, which hurts performance. In my script, tokenizing the rendered text with defaults gave 2 begin-of-text tokens, and with `add_special_tokens=False` 1.
- **Forgetting the generation prompt.** `add_generation_prompt=True` appends the open assistant header. Without it, the model may continue the user's message instead of replying [ChatTemplates]. Some models, [ChatTemplates] notes, have no special tokens before the assistant response, and for those the flag does nothing.
- **Letting users write control tokens.** Section 7 showed the default that keeps them out. Keep it on when you render user text.
- **Adding tokens without rows.** A new control token is a new id with no learned row. `resize_token_embeddings` in my script grew GPT-2's table from 50,257 rows to 50,263, and the library initializes the new rows from a normal distribution fitted to the old rows. The mean row norm was 2.05 for the new rows against 3.96 for the old. The new rows mean nothing until the model is trained with them, and under-trained tokens are the failure [Magikarp] studies.

## Worked example

Count the bill for a short line of text under three tokenizers: cl100k (BPE, digits in groups of three), GPT-2 (BPE with no cap on digit runs), and a digit-splitting BPE. The third is my own SentencePiece model with `split_digits=True` and byte fallback, trained on the Python docs as in section 5, so only its digit behavior is meaningful. The code is `code/l01_count.py`:

```python
import tiktoken, sentencepiece as spm, pydoc_data.topics as T, pathlib, tempfile
from transformers import AutoTokenizer

work = pathlib.Path(tempfile.mkdtemp())
(work / "t.txt").write_text("\n".join(T.topics.values()), encoding="utf-8")
spm.SentencePieceTrainer.train(input=str(work / "t.txt"), model_prefix=str(work / "d"), vocab_size=2000, model_type="bpe",
                               byte_fallback=True, split_digits=True, minloglevel=2)       # mine: digit-splitting, trained on Python docs
digits = spm.SentencePieceProcessor(model_file=str(work / "d.model"))
cl, gpt2 = tiktoken.get_encoding("cl100k_base"), AutoTokenizer.from_pretrained("gpt2")

for s in ["1234567", "2024-03-15", "3.14159265"]:
    a = [cl.decode([i]) for i in cl.encode(s)]
    b = gpt2.convert_ids_to_tokens(gpt2.encode(s))
    c = [p for p in digits.encode(s, out_type=str) if p != "▁"]
    print(f"{s:11} cl100k {len(a)} {a} | GPT-2 {len(b)} {b} | digit-split {len(c)} {c}")
```

| String | cl100k_base | GPT-2 | Digit-split (mine) |
|---|---|---|---|
| `1234567` | 3: `123` `456` `7` | 3: `123` `45` `67` | 7: one per digit |
| `2024-03-15` | 6: `202` `4` `-` `03` `-` `15` | 6: `20` `24` `-` `03` `-` `15` | 10 |
| `3.14159265` | 5: `3` `.` `141` `592` `65` | 5: `3` `.` `14` `159` `265` | 10 |

The token counts are the same for the two BPE tokenizers here, but the cuts are not, and the digit-split tokenizer pays 1.7 to 2.3 times as many tokens for these numbers. What it buys is a regular layout: every digit is its own token, so a given place value always sits at the same distance from the end of the number. That regularity is what the [TokenCounts] comparison is about. The trade-off is context spent on digits against a predictable layout for arithmetic.

One more check against a real vocabulary. Llama 3's tokenizer gets 3.94 characters per token on English, up from 3.17 for Llama 2 [Llama3]. With a budget of 8,000 tokens, that is 8,000 × 3.17 = 25,360 characters before, and 8,000 × 3.94 = 31,520 after. The same budget reads 24% more text.

## Limits and open questions

**Glitch tokens.** The tokenizer is trained first, on its own sample of text, with a greedy counting algorithm. The model is trained afterward, on a different dataset, using whatever the tokenizer produced. Nothing makes the two data sets agree. [Magikarp] states the consequence: tokens can exist in the vocabulary that are "nearly or entirely absent during model training". These are called **glitch tokens** or **under-trained tokens**. The mechanism the paper describes: when the input and output tables are separate, an input embedding that never appears in a training batch is changed only by weight decay, if any is applied. It tends toward zero, or stays at its typically low starting value. Feeding such a token to the model can produce unwanted behavior.

The paper's contribution is a way to find these tokens automatically, using the tokenizer, the model weights and prompting. Its main claim is that such tokens are common across many models, not a quirk of one. It also gives recommendations: check the tokenizer configuration, especially when a custom vocabulary was added by hand, and take care over how weight decay treats embeddings of unseen tokens. It says its indicators relate to model behavior only noisily, and that it knows of no systematic ablations of the weight-decay choice in recent models. What is established: such tokens exist and detection methods find them. What is not: a complete cure.

**Dropping the tokenizer.** Models that read raw bytes need no tokenizer, so none of the problems above apply. The cost is measured in [ByT5]: against mT5, a subword model, ByT5 was 1.5 to 2.6 times slower at inference on the word-level transliteration task, 3.7 to 6.4 times slower on document summarization, and 6.4 to 9.5 times slower on zero-shot classification, with the slowdown larger on longer inputs, because byte sequences are longer. [Magikarp] adds that specialized architectures can compensate at the first and last layers, and that these techniques are not widely adopted. Whether tokenizer-free models can match subword models at scale is open. For this course the working assumption is a subword tokenizer: a compression choice made for efficiency, which can be questioned.

**How much does tokenization limit ability?** Open. [TokenCounts] shows that digit grouping changes arithmetic accuracy for two frontier models of March 2023, and that the effect shrinks with scale. It does not say that spelling and counting failures are caused by tokenization alone, and none of the sources opened for this lecture settles how much of such failures it explains.

**Fairness.** [Petrov] measured the token-count disparity. That unequal token counts are unfair is their argument, not a measured outcome.

**What my own runs cover.** Every experiment on a trained vocabulary above (BPE, WordPiece, Unigram and byte fallback on the Python docs; the compression curve) is one small English-technical corpus. The language table is one sentence translated by me, tokenized by one vendor's vocabulary. The WordPiece description is the BERT-style one from the Hugging Face course; I did not open the 2012 paper that introduced the method. The shapes carry over; the numbers do not.

**Normalization drift.** Two tokenizers can give different ids for visually identical text, because of normalization (section 7), and NFKC results can differ between Unicode versions [SentencePiece]. Treat a tokenizer as a versioned artifact.

## In practice

**Count with the model's own tokenizer.** For cost and context budgets, never use words or `len(text) / 4`. The 4-bytes rule holds for English and fails for Hindi (section 9). Budget multilingual traffic per language, measured on your own data. Never compare token counts from two different tokenizers.

**Truncate by tokens and decode at character boundaries.** Slice a token list, not a string, to fit a limit. When streaming, buffer bytes until they form a whole character (section 5).

**Use the model's own chat template, and test it.** Render a conversation once in a unit test and assert the exact token ids, including the begin token, the end-of-turn token and the generation prompt. After a checkpoint swap, compare the rendered prompt to the model card's example. When a swapped model ignores the system prompt or rambles past the answer, check in this order: is the template the new model's own; are special tokens duplicated or missing; does generation stop on the model's end-of-turn token, not only on end-of-text; is a base model being used where an instruct model was meant.

**Never let user text become control tokens.** Keep the library's special-token checks on and validate role names.

**Do not end a prompt with a trailing space.** Let the next word carry it.

**When you add tokens.** Resize the embedding and output tables, initialize the new rows sensibly, train with them, and scan for under-trained tokens afterward [Magikarp].

**Code-review checklist.**

- Any place that slices a string to fit a token limit.
- Any comparison of counts across tokenizers.
- Any call that tokenizes already-templated text with default special-token settings.
- Any chat rendering that skips `add_generation_prompt` for a model that needs it.
- Any `allowed_special="all"` or disabled special-token check on user input.

A metric worth tracking: tokens per request by language, and the ratio of the p95 to the median. A jump after a model or tokenizer change is a sign the template or tokenizer changed, even when the answers look fine.

## Explain it back

<details><summary>Prompt: Explain to a colleague how a BPE vocabulary is learned, and how a new word is encoded with it.</summary>

A good explanation covers:

- The start: every word as single symbols (bytes in production), with an end-of-word mark in the toy version.
- The loop: count adjacent pairs weighted by word frequency, merge the top pair everywhere, record the merge, repeat to the wanted size.
- That the ordered merge list is the tokenizer, and that ties need a rule.
- Encoding: split into symbols and apply the lowest-rank merge present until none applies; it is not a search for the fewest pieces.
- Why a word never seen in training still gets encoded.

</details>

<details><summary>Prompt: A user asks why the model cannot count the letters in "strawberry" or add two long numbers reliably. Explain what the tokenizer has to do with it.</summary>

A good explanation covers:

- The model receives ids for pieces (`str`, `aw`, `berry`), not letters.
- Spelling inside a piece is something learned from text, not something visible.
- Digit grouping is a tokenizer choice: groups of three from the left in cl100k, a learned cut in GPT-2, single digits in LLaMA.
- The evidence: grouping changed GPT-3.5 and GPT-4 addition accuracy (75.6% to 97.8%, 84.4% to 98.9%), and the effect shrank with scale; it is evidence for those models on that task, not proof that tokenization explains every failure.

</details>

<details><summary>Prompt: Explain how BPE, WordPiece and Unigram differ.</summary>

A good explanation covers:

- Training: BPE merges the most frequent pair; WordPiece merges the pair with the best score count(ab) / (count(a) x count(b)); Unigram starts big and prunes pieces by how much the likelihood drops.
- What is kept: a ranked merge list, a vocabulary, a vocabulary with probabilities.
- Encoding: replay by rank, greedy longest match (whole word unknown if nothing fits), Viterbi best path.
- That only Unigram naturally gives several segmentations with probabilities, which enables subword regularization.
- That the three are close in compression on the author's small corpus, so the encoding rule is what matters in practice.

</details>

<details><summary>Prompt: Explain what a chat template is and what goes wrong when it does not match the model.</summary>

A good explanation covers:

- A chat is one token sequence; the template turns role-and-content messages into it, with control tokens for roles and turn ends.
- Different models, even from one base, use different formats.
- The generation prompt: the open assistant header that tells the model to answer.
- That a mismatch raises no error; the model gets a layout it was not trained on, and quality drops.
- Duplicated beginning tokens, missing end-of-turn stops, and user text that becomes control tokens.

</details>

## Interview questions

<details><summary>Question: How is a BPE tokenizer trained, and how does it encode a new string?</summary>

**Model answer.** Start with each word as single symbols: bytes, or characters plus an end-of-word mark. Count adjacent pairs weighted by word frequency. Merge the most frequent pair into a new symbol everywhere and record it. Repeat until the vocabulary has the target size. The ordered merge list is the tokenizer. To encode, split into the same starting symbols, find the adjacent pair with the lowest rank (learned earliest), merge it, and repeat until no pair is in the list. A tie in counts needs a rule, usually first seen. Training is made fast with an index of where each pair occurs; naive encoding is quadratic in word length, and a priority queue brings it to O(N log N).

**Weak answer.** "It finds the fewest tokens that spell the string" or "it matches the longest known token." That is not the algorithm: BPE applies merges by rank, which can give a different split than longest match, and the result depends on the order of the list.

**Follow-up: Why is the pre-tokenizer a separate step?** It decides what may merge. [BPE] disallows merges across word boundaries for efficiency, and production tokenizers use a regular expression to split off contractions, whitespace runs and digit groups before the merges run. Behavior such as "three digits at most" lives in the regex, not in the learned list.

</details>

<details><summary>Question: Compare BPE, WordPiece and Unigram: training, encoding, and where each is used.</summary>

**Model answer.** BPE merges the most frequent pair and encodes by replaying merges in rank order; GPT-2, cl100k and LLaMA use it. WordPiece, as BERT uses it, merges the pair with the highest count(ab) / (count(a) x count(b)), which favors pairs whose parts are rare elsewhere, stores only a vocabulary with `##` marks on continuation pieces, and encodes by greedy longest match; if nothing fits, the whole word is `[UNK]`. Unigram starts from a large seed vocabulary, estimates a probability per piece with EM, repeatedly drops the pieces whose removal costs the least likelihood while keeping all single characters, and encodes with the most probable path (Viterbi). Because it has probabilities it can sample segmentations, which gives subword regularization. In compression the three are close; on my small test BPE was 4.35 bytes per token and Unigram 4.42.

**Weak answer.** "They are the same thing with different names." They differ in the training objective and, more visibly, in the encoding rule, which changes how a rare word is cut and whether an unknown word is lost whole.

**Follow-up: When would you want Unigram?** When you want several segmentations of one string, for example to regularize a downstream model by sampling during training. [Unigram] reports gains of about 1 to 2 BLEU points in translation, mostly in low-resource and out-of-domain settings.

</details>

<details><summary>Question: What is the difference between byte-level BPE and byte fallback?</summary>

**Model answer.** Both guarantee that no input is out of vocabulary. In byte-level BPE (GPT-2, cl100k) the base alphabet is the 256 byte values, and every character, even a common one, is built by merging bytes. Many characters in rare scripts end as two or three byte tokens. With byte fallback (LLaMA, via SentencePiece) the base alphabet is characters, and 256 extra byte pieces such as `<0xE7>` are used only for characters that are not in the vocabulary. In my SentencePiece run, 256 of 2,000 slots were byte pieces, and 猫, absent from the training text, came out as three byte pieces. GPT-2's `Ġ` is a display convention: its `bytes_to_unicode` maps each byte to a printable character, so the space byte is shown as `Ġ`.

**Weak answer.** "Byte-level means it uses bytes and byte fallback means it uses bytes too, so they are the same." The difference is where the bytes sit: the alphabet or the emergency path.

**Follow-up: What breaks if you stream a byte-level model's output token by token?** A character can span several tokens, so decoding one token can give a replacement character. Buffer bytes until a full UTF-8 character forms; Python's incremental decoder does this.

</details>

<details><summary>Question: Why do language models make mistakes on letters and digits, and what tokenizer choices help?</summary>

**Model answer.** The model sees ids of pieces, not letters, so spelling inside a piece is knowledge it must have learned. For numbers, the grouping decides which digits share a token. cl100k groups from the left in threes, so `1234567` is `123` `456` `7`; GPT-2 learns its cuts (`123` `45` `67`); LLaMA splits every digit. [TokenCounts] found that forcing right-to-left grouping with commas lifted GPT-3.5 addition from 75.6% to 97.8% and GPT-4 from 84.4% to 98.9%, and that the gap shrank with scale. Splitting into single digits costs more tokens per number (7 against 3 for `1234567` in my count) but gives a regular layout.

**Weak answer.** "Models are just bad at math." That skips a cause you can test and change, and the cause varies by tokenizer and size.

**Follow-up: Does that prove tokenization explains arithmetic errors?** No. It is evidence for two models and one task, and the paper itself notes larger models override the bias. How much of spelling and arithmetic failure tokenization explains is not settled by these sources.

</details>

<details><summary>Question: After swapping the model checkpoint, outputs ramble past the answer or the system prompt is ignored. What do you check?</summary>

**Model answer.** First the chat template. A chat is one token sequence with control tokens, and formats differ between models even from one base. Render a conversation and compare it to the model card's example. Then check for a duplicated begin token (template writes one, tokenizer adds another), a missing generation prompt (the open assistant header), and the stop condition: generation must stop on the new model's end-of-turn token (`<|eot_id|>` for Llama 3), not only on end-of-text. Also check that you are using an instruct model and not a base model. A mismatch raises no error, so assert the rendered ids in a test.

**Weak answer.** "Raise the temperature or rewrite the prompt." That treats a formatting bug as a prompt-quality problem, and the symptoms will not go away.

**Follow-up: How do you test it?** Render a fixed conversation with the model's own template, assert the exact string and ids including special tokens, and count the begin tokens.

</details>

<details><summary>Question: How do you choose a vocabulary size, and why not a million tokens?</summary>

**Model answer.** Three costs move with it. Sequence length falls as pieces get longer: Llama 3's 128K vocabulary gave 3.94 characters per token on English against 3.17, about a fifth fewer tokens. Parameters rise: one table of 128,000 by 4,096 is 524,288,000 numbers, and the output layer grows the same way. Sparsity rises: rare tokens get poorly trained vectors. Returns diminish: in my small experiment the first 250 merges lifted compression from 1.00 to 2.49 bytes per token while the next 3,750 added about 1.95. That curve is my inference for why real vocabularies stop in the hundreds of thousands. Language mix matters too: Llama 3 added 28,000 non-English tokens and improved those languages without changing English tokenization.

**Weak answer.** "Bigger is always better because the sequences are shorter." It ignores the table cost and the undertrained rare tokens.

**Follow-up: What happens when a token is rare in the model's data but present in the vocabulary?** Its embedding gets little or no training signal, and when input and output tables are separate it is moved only by weight decay. Such tokens are glitch tokens [Magikarp]; scan for them, especially after adding tokens by hand.

</details>

<details><summary>Question: A user types the literal text `<|endoftext|>` into your app. What should happen?</summary>

**Model answer.** It should be tokenized as ordinary text. Special tokens are inserted by the application, not produced by merging, and tiktoken refuses by default: encoding the string raises a `ValueError`. With checks off it becomes 7 ordinary tokens, and with special tokens allowed it becomes the single id 100257, a control token. An app that pastes strings together and then allows special tokens lets users write control tokens, so keep the checks on, or encode user text with special tokens disabled and add control tokens only through the template.

**Weak answer.** "Strip the string from the input." Filtering one string misses other control tokens and other models' markers. The fix is to encode user text as text.

**Follow-up: Is this a documented attack?** I did not find a documented incident in the sources I opened, so it is a design hazard, not a reported attack.

</details>

## Check yourself

<details><summary>A model has a context limit of 8,192 tokens. Does that hold the same amount of English and Hindi text?</summary>No. In the example above the same sentence took 8 tokens in English and 30 in Hindi, so Hindi uses 3.75 times as much of the limit. The exact ratio changes with the tokenizer and the text, but the limit is always counted in tokens.</details>

<details><summary>Why do `hello` and ` hello` get different ids?</summary>The space is part of the data, so the tokenizer learned the two strings as different pieces. A word after a space is far more common in running text than a word at the very start. Each form got its own merged token.</details>

<details><summary>In the worked example, why does `lower` end up as `low`, `e`, `r`, `·`?</summary>Merges are chosen by count, and encoding applies them by rank. `e` followed by `r` occurs only twice, once per occurrence of `lower`, while pairs such as `e` + `s` occur nine times. The ten merges ran out before the pair `e` + `r` was ever the most frequent, so no merge joins them.</details>

<details><summary>How does WordPiece encode a word differently from BPE, and what happens to a word it cannot cover?</summary>WordPiece keeps only a vocabulary and cuts the longest piece that fits at each position, left to right. BPE replays learned merges by rank. If no piece fits, WordPiece makes the whole word `[UNK]`; BPE would leave only the unknown character as an unknown symbol, and a byte-level BPE has no unknown at all.</details>

<details><summary>Llama 3 moved from 3.17 to 3.94 characters per token. What does that change for a fixed 8,000-token limit?</summary>The same limit holds 24% more English text: 31,520 characters instead of 25,360. It also means the same training compute reads more text, which [Llama3] gives as the reason for the change.</details>

## References
