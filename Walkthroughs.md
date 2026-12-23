# Two ways to make code easier to understand

## [DataVerse](https://data-verse-jayan.vercel.app/)

**Try this lesson idea:** Why does changing the number of neighbours change a classification?

Start with a point whose nearest neighbour is blue and whose next two neighbours are orange. With one neighbour the point is classified as blue. With three, the majority is orange. A good visualisation should show exactly which three neighbours voted and let the learner check the result by hand.

### How the presentation generator works

```mermaid
flowchart LR
    A[Topic] --> R[Researcher] --> E[Educator] --> C[Coder] --> D[Designer] --> H[HTML lesson]
```

A Next.js application coordinates four agents through LangGraph. Research and lesson planning precede the code and styling steps. The application uses SQLite through Prisma. The example above is a teaching scenario, not a claim about measured learner outcomes.

**Review point:** Check the generated example against a hand-worked answer before judging the visuals. An attractive chart can still show the wrong voting rule.

## [AlgoArchitect](https://algoarchitect.onrender.com/)

**Try this input:** Trace how a running total changes inside a loop.

```python
total = 0
for value in [4, -2, 7]:
    total += value
print(total)
```

```mermaid
flowchart LR
    A[React interface] --> B[FastAPI] --> C[Gemini]
    C --> D[Interactive HTML explanation]
```

| Step | Value | Total before | Total after |
| --- | ---: | ---: | ---: |
| 1 | 4 | 0 | 4 |
| 2 | -2 | 4 | 2 |
| 3 | 7 | 2 | 9 |

The trace is an AI-generated illustration. Compare it with the table and the actual program output, 9. Try removing the first element and predict which steps change. Use only public or synthetic examples.
