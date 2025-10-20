# Algorithm testing


## Interleavint

- https://netflixtechblog.com/interleaving-in-online-experiments-at-netflix-a04ee392ec55


Two-step approach to algo testing

1. Interleaving to quickly shortlist candidates
2. A/B tests to identify winner

Interleaving approach
- Use team draft interleaving (randomly chose first slot, then alternate in contributing highest-ranked still available recommendation)

- Compare streaming time coming from each algorighm

- Validation

  - It is more powerful than A/B testing (100x reduction in sample required)
  - Interleaving results highly predictive of A/B results - i.e. results are aligned

Disadvantage:

- Relative comparison only, can't estimate impact on metrics like retention.
- That's why Netflix runs A/B test afterwards