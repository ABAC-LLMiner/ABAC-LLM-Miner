# Rule Files Description


```
rule(subCond; resCond; acts; cons)
```

The `rule` lines define the rules of the policy.

- `subCond` is a subject condition. It is a conjunction, with the conjuncts separated by commas. Each conjunct has the form 
`attr [ {value1 value2 ...}`, where `attr` is a single-valued user attribute and `[` denotes the "in" operator (note that elements of a set are separated by spaces, not commas), or 
`attr ] value`
, where attr is a muli-valued attribute, value is an atomic value, and `]` denotes the "contains" operator.

- `resCond` is a resource condition. The syntax is analogous to the syntax for subject condition.

- `acts` is a set of actions.

- `cons` is a constraint. It is a conjunction of atomic constraints, with the
conjuncts separated by commas. An atomic constraint is a formula of one of the following forms:
    ```
    aum > arm 
    aus [ arm
    aum ] ars
    aus = ars
    ```
    , where `aus` is a single-valued user attribute, `aum` is a multi-valued user attribute, `ars` is a single-valued resource attribute, and `arm` is a multi-valued resource attribute. Note that `>` denotes the "supseteq" (⊇) operator.


