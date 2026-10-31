# Roadmap: what is still open

This page gathers what the repository records as open. Each item links to the
document that holds it; where this page and that document disagree, the
document is right. Nothing here is a promise of a date.

## Measured next

- **Does the remediation prompt measurably bound agent behaviour?** The work
  order's central claim, and the one success criterion with no evidence behind
  it yet. The method is fixed in advance: a fixture repository, seeded
  findings, patches from several agents scored against the prompt's own ten
  constraints, with the ways the result would be worthless written down before
  any run. Designed, not yet run.
  ([product intent §8, question 2](https://github.com/marshallguillory86/secure-code-agent/blob/main/docs/product-intent.md#8-open-product-questions) ·
  [the evaluation design](https://github.com/marshallguillory86/secure-code-agent/blob/main/docs/remediation-prompt-evaluation.md))

## Open questions

- **How deep must a language's coverage be to count as covered?** Coverage
  names any language in the scored tree that nothing in the run reads. Whether
  a handful of generic rules counts as *covering* a language is a statement
  about what the tool promises, and it is not decided.
  ([D35](https://github.com/marshallguillory86/secure-code-agent/blob/main/docs/decisions.md#d35--coverage-names-a-language-nothing-read-depth-is-still-open))

## Deferred, deliberately

- **One verdict, or a score beside a coverage status?** Deferred to 1.0, when
  the configuration schema locks and the output contract is what is being
  frozen. ([product intent §8, question 1](https://github.com/marshallguillory86/secure-code-agent/blob/main/docs/product-intent.md#8-open-product-questions))
- **Verifying installed scanner versions against pinned expectations.** The
  tool never installs a scanner; whether it should also verify their versions
  is unsettled, and nothing is pulling on it yet.
  ([product intent §8, question 4](https://github.com/marshallguillory86/secure-code-agent/blob/main/docs/product-intent.md#8-open-product-questions))

## Shipped

Everything released is in the
[changelog](https://github.com/marshallguillory86/secure-code-agent/blob/main/CHANGELOG.md).
