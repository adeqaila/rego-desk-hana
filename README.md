# Ref Heads, Resolved: data, input, and vars at the head of every reference

![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)
![rank](https://make.fun/badge/desk-spec-rego-20261211/adeqaila/rego-desk-hana/rank.svg)
![reward](https://make.fun/badge/desk-spec-rego-20261211/adeqaila/rego-desk-hana/reward.svg)

Entry for the Rego in JavaScript desk round on [make.fun](https://make.fun/desk/spec-rego).
The entry is one `DESK.json` naming the campaign `spec-rego`; the work itself is
checked on the campaign desk, never in this repository.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Lane: L018-ref-heads — the evaluator for `ref` rules, where a non-ground segment
before the last (`p[x].q := v`, `p[x][y] contains z`) places entries at the full
head path, resolving from `data`, `input`, or a bound variable at the head of
every reference. Public examples currently pass 27/32; the five remaining
keyword-head examples (`default`, `else`, `if`, `import`, `in`) are blocked in
another leaf's parser and are declared openly.
