# cells/1

The model of a feature and an answer for each of its cells, as "Completing the
requirements" in `specrig/spec.md` asks for them, in a file `specrig-cells` reads.
It belongs to the delta list, so it lives with the ticket and is not committed.

```
specrig-cells <service> <cells.yaml>
```

`specrig-cells` is released with [specrig-go](https://github.com/specrig/specrig-go)
for each platform, as `specrig-flows` is, so a project on any stack runs it without Go.

```yaml
specrig: cells/1
service: shop
feature: A customer pays for an order
touches:
  serves:
    - POST /orders/{id}/payments
  calls:
    - POST /payments
cells:
  - cell: serves POST /orders/{id}/payments × the same request again
    answer: case
    says: "payments.feature: Paying twice charges the customer once"
  - cell: calls POST /payments × the work done and the answer lost
    answer: question
    says: The provider charged the card and the answer timed out. Retry, or show the order as unpaid?
  - cell: an order cancelled × a payment for it
    answer: fact
    says: 'The payment form is shown only for an order awaiting payment: "Rule: Only an order awaiting payment can be paid", orders.feature'
```

| key | what |
|---|---|
| `feature` | what the model is of, in the requirements' words |
| `touches` | the operations and events of the feature, under the keys of `surface/1`: `serves`, `consumes`, `calls`, `publishes`. One the code does not have yet is new, and says so |
| `cells` | each cell of the model, in any order, the tool's and the agent's alike |
| `cell` | what is asked. A cell of an entry in `touches` is `<key> <entry> × <kind>`; any other is the agent's own, worded freely |
| `answer` | `case`, `as`, `fact`, `out` or `question`, as `specrig/spec.md` defines them |
| `says` | the answer itself: for `case`, `<file>: <title>`, the file by its path below `tests/` or any tail of it |

The kinds for each key:

| key | kinds |
|---|---|
| `serves`, `consumes` | zero or negative; empty or missing; enormous; malformed; unknown or someone else's; the same request again; two at the same time |
| `consumes` besides | delivered out of order; naming what does not exist; failing while it is handled |
| `calls` | no answer; a refusal; nonsense; the work done and the answer lost; stopping between the call and its record |
| `publishes` | the record saved and the publish failed; published and the record not saved |

## What the tool does

It reads `<service>/tests/surface.yaml` and the cases under `<service>/tests/`, then:

1. adds to the file every cell of `touches` it lacks, with no answer, after the
   cells already there, and writes the file back;
2. names each entry of `touches` the surface does not have, as new;
3. fails, naming each, on a cell with no answer or an unknown one, a `says` that is
   empty, and a `case` that names no case below `tests/`;
4. otherwise lists the questions, which go to the owner, and the count of each
   answer.

A file of a newer `cells/` version is refused.

## Fixtures

[fixtures/cells](fixtures/cells) holds one service, `service/`, and a directory per
case: `before.yaml` is the file given, `after.yaml` the file as the tool leaves it,
and `expect.yaml`, `specrig: cells-fixtures/1`, the entries named as new, the cells
it fails on, the cells answered by a question, and whether it fails.
