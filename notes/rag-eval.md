
## Two families of metric

Retrieval metrics (recall@k, mrr) score whether the right passage was fetched.
Answer metrics (faithfulness, correctness) score what the model did with it.
A system can win the first and still fail the second.

### Faithfulness

Judge-style scoring with a model is cheap but noisy; I get ~2-3 point swings on
the same input with temperature above 0. Use a fixed seed, and always keep a
small hand-labelled set to check the judge against.

### Chunking

Fixed-size chunks split mid-argument far more often than I expected. Splitting on
headings, then falling back to size, improved recall on questions whose answer
spans two paragraphs.
