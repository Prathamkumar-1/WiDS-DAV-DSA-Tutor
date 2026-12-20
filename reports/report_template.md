# Week 1 Report: Pratham Kumar (@Prathamkumar-1)

> Copy this file to `reports/week1.md` and fill it in. Short and honest beats long and polished.
> Tables and numbers are great; "I'm not sure why" is a perfectly good answer if you explain what you tried.

## Setup
- LLM provider and model: Groq, `allam-2-7b`
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- Levels completed per task: T0: 1-2; T1: 1-2; T2: 1-2; T3: 1-2; T4: 1-2; T5: 1-2

## Task 0: First LLM call
- Best hallucination caught (question / LLM answer / correct answer / why it went wrong):  I asked the model about Mo's algorithm. Instead of explaining offline range queries it started explaining how to sort an array and insert elements into a BST. I think the model confused it with another data structure because Mo's algorithm is a less common topic.
- What changing the system prompt did: The first-year tutor prompt understood "two pointers" as C++ pointer variables, while the pirate prompt explained the two-pointer DSA technique.
## Task 1: Corpus and chunking
| | fixed-size | heading-based |

|---|---|---|
| chunks | 1,858 | 1,040 |
| min / median / max size | 108 / 1,000 / 1,000 | 31 / 965 / 15,775 |

- A badly cut fixed-size chunk and why it would hurt search: `algebra/all-submasks.md#f0` ends mid-sentence after "we will remove". `algebra/big-integer.md#f4` starts mid-word and ends in the middle of a C++ expression. These chunks can give search incomplete context.
- One design decision you made, and why: I excluded sections such as "Practice Problems", "References", and "Related Articles". They are often link instead of explanations, so removing them keeps search focused on useful content.

## Task 2: BM25
- Worked example result (your scores for "negative weights"): IDF for both "negative" and "weights" is 0.470. Final scores: D1 = 0.963, D2 = 1.039, D3 = 0. D2 scores higher because it contains "negative" twice; it's longer length reduces the score. 
- Queries where BM25 worked / failed, and why:
  - Worked: "fenwick tree prefix sum" returned Fenwick Tree chunks about sums near the top because the query used the article's exact terms.
  - Worked: "dijkstra shortest path" returned a Dijkstra chunk first (score 16.302), matching the exact algorithm and concept words. 
  - failed: "how do I order tasks so each comes after the ones it depends on" ranked a Knapsack chunk first. BM25 did not get to "topological sort".
  - failed: "can I paint a graph with two colours" ranked a tree-painting chunk first, likely due to the word "paint". The correct bipartite-graph chunk appeared at rank 2.

## Task 3: Embeddings
| query | BM25 good? | embeddings good? |
|---|---|---|
| "fenwick tree prefix sum" | Yes. Fenwick sum chunks appeared in the top results. | Yes. The sum-query chunk was ranked first. |
| "how do I order tasks so each comes after the ones it depends on" | No. An unrelated Knapsack chunk was first; topological sorting was not found. | No. The results were about job scheduling, not topological sorting. |
| "can I paint a graph with two colours" | Partly. The bipartite-graph introduction was second, but tree painting was first. | No. Tree painting was first|
| "dijkstra shortest path" (my query) | Yes. A Dijkstra chunk was first. | Yes. The shortest-path restoration chunk was first. |
| "put prerequisites before the tasks that depend on them" (my query) | No. The top results were unrelated to topological sorting. | No. The top results were about job scheduling, not topological sorting. |

- When does each win, in your own words? BM25 worked well when I used exact topic words such as "Fenwick" and "Dijkstra". Embeddings also found relevant chunks for those queries. I was expecting that embeddings would understand the task-ordering questions better, but they still returned wrong pages instead of correct ones. 

## Task 4: Benchmark and evaluation
**All questions:**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | mrr |
|---|---|---|---|---|---|
| bm25 | 0.40 | 0.50 | 0.80 | 0.80 | na |
| dense | 0.40 | 0.40 | 0.50 | 0.80 | na |

