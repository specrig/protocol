# cells/1

The model of a feature and an answer for each of its cells, as "Completing the
requirements" in `specrig/spec.md` asks for them, in a file `specrig-cells` reads.
It is part of the specification: one file per feature, in `tests/cells/`, committed
with the cases, written in spec mode and changed by every change to the feature. The
cases keep only the answers that are cases; the rules, the decisions, the facts and what
is out of scope live here, so the next change to the feature starts from them.

```
specrig-cells [--system <root>] [--coverage <file>] <service> [<cells.yaml>]
specrig-cells --breaks [--since <revision>] [--first <command>] [--within <time>] [--again] [--coverage <file>] <service> [<cells.yaml>] -- <command>
specrig-cells --swap <file>=<other> <service> -- <command>
specrig-cells --bare [--within <time>] <service> [<cells.yaml>] -- <command>
specrig-cells --rules <page.md> <root>
```

With no file it checks every `*.yaml` in `<service>/tests/cells/`, and a service with
none passes. `specrig-cells` is released with
[specrig-go](https://github.com/specrig/specrig-go) for each platform, as
`specrig-flows` is, so a project on any stack runs it without Go.

```yaml
specrig: cells/1
service: shop
feature: A customer pays for an order
model:
  states:
    - "an order: awaiting payment, paid, cancelled"
  rules:
    - rule: "payments.feature: An order is charged once, however many times the customer pays"
      whose: the owner, 2026-12-20
    - rule: A payment is refunded within 30 days.
      whose: the shop's terms
    - A payment takes any card the provider does.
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
  - cell: calls POST /payments × a refusal
    answer: case
    says:
      - "payments.feature: A refused card leaves the order awaiting payment"
      - "payments.feature: A refusal is shown to the customer"
    whose: the owner, 2026-12-20
  - cell: an order paid in two currencies × a refund
    answer: out
    says: An order is paid in one currency.
    whose: the owner, 2026-12-20
```

| key | what |
|---|---|
| `feature` | what the model is of, in the requirements' words |
| `model` | what the cells are asked of, a list of sentences under each key: `actors`, `states`, `rules`, `inputs`, `neighbours`, as `specrig/spec.md` defines them |
| `rules` | each a sentence, or a `rule` with its `whose`: who agreed to it and when, as for an answer. One with none is nobody's word yet and may only say what the code does. A rule the cases have as a `Rule` is written there alone; here it is named as a case is, `<file>: <Rule>`, to say whose it is. They may be left out where the cases of the feature stand under `Rule`s |
| `touches` | the operations and events of the feature, under the keys of `surface/1`: `serves`, `consumes`, `calls`, `publishes`, each written as the surface writes it, with nothing added, an app's requests under `calls`; under `pages` the pages of an app the feature is on, each by its address, `/orders/{id}`; and under `code` the files, directories or [parts of a file](#the-code-no-case-ran) it is written in, below the service. One the service does not have yet is new, and says so |
| `cells` | each cell of the model, in any order, the tool's and the agent's alike |
| `cell` | what is asked. A cell of an entry in `touches` is `<key> <entry> × <kind>`, one of its code as [below](#the-code-no-case-ran); any other is the agent's own, worded freely |
| `answer` | `case`, `as`, `fact`, `out` or `question`, as `specrig/spec.md` defines them |
| `says` | the answer itself: for `case`, `<file>: <title>`, the file by its path below `tests/` or any tail of it; for `as`, another cell of the file or such a case. A `case` or `as` held by several is a list of them |
| `whose` | who gave the answer and when — the owner, the ticket, the contract. An `out` has one; a note in `says` after a case's title is read as part of the title |

The kinds for each key:

| key | kinds |
|---|---|
| `serves`, `consumes` | zero or negative; empty or missing; enormous; malformed; unknown or someone else's; the same request again; two at the same time |
| `consumes` besides | delivered out of order; naming what does not exist; failing while it is handled |
| `calls` | no answer; a refusal; nonsense; the work done and the answer lost; stopping between the call and its record |
| `publishes` | the record saved and the publish failed; published and the record not saved |
| `pages` | opened by its link; reloaded or gone back to; the session over; changed elsewhere since it opened |

What an app calls is asked about as its user meets it:

| request | kinds |
|---|---|
| `GET` and `HEAD`, which read | still on its way; nothing in it; missing a field it may lack; a refusal; no answer; answered after a later one |
| any other, which changes | something typed empty or malformed; pressed again before the answer; a refusal; no answer, the work done or not; the user gone before the answer |

An app is a service whose surface has `clients` alone, or one whose surface has nothing yet
and whose model names `pages` and nothing served or consumed. What the whole app does one
way, as when the session is over, is one case, and the cells name it by `as`. A service that
renders its own pages names them too, and what it calls is asked about as any service's.

## What the tool does

It reads `<service>/tests/surface.yaml` and the cases under `<service>/tests/`, then,
for each file:

1. adds to the file every cell of `touches` it lacks, with no answer, after the
   cells already there, and writes the file back;
2. names each entry of `touches` the surface does not have, and each path of `code` that is
   not there, as new; `pages` are in no surface, nor are the requests of an app whose
   surface has none, and neither is named;
3. names, as open, a cell with no answer or an unknown one, a `says` that is empty,
   a `case` that names no case below `tests/` (a case renamed or deleted
   included), an `as` that names neither another cell of the file nor such a case or
   that leads back to itself, and an `out` with no `whose`; an app's model with no page; a
   model with no rule, neither its own nor a `Rule` in a file its `case`s name; a rule that
   names no `Rule`
   with a case below `tests/`, or repeats one of the feature's `Rule`s word for word; a
   `service` that is not the surface's; and a key this page does not name;
4. lists the questions and the rules nobody has agreed to, which go to the owner, and the
   count of each answer.

It fails while a cell is open or a question is: a specification with either is not
finished. A rule nobody has agreed to fails nothing. A file of a newer `cells/` version
is refused.

## The system

With `--system` the tool also reads the records of [the set](system.md#the-set) below the
root and adds a cell for each [refusal](system.md#refusals) this service's cases and
another's disagree on, where `touches` has the message:

| cell | what is asked |
|---|---|
| `calls <entry> × a refusal: <refusal>` | the neighbour's cases refuse so and this service's never got it, a call no case makes yet included: what happens then |
| `serves <entry> × <service> expects <refusal>` | the cases of a service that calls it got this refusal and this service's never give it: whether it does |

A root with no other service's surface below it fails the run.

## The code no case ran

With `--coverage` the tool reads a run of the whole suite, recorded as a Go cover profile or
as Cobertura, and adds a cell for each place in the `code` under `touches` that no case ran:

```yaml
  - cell: "code src/refunds.js × if (order.paidDaysAgo > 30) { → throw new TooLate(order)"
```

the file, the line that leads there and the first line of the place. Places of one file that
read the same are one cell, and a place another model has a cell for is not added again. The
tool names the lines, which move, only as it reports. How a suite is recorded is the
stack's.

Of a file the feature shares with others `code` names its own part, by a line of the file:

```yaml
  code:
    - src/refunds.js
    - "src/api.js × function refund("
```

The part is what is indented deeper after the line, and after a decorator or an attribute
what it stands on.

A cell goes with its place, once a case runs it or the code is gone, unless its answer is
someone's word: an `out`, a `question` or one with a `whose` is named as open instead, and
so is a `case` that leaves its place unrun. What no case ran in the code of no model is
listed after the models, by file and line, and fails nothing.

Left out are the code below `tests/`, generated code and, in Go, a line that only returns the
error it got: the place it comes from is the one to ask about. A recording older than a file
it covers, or of no file of the service, fails the run.

A place that ran is reached, not checked, and a condition on one line counts as run
whichever way it went. That is what a break asks.

## The breaks no case noticed

With `--breaks` the tool breaks the code one condition at a time, runs the suite on each
break and adds a cell for each one the suite stayed green on:

```yaml
  - cell: "break src/refunds.js × function refund(order) { → order.paidDaysAgo > 30 × always false"
```

the file, the line that leads to the condition, the condition, and `always true` or `always
false`. It is a cell of the code as [above](#the-code-no-case-ran): a condition of one file
that reads the same is one cell, it goes once a case notices it or the condition is gone,
and an answer that is someone's word outlives it. A break no case notices is a case that is
missing, code that is not needed, or a difference nobody outside can see: the last is a
`fact`.

**No file of the service is changed and none is copied but the one being broken.** The
suite is given the broken text in place of the file, from the system's temporary directory,
and it is gone after the run.

`<command>` runs the whole suite, in the service's directory; it may stop at its first
failure, which is all a break needs. `--first "<command>"` runs the cases likeliest to
notice, the feature's own: each break is run on those, and on the whole suite only where they
stay green.

What is broken is the conditions of the `code` under `touches` or, with `--since`, those
changed since the branch left `<revision>`, whatever model they are in; what is in none is
listed after the models and fails nothing. A file named with `--since` narrows it to that
model's code. A condition is what an `if`, an `else if`, a conditional expression or a `case`
that stands for one decides by, in Go, JavaScript and TypeScript, PHP, C# and Python, and a
`v-if` or an `{#if}` in Vue and Svelte. Left out are the code below `tests/`, generated code,
in Go a check that only returns the error it got and, with `--coverage`, a condition no case
reached and a way it never went: those have a cell already.

A command red on a break runs once on the files as they are too, and red there as well it
stops the tool. The breaks take `--within` at most, ten minutes unless given: the tool starts no run it has no time for,
says how many breaks are left and how long they take, and fails. The same command goes on
from there, and whether it does is the human's to decide.

**What came of a break is kept,** as hashes in the user's cache directory. A break a case
noticed is not run again while the function around it and every line of the tests stand, so
adding a case costs nothing; any other is not while nothing in the service has changed. A
change elsewhere that would hide a break by now, in another function, in a library or an
`@ignore` put on the case, is not seen: `--again` runs them all.

A break that does not build, or that the suite did not take, is named as not tried and is no
answer. One the suite takes three times as long on counts as noticed, and the suite is
stopped as Ctrl-C stops it, with the servers it started. A stack that builds into the
service's own directory is run once more at the end, on the files as they are, so that what
is built there is whole.

`--swap` runs the suite once with `<other>` in place of `<file>`, for a break the agent
writes itself: it passes on what the suite prints, says whether a case noticed, and fails
where none did.

### What a suite does under a break

`SPECRIG_BREAK` names a directory for one run. `overlay.json` in it holds the files to
take in place of others, by their absolute paths, in the form of Go's `-overlay`:

```json
{ "Replace": { "/work/shop/src/refunds.js": "/tmp/specrig-break-1/refunds.js" } }
```

A suite's harness, wherever it is given one:

1. runs the service with the other text, under the name of the file it stands for;
2. leaves an empty file `taken` in the directory once it has, and at once where there is
   nothing to replace: a run without it says nothing of the break;
3. writes `tests/flows.yaml` to the directory instead of the service: what a broken service
   sends is no record of it.

Where the compiler takes the files itself the tool tells it to: Go by `-overlay` in
`GOFLAGS`, with the cache of test results off, and .NET by `break.targets` in the directory,
which MSBuild reads and which leaves an empty file `compiled` once a project compiles the
other text. The harness then leaves `taken` where it finds that.

## The fields an app breaks without

A case gives a backend's answer whole, and the contract lets the backend send less. With
`--bare` the tool runs an app's suite with one field gone from the answers of each case and
adds a cell for each field the app breaks without:

```yaml
  - cell: "bare GET /orders × orders[].courier null"
```

the request as the contract writes it, the field, `[]` for each of a list and `*` for each
key of a map, and how it is gone: `absent`, where the contract does not require it, or
`null`, where it lets it be null. The cell belongs to a model whose `calls` have the request;
what is in none is listed after the models and fails nothing. It goes once the app does
without the field, and an answer that is someone's word outlives it. A field the backend
always sends is a `fact`, and its contract says less than it could.

**What breaks an app is seen on the page, not by the case,** which may well miss the value it
asserts: an exception nobody caught, or one the app logged; `undefined`, `null`, `NaN`,
`Invalid Date` or `[object Object]` on the screen; `undefined`, `null` or `NaN` in the address
of a request; a page the app's own server failed to render. What the suite does as ever is
left out.

`<command>` runs the whole suite and must not stop at its first failure. It runs once as it
is, green, and then until each field has been gone in one case at least, and in up to three
where cases are free, those of different features first: a few short runs. The runs take
`--within` at most, ten minutes unless given: the tool starts none it has no time for, says
how many fields are left, and fails. One field at a time, because an app that breaks on the
first of many shows nothing of the rest.

### What a suite does with bare answers

`SPECRIG_BARE` names a directory for one run. With no `plan.json` in it the cases are answered
as their steps say. With one, `{"<case>": {"request": "GET /orders", "field":
"orders[].courier null"}}`, a case is answered without its field wherever the answer still
fits the contract, and a case the plan does not have is skipped. Either way the harness leaves
one file a case, `<case>.json`:

| key | |
|---|---|
| `case` | the harness's own name for it, the same from run to run |
| `title` | `<file>: <title>`, as a cell names it |
| `fields` | with no plan, the `request` and `field` of each one its answers had and may lack |
| `tried` | whether an answer went without the field |
| `broke` | what the page did, a line each |

and writes `tests/flows.yaml` to the directory instead of the service. Only a successful
answer of a backend with a contract is made bare. `@specrig/web` does it; a suite that leaves
no file fails the tool.

## The page of rules

`--rules` reads the models and the cases of every service below `root`, or of the one
`root` is, and writes one page for people: what the services keep to, in one place, so
that a change to it is read as the page's diff. `tests/rules.md` is that page of one
service, and no mode edits it; the page of several is wherever the project keeps it. The
set is found as [the system's](system.md#the-set), a directory with `tests/cells/`
included. For each service the page has:

- each model: its rules, then the `Rule`s of the files its `case`s name, each with whose
  it is; its states; what the owner **decided**, every cell with a `whose`; its **open**
  questions; a cell of code, of a break or of a bare answer by its answer alone;
- each other `.feature` file with a `Rule`, and its rules;
- what is **not here yet**: the files with no rule and no model, and the operations served
  and events consumed, or an app's requests, that no model touches.

**Asked alike**, at the end, puts the answers to one kind of cell side by side over all
the services, an `as` followed to the answer it stands on, where they are not all one
answer. Facts are left out: they say why nothing happens. The tool does not judge whether
two answers contradict each other; the reader does. A case an answer names,
or a `Rule` a rule does, that is no longer below `tests/` is marked.

It writes no model and fails on none left open. A file at the path that the tool did not
write fails the run.

## Fixtures

[fixtures/cells](fixtures/cells) holds one service, `service/`, `page/` with a set and the
`rules.md` it comes out as, and a directory per
case: `before.yaml` is the file given, `after.yaml` the file as the tool leaves it,
and `expect.yaml`, `specrig: cells-fixtures/1`, the entries named as new, the cells
named as open, the cells answered by a question, the rules nobody has agreed to, and
whether it fails. A case with `of: app` is of the app in `app/`. A case with `system: true` is run with `--system` on `set/`, and one with
a `coverage` with that file, `dropped` naming the cells taken out.