**My 10 questions:** Same results as above. The evaluation file contains these 10 questions.

**5 failures analyzed:**

1. **Cheapest routes with non-negative costs** — The correct article is `graph/dijkstra.md`, but the first chunks were about Prim's minimum spanning tree, online bridge finding etc. The question describes shortest paths without using that phrase, so the search matched the general graph context.

2. **Point changes and prefix totals** — The correct article is `data_structures/fenwick.md`. The top chunks were about binary lifting on trees, big-integer arithmetic, and disjoint sets. The question says “change single numbers” and “total from the start,” while the Fenwick article calls these point updates and prefix sums. 

3. **Ordering dependent build steps and detecting a loop** — The correct article is `graph/topological-sort.md`. The first results were chunks about Floyd's linked-list cycle algorithm and numerical integration. The word “loop” might have confused the search in cycle-related searches, but the question is about cycles in a dependency graph and finding an order.

4. **Fast powers with a remainder** — The correct article is `algebra/binary-exp.md`. The first chunks were about binomial coefficients modulo a number, arbitrary-precision arithmetic, and polynomial powers. The query could include “repeated squaring” or “modular exponentiation.”

5. **Shortest routes with negative edges and a negative cycle** — The correct article is `graph/bellman_ford.md`, but the first results were D'Esopo-Pape, games on graphs, and Floyd-Warshall. Floyd-Warshall discusses negative cycles but is for all-pairs paths. Bellman-Ford appeared at rank 4, so the search found the right topic but ranked similar algorithms ahead of the exact answer.

**What I learned:** The labels are not the problem here. The misses mostly came from generic wording and closely related algorithms. Adding standard terms to a question should help.

*(Level 3)* experiment tables (chunking, k1/b, models, hybrid), failure categories with counts, and your recommendation:

## Task 5: RAG with citations
- Summary line from `compare_baseline.py`: 10 questions. RAG answers with at least one citation: 0/10. Answers citing a source that doesn't exist: 0/10. Answers saying 'not in my notes': 3/10.

- RAG clearly better (question + why): For question 8, about finding a short word in a long text, RAG identified the prefix function, which is the right idea. The plain LLM suggested a hash table, which does not solve the mismatch problem. RAG's answer was too brief and had no citation, so it was only better in the main idea.
- Plain LLM better or equal (question + why): For question 6, about ordering dependent build steps, the plain LLM at least used a directed graph and connected cycles with impossible dependencies. Its cycle test and suggested ordering were still flawed. RAG discussed Floyd's linked-list cycle algorithm, which is the wrong problem. For question 10, the plain LLM named Bellman-Ford, while RAG refused even though a Bellman-Ford chunk was among its sources; the plain answer's negative-cycle test was also wrong.
- RAG failed (question + why): RAG gave no citations in any of the 10 answers. For question 10, it said the answer was not in the notes even though the Bellman-Ford article was included as source [S4]. For question 4, the retrieved chunks were about knapsack, but RAG gave the same incorrect transition for both cases. Question 1's RAG response was empty.
- *(Level 3)* Not measured: I did not add unanswerable questions or run prompt experiments. Citation faithfulness was not meaningfully scored because RAG cited no sources (0/10 answers had citations).

## Reflection
- The most surprising thing this week: The model's hallucinations were a lot than I expected. Even when the chunks were relevant, the model sometimes ignored them and gave a wrong answer.
- What still feels fuzzy: How to improve search for questions that don't use standard terms. I tried adding related words, but the results were still wrong.
- 3 questions for my mentor:
  1. How to improve search for questions that don't use standard terms. I tried adding some related words, but the results were still wrong.
  2. How to get RAG to cite sources. I tried changing the system prompt and adding citations to the prompt, but it still gave no citations.
  3. How to get RAG to use the retrieved chunks. It sometimes ignored them and gave a wrong answer.
