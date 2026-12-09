<!-- SPDX-License-Identifier: MIT -->

# Triple-store discovery

**What this is.** A record of how each triple store we ran actually behaves: its features, its limits, and how it reads the standards it implements, SPARQL 1.1 Query and Update above all. Each entry says what we were doing, how we found out, what the store does, why, and how to see it again.

**Status:** a living record, begun 2026-10-13 from work on generated SPARQL Update operations. Read it before relying on how a store behaves, and add to it when you find something.

**Stores covered:** rdflib 7.6.0 and Oxigraph 0.5.11 (through `pyoxigraph`), Oxigraph 0.5.12 for the findings a test suite probes, of which TSD-01 and TSD-17 changed (R-H), and Oxigraph 0.5.13 for TSD-40, TSD-41 and TSD-43. Apache Jena ARQ 5.1.0 is covered for TSD-15, TSD-16, TSD-25 to TSD-27, TSD-34, TSD-42, TSD-43, TSD-50 to TSD-54, TSD-56, TSD-57, TSD-60 and TSD-61, run in process through a small Java test harness on an in-memory transactional dataset (`DatasetFactory.createTxnMem()`). Apache Jena ARQ 6.2.0 in memory is covered for TSD-76. Oxigraph 0.5.13 and rdflib 7.6.0 are covered for TSD-77 to TSD-79. dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 is covered for TSD-81 to TSD-91 and TSD-94 to TSD-140 (TSD-122 first by a scratch probe), with rdflib 7.6.0 and Oxigraph 0.5.13 run beside it for the addendum of TSD-82, for TSD-94 to TSD-97, for TSD-101 and for the nested `EXISTS` of TSD-102. Oxigraph 0.5.13 is covered for TSD-92 and TSD-93, and Jena ARQ 5.1.0 for TSD-92. Jena TDB2 and Fuseki appear in TSD-42, TSD-44, TSD-62, TSD-65 and TSD-66. rdflib 7.6.0, Oxigraph 0.5.13, Jena ARQ 5.1.0 and dotNetRDF 3.5.2 are covered together for TSD-141, and Fuseki 6.2.0 with Jena 6.2.0's HTTP client for TSD-142. Each finding names the versions it was seen on. A finding holds for those versions only, until it is checked again. **Tools above a store covered:** pySHACL 0.40.1, which validates shapes on rdflib (TSD-23, TSD-24, TSD-31). TSD-22 to TSD-33 are about the cost of running queries and shapes, and the query rules say which of them are properties of rdflib or pySHACL and which hold anywhere.

## Contents

1. [How to read and write this record](#1-how-to-read-and-write-this-record)
2. [Why we started looking](#2-why-we-started-looking)
3. [How we reach each store](#3-how-we-reach-each-store)
4. [A short primer on how SPARQL evaluates an update](#4-a-short-primer-on-how-sparql-evaluates-an-update)
5. [The findings at a glance](#5-the-findings-at-a-glance)
6. [The findings](#6-the-findings)
7. [Corrections, and what they taught us](#7-corrections-and-what-they-taught-us)
8. [Open questions](#8-open-questions)

## 1. How to read and write this record

Every finding has an identifier, `TSD-nn`, that other documents cite. It is never reused. A finding that turns out wrong is corrected in place, with a dated note, and the story goes in §7. An open question has an identifier `TSD-Qn`, and §8 lists them.

Each finding states its evidence, as one or more of these.

| Evidence | Means | Example |
|---|---|---|
| **Source** | we read the store's code, at a named version and path | rdflib's `plugins/sparql/evaluate.py`, `evalJoin` |
| **Observed** | we ran a probe and saw the result, and a script or a test shows it | a script that runs an update under twelve hash seeds |
| **Documented** | the store's own documentation says so | a page of the store's manual |
| **Reasoned** | it follows from the specification or from other findings, and is not yet observed | marked as a hypothesis until it is |

A finding is only as strong as its evidence. Source tells us the mechanism, Observed tells us it really happens on this version, and the two together are what we aim for. A finding built only on Documented or Reasoned evidence says so in its first line.

**A run record** goes with every Observed finding: the date, the store and its version, the Python version, and the kind of machine, never the machine or person. Twenty-one run records appear below.

| Run | Machine | Python | Stores |
|---|---|---|---|
| **R-A** | a Linux x86_64 container, 15 GB, 2026-10-12 | 3.14.8 | rdflib 7.6.0, pyoxigraph 0.5.11 |
| **R-B** | a macOS arm64 workstation, 2026-10-10 to 2026-10-13 | 3.14.7 | rdflib 7.6.0, pyoxigraph 0.5.11 |
| **R-C** | a Linux x86_64 container, 15 GB, 2026-10-13 | 3.14.8 | rdflib 7.6.0, pyoxigraph 0.5.11 |
| **R-D** | a Linux x86_64 container, 4 logical cores, 15 GB, used for the test-suite speed work on query and shape cost, 2026-10-16 to 2026-10-17 | 3.14.8 | rdflib 7.6.0, pyoxigraph 0.5.11, pySHACL 0.40.1 |
| **R-E** | a macOS arm64 laptop with four performance and four efficiency cores and 8 GB, used to repeat R-D's runs, 2026-10-16 to 2026-10-17 | 3.14.7 | rdflib 7.6.0, pyoxigraph 0.5.11, pySHACL 0.40.1 |
| **R-F** | a macOS arm64 laptop, used for a read over a chain of versions, 2026-10-20 | 3.14.7 | rdflib 7.6.0, pyoxigraph 0.5.11 |
| **R-G** | a macOS arm64 laptop, used to prepare TSD-34's upstream report, 2026-10-20 | 3.14.7 | rdflib 7.6.0, rdflib `main` at `62bf240` (7.7.0a0), rdflib `next` at `0fdac39` (8.0.0a0) |
| **R-H** | a Linux x86_64 container, 4 logical cores, 2026-10-20, where a fresh bootstrap installed pyoxigraph 0.5.12 | 3.14.8 | rdflib 7.6.0, pyoxigraph 0.5.11 and 0.5.12 |
| **R-I** | a macOS arm64 laptop, used for posting-cost and graph-partition benchmarks, 2026-10-24 and 2026-10-27 | 3.14.7 | pyoxigraph 0.5.13 |
| **R-J** | a macOS arm64 laptop, used to isolate TSD-41, 2026-10-27 | 3.14.7 | rdflib 7.6.0, pyoxigraph 0.5.13, and 0.5.11 for the minimal probes |
| **R-K** | a macOS arm64 laptop, used to compare pyoxigraph releases, 2026-10-27 | 3.14.7 | pyoxigraph 0.5.11, 0.5.12 and 0.5.13 |
| **R-L** | a macOS arm64 laptop, used for the aggregate matrix of TSD-43, 2026-10-27 | 3.14.7, and OpenJDK 25.0.2 for Jena | rdflib 7.6.0, pyoxigraph 0.5.13, Apache Jena ARQ 5.1.0 |
| **R-M** | a Linux x86_64 container, used for TSD-42, 2026-10-28, each pyoxigraph version in its own scratch virtual environment | 3.14.10 | pyoxigraph 0.5.11 and 0.5.13 |
| **R-N** | a Linux x86_64 container, 15 GB, used for TSD-42's Jena and RDF4J runs and for TSD-48, 2026-10-28, Java in a forked JVM with a 10 GB heap | Java 25.0.4.1 | Jena 5.1.0 (an in-memory dataset and an in-memory TDB2 store), RDF4J 6.1.0 `MemoryStore` |
| **R-S** | a macOS arm64 laptop with 8 logical cores, used to run store probes for TSD-42, 2026-10-27 | 3.14.7 | rdflib 7.6.0, pyoxigraph 0.5.11, 0.5.12 and 0.5.13 |
| **R-T** | a macOS arm64 laptop, used to run the same conformance tests on three engines, 2026-10-27 | 3.14.7, and OpenJDK 25.0.2 for Jena | rdflib 7.6.0, pyoxigraph 0.5.13, Apache Jena ARQ 5.1.0 in memory |
| **R-U** | the same laptop, used to run the standalone Java reproduction of TSD-50's `CLEAR GRAPH` departure, 2026-10-27 | OpenJDK 25.0.2 | Apache Jena ARQ 5.1.0 (`DatasetFactory.createTxnMem()`) |
| **R-V** | a macOS arm64 laptop, used to run generated queries on Jena and to probe a read set, 2026-10-27 | 3.14.7, and OpenJDK 25.0.2 for Jena | rdflib 7.6.0, pyoxigraph 0.5.13, Apache Jena ARQ 5.1.0 |
| **R-W** | the same laptop, used to run the store probes and the query-cost experiments with Jena, 2026-10-27. Jena's JVM ran with its full compiler and the serial collector | 3.14.7, and OpenJDK 25.0.2 for Jena | rdflib 7.6.0, pyoxigraph 0.5.13, Apache Jena ARQ 5.1.0 |
| **R-X** | the same laptop, used to run the conformance probes and standalone Java reproductions against Jena, 2026-10-27 | 3.14.7, and OpenJDK 25.0.2 for Jena | rdflib 7.6.0, pyoxigraph 0.5.13, Apache Jena ARQ 5.1.0 |
| **R-Y** | the same laptop, used to read the W3C texts of SPARQL 1.1 Query and the SPARQL 1.2 Query working draft and to search the engines' issue trackers through the GitHub search API, 2026-10-27 | not applicable | not applicable |

**How to add a finding.** Say what you were testing, how you found it, the smallest SPARQL that shows it, the result on each store you have, the reason if you can find it in the source, and how to reproduce it. If reproducing it takes more than one query, write a short plan for a script.

## 2. Why we started looking

We generate SPARQL 1.1 Update operations from a description of how an application stores its data in an RDF store. The description says which graph an aggregate lives in, how two writers are kept from overwriting each other, and what receipt each write leaves. The generated operations are guarded writes. For example, a compare-and-set replace deletes an aggregate's old state and writes its new state only if the version row still says the sequence the caller read.

Until we set out to prove things about those operations, nothing executed them. Proving things about a query means knowing what the query does. Three questions turned that into store discovery.

1. **Does the generated SPARQL do what the description intends?** We rebuilt the generator's output as a typed intermediate representation, and every rule of its checker is a claim about SPARQL. Two of those claims were wrong when first written (§7), and only running the queries showed it.
2. **What does a write cost?** A composite aggregate's replace was suspected, then shown, to cost time or memory quadratic in the aggregate's size. The cost depends on how the store applies an update, which is not fixed by the standard.
3. **What may a generator assume about a store?** A generator can choose the right form of an operation for a store only if it knows what the store does, including how the store behaves under concurrent writers. The probes in this record are the first entries of that knowledge.

```mermaid
flowchart LR
  P["description of the storage<br/>(configuration)"] --> G["generate"]
  G --> Q["SPARQL Update text"]
  Q --> R["rdflib 7.6.0"]
  Q --> O["Oxigraph 0.5.11"]
  R --> D["what each store did"]
  O --> D
  D --> T["this record"]
  T --> CR["the generator's choices<br/>per store"]
```

## 3. How we reach each store

The first two stores are reached in different ways, and the difference matters to several findings.

```mermaid
flowchart TB
  E["test fixture<br/>one test, each engine"] -->|"rdflib"| RD["rdflib Dataset<br/>in process"]
  E -->|"oxigraph"| OX["facade with an<br/>rdflib-shaped API"]
  OX --> AD["adapter around<br/>pyoxigraph.Store, in memory"]
  RD -.->|"parameters as<br/>initBindings"| RD
  AD -.->|"parameters substituted<br/>into the text"| AD
```

- **rdflib** runs in the test process. An update is `Dataset.update(text, initBindings={...})`, so a request-time parameter such as `$root` is an *initial binding*, a value the engine starts from, and never text.
- **Oxigraph** runs through an adapter around `pyoxigraph.Store`. The adapter writes each parameter into the query text as an encoded term, as a caller with no initial-binding API would. A thin facade offers the part of rdflib's `Dataset` API the tests use.
- **A test can opt in to each engine** and run on each one, and a test whose subject is one engine's behaviour is marked as a conformance test.
- **A benchmark** of the composite replace runs each size in a child process under a memory cap, on both engines.
- **Jena ARQ** is run in process through a small Java harness. The harness runs each request in one write transaction.

So "the store" in a finding means the store as reached this way. A finding that depends on initial bindings, for example, says which mechanism it used.

## 4. A short primer on how SPARQL evaluates an update

Most findings below are about where a store departs from, or interprets, a part of SPARQL 1.1 that few people need to think about. This section sets out those parts once.

### 4.1 `DELETE … INSERT … WHERE`, by the specification

SPARQL 1.1 Update (§3.1.3) defines `DELETE { D } INSERT { I } WHERE { P }` in three steps. Evaluate `P` once, against the dataset as it was before the operation, giving a sequence of solutions. Fill `D` and `I` with each solution, skipping any triple with an unbound variable. Remove every filled deletion, then add every filled insertion. The result does not depend on the order of the solutions.

```mermaid
flowchart LR
  D0["dataset before"] --> W["WHERE, evaluated once"]
  W --> S["solutions"]
  S --> FD["fill DELETE<br/>for each solution"]
  S --> FI["fill INSERT<br/>for each solution"]
  FD --> UD["all deletions"]
  FI --> UI["all insertions"]
  UD --> A["remove all deletions,<br/>then add all insertions"]
  UI --> A
  A --> D1["dataset after"]
```

We call a store that does exactly this **snapshot**. A store may instead take the solutions one at a time and, for each, remove its deletions and add its insertions. Then a triple one solution inserts can be removed by a later solution, and the order of solutions decides the result. TSD-01 is about exactly this.

### 4.2 Groups are evaluated bottom-up

A `WHERE` clause is a group, and it may hold inner groups: `{ … }`, `OPTIONAL { … }`, a `UNION` branch, a `GRAPH g { … }`. The specification translates the query into an algebra (§18.2) in which each inner group is evaluated on its own and then joined with what came before it. So an inner group cannot *see* a variable bound outside it, although its result is *joined* with it. `FILTER NOT EXISTS { … }` is the exception. It is evaluated once per outer solution, with that solution's values substituted.

```mermaid
flowchart TB
  O["outer group<br/>BIND(1 AS ?a)"] --> J["join, on shared variables"]
  N["inner group, evaluated alone<br/>BIND(?a + 1 AS ?b)<br/>?a is unknown here"] --> J
  J --> R["?a = 1, ?b unbound"]
  O2["outer solution ?a = 1"] --> NE["NOT EXISTS, per outer solution<br/>FILTER(?a = 1) sees ?a"]
```

This decides two things that matter here: what a `BIND` inside an inner group computes (TSD-03), and how much a `GRAPH ?g` inside an inner group reads (TSD-04).

### 4.3 A `FILTER` applies to its whole group

A `FILTER` is not a step in a sequence. It applies to every solution of the group it is written in, after all the group's patterns have matched, wherever in the group it is written. A filter that tests whether a variable is bound, written at the top of a group whose patterns also bind that variable, therefore sees it bound by the data. TSD-13 shows what this did to a guard.

### 4.4 Request-time parameters: initial bindings or text

A generated operation leaves its request-time values as variables, written `$root`, `$epoch` and so on. A caller fills them in one of two ways.

| Way | How | Example |
|---|---|---|
| initial bindings | the engine starts evaluation with the variable bound | rdflib's `initBindings`, a prepared query's parameters |
| text substitution | the caller writes the value into the query text before sending it | the SPARQL 1.1 Protocol, which has no binding parameters, and our Oxigraph adapter |

The two are not interchangeable. Some functions accept only a variable (`BOUND`), so substituted text can stop a query parsing (TSD-11).

## 5. The findings at a glance

`✔` means the store does what SPARQL 1.1 says, `✘` that it departs from it, and a word where the specification leaves the choice to the store or where it is a matter of capacity.

| # | Finding | Specification | rdflib 7.6.0 | Oxigraph 0.5.11 (and 0.5.12 where it differs) | Evidence |
|---|---|---|---|---|---|
| [TSD-01](#tsd-01-the-order-in-which-a-deleteinsertwhere-is-applied) | applying a `DELETE`/`INSERT` | all deletions, then all insertions | ✘ one solution at a time, in hash order | ✘ one solution at a time, in solution order. ✔ from 0.5.12 | Source, Observed, Documented |
| [TSD-02](#tsd-02-what-filling-a-template-once-per-solution-costs) | filling a template once per solution | not specified | quadratic in time | quadratic in time and memory | Source, Observed |
| [TSD-03](#tsd-03-what-a-bind-inside-an-inner-group-can-see) | a `BIND` in an inner group | sees only its group | ✔ | ✔ | Observed |
| [TSD-04](#tsd-04-a-graph-variable-bound-outside-an-inner-group) | `GRAPH ?g` inside an inner group, `?g` bound outside | joined afterwards | passes the binding in, reads one graph | passes a constant `?g` in on 0.5.11, reads one graph. **A computed `?g` is not passed in, and a constant one is not from 0.5.13** (TSD-42). Jena ARQ: reads one graph (TSD-42) | Observed |
| [TSD-05](#tsd-05-a-template-quad-whose-graph-variable-is-unbound) | template quad, graph variable unbound | skipped | ✘ written to a new blank-node graph | ✔ skipped | Source (rdflib), Observed |
| [TSD-06](#tsd-06-a-request-whose-second-operation-fails-and-graph-management) | a request whose second operation fails | should be atomic | keeps the first operation | rolls the first back | Observed |
| [TSD-07](#tsd-07-numeric-datatypes-are-not-kept-by-oxigraph) | `"1"^^xsd:long` stored and read | the term is kept | ✔ kept | ✘ becomes `xsd:integer` | Observed |
| [TSD-08](#tsd-08-a-zero-length-path-from-a-term-that-is-in-no-triple) | zero-length path from a term in no triple | our reading: matches the term | matches it | matches nothing | Observed |
| [TSD-09](#tsd-09-unicode-escapes-and-an-escaped-backslash) | `\u` escapes and an escaped backslash | processed before parsing (§19.2) | whole-text pre-pass | inside string tokens | Source (rdflib), Observed |
| [TSD-10](#tsd-10-a-result-row-whose-projected-variables-are-all-unbound) | a result row with every projected variable unbound | kept | ✘ dropped | ✔ kept | Observed |
| [TSD-11](#tsd-11-bound-and-text-substitution) | `BOUND(<iri>)` after text substitution | a syntax error | syntax error | syntax error | Observed |
| [TSD-12](#tsd-12-initial-bindings-are-visible-inside-inner-groups-on-rdflib) | initial bindings inside an inner group | not specified | visible | not tested, the adapter substitutes text | Observed |
| [TSD-13](#tsd-13-a-filter-at-the-top-of-a-group-sees-what-the-groups-patterns-bound) | a top-level `FILTER(BOUND(?x))` with `?x` in the group's patterns | sees `?x` bound by the data | ✔ | ✔ | Observed |
| [TSD-14](#tsd-14-graph-management-operations-on-rdflib) | `CREATE GRAPH`, `DROP GRAPH` of an absent graph | defined | `CREATE` not implemented, `DROP` succeeds | `DROP` fails | Observed |
| [TSD-15](#tsd-15-a-sub-select-and-the-variables-around-it) | a sub-select and the variables around it | evaluated on its own, only its projections leave it | ✘ an outer binding leaks in | ✔. Jena ARQ ✔ (TSD-56) | Observed |
| [TSD-16](#tsd-16-min-and-max-over-iris) | `MIN` and `MAX` over IRIs | the lowest or highest IRI | ✘ a plain literal of the IRI text | ✔ an IRI. Jena ARQ ✔ an IRI (TSD-56) | Observed |
| [TSD-17](#tsd-17-a-chain-of-additions-and-subtractions) | `a - b + c` and `a / b / c` | grouped from the left | ✔ | ✘ grouped from the right. ✔ from 0.5.12 | Observed, Documented |
| [TSD-18](#tsd-18-countdistinct-over-xsdlong-and-xsdinteger-terms) | `COUNT(DISTINCT)` over `xsd:long` and `xsd:integer` | two terms, so two | counts them apart | counts them together, since it stores both as `xsd:integer` | Observed |
| [TSD-19](#tsd-19-the-order-of-group_concat) | the order of `GROUP_CONCAT` | not specified | the order the data was stored in, whatever the hash seed (this query shape) | the order of the solutions | Observed |
| [TSD-20](#tsd-20-a-filter-inside-not-exists-and-a-parameter) | a `FILTER` inside `NOT EXISTS` and a parameter or a sub-select's projection | sees them by substitution | ✔ by initial binding and by text | ✔ by text | Observed |
| [TSD-21](#tsd-21-an-empty-values-block-in-an-update) | an empty `VALUES` block in an update `WHERE` | no solution | ✘ raises `AttributeError`, before changing anything | ✔ no solution, nothing written | Observed |
| [TSD-22](#tsd-22-rdflib-parses-and-translates-a-querys-text-on-every-call) | parsing a query's text | not specified | ✘ costs 20 ms for a 20-line query, 0.5 ms when prepared | 0.17 ms, parse and run | Source, Observed |
| [TSD-23](#tsd-23-pyshacl-runs-a-sparql-constraint-once-per-focus-node) | how often a SPARQL-based constraint is run | defined per focus node | pySHACL: once per focus node | pySHACL runs on rdflib only | Source, Observed |
| [TSD-24](#tsd-24-the-prefix-block-pyshacl-writes-changes-order-between-validations) | the order of the `PREFIX` lines pySHACL writes | not specified | varies between validations | not applicable | Source, Observed |
| [TSD-25](#tsd-25-rdflib-fixes-the-order-of-a-groups-patterns-before-it-knows-the-initial-bindings) | the order of a group's patterns | not specified | ✘ fixed at translation, ignores initial bindings | ✔ no sensitivity seen. Jena ARQ: none (TSD-57) | Source, Observed |
| [TSD-26](#tsd-26-a-chain-of-three-or-more-groups-is-joined-by-evaluating-the-later-ones-whole) | joining a chain of groups | not specified | evaluates the later groups whole | not tested. Jena ARQ: no growth with size (TSD-57) | Source, Observed |
| [TSD-27](#tsd-27-a-filter-is-applied-after-its-groups-patterns-and-rdflib-does-not-move-it-earlier) | when a `FILTER` runs | after the group's patterns (scope) | ✘ after all of them | 1.3 to 1.5 times between forms. Jena ARQ: 0.9 to 1.1 times (TSD-57) | Source, Observed |
| [TSD-28](#tsd-28-presence-and-absence-tests-the-forms-differ-little) | forms of a presence or absence test | equal | 1.0 to 1.4 times | 1.1 to 1.2 times | Observed |
| [TSD-29](#tsd-29-two-parses-of-one-document-never-give-equal-triple-sets) | two parses of one document | blank nodes are fresh | fresh labels | fresh labels | Observed |
| [TSD-30](#tsd-30-a-querys-undeclared-prefixes-resolve-from-the-data-graphs-bindings) | a prefix the query does not declare | an error | resolved from the graph's bindings | not tested | Source, Observed |
| [TSD-31](#tsd-31-pyshacl-copies-the-data-graph-on-every-validation-unless-told-not-to) | copying the data graph for a validation | not specified | pySHACL copies it, 0.09 s for 5,000 to 14,000 triples | not applicable | Source, Observed |
| [TSD-32](#tsd-32-a-constant-filter-whose-value-is-false-is-dropped-by-rdflib) | `FILTER (false)` | removes every solution | ✘ removes none | ✔ | Source, Observed |
| [TSD-33](#tsd-33-on-oxigraph-count-over-a-statically-false-filter-returns-no-row) | `COUNT(*)` over a filter that is statically false | one row, 0 | ✔ except TSD-32 | ✘ no row | Observed |
| [TSD-34](#tsd-34-rdflib-evaluates-a-filter-not-exists-in-a-graph-block-against-the-wrong-graph-for-some-solutions) | `FILTER NOT EXISTS` without its own `GRAPH`, inside a `GRAPH` block that holds a sub-select and a `UNION` | tests the block's graph | ✘ sometimes tests the default graph, by hash seed | ✔ | Source, Observed |
| [TSD-35](#tsd-35-a-literal-as-the-graph-of-a-graph-block-is-refused-by-oxigraph-and-parsed-by-rdflib) | a literal as the graph of a `GRAPH` block | a syntax error | ✘ parsed, the block matches nothing | ✔ a syntax error | Observed |
| [TSD-36](#tsd-36-a-bound-object-does-not-give-the-seek-a-bound-subject-gives) | the same row reached by a bound object or by a bound subject | not specified | not tested | the bound object scans the predicate's matches, the bound subject seeks | Observed |
| [TSD-37](#tsd-37-oxigraph-refuses-an-iri-with-two-fragment-separators-and-rdflib-accepts-it) | a Turtle document whose subjects hold two `#`, such as `http://example.org/ns#http://example.org/examples/Contract#acceptingParty` | a second `#` is not a legal IRI code point, so the document is not valid | ✘ parses it, 190 triples, with the malformed text as the subject IRI | ✔ refuses the whole document with a syntax error naming the line and column, and loads none of it | Observed |
| [TSD-38](#tsd-38-oxigraphs-read-only-open-costs-a-fraction-of-a-read-write-open-and-a-query-over-the-whole-corpus-is-sub-millisecond) | `Store(path)` against `Store.read_only(path)` over 72,832 quads, and four queries over the corpus | not specified | not applicable | read-write open 141 ms cold and about 32 ms warm, read-only open 23.8 ms, and each query 0.1 to 0.9 ms (0.5.13) | Observed |
| [TSD-39](#tsd-39-one-oxigraph-bulk-load-per-document-fragments-the-store-past-a-default-open-file-limit) | one `bulk_load` for each of 270 documents, against one `bulk_extend` of all of them | not specified | not applicable | ✘ 1,016 SST files after compaction against 9, and `Too many open files` at a limit of 256 (0.5.13) | Observed |
| [TSD-40](#tsd-40-a-zero-or-more-property-paths-cost-changed-between-oxigraph-0511-and-0513) | a `*` property path from a bound object | not specified | not tested | 2.4 times faster on 0.5.13 than on 0.5.11, where enumeration is unchanged | Observed |
| [TSD-41](#tsd-41-an-aggregate-over-an-expression-that-errors-on-one-row-of-a-group-is-unbound-on-oxigraph-and-skips-the-row-on-rdflib) | `GROUP_CONCAT`, `SUM` and `AVG` over an expression that errors on one row of the group. `COUNT` over such an expression | an error for `GROUP_CONCAT`, `SUM` and `AVG`. `COUNT` removes the error | ✘ skips the row. ✘ `COUNT` counts it | ✔ unbound. ✘ `COUNT` unbound | Source, Observed |
| [TSD-42](#tsd-42-oxigraph-reads-every-graph-for-a-graph-g-whose-g-is-bound-outside-a-computed-name-on-every-version-and-a-constant-one-inside-an-optional-from-0513) | `GRAPH ?g` with `?g` bound outside, by a constant or computed by an expression, in an `OPTIONAL` or the same group | joined afterwards | reads one graph (R-S, R-M) | a computed `?g`: ✘ reads every graph on 0.5.11 to 0.5.13. A constant `?g` in an `OPTIONAL`: passes it in, ✘ reads every graph from 0.5.13. Jena ARQ and RDF4J read one graph (R-W, R-N) | Observed |
| [TSD-43](#tsd-43-what-an-aggregate-does-with-a-row-that-has-no-value-or-errors-for-every-aggregate-and-what-each-remedy-does) | each aggregate over a group with an unbound row, a row of the wrong type and no row, and the four remedies | `COUNT` removes an error row. `SUM`, `AVG` (unless the count is 0) and `GROUP_CONCAT` are an error. `MIN` is unbound. `MAX` is `2` or unbound, the text allowing both | ✘ skips the row for `SUM`, `MIN`, `GROUP_CONCAT`, counts it for `COUNT(expr)`, raises for `SUM` over an IRI, returns a row for a grouped query over no rows. 54 of 91 cells conform | ✔ except `COUNT(expr)` and `AVG` over an all-unbound group. 84 of 91 conform. Jena ARQ 5.1.0: 84 of 91 | Source, Observed, Documented |
| [TSD-45](#tsd-45-oxigraph-passes-a-constant-graph-variable-into-an-optional-before-0513-and-a-computed-one-never) | recorded with TSD-42 | see TSD-42 | see TSD-42 | see TSD-42 | Observed |
| [TSD-48](#tsd-48-rdf4j-counts-0-for-count-over-a-pattern-with-no-variable-that-matches) | `COUNT(*)` over a pattern with no variable that matches | 1, from one empty solution | not tested | not tested. **RDF4J 6.1.0 gives 0** | Observed |
| [TSD-50](#tsd-50-on-jena-arq-in-memory-a-failed-request-is-rolled-back-and-clear-graph-of-an-absent-graph-fails-where-drop-graph-does-not) | a request whose second operation fails. `CLEAR GRAPH` and `DROP GRAPH` of a graph that is not there | should be atomic. A store that does not record empty graphs always returns success for both (§3.1.5, §3.2.2) | not tested | not tested. Jena ARQ in memory: rolled back. ✘ `CLEAR GRAPH` fails and `DROP GRAPH` succeeds | Observed |
| [TSD-51](#tsd-51-jena-arq-matches-a-zero-length-path-from-a-term-in-no-triple-with-the-term-itself) | zero-length path from a term in no triple | our reading: matches the term | as TSD-08 | as TSD-08. Jena ARQ: matches it, as rdflib does | Observed |
| [TSD-52](#tsd-52-jena-arq-keeps-xsdlong-counts-distinct-terms-groups-arithmetic-from-the-left-and-divides-integers-into-a-decimal) | `"1"^^xsd:long` stored and read, `COUNT(DISTINCT)` over `xsd:long` and `xsd:integer`, a chain of `-` and `+`, a division of integers | the term is kept, distinct is by term, from the left, `xsd:decimal` (§17.3) | as TSD-07, TSD-18 and TSD-17 | as TSD-07, TSD-18 and TSD-17. Jena ARQ: ✔ all four, so `"8 / 4 / 2"` is `"1.0"^^xsd:decimal` | Observed |
| [TSD-53](#tsd-53-jena-arq-applies-a-deleteinsert-in-the-specifications-order-skips-an-unbound-template-graph-and-tests-the-right-graph-in-tsd-34s-form) | probes P1 (order of an update), P4 (unbound graph variable in a template) and TSD-34's `FILTER NOT EXISTS` | as TSD-01, TSD-05 and TSD-34 | as TSD-01, TSD-05 and TSD-34 | as TSD-01, TSD-05 and TSD-34. Jena ARQ: ✔ all three | Observed |
| [TSD-60](#tsd-60-an-aggregate-over-if-of-an-unbound-variable-raises-on-rdflib-and-is-unbound-on-oxigraph-and-jena) | `SUM(IF(?d = "x", 1, 0))` and `MAX(IF(...))` over a row whose `?d` is unbound | an error, so the aggregate is unbound | ✘ `AttributeError` from `SUM` when the result is read, and no row from `MAX` | ✔ unbound. Jena ARQ 5.1.0 ✔ unbound | Source, Observed |
| [TSD-61](#tsd-61-rdflib-orders-a-string-against-a-number-where-the-specification-gives-a-type-error) | `"abc" >= 5`, `"abc" < 5` | a type error, so unbound | ✘ a boolean | ✔ unbound. Jena ARQ 5.1.0 ✔ unbound | Observed |
| [TSD-54](#tsd-54-a-blank-node-label-loaded-twice-is-one-node-on-rdflib-and-jena-with-labels-kept-and-two-on-oxigraph) | a blank node label in a document loaded twice into one store | a label is scoped to its document, so two nodes (RDF 1.1 N-Quads) | one node (N-Quads) | two nodes. Jena ARQ: two by default, one when the parser is given `LabelToNode.createUseLabelEncoded()` | Observed |
| [TSD-55](#tsd-55-rdflibs-n3-writes-a-multi-line-literal-in-triple-quotes-which-n-quads-refuses) | `Literal.n3()` of a literal holding a newline, used as an N-Quads term | N-Quads has no triple-quoted form | triple quotes (Notation3). `serialize(format="nt")` escapes | refuses the line. Jena ARQ refuses it | Observed |
| [TSD-56](#tsd-56-jena-arq-evaluates-a-sub-select-on-its-own-and-orders-iris-as-iris) | TSD-15 and TSD-16 on Jena | as TSD-15 and TSD-16 | as TSD-15 and TSD-16 | Jena ARQ: ✔ both, as Oxigraph | Observed |
| [TSD-57](#tsd-57-jena-arq-shows-none-of-the-growth-that-tsd-25-to-tsd-27-record-on-rdflib) | the cost forms of TSD-25 to TSD-27 and TSD-22 on Jena | not specified | as TSD-25 to TSD-27 | Jena ARQ: no growth with size, a constant 2 to 3 times in E2 only | Observed |
| [TSD-62](#tsd-62-fuseki-on-tdb2-applies-concurrent-updates-one-at-a-time-and-a-read-does-not-wait-for-them) | concurrent SPARQL updates to one TDB2 dataset on Fuseki | not specified | not applicable | not applicable | Observed (Fuseki 6.2.0, TDB2) |
| [TSD-63](#tsd-63-rdflib-rewrites-an-xsddatetimes-z-as-0000-when-it-parses) | the lexical form of an `xsd:dateTime` ending in `Z` | kept, a literal is its lexical form | ✘ rewritten as `+00:00` on parse | not tested | Observed |
| [TSD-44](#tsd-44-a-small-update-on-fuseki-tdb2-costs-its-commit-so-batching-updates-is-the-lever-for-write-throughput) | many small updates to one TDB2 dataset, one request each or batched | not specified | not applicable | not applicable | Observed (Fuseki 6.2.0, TDB2) |
| [TSD-64](#tsd-64-a-cast-lookup-key-joins-a-stored-integer-by-value-on-both-stores-and-oxigraph-joins-xsdlong-with-xsdinteger-too) | `BIND (STRDT("007", xsd:integer) AS ?c) ?s <urn:n> ?c` over a stored `"7"^^xsd:integer` and `"7"^^xsd:long` | not specified | joins by value within one datatype. `"7"` and `"007"` cast to `xsd:integer` find the integer, and `"7"` cast to `xsd:long` finds the long | joins both whatever the cast, since every integer-derived literal is stored as an `xsd:integer` (0.5.13) | Observed |
| [TSD-65](#tsd-65-a-deleteinsert-fills-every-template-quad-once-per-solution-on-every-engine-measured-whether-or-not-the-quad-is-then-skipped-and-only-jena-applies-a-quad-with-no-variable-once-per-operation) | what a generated replace and four other forms cost at M = N up to 10,000, on six engines, for both families, with the empty cases and the zero-length path | each template filled once per solution | quadratic for every form that keeps the payload in the template | the same, and Jena applies a quad with no variable once | Source (Jena, Oxigraph) and Observed (six engines) |
| [TSD-66](#tsd-66-jena-tdb2-and-fuseki-over-it-apply-an-update-as-arq-in-memory-does-roll-back-a-request-whose-second-operation-fails-and-apply-a-request-the-client-abandoned) | TSD-53's order and skip, TSD-06's failing request, a blank node in a template, and an abandoned request, on TDB2 and Fuseki | all deletions then all insertions, the quad skipped, a request should be atomic, a blank node minted per solution | not applicable | not applicable | Source and Observed (Jena 5.1.0, TDB2 on disk, Fuseki main over HTTP) |
| [TSD-67](#tsd-67-rdf4j-610s-memorystore-applies-a-deleteinsert-one-solution-at-a-time-writes-a-template-quad-whose-graph-is-unbound-and-rolls-back-a-request-whose-second-operation-fails) | TSD-01, TSD-05 and TSD-06 on RDF4J, and a generated composite replace | as those, and the replace should leave only the payload | not applicable | not applicable | Observed (RDF4J 6.1.0 MemoryStore): ✘ per solution, ✘ the quad written, rolls back. ✘ the composite replace leaves the old members and the old head (addendum) |
| [TSD-68](#tsd-68-oxigraph-refuses-a-prologue-after-the--of-an-update-request) | a `PREFIX` after the `;` of an update request, as in `... INSERT DATA {...} ; PREFIX b: <urn:b#> INSERT DATA {...}` | the grammar lets each operation of a request carry a prologue | ✔ applies both operations | ✘ refused, "expected one of CREATE, DELETE, INSERT" at the second `PREFIX` (0.5.13). Jena ARQ ✔ applies both | Observed |
| [TSD-69](#tsd-69-jena-keeps-no-empty-named-graph-from-a-trig-body) | `<urn:g> { }`, an empty graph block of a TriG body, parsed into a Jena `Dataset` | not specified | not applicable | not applicable. Jena 5: no graph is kept, and `containsNamedModel` is false for it | Observed |
| [TSD-70](#tsd-70-no-store-compares-an-owlrational-literal-by-value) | `"1/3"`, `"2/6"` and `"1/2"` as `owl:rational` literals, compared by `=` and `<` | `=` is term equality and a type error between literals that are different terms (17.4.1.7), and `<` has no mapping for the datatype, so a type error (17.3). An error drops the solution | ✔ kept as a term. `=` matches the same lexical form only and `<` matches nothing | ✔ the same (0.5.13). Jena ARQ 5.1.0 ✔ the same | Observed |
| [TSD-71](#tsd-71-an-optional-join-and-a-union-that-stands-for-it-cost-differently-on-each-engine) | an `OPTIONAL` join against a `UNION` standing for it, in a summed read | not specified | `OPTIONAL` 1.2 times the plain sum, `UNION` 6.0 | `OPTIONAL` 4.1, `UNION` 1.7 (0.5.13) | Observed |
| [TSD-72](#tsd-72-a-running-balance-clamped-at-a-ceiling-is-not-one-sparql-query-and-the-ordered-read-that-replaces-it) | a running balance clamped at a ceiling | not expressible in SPARQL 1.1 | an ordered read folded by the caller, 1.2 to 1.6 times the sum | the same, 1.9 to 2.0 times (0.5.13). Jena from Java, 1.7 to 2.6 | Reasoned, Observed |
| [TSD-73](#tsd-73-oxigraph-on-disk-does-not-make-concurrent-updates-wait-for-each-other-so-a-guarded-update-loses-writes-and-oxigraph-in-memory-does) | two concurrent `DELETE`/`INSERT`/`WHERE` updates guarded on one expected value | not specified | not tested | in memory ✔ the second waits and writes nothing. **On disk ✘ both commit** (0.5.13) | Observed, Source |
| [TSD-74](#tsd-74-jena-in-memory-and-tdb2-called-in-process-make-a-second-write-transaction-wait-so-a-guarded-update-holds) | the same two guarded updates on Jena, in memory and on TDB2, called in process | not specified | not applicable | not applicable. Jena 5.1.0: ✔ the second waits and writes nothing, on both | Observed, Documented |
| [TSD-75](#tsd-75-on-rdflib-a-pattern-inside-a-named-graph-scans-the-whole-store-for-its-predicate-so-a-read-over-many-graphs-costs-graphs-times-rows) | a sum over rows held in many named graphs, listed by `VALUES ?g` | not specified | the time follows the number of graphs with the rows fixed, and each graph costs in proportion to the rows of the whole store | flat in the number of graphs (0.5.13) | Source, Observed |
| [TSD-76](#tsd-76-jena-overwrites-a-time-set-in-advance-for-now-once-for-each-operation-of-an-update-request) | `NOW()` in an update request of three operations, with a time set in advance in the context | every call in one query execution returns the same value, and an update request is not specified | not probed | not probed. Jena ARQ 6.2.0: ✘ the time set is overwritten, and each operation reads the clock again | Source, Observed |
| [TSD-77](#tsd-77-a-decimal-sum-or-product-keeps-its-scale-on-rdflib-and-is-canonical-on-oxigraph) | `29.50 * 12` and `1.10 + 2.20` | the value, its lexical form not stated | `"354.00"`, `"3.30"`, the operands' scale kept | `"354"`, `"3.3"`, canonical (0.5.13) | Observed |
| [TSD-78](#tsd-78-a-float-or-double-divided-by-zero-is-unbound-on-rdflib-and-infinity-on-oxigraph) | a float or double, and a decimal, divided by zero | `INF` for a float or double, an error for a decimal | ✘ unbound for both | ✔ `INF`, and unbound for a decimal (0.5.13) | Observed, Documented |
| [TSD-79](#tsd-79-rdflib-evaluates-a-sub-select-with-the-outer-querys-bindings-where-sparql-evaluates-it-on-its-own) | a grouped sub-select that reuses an outer variable it does not project | evaluated on its own, the variable local to it | ✘ the outer bindings fed in | ✔ (0.5.13) | Observed, Documented |
| [TSD-80](#tsd-80-a-later-operation-of-one-update-request-sees-what-an-earlier-one-wrote-so-a-receipt-written-first-can-gate-the-rest-on-rdflib-oxigraph-and-jena-in-memory) | a request whose first operation inserts a marker under a guard over several rows, and whose later operations each require the marker | the operations of a request take effect in the order written | ✔ every later operation applies where the guard held and none where it did not (7.6.0) | ✔ the same (0.5.13). Jena ARQ 5.1.0 in memory, and Fuseki over TDB2 by HTTP at 5.1.0 and 6.2.0: ✔ the same. Oxigraph on disk by one client: ✔ the same | Observed |
| [TSD-81](#tsd-81-dotnetrdf-returns-the-one-empty-solution-when-a-filter-that-names-no-variable-is-in-or-beside-a-pattern-that-matches-nothing) | a filter that names no variable, such as `FILTER(true)`, `FILTER EXISTS { … }` or `FILTER NOT EXISTS { … }`, in a group joined with a pattern that matches nothing, or after a ground match and a ground failure in a block | no solution, since the identity joined with no solution is empty (`Join(Z, {})`) | ✔ no rows | ✔ no rows (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ one row with no bindings** | Observed, Documented |
| [TSD-82](#tsd-82-dotnetrdf-returns-a-language-tagged-literal-with-no-text-for-encode_for_uri) | `ENCODE_FOR_URI("a b/c:d")` | `"a%20b%2Fc%3Ad"`, every character outside the unreserved set encoded | ✔ | ✔ (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ a literal with an empty value and the language tag `a%20b/c:d`. Called by its XPath IRI, a string `a%20b/c:d`, with `/` and `:` left as they are** | Observed, Documented, Source |
| [TSD-83](#tsd-83-dotnetrdf-evaluates-an-aggregate-inside-an-expression-once-for-each-solution-and-countdistinct-over-no-rows-has-no-row) | `SELECT (COUNT(*) + 1 AS ?n)` over two default-graph triples, and `COUNT(DISTINCT ?o)` over no rows, or over a group whose `?o` is unbound | one group, so one row. `COUNT(DISTINCT)` over no rows is 0 | ✔ one row | ✔ one row (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ two rows of 3, and `COUNT(DISTINCT)` over no rows or an unbound `?o` unbound** | Observed, Documented |
| [TSD-84](#tsd-84-dotnetrdf-skips-a-row-whose-value-is-an-error-in-sum-and-group_concat-where-the-specification-makes-the-aggregate-an-error) | `SUM`, `MAX`, `MIN`, `GROUP_CONCAT` and `COUNT(expr)` over an expression that errors on one row of the group | `SUM` and `GROUP_CONCAT` are an error, so the result is unbound (18.5.1.3, 18.5.1.7). `COUNT(expr)` removes the row (18.5.1.2). `MAX` and `MIN` are not decided (TSD-43) | `SUM` and `GROUP_CONCAT` skip the row | `SUM` and `GROUP_CONCAT` unbound (0.5.13), as Jena 5.1.0. **dotNetRDF 3.5.2: ✘ skips the row for `SUM` and `GROUP_CONCAT`. ✔ `COUNT(expr)` counts the rest, and `Max` skips and `Min` is unbound, a reading the text allows** | Observed, Documented |
| [TSD-85](#tsd-85-dotnetrdf-does-not-show-a-bind-the-variable-of-a-values-block-before-it) | `VALUES ?c { 7 } BIND(?c + 1 AS ?d)` | the BIND sees `?c` from the VALUES block before it, so `?d` is 8 | ✔ 8 | ✔ 8 (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ `?d` unbound** | Observed, Documented |
| [TSD-86](#tsd-86-dotnetrdf-refuses-a-bind-that-follows-a-triple-pattern-with-no-full-stop) | a `BIND` after a triple pattern with no full stop, `?s ?p ?o BIND(1 AS ?x)` | accepted (the grammar, 19.8) | ✔ accepted | ✔ accepted (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ a parse error, and `?o . BIND(...)` accepted** | Observed, Documented |
| [TSD-87](#tsd-87-dotnetrdf-divides-two-integers-to-an-integer-when-the-division-is-exact) | `6 / 3`, a division of two integers that is exact | `2`, an `xsd:decimal` (17.3) | ✔ a decimal | ✔ a decimal (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ an `xsd:integer` when exact, a decimal otherwise** | Observed, Documented |
| [TSD-88](#tsd-88-dotnetrdf-never-passes-the-filter-of-an-optional-that-names-a-variable-bound-by-a-bind-over-an-unbound-variable) | `BIND(COALESCE(?u, 1) AS ?l)` with `?u` unbound, then `OPTIONAL { … FILTER(?l = 1) }` | the filter sees `?l`, which is 1, so it passes and `?o` is bound | ✔ `?o` bound | ✔ `?o` bound (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ `?o` unbound** | Observed, Documented |
| [TSD-89](#tsd-89-dotnetrdf-refuses-a-bind-over-an-unbound-variable-when-a-later-pattern-uses-the-variable-the-bind-introduces) | `BIND(COALESCE(?x, "2") AS ?g)` followed by a pattern that uses `?g` | accepted, one row | ✔ one row | ✔ one row (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ an error, that it cannot create an `Extend`, or that the variable has been used before** | Observed, Documented |
| [TSD-90](#tsd-90-dotnetrdf-matches-a-node-after-an-earlier-step-of-a-sequence-path-of-three-steps-or-more-that-ends-in-an-optional-step-when-the-object-is-bound) | `<urn:n6> <urn:a>/<urn:b>/<urn:c>? ?o` with `?o` bound to `<urn:n7>` by `VALUES` or `FILTER` | no row, since `n7` is one step in | ✔ no row | ✔ no row (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ a row for `n7` and for `n6`, and `FILTER NOT EXISTS` over the path returns nothing. The rows also repeat (addendum)** | Observed, Documented |
| [TSD-91](#tsd-91-dotnetrdf-adds-no-solution-for-an-empty-group-that-is-a-branch-of-a-union-when-the-other-branch-has-solutions) | `{ ?x <urn:q> ?z } UNION { }` joined with a pattern, and `{ } UNION { }` counted | the empty group has one solution, so two rows and a count of 2 | ✔ two rows | ✔ two rows (0.5.13). Jena 5.1.0 ✔. **dotNetRDF 3.5.2: ✘ one row, and a count of 0** | Observed, Documented |
| [TSD-92](#tsd-92-a-group-of-constant-tests-in-the-where-of-an-update-adds-no-measurable-time-on-oxigraph-and-jena) | a group of constant tests, with and without a constant `BIND`, at the top of an update's `WHERE` | not specified | not tested | within 2 per cent of no group, either way (0.5.13). Jena 5.1.0 the same | Observed |
| [TSD-93](#tsd-93-on-oxigraph-a-filter-not-exists-at-the-top-of-a-group-that-also-holds-a-large-union-adds-3-to-5-per-cent-to-an-update-and-none-in-a-group-of-its-own) | a `FILTER NOT EXISTS` at the top of a group beside a large `UNION`, against the same filter in a `GRAPH` block or a group of its own | the same result (scope) | not tested | 3 to 5 per cent slower at the top (0.5.13). Jena 5.1.0: no cost at the top, and 7 to 9 per cent faster in a group of its own | Observed |
| [TSD-94](#tsd-94-dotnetrdf-leaves-the-optional-part-unbound-when-the-filter-of-an-optional-is-an-exists-over-a-pattern-that-names-a-variable-the-optional-part-does-not-bind) | an `OPTIONAL` whose filter is an `EXISTS` over a pattern naming a variable the optional part does not bind | `?o` bound in both rows | ✔ | ✔ (0.5.13). **dotNetRDF 3.5.2: ✘ `?o` unbound in both rows** | Observed, Documented, Source |
| [TSD-95](#tsd-95-dotnetrdf-evaluates-a-filter-inside-exists-without-the-variables-bound-outside-the-exists) | a `FILTER` inside an `EXISTS` that names a variable bound outside it | the filter sees the outer variable, as the solution is substituted into the pattern | ✔ | ✔ (0.5.13). **dotNetRDF 3.5.2: ✘ the filter fails as if the variable were unbound** | Observed, Documented, Source |
| [TSD-96](#tsd-96-dotnetrdf-orders-strings-by-the-current-culture-in-min-and-max-and-by-code-point-in-order-by) | `MIN` and `MAX` over plain strings | code point order, so `"B"` and `"b"` over `"B" "a" "Z" "b"` | ✔ | ✔ (0.5.13). **dotNetRDF 3.5.2: ✘ `"a"` and `"Z"`, the current culture's order. Its `ORDER BY` is by code point** | Observed, Documented, Source |
| [TSD-97](#tsd-97-dotnetrdf-evaluates-a-bind-that-is-not-the-first-after-a-pattern-without-the-variables-bound-before-it-when-query-optimisation-is-off-in-the-parser) | a `BIND` that is not the first after a pattern, with `QueryOptimisation = false` in the parser | `BIND(1 AS ?a) BIND(?a + 1 AS ?b)` gives `?b` 2 | ✔ | ✔ (0.5.13). **dotNetRDF 3.5.2: ✘ `?b` unbound with the setting off, `2` by default** | Observed, Documented, Source |
| [TSD-98](#tsd-98-dotnetrdf-reads-group-by-having-and-order-by-from-the-query-and-not-from-the-algebra-and-builds-the-pattern-of-an-exists-with-no-optimiser-applied) | which clauses a replacement of the algebra by an optimiser reaches, and the pattern of an `EXISTS` | not specified, an extension point of dotNetRDF | not applicable | not applicable. **dotNetRDF 3.5.2: the query's `GROUP BY`, `HAVING` and `ORDER BY` are used, not the algebra's, and an `EXISTS` pattern is built with no optimiser** | Observed, Source |
| [TSD-99](#tsd-99-dotnetrdf-applies-a-different-list-of-algebra-optimisers-to-a-query-to-the-where-of-an-update-to-a-sub-query-and-to-a-command-run-alone-and-discards-what-an-optimiser-throws) | which list of algebra optimisers reaches a query, an update's `WHERE`, a sub-query and a single command, and an optimiser that throws | not specified, an extension point of dotNetRDF | not applicable | not applicable. **dotNetRDF 3.5.2: a different list for each, and an exception from an optimiser is discarded** | Observed, Source |
| [TSD-100](#tsd-100-dotnetrdf-shows-an-algebra-optimiser-a-bind-and-a-filter-as-patterns-in-a-bgp-or-as-extend-and-filter-nodes-by-the-optimisers-place-in-the-list) | what an algebra optimiser is shown for a `BIND` and a `FILTER` | not specified, an extension point of dotNetRDF | not applicable | not applicable. **dotNetRDF 3.5.2: patterns in a `Bgp`, or `Extend` and `Filter` nodes, by the optimiser's place in the list** | Observed, Source |
| [TSD-101](#tsd-101-dotnetrdf-evaluates-a-call-of-an-unclaimed-function-to-unbound-with-no-error-a-setting-that-refuses-it-does-not-reach-every-place-and-a-custom-function-must-report-its-variables) | a call of an IRI no factory claims, the parser setting that refuses it, and the `Variables` a custom function reports | not specified, the engine's own settings and extension interface | unbound, no error, as dotNetRDF | an error, the custom function is not supported (0.5.13). **dotNetRDF 3.5.2: unbound with no error by default. `AllowUnknownFunctions = false` refuses it in a query's groups and not in an update, a sub-query or a bracketed `EXISTS`. A custom function that reports no variables is placed wrongly, and 158 of the spike's 262 cases pass against 261** | Observed, Source |
| [TSD-102](#tsd-102-dotnetrdf-cannot-have-a-built-in-function-replaced-by-a-registered-factory-and-reaches-a-per-parser-factory-in-a-query-but-not-in-an-update-or-a-bracketed-exists) | replacing a built-in by a registered expression factory, a per-parser factory, `CALL`, and a bracketed `EXISTS` inside a bracketed `EXISTS` | not specified, an extension point of dotNetRDF. The nested `EXISTS` is valid | not applicable. The nested `EXISTS` parses | not applicable. The nested `EXISTS` parses (0.5.13). **dotNetRDF 3.5.2: the built-in factories are asked first and the keyword asks none, so a built-in is not replaced. A per-parser factory reaches a query's groups and not an update or a bracketed `EXISTS`. The nested bracketed `EXISTS` is refused at parse** | Observed, Source |
| [TSD-103](#tsd-103-dotnetrdf-formats-some-queries-so-that-they-do-not-read-back-the-same-and-its-tokeniser-gives-the-exact-span-of-each-token) | a query printed by `SparqlFormatter` and read again, and the positions of `SparqlTokeniser` | the same query | not applicable | not applicable. **dotNetRDF 3.5.2: ✘ `Format` drops the `SEPARATOR` and the `DISTINCT` of aggregates, prints `DISTINCTSTRLEN`, indents a line break in a literal, and prints a nested `EXISTS` the parser refuses. The tokeniser's spans cut the text exactly** | Observed, Source |
| [TSD-104](#tsd-104-dotnetrdf-leaves-the-start-node-out-of--when-a-cycle-or-a-self-loop-leads-back-to-it) | `ex:a skos:broader+ ?o` where `ex:a` is on a cycle or a self-loop | the start node is in the result | not tested | not tested. **dotNetRDF 3.5.2: ✘ the start node is left out** | Observed, Documented |
| [TSD-105](#tsd-105-dotnetrdf-ignores-a-constant-start-or-end-of-a-negated-property-set) | a negated property set with a constant start or end | the constant restricts the triples | not tested | not tested. **dotNetRDF 3.5.2: ✘ the constant is ignored** | Observed, Documented |
| [TSD-106](#tsd-106-dotnetrdf-gives-a-zero-length-row-to-a-values-term-that-is-not-in-the-graph) | `VALUES ?s { ex:z } ?s ex:p* ?o` with `ex:z` in no triple | our reading, no row. A constant in the pattern is its own match | not tested | not tested. **dotNetRDF 3.5.2: ✘ a row `ex:z`, `ex:z` (an arguable reading)** | Observed, Documented |
| [TSD-107](#tsd-107-dotnetrdf-counts-0-for-count-over-a-pattern-with-no-variable-that-matches) | `COUNT(*)` over a pattern with no variable that matches | 1 | not tested | not tested. **dotNetRDF 3.5.2: ✘ 0** | Observed, Documented |
| [TSD-108](#tsd-108-dotnetrdf-gives-the-wrong-number-of-rows-for--and--when-an-earlier-pattern-binds-the-start) | `?` and `|` after a pattern that binds the start | `?` a set, `|` a union, a join changes no count | not tested | not tested. **dotNetRDF 3.5.2: ✘ the self-loop four times, a pair found by both branches four times** | Observed, Documented |
| [TSD-109](#tsd-109-dotnetrdf-multiplies-the-rows-of-a-sub-select-that-holds-a-path-when-the-algebra-optimiser-is-off) | a sub-select that holds a path, joined with an earlier pattern | each row once | not tested | not tested. **dotNetRDF 3.5.2: ✘ rows doubled with `AlgebraOptimisation` false** | Observed, Documented |
| [TSD-110](#tsd-110-dotnetrdf-leaves-a-bindifbound-after-an-optional-unbound-when-the-parsers-optimisation-is-off) | `BIND(IF(BOUND(?t), …))` after an `OPTIONAL` | `?c` bound | not tested | not tested. **dotNetRDF 3.5.2: ✘ unbound with `QueryOptimisation` false** | Observed, Documented |
| [TSD-111](#tsd-111-dotnetrdf-prints-a-grouped-path-as-another-path) | the text printed for a grouped path | the same path | not tested | not tested. **dotNetRDF 3.5.2: ✘ `ToString()` loses the group and the inverse of a negated set, and prints `**`** | Observed, Documented |
| [TSD-112](#tsd-112-dotnetrdf-returns-one-row-with-the-variable-unbound-for--with-a-constant-end-when-nothing-matches-so-exists-and-not-exists-are-wrong) | `?o skos:broader+ ex:a` and `ex:a ^skos:broader+ ?o` where nothing matches, inside `EXISTS` | no row | not tested | not tested. **dotNetRDF 3.5.2: ✘ one row with `?o` unbound, so `EXISTS` and `NOT EXISTS` are wrong** | Observed, Documented |
| [TSD-113](#tsd-113-which-sparql-11-path-forms-and-positions-dotnetrdf-evaluated-as-the-specification-says) | the path forms and positions that passed | the path semantics | not tested | not tested. **dotNetRDF 3.5.2: `^p`, `p/p` and `ex:type/p*` passed in every position. 737 of 886 cases passed, corrected from 752** | Observed |
| [TSD-114](#tsd-114-dotnetrdfs-graph-api-and-its-sparql-engine-use-the-same-indexes-and-removing-the-pair-indexes-slows-both) | the graph API and SPARQL, and the pair indexes | not specified | not tested | not tested. **dotNetRDF 3.5.2: the same indexes serve both. Without the pair indexes both slow down, about 90 and 26 times on one question** | Observed, Source |
| [TSD-115](#tsd-115-dotnetrdfs-skos-reasoner-keeps-one-parent-for-a-concept-so-on-a-diamond-the-first-triple-asserted-decides-which-is-copied) | the SKOS reasoner on a diamond | not applicable | not tested | not tested. **dotNetRDF 3.5.2: the first parent stored is the only one copied** | Observed, Source |
| [TSD-116](#tsd-116-dotnetrdfs-skos-reasoner-copies-match-links-up-the-hierarchy-and-does-not-infer-the-closure-of-skosbroader) | the SKOS reasoner and match links | not applicable | not tested | not tested. **dotNetRDF 3.5.2: `skos:exactMatch` and `skos:broadMatch` are copied up the hierarchy** | Observed, Source |
| [TSD-117](#tsd-117-dotnetrdfs-skos-reasoner-does-not-end-on-a-cycle-or-a-self-loop) | the SKOS reasoner on a cycle or a self-loop | not applicable | not tested | not tested. **dotNetRDF 3.5.2: does not end, `OutOfMemoryException` with a 256 MB heap** | Observed, Source |
| [TSD-118](#tsd-118-dotnetrdfs-reasoners-infer-nothing-if-attached-before-the-load-or-not-initialised-once-and-never-retract) | when a reasoner infers | not applicable | not tested | not tested. **dotNetRDF 3.5.2: nothing if attached before load or not initialised, once only, never retracted** | Observed, Source |
| [TSD-119](#tsd-119-dotnetrdfs-dataset-without-a-union-default-graph-sees-only-the-default-graph-and-a-lookup-on-one-graph-sees-that-graph-alone) | a dataset without a union default graph, and a lookup on one graph | not specified | not tested | not tested. **dotNetRDF 3.5.2: sees the default graph or that graph alone** | Observed, Source |
| [TSD-120](#tsd-120-dotnetrdf-compares-a-literal-by-lexical-form-in-strict-mode-and-by-value-in-loose-mode-and-under-loose-the-index-disagrees-with-equals) | a literal under `Strict` and `Loose` equality | not specified | not tested | not tested. **dotNetRDF 3.5.2: lexical under `Strict`, by value under `Loose`, and the index disagrees with `Equals` under `Loose`** | Observed, Source |
| [TSD-121](#tsd-121-dotnetrdf-throws-when-a-triple-is-asserted-while-a-lookup-of-the-graph-is-enumerated) | asserting a triple while a lookup is enumerated | not specified | not tested | not tested. **dotNetRDF 3.5.2: `InvalidOperationException`. Retracting threw nothing** | Observed |
| [TSD-122](#tsd-122-dotnetrdfs-parser-throws-nullreferenceexception-for-an-exists-inside-an-expression-when-an-expression-inside-it-uses-a-prefixed-name) | `BIND(IF(EXISTS { … FILTER(?t != ex:none) }, …))` or `FILTER(EXISTS { … })`, a prefixed name in an expression inside the `EXISTS` | parses | not tested | not tested. **dotNetRDF 3.5.2: ✘ `NullReferenceException` from the parser. Full IRIs parse** | Observed |
| [TSD-123](#tsd-123-dotnetrdf-gives-exists-the-wrong-answer-for-a-solution-that-leaves-one-of-its-variables-unbound-and-the-answer-depends-on-the-other-solutions) | `IF(EXISTS { ?u ex:p ?t }, …)` for a solution that leaves `?t` unbound, after an `OPTIONAL` | each solution substituted on its own | not tested | not tested. **dotNetRDF 3.5.2: ✘ wrong for that solution, and right only when another solution binds `?t` to a term the pattern reaches** | Observed, Documented |
| [TSD-124](#tsd-124-dotnetrdfs-default-in-memory-graph-takes-about-128-kb-of-heap-a-triple-60-gib-at-5-million-triples-and-a-peak-working-set-of-70-to-82-gib-while-loading) | the heap of the default graph | not specified | not tested | not tested. **dotNetRDF 3.5.2: about 1.28 KB a triple, 6.0 GiB at 5 million triples, peak working set 7.0 to 8.2 GiB** | Observed |
| [TSD-125](#tsd-125-dotnetrdfs-in-memory-graph-takes-about-twice-the-heap-when-each-triple-has-its-own-node-objects-instead-of-one-node-per-distinct-term) | a node object per term against per triple | not specified | not tested | not tested. **dotNetRDF 3.5.2: about twice the heap without sharing, 2,499 bytes a triple against 1,319 at 1 million** | Observed |
| [TSD-126](#tsd-126-dotnetrdfs-cheaper-triple-collections-take-509-737-or-295-bytes-a-triple-at-5-million-against-1279-and-each-makes-a-different-lookup-scan-the-store) | cheaper triple collections | not specified | not tested | not tested. **dotNetRDF 3.5.2: three, pairs and none take 509, 737 and 295 bytes a triple at 5 million, and each makes a lookup scan the store** | Observed |
| [TSD-127](#tsd-127-dotnetrdfs-scapegoat-trees-for-the-pair-indexes-gain-nothing-over-the-default-avl-trees-and-take-more-memory) | scapegoat trees for the pair indexes | not specified | not tested | not tested. **dotNetRDF 3.5.2: no faster, larger than AVL** | Observed |
| [TSD-128](#tsd-128-dotnetrdf-rebuilds-5-million-triples-in-about-80-s-from-a-log-129-s-from-n-quads-and-59-s-from-a-binary-snapshot-in-time-that-is-linear-in-the-triples) | rebuilding the graph from a log, N-Quads or a snapshot | not specified | not tested | not tested. **dotNetRDF 3.5.2: 5 million triples in 79.8 s by log, 128.7 s by N-Quads, 58.9 s by snapshot** | Observed |
| [TSD-129](#tsd-129-a-binary-snapshot-loads-dotnetrdfs-graph-about-13-times-faster-than-a-replay-of-the-same-state-and-gzip-changes-the-time-of-none-of-the-forms) | a snapshot against a replay, and gzip | not specified | not tested | not tested. **dotNetRDF 3.5.2: snapshot about 1.3 times faster, gzip changes no time** | Observed |
| [TSD-130](#tsd-130-most-of-the-time-of-an-indexed-load-of-dotnetrdfs-graph-is-index-building-and-garbage-collection-pause-and-fewer-indexes-load-faster) | where a load spends its time | not specified | not tested | not tested. **dotNetRDF 3.5.2: 40 to 50 percent GC pause, the rest mostly index building, fewer indexes load faster** | Observed |
| [TSD-131](#tsd-131-server-gc-cut-the-bulk-load-of-dotnetrdfs-graph-from-80-s-to-51-s-at-5-million-triples-where-a-larger-gen0-budget-helped-a-little-and-non-concurrent-gc-did-nothing-consistent) | GC settings for a bulk load | not specified | not tested | not tested. **dotNetRDF 3.5.2: server GC 50.8 s against 79.8 s for the 5 million replay** | Observed |
| [TSD-132](#tsd-132-dotnetrdfs-lookups-and-walks-over-the-loaded-graph-grow-with-what-they-return-and-not-with-the-size-of-the-graph) | reads over a loaded graph | not specified | not tested | not tested. **dotNetRDF 3.5.2: microseconds for a lookup, grows with what a walk returns and not with the graph** | Observed |
| [TSD-133](#tsd-133-dotnetrdfs-assert-and-retract-of-100-quads-stay-near-half-a-millisecond-from-1-to-5-million-triples) | assert and retract of 100 quads | not specified | not tested | not tested. **dotNetRDF 3.5.2: about half a millisecond from 1 to 5 million triples** | Observed |
| [TSD-134](#tsd-134-dotnetrdfs-graph-and-inmemorydataset-throw-and-give-torn-reads-for-a-reader-beside-a-writer-when-both-use-the-graph-api-in-every-run) | a reader beside a writer, both by the graph API, on a plain `Graph` or an `InMemoryDataset` | not specified | not tested | not tested. **dotNetRDF 3.5.2: ✘ exceptions and torn reads in every run, 50,000 and 1 million triples** | Observed, Source |
| [TSD-135](#tsd-135-dotnetrdfs-lock-covers-its-query-and-update-processors-only-so-sparql-beside-sparql-was-isolated-in-every-run-and-each-case-that-mixed-the-graph-api-with-sparql-failed) | the dataset's lock, SPARQL beside SPARQL and beside the graph API | not specified | not tested | not tested. **dotNetRDF 3.5.2: SPARQL beside SPARQL none seen in 20 runs. ✘ each case mixing the graph API with SPARQL failed** | Observed, Source |
| [TSD-136](#tsd-136-two-graph-api-writers-corrupt-the-indexes-of-dotnetrdfs-graph-and-inmemorydataset-and-the-damage-is-still-there-after-the-writers-stop) | two writers by the graph API on a plain `Graph` or an `InMemoryDataset` | not specified | not tested | not tested. **dotNetRDF 3.5.2: ✘ exceptions and indexes that disagree with the triples in 19 or 20 of 20 runs** | Observed, Source |
| [TSD-137](#tsd-137-dotnetrdfs-threadsafegraph-threadsafetriplestore-and-threadsafetriplecollection-lock-each-call-and-not-each-batch-so-the-exceptions-stop-and-the-torn-reads-and-lost-updates-remain) | the thread-safe graph, store and collection beside a writer | not specified | not tested | not tested. **dotNetRDF 3.5.2: no exception in the graph-API cases, ✘ torn reads and lost updates in 20 of 20 runs** | Observed, Source, Documented |
| [TSD-138](#tsd-138-dotnetrdfs-dataset-lock-refuses-recursion-and-a-processor-that-fails-to-enter-it-releases-the-hold-of-the-caller) | a processor called while the caller holds the dataset's lock | not specified | not tested | not tested. **dotNetRDF 3.5.2: ✘ `LockRecursionException`, and the caller's hold is released** | Observed, Source |
| [TSD-139](#tsd-139-dotnetrdf-undoes-a-failed-command-set-but-its-earlier-operations-change-the-graph-at-once-so-a-graph-api-reader-can-see-them-before-the-undo) | a command set that fails after four operations | should be atomic | not tested | not tested. **dotNetRDF 3.5.2: ✔ undone, but its earlier operations change the graph at once** | Observed, Source |
| [TSD-140](#tsd-140-with-dotnetrdfs-in-memory-graph-and-dataset-a-lock-of-our-own-around-every-read-and-write-held-in-every-case-and-so-did-a-snapshot-swapped-at-each-commit-at-the-cost-of-a-copy-of-the-graph) | a lock of our own, or a snapshot swapped at commit | not specified | not tested | not tested. **dotNetRDF 3.5.2: none seen in 20 runs of every case with the lock. The snapshot ran one case** | Observed |
| [TSD-141](#tsd-141-a-walk-kept-among-a-sets-members-is-a-property-path-with-the-members-it-reaches-only-through-a-non-member-excluded-by-not-in-right-on-four-engines-up-to-6266-entries) | a walk kept among a set's members | not expressible by a path alone | ✔ the `NOT IN` form, costlier than the plain path from about 100 entries | ✔, costlier from about 1,200 entries. Jena ARQ 5.1.0 the same, dotNetRDF 3.5.2 near the plain path's | Observed, Documented |
| [TSD-142](#tsd-142-fuseki-62-answers-a-114-kb-query-sent-by-get-and-refuses-a-571-kb-one-with-414-answers-both-by-post-and-jenas-client-sends-a-query-longer-than-2048-characters-by-post) | a long query sent over HTTP | not specified | not tested | not tested. **Fuseki 6.2.0: 571 KB by GET refused with 414, by POST answered. Jena's client posts above 2,048 characters** | Observed, Source |
| [TSD-143](#tsd-143-rdflib-drops-an-optional-match-whose-group-is-a-sub-select-and-a-filter-on-an-outer-variable-where-the-same-optional-without-the-sub-select-matches) | an `OPTIONAL` holding a sub-select and a `FILTER` on an outer variable | a left join, the filter on the merged solution | ✘ no match | ✔ | Observed, Documented |
| [TSD-144](#tsd-144-rdflib-orders-a-basic-graph-pattern-by-the-terms-bound-before-it-starts-so-a-chain-with-a-test-on-each-node-becomes-a-cross-product-of-the-tests) | ordering a basic graph pattern with a test on each node of a chain | not specified, an engine's choice | ✘ the tests run as a cross product, cubic for three | ✔ | Observed, Source |
| [TSD-145](#tsd-145-dotnetrdf-orders-the-triple-patterns-of-a-unions-right-branch-without-joining-each-to-the-one-before-so-a-chain-there-runs-as-a-cross-product) | a chain in a `UNION`'s right branch | not specified, an engine's choice | not tested | not tested. **dotNetRDF 3.5.2: ordered without joins, 6.8 s where the left branch takes 0.003 s** | Observed, Source |
| [TSD-146](#tsd-146-dotnetrdf-takes-time-quadratic-in-the-solutions-for-a-filter-not-exists-that-names-two-outer-variables-where-minus-over-the-same-pattern-stays-near-linear) | `FILTER NOT EXISTS { ?m <p> ?b }` after a join binding both | the same solutions as `MINUS` here, since both variables are bound | not tested | not tested. **dotNetRDF 3.5.2: 11 s at 2,000 nodes where `MINUS` takes 0.07 s** | Observed |
| [TSD-147](#tsd-147-dotnetrdf-refuses-to-parse-a--inside-an-exists-that-sits-inside-brackets-in-an-expression) | `BIND(IF(EXISTS { :a :p ?x ; :q ?y }, …) AS ?d)` | a predicate-object list is a triples block like any other | not tested | not tested. **dotNetRDF 3.5.2: `RdfParseException`, unexpected end of tokens**, and parses with the list written as two patterns | Observed |
| [TSD-148](#tsd-148-a-walk-kept-among-a-sets-members-read-from-a-graph-of-only-the-links-among-them-is-right-on-three-engines-when-the-path-ends-at-a-tested-variable-and-each-shorter-spelling-fails-or-slows-on-one) | `EXISTS { GRAPH <links> { ?candidate <p>+ ?t } FILTER (?t IN (<c>)) }` over a graph of the links among members | the walk among members, since no other link is in the graph | not tested | Oxigraph 0.5.13, Jena ARQ 5.1.0 and dotNetRDF 3.5.2 right. **`<p>*` to a constant is wrong on Oxigraph for a member with no link (TSD-08), and `<p>/<p>*` takes 13 times `<p>+` on Jena** | Observed |
| [TSD-149](#tsd-149-rdflib-evaluates-p-with-one-python-call-a-step-so-a-chain-of-about-990-steps-raises-recursionerror) | `<v> <p>* ?w` over a chain of n steps | every node the path reaches, whatever n | ✗ `RecursionError` from about 990 steps at Python's default limit of 1,000 | ✔ at 5,000 steps | Observed |
| [TSD-150](#tsd-150-rdflib-does-not-give-a-filter-inside-a-graph-block-inside-not-exists-the-variables-bound-outside-the-not-exists) | `FILTER NOT EXISTS { GRAPH <g> { ?b :n ?y FILTER (?y > ?x) } }` with `?x` bound outside | the outer solution is substituted into the pattern, so the filter sees `?x` | ✗ the filter is an error, so the `NOT EXISTS` holds for every solution. Right with the filter after the `GRAPH` block | ✔ | Observed, Documented |
| [TSD-151](#tsd-151-oxigraph-0513-joins-through-a-computed-variable-as-a-cartesian-product-and-coalesce-with-a-bound-fallback-makes-it-a-keyed-join) | a `GRAPH` pattern joined to a second through a variable bound by `BIND` to `STR(?k)` | not specified, an engine's choice | not tested | not tested. **Oxigraph 0.5.13 joins through a variable bound by `BIND` to `STR`, a cast, `IF`, `STRDT` or `CONCAT` as a cartesian product, and `COALESCE` with a bound fallback makes it a keyed join.** | Observed, Source |
| [TSD-152](#tsd-152-oxigraph-0513-never-reorders-the-joins-inside-an-exists-or-not-exists-so-two-patterns-joined-inside-one-cost-their-product-for-every-outer-row) | a `FILTER NOT EXISTS` holding two patterns and a filter on an outer variable, against a `MINUS` of the inner pattern | not specified, an engine's choice | not tested | not tested. **Oxigraph 0.5.13 never reorders the joins inside an `EXISTS` or `NOT EXISTS`, so two joined patterns inside one cost their product for every outer row.** | Observed, Source |

## 6. The findings

### 6.0 The shape of an entry

Each entry has the same parts, so a reader can find what they need.

- **Context.** What we were building or testing when it came up, and why it mattered then.
- **How we found it.** The steps, in order, and the evidence each gave.
- **What the store does.** The smallest SPARQL that shows it, and the result on each store.
- **Why.** The mechanism, from the source where we read it.

---

### TSD-01. The order in which a `DELETE`/`INSERT`/`WHERE` is applied

**Evidence:** Source and Observed, on both stores. Runs R-A and R-B. **Corrected 2026-10-13**, see §7.1. **Oxigraph 0.5.12 (2026-10-20, R-H):** Documented, Source and Observed. It applies the specification's order (step 7).

**Context.** A composite aggregate's replace deletes every triple of the aggregate and inserts the new state. A cheaper form of it would put the payload in `VALUES` rows beside the sweep's rows, so each payload triple is filled once. That form is right only if the store removes every deletion before it adds any insertion, because a payload often repeats a triple the aggregate already holds, an unchanged name for example. So we needed to know how each store applies an update.

**How we found it.**

1. *Source, rdflib.* We read `rdflib/plugins/sparql/update.py`, `evalModify`, in 7.6.0. After evaluating the `WHERE` it loops `for c in list(res):` and, inside the loop, does `dg -= _fillTemplate(u.delete.triples, c)` and then `dg += _fillTemplate(u.insert.triples, c)` (and the same for each graph's quads). So it removes and adds per solution.
2. *A first probe.* The probe P1 stores one triple, then runs an update whose two solutions, written as `VALUES` rows, respectively insert and delete that triple. Under the specification the triple survives in either row order. In run R-A rdflib kept it in both orders, and we concluded that rdflib is snapshot. That conclusion was wrong.
3. *The contradiction.* In run R-B the same probe lost the triple on rdflib. A trace of the order of solutions, and then the same probe run with `PYTHONHASHSEED` fixed to each of 0 to 11, showed the result changing with the seed: lost in both orders for 6 seeds, kept in both for 4, and dependent on the row order for 2. The probe's test, which asserted "kept", failed in 2 of 3 runs with no seed set.
4. *Source again.* rdflib translates the probe's `WHERE { VALUES … }` to `Join(BGP{}, ToMultiSet(Values))`, and the join is not marked lazy. `evaluate.py`, `evalJoin`, then does `b = set(evalPart(ctx, join.p2))`. A Python `set` of solutions iterates in an order that follows the hash of each solution, and string hashes change with `PYTHONHASHSEED` per process. So the order of solutions, and with it the result of the update, can change from one process to the next.
5. *Source, Oxigraph.* In Oxigraph 0.5.11, `lib/oxigraph/src/sparql/update.rs`, `eval_delete_insert` does `prepared.execute(...).collect::<Result<Vec<_>, _>>()?` to gather every computed `DeleteInsertQuad`, then `for mutation in mutations` applies each `Delete` or `Insert` in turn. The reads happen before any write. The order inside the `Vec` is the order of solutions, deletions then insertions for each, which the probe confirms.
6. *Observed, Oxigraph.* P1 on Oxigraph loses the triple when the inserting row comes first and keeps it when the deleting row comes first, every time.
7. *Oxigraph 0.5.12, 2026-10-20.* A fresh bootstrap installed pyoxigraph 0.5.12, which the adapter's version range (`>=0.5.11,<0.6`) allowed, and the P1 tests failed on Oxigraph. P1 kept the triple in both row orders. The release notes of 0.5.12 say "SPARQL Update: apply all deletions before insertions", and in `lib/oxigraph/src/sparql/update.rs` at the tag `0.5.12`, `eval_delete_insert` still collects every mutation into a `Vec`, then loops over it twice, removing each `Delete` in the first loop and adding each `Insert` in the second. With 0.5.11 reinstalled, P1 behaved as in step 6 again.

**What the store does.**

```sparql
# stored beforehand: GRAPH <urn:g> { <urn:s> <urn:p> <urn:o> }
DELETE { GRAPH <urn:g> { ?d <urn:p> <urn:o> } }
INSERT { GRAPH <urn:g> { ?i <urn:p> <urn:o> } }
WHERE  { VALUES (?i ?d) { (<urn:s> UNDEF) (UNDEF <urn:s>) } }
```

| Store | Row order as written | Is `<urn:s> <urn:p> <urn:o>` still there? |
|---|---|---|
| specification | either | yes |
| rdflib 7.6.0 | either | depends on the process's hash seed |
| Oxigraph 0.5.11 | inserting row first | no |
| Oxigraph 0.5.11 | deleting row first | yes |
| Oxigraph 0.5.12 | either | yes |

```mermaid
sequenceDiagram
  participant W as WHERE
  participant R as rdflib evalModify
  participant G as graph
  W->>R: solutions, from a set, in hash order
  loop each solution in turn
    R->>G: remove this solution's deletions
    R->>G: add this solution's insertions
  end
  Note over R,G: insert row then delete row, the triple is lost
  Note over R,G: delete row then insert row, the triple survives
```

```mermaid
sequenceDiagram
  participant W as WHERE
  participant X as Oxigraph eval_delete_insert
  participant G as store
  W->>X: solutions, in evaluation order
  X->>X: collect every Delete and Insert into one Vec
  loop each mutation in the Vec
    X->>G: apply it
  end
  Note over X,G: the Vec keeps solution order, so the last word on a triple wins
```

To reproduce the rdflib result, run the update twelve times per row order, each time with a different `PYTHONHASHSEED`, and expect a mix of outcomes. A store that applied the specification's order would keep the triple every time.

**Why.** rdflib 7.6.0 and Oxigraph 0.5.11 do not keep the specification's two phases. rdflib interleaves per solution, and its solution order for a non-lazy join comes from a Python `set`. Oxigraph separates reading from writing, which protects the `WHERE` from the update's own changes, and 0.5.11 then applied the collected mutations in solution order rather than all deletions first. 0.5.12 applies all the deletions and then all the insertions, which is the specification's order.

Two consequences follow for a generated replace. A form that puts the whole payload in the `INSERT` template stays right on both, because every solution adds every payload triple again and the last solution restores anything an earlier one removed, and that redundancy is what TSD-02 measures. A form that carries the payload in `VALUES` rows is unsafe on rdflib 7.6.0 and Oxigraph 0.5.11, and safe on Oxigraph 0.5.12. A test of order-dependent behaviour on rdflib must fix the hash seed or sweep it.

---

### TSD-02. What filling a template once per solution costs

**Evidence:** Source and Observed, on both stores. Run R-A for the benchmark, R-B for the first measurement.

**Context.** A composite replace sweeps the root and every member of an aggregate in one `OPTIONAL` pattern, which gives one solution per stored triple, M of them. Its `INSERT` template holds the N payload triples, and none of them uses a sweep variable. So, by the definition in §4.1, the payload is filled M times before the union removes the copies. Whether a store does that literally was the question.

```sparql
DELETE { GRAPH <data> { ?s ?p ?o } … }
INSERT { GRAPH <data> { …N payload triples… } … }
WHERE  {
  … the version-row guard, one solution …
  OPTIONAL { GRAPH <data> { $root <ownedPath> ?s . ?s ?p ?o } }   # M solutions
}
```

```mermaid
flowchart TB
  G["guards<br/>1 solution"] --> J["join"]
  SW["sweep<br/>M stored triples"] --> J
  J --> SOL["M solutions"]
  SOL --> DEL["DELETE fills: M"]
  SOL --> INS["INSERT fills: M x N<br/>the whole payload each time"]
```

**How we found it.**

1. *Source, rdflib.* `evalModify`'s per-solution loop (TSD-01) calls `_fillTemplate` on the whole `INSERT` template for every solution, and `Graph.__iadd__` adds each filled triple.
2. *Observed, rdflib, R-B.* A scratch script reduced the replace to its essentials and timed it at M = N: 0.007 s at 10, 0.077 s at 100, 5.6 s at 1000. Ten times the size took about seventy times as long.
3. *Source, Oxigraph.* `eval_delete_insert` collects every filled quad into a `Vec` before applying any (TSD-01), so the M × N filled quads exist in memory at once.
4. *Observed, both, R-A.* A benchmark ran M = N from 10 to 10,000, each size in a child process capped at 8 GB.

**What the store does.**

| M = N | rdflib 7.6.0 | Oxigraph 0.5.11 |
|---|---|---|
| 10 | 0.03 s | 0.0005 s |
| 100 | 0.17 s | 0.0056 s |
| 1,000 | 9.2 s | 0.59 s |
| 3,000 | 83 s | 14.4 s |
| 10,000 | 983 s | did not finish |
| fitted growth k, 100 and up | 1.87 | 2.26 |

At 10,000 Oxigraph tried to allocate about 7 GB and failed under the cap, and an uncapped run was killed at 14 GB on a 15 GB machine. Separately, a run at 2,000 used 1.5 GB and one at 4,000 used 5.8 GB, so memory grows as the square of the size, and 10,000 would need about 36 GB. Every finished run left exactly the payload, the bystander aggregate untouched and the version row at the next sequence.

**Why.** Both stores fill the template once per solution, as the specification's definition reads. rdflib pays in time, adding the same triples again and again. Oxigraph is fast per quad but holds every filled quad at once.

A two-operation form of the replace is safe only where a failing request rolls back (TSD-06), which Oxigraph does and rdflib does not. So no single linear form fits both stores. A benchmark of this kind should fail on a wrong result and never on time or memory, and a run that does not finish is recorded with its exit status.

---

### TSD-03. What a `BIND` inside an inner group can see

**Evidence:** Observed on both stores, R-B. rdflib is also covered by tests.

**Context.** A static check tracks, for each point of a `WHERE`, which variables are bound in every solution, so it can refuse a template variable that might not be bound. Its first version let an inner group see the enclosing group's variables. A review then "fixed" the `GRAPH` block the same way. Both were wrong, and only running queries showed it (§7.2).

**How we found it.** We ran the same six queries on each store, each binding `?a` outside and computing `?b` from it inside.

**What the store does.**

| Query | rdflib | Oxigraph | Specification |
|---|---|---|---|
| `BIND(1 AS ?a) { BIND(?a + 1 AS ?b) }` | `?b` unbound | `?b` unbound | unbound |
| `BIND(1 AS ?a) GRAPH <g> { ?s ?p ?o BIND(?a + 1 AS ?b) }` | unbound | unbound | unbound |
| `BIND(1 AS ?a) OPTIONAL { BIND(?a + 1 AS ?b) }` | unbound | unbound | unbound |
| `BIND(1 AS ?a) { BIND(?a + 1 AS ?b) } UNION { BIND(5 AS ?b) }` | unbound and 5 | not run | unbound and 5 |
| `BIND(1 AS ?a) BIND(?a + 1 AS ?b)` | 2 | 2 | 2 |
| `BIND(1 AS ?a) FILTER NOT EXISTS { FILTER(?a = 1) }` | no row, so `?a` is seen | no row | no row |

Each row is one `SELECT ?a ?b WHERE { … }` over any dataset with one triple in `<g>`. Select `?a` as well as `?b`, or rdflib drops the row (TSD-10).

**Why.** The algebra of §4.2. Both stores follow it. So a nested group, an `OPTIONAL`, a `UNION` branch and a `GRAPH` block start with nothing in scope, and only `NOT EXISTS` starts from the enclosing scope.

---

### TSD-04. A graph variable bound outside an inner group

**Evidence:** Observed on both stores, R-A and R-B.

**Context.** A named-graph replace sweeps the root's graph with `OPTIONAL { GRAPH ?g { ?s ?p ?o } }`, where `?g` is bound by a `BIND` at the top of the `WHERE`. By §4.2 the inner group is evaluated on its own, so `GRAPH ?g` there ranges over every graph until the join narrows it. The result is right either way. The question was the cost, and whether a static check should refuse the form.

**How we found it.**

1. *Reasoned.* rdflib's translation of the template and of the form the check already accepted, `BIND(… AS ?g) GRAPH ?g { … }`, differ only in `LeftJoin` against `Join`. Both are `Extend[?g]` beside an independent `Graph[?g]`, so neither is cheaper by the specification.

   ```mermaid
   flowchart TB
     subgraph accepted["same group"]
       J1["Join"] --> E1["Extend ?g"]
       J1 --> G1["Graph ?g"]
     end
     subgraph template["inside OPTIONAL"]
       J2["LeftJoin"] --> E2["Extend ?g"]
       J2 --> G2["Graph ?g"]
     end
   ```

2. *Observed, rdflib, R-B.* On 50 graphs of 200 triples, both forms returned the 200 triples of the bound graph in about 10 ms, against 237 ms for `GRAPH ?g { ?s ?p ?o }` with nothing bound.
3. *Observed, both, R-A.* Probe P3 timed the `OPTIONAL` form over 100 graphs of 3,000 triples against 1 graph. The ratio was 1.1 on both stores.

To repeat the timing, load 100 graphs of 3,000 triples, then time `SELECT (COUNT(*) AS ?n) WHERE { BIND(<urn:g:0> AS ?g) OPTIONAL { GRAPH ?g { ?s ?p ?o } } }` against the same with one graph loaded, taking the best of three. A ratio near 1 means the binding is passed in.

**What the store does.** Both pass the outer binding of `?g` into the graph pattern, so they read one graph. Oxigraph stopped doing so for a left join in 0.5.13 (TSD-42). A store that followed the algebra literally would read every graph and then discard most of what it read.

**Why.** Not read for either store. The timings show both pass the left side's bindings into the right side, as an engine does when it evaluates a join lazily (rdflib has `evalLazyJoin` for that, and TSD-Q1 asks when it is used).

**Correction, 2026-10-28.** The Oxigraph half of this finding holds on 0.5.11 and 0.5.12 for a `?g` bound to a constant, which is the form the probe used. It does not hold on 0.5.13, and it never held for a `?g` computed by an expression, which is the form a generator emits (TSD-42). The result is unchanged and only the cost differs. The rdflib half was re-run for both forms and holds.

---

### TSD-05. A template quad whose graph variable is unbound

**Evidence:** Source (rdflib) and Observed, both stores, R-A and R-B.

**Context.** We tested what an unguarded write does when the caller leaves out `$root`. The graph name `?g` is computed from `$root`, so it is unbound.

**How we found it.** A test expected nothing to be written and found a new graph. A direct probe confirmed it, and probe P4 now checks both stores.

**What the store does.**

```sparql
INSERT { GRAPH ?g { <urn:s> <urn:p> <urn:o> } } WHERE { }
```

| Store | Result |
|---|---|
| specification | skipped, since the quad has an unbound variable |
| rdflib 7.6.0 | the triple is written into a new graph named by a blank node |
| Oxigraph 0.5.11 | skipped, nothing written |

Run the update on an empty `Dataset` and list `ds.graphs()` with at least one triple to see the rdflib result.

**Why.** rdflib's `evalModify` does `cg = ctx.dataset.get_context(c.get(g))` for each graph of the template (Source). With `?g` unbound, `c.get(g)` is `None`, and the observed result is a graph with a fresh blank-node name, so `get_context(None)` must create one. We did not read `get_context` itself. With parameter guards on, a missing `$root` is refused before this point. Without them, on rdflib, it leaves an orphan graph that no audit names.

**Addendum, 2026-10-31.** What this costs a form that relies on the skip. A replace whose `INSERT` blocks name their graphs by variables bound in one branch of a `UNION`, so that the sweep's solutions leave them unbound (form F2′ of TSD-65), wrote the whole `INSERT` once per sweep solution on rdflib 7.6.0. At M = 100 stored triples the quads outside the replace's own graphs went from 100 to 21,300, which is 100 solutions times the template's 213 quads, each into a fresh blank-node graph, under every one of twelve hash seeds. A form that depends on the skip therefore needs it probed, P4, beside the order, P1.

---

### TSD-06. A request whose second operation fails, and graph management

**Evidence:** Observed on both stores, R-A and R-B.

**Context.** A two-operation form of a replace is safe only if a request whose second operation fails leaves no trace of its first. SPARQL 1.1 Update says a request *should* be atomic. Probe P2 asks each store.

**How we found it.** P2 sends `INSERT DATA { … } ; <a failing operation>` and reads back. Finding a failing operation took two tries on rdflib (TSD-14).

**What the store does.**

| Store | Failing second operation | The request | The first insert |
|---|---|---|---|
| rdflib 7.6.0 | `LOAD <urn:no-such>` | fails | kept |
| Oxigraph 0.5.11 | `DROP GRAPH <urn:absent>` | fails with `RuntimeError` | rolled back |

```mermaid
sequenceDiagram
  participant C as caller
  participant S as store
  C->>S: INSERT DATA t, then a failing operation, in one request
  alt rdflib
    S-->>C: error
    Note over S: t is stored
  else Oxigraph
    S-->>C: error
    Note over S: t is not stored
  end
```

On each store, run the request and then check whether `<urn:s> <urn:p> <urn:o>` is in `<urn:g>`.

**Why.** We did not read either store's transaction code. Oxigraph applies an update inside a transaction (TSD-01's source shows `self.transaction`), which is consistent with the rollback. This is only the failure half of request atomicity. Its isolation half, what a concurrent writer sees between the two operations, needs concurrent writers.

**Other stores, from their documentation (Documented, not probed, gathered 2026-10-14).** SPARQL 1.1 Update says a request *should* be treated atomically, a recommendation the working group chose not to make a requirement ([working draft of October 2010](https://www.w3.org/TR/2010/WD-sparql11-update-20101014/), [a comment on the list](https://lists.w3.org/Archives/Public/public-rdf-dawg-comments/2011May/0012.html)). So it is each store's choice.

| Store | What its documentation says | Reading |
|---|---|---|
| Apache Jena, TDB2 | TDB2 is transactional only, with serializable transactions that cover SPARQL Update ([TDB transactions](https://jena.apache.org/documentation/tdb/tdb_transactions.html), [Jena transactions](https://jena.apache.org/documentation/txn)) | atomic per request, by inference. The documentation does not name the request as the transaction's scope |
| Amazon Neptune | a community answer says the operations of one request run as one transaction and roll back together ([Repost](https://www.repost.aws/questions/QUE09h4w48RFOW6I8RrId6SQ/are-multiple-sparl-update-queries-in-same-post-message-one-transaction)). The official page states strict isolation without that detail ([transaction semantics](https://docs.aws.amazon.com/neptune/latest/userguide/transactions.html)) | atomic per request, unconfirmed |
| Virtuoso | SPARQL updates "are generally not meant to be transactional", and the recommended mode, `log_enable(2)`, commits every operation as it is done. One mode autocommits per triple inserted or deleted ([tip](https://docs.openlinksw.com/virtuoso/virtuosotipsandtrickssparulupdatestrl), [`log_enable`](https://docs.openlinksw.com/virtuoso/fn_log_enable)) | **not atomic per request** in its recommended mode, and possibly not atomic within one operation (TSD-Q13) |

So atomicity is a property of the store and, on Virtuoso, of its configuration. A generated operation that needs two operations to commit together cannot assume it, and it must be known per deployment, not per product.

---

### TSD-07. Numeric datatypes are not kept by Oxigraph

**Evidence:** Observed on both stores, R-A and R-B.

**Context.** Sequences, epochs and positions are pinned to `xsd:long`, because `"1"^^xsd:long` and `"1"^^xsd:integer` are different RDF terms and a pattern that matches by term will not match one with the other. A parameter guard tested `DATATYPE($epoch) = xsd:long` for that reason. On Oxigraph every guarded operation wrote nothing, and probe P5 found why.

**What the store does.**

```sparql
INSERT DATA { GRAPH <urn:g> { <urn:s> <urn:p> "1"^^<http://www.w3.org/2001/XMLSchema#long> } }
SELECT (DATATYPE(?o) AS ?d) WHERE { GRAPH <urn:g> { ?s ?p ?o } }
```

| Store | Stored object's datatype | `DATATYPE(?o)` |
|---|---|---|
| rdflib 7.6.0 | `xsd:long` | `xsd:long` |
| Oxigraph 0.5.11 | `xsd:integer` | `xsd:integer` |

A guard `DATATYPE($p) = xsd:long` could therefore never pass on Oxigraph. The guard `DATATYPE($p) = DATATYPE("0"^^xsd:long)` compares the parameter with what the store makes of a constant. P5 asserts that a constant, a substituted parameter, a `VALUES` row and a stored value report one datatype on each store, and that a simple literal stays `xsd:string` in every form. Because every number on Oxigraph is an `xsd:integer`, requests and stored rows match each other there. What stays is that a pinning to `xsd:long` cannot be checked on Oxigraph.

**Why.** Not read. The observation is that Oxigraph stores an integer-derived literal as `xsd:integer`, and reports it so in every expression.

---

### TSD-08. A zero-length path from a term that is in no triple

**Evidence:** Observed on both stores, R-A and R-B. The specification's reading is ours and is not yet checked against the text.

**Context.** A sweep starts with `$root <ownedPath> ?s`, and the owned path can take zero steps, so `?s` includes the root itself. A test asked what happens when the root is in no triple of the data graph.

**What the store does.**

```sparql
# the graph <urn:g> holds only <urn:a> <urn:p> <urn:b>
SELECT ?x WHERE { GRAPH <urn:g> { <urn:lonely> <urn:p>* ?x } }
```

| Store | `?x` |
|---|---|
| rdflib 7.6.0 | `<urn:lonely>` |
| Oxigraph 0.5.11 | no rows |

A sweep that also needs `?s ?p ?o` to match is unaffected, since a term in no triple has none.

---

### TSD-09. Unicode escapes and an escaped backslash

**Evidence:** Observed on both stores, R-B. Found by a property test.

**Context.** A literal encoder escaped a backslash as `\\`. A value holding a backslash followed by `u0041` therefore became the text `"\\u0041"`. SPARQL 1.1 §19.2 says `\u` escapes are processed before the rest of the grammar.

**What the store does.**

| Query text | rdflib 7.6.0 | Oxigraph 0.5.11 |
|---|---|---|
| `"\\u0041"` | syntax error | the five characters `A` |
| `"A"` | `A` | `A` |

```mermaid
flowchart LR
  T["query text<br/>backslash backslash u0041"] --> RP["rdflib: a pre-pass over<br/>the whole text replaces<br/>backslash u0041 first"]
  RP --> RE["leaves a lone backslash<br/>before A: syntax error"]
  T --> OP["Oxigraph: escapes read<br/>inside the string token"]
  OP --> OE["escaped backslash, then u0041:<br/>the value keeps them"]
```

To see it, run `INSERT DATA { GRAPH <urn:e> { <urn:s> <urn:p> "\\u0041" } }` on each store, then read the value back. Code that writes SPARQL text must assume the stricter rdflib reading.

---

### TSD-10. A result row whose projected variables are all unbound

**Evidence:** Observed on both stores, R-A and R-B. Found while making a test of TSD-03 pass.

**What the store does.** `SELECT ?b WHERE { BIND(1 AS ?a) { BIND(?a + 1 AS ?b) } }` has one solution, with `?b` unbound. Oxigraph returns one row with `?b` empty. rdflib returns no rows. A test that counts rows on rdflib must therefore project at least one variable it knows is bound.

---

### TSD-11. `BOUND` and text substitution

**Evidence:** Observed on both stores, R-B.

**Context.** The first parameter guard was `FILTER(BOUND($root) && …)`. A caller that substitutes text writes `FILTER(BOUND(<urn:x>) && …)`.

**What the store does.** Both refuse it as a syntax error (rdflib `ParseException`, Oxigraph `SyntaxError`), as the grammar requires, since `BOUND` takes a variable. A type test such as `isIRI(<urn:x>)` parses, and `isIRI(?root)` with `?root` unbound is an error, which fails the filter. A guard that survives text substitution is therefore a type test per parameter, never `BOUND`.

---

### TSD-12. Initial bindings are visible inside inner groups on rdflib

**Evidence:** Observed on rdflib, R-B. Oxigraph not tested, since our adapter substitutes text.

**What the store does.** With `initBindings={"root": <urn:a>}`, `{ FILTER(isIRI(?root)) }` in its own inner group passes on rdflib, so the initial binding is seen inside the group. An engine that joined initial bindings in only at the end would make the guard fail every time, which would fail closed. A guard in its own group therefore works for an initial-binding caller on rdflib and for a text-substituting caller anywhere. Another engine's initial-binding API must be probed before it is relied on.

---

### TSD-13. A filter at the top of a group sees what the group's patterns bound

**Evidence:** Observed on both stores, R-B.

**Context.** The first guard was a `FILTER` at the top of the `WHERE`, whose patterns also matched `$root`.

**What the store does.**

```sparql
# <urn:a> and <urn:b> each have <urn:seq> 0 in <urn:m>, and ?root is not bound by the caller
INSERT { GRAPH <urn:m> { ?root <urn:w> true } }
WHERE  { FILTER(BOUND(?root)) GRAPH <urn:m> { ?root <urn:seq> ?s } }
```

| Form | rdflib | Oxigraph |
|---|---|---|
| `FILTER` at the top of the group | writes both `<urn:a>` and `<urn:b>` | writes both |
| `{ FILTER(…) }` as its own group | writes nothing | writes nothing |

```mermaid
flowchart TB
  subgraph top["FILTER at the top of the group"]
    P1["patterns bind ?root<br/>from the data"] --> F1["FILTER applied after,<br/>?root is bound"]
    F1 --> W1["every aggregate written"]
  end
  subgraph own["FILTER in its own group"]
    F2["inner group alone:<br/>?root unbound, FILTER fails"] --> J2["join with nothing"]
    J2 --> W2["nothing written"]
  end
```

A guard written as its own group runs once per request, where the top-level form ran once per solution and cost about 60% on a 20,000-triple sweep on rdflib.

---

### TSD-14. Graph management operations on rdflib

**Evidence:** Observed, R-A.

**What the store does.** On rdflib 7.6.0, `CREATE GRAPH` is not implemented, and `DROP GRAPH` of a graph that does not exist succeeds. On Oxigraph 0.5.11, `DROP GRAPH` of an absent graph fails, as the specification says it should without `SILENT`. A probe or a test that needs an operation to fail at run time on rdflib can use `LOAD` of a source that does not exist.

---

### TSD-15. A sub-select and the variables around it

**Evidence:** Observed on both stores, R-C. Answers TSD-Q9.

**Context.** A merge and a quarantine operation join a sub-select, `{ SELECT ?claim ... GROUP BY ?claim HAVING ... }`, to the patterns around it. A static check treats a sub-select as evaluated on its own, so it starts with nothing in scope and only its projections leave it, and it refuses an inner variable that is also used outside without being projected.

**What the store does.**

```sparql
# <urn:g2> holds three subjects, <urn:s1> to <urn:s3>
SELECT ?c WHERE { VALUES ?s { <urn:s1> } { SELECT (COUNT(*) AS ?c) WHERE { GRAPH <urn:g2> { ?s <urn:p> ?o } } } }
SELECT ?c WHERE { GRAPH <urn:g1> { { SELECT (COUNT(*) AS ?c) WHERE { ?s ?p ?o } } } }   # <urn:g1> holds two triples
```

| Query | Specification | rdflib | Oxigraph |
|---|---|---|---|
| the count with `?s` bound outside the sub-select | 3, since `?s` inside is another variable | **1**, the outer binding is let in | 3 |
| the count inside `GRAPH <urn:g1>` | 2, the sub-select reads the active graph | 2 | 2 |

**Jena ARQ 5.1.0 (R-X).** 3 and 2, as Oxigraph (TSD-56).

A sub-select that reuses an outer variable's name without projecting it therefore gives different results on the two stores. A sub-select inside a `GRAPH` block reads that graph on both.

---

### TSD-16. `MIN` and `MAX` over IRIs

**Evidence:** Observed on both stores, R-C. Answers TSD-Q6.

**Context.** A merge picks a claim's canonical owner with `MIN(?owner)` over the owners' IRIs, then compares it with each owner and writes a link from every other owner to it.

**What the store does.**

```sparql
INSERT DATA { GRAPH <urn:g> { <urn:c> <urn:p> <urn:o:2> , <urn:o:10> , <urn:o:1> } }
SELECT (MIN(?o) AS ?l) (MAX(?o) AS ?h) WHERE { GRAPH <urn:g> { <urn:c> <urn:p> ?o } }
```

| Store | `MIN` | `MAX` |
|---|---|---|
| rdflib 7.6.0 | the literal `"urn:o:1"` | the literal `"urn:o:2"` |
| Oxigraph 0.5.11 | the IRI `<urn:o:1>` | the IRI `<urn:o:2>` |

Both choose by the IRI's text, so `urn:o:10` sorts before `urn:o:2`. `IRI(MIN(STR(?o)))` gives the IRI on both. Jena ARQ 5.1.0 gives the IRIs `<urn:o:1>` and `<urn:o:2>`, as Oxigraph does (R-X, TSD-56).

A first port of the merge equalled its template, so on rdflib it wrote a plain literal as the link's object, and because an IRI is never equal to a literal, `?other != ?canonical` also held for the canonical owner, which got a link to itself. On Oxigraph it wrote IRIs and no self-link. Projecting `IRI(MIN(STR(?owner)))` gives an IRI on both, though the `MIN` itself is still different on the two stores.

---

### TSD-17. A chain of additions and subtractions

**Evidence:** Observed on Oxigraph, R-C, directly through `pyoxigraph`, and on rdflib. **Oxigraph 0.5.12 (2026-10-20, R-H):** Observed and Documented. It groups from the left. The release notes of 0.5.12 say "group operators of equal precedence from left to right".

**Context.** A gap scan compares `COUNT(DISTINCT ?seq)` with `?S - ?L + 1`. On Oxigraph every audit row for a complete stream was reported as a gap.

**What the store does.**

```sparql
SELECT (10 - 3 + 2 AS ?x) WHERE {}      SELECT (10 - 3 - 2 AS ?x) WHERE {}      SELECT (8 / 4 / 2 AS ?x) WHERE {}
```

| Query | Specification (from the left) | rdflib | Oxigraph 0.5.11 | Oxigraph 0.5.12 |
|---|---|---|---|---|
| `10 - 3 + 2` | 9 | 9 | **5**, as `10 - (3 + 2)` | 9 |
| `10 - 3 - 2` | 5 | 5 | **9**, as `10 - (3 - 2)` | 5 |
| `8 / 4 / 2` | 1 | 1 | **4**, as `8 / (4 / 2)` | 1 |
| `(10 - 3) + 2` | 9 | 9 | 9 | 9 |

The gap scan's template, written as a chain, counted wrongly on Oxigraph 0.5.11. Writing the parentheses of a nested arithmetic operand, as `(?S - ?L) + 1`, is correct on either store and on either version.

---

### TSD-18. `COUNT(DISTINCT)` over `xsd:long` and `xsd:integer` terms

**Evidence:** Observed on both stores, R-C. Answers TSD-Q10 for the counts.

**What the store does.** Three triples with the objects `"1"^^xsd:long`, `"1"^^xsd:integer` and `"2"^^xsd:long`, counted with `COUNT(DISTINCT ?o)`.

| Count | rdflib | Oxigraph |
|---|---|---|
| over the stored objects | 3 | 2, since it stores both `1`s as `xsd:integer` (TSD-07) |
| over a `VALUES` row of `"1"^^xsd:long` and `"1"^^xsd:integer` | 2 | 1 |

A gap scan that counts distinct `seq` terms therefore sees a term written with another integer type as one more on rdflib and none on Oxigraph, so a duplicate `seq` written that way is reported on rdflib only. Comparisons with `>=` and `<=` work across numeric types on both.

---

### TSD-19. The order of `GROUP_CONCAT`

**Evidence:** Observed on rdflib, R-C. Answers TSD-Q7 for the query shape of a duplicate audit.

**What the store does.** Six owners stored in a fixed order and concatenated by a duplicate audit's query, run in child processes under `PYTHONHASHSEED` 0 to 5 (12 seeds in the exploration), gave the same string every time, in the order the owners were stored. Unlike the update of TSD-01, this query does not go through a hash-ordered join. We take the order to be the store's scan order and no guarantee, and a different query shape or store could differ.

---

### TSD-20. A `FILTER` inside `NOT EXISTS` and a parameter

**Evidence:** Observed on both stores, R-C. Answers TSD-Q8.

**What the store does.** `FILTER NOT EXISTS { GRAPH <g> { ?claim <claimedBy> ?other . FILTER(?other != $owner) } }`, after a sub-select that projects `?claim`, keeps a claim held by the owner or by nobody and drops one held by someone else. The result is the same when `$owner` is put in the text and when it is an initial binding (rdflib).

### TSD-21. An empty `VALUES` block in an update

**Evidence:** Observed on both stores, rdflib 7.6.0 and Oxigraph 0.5.x.

**What the store does.** `VALUES (?a ?b) { }` as the first element of an update's `WHERE`, with a `DELETE`/`INSERT` template after it, gives no solution on Oxigraph, so nothing is written. rdflib raises an `AttributeError` while evaluating the block. It does so before it changes anything, so the store is left as it was. An append with an empty rows slot therefore writes nothing on either store, and on rdflib it raises.

---

### TSD-22. rdflib parses and translates a query's text on every call

**Evidence:** Source (rdflib 7.6.0) and Observed, R-D and R-E. A property of rdflib. Oxigraph was timed from text only.

**Context.** A test suite that validates shapes with pySHACL on rdflib took 427 s. One validation of a fixture took 13 s, and we wanted to know where.

**How we found it.**

1. `cProfile` of that one test. Under the profiler, which inflates figures two to three times, the pySHACL call took 34 s of 36 s, and 26.6 s of it was `pyparsing`, the library rdflib's SPARQL grammar is written in.
2. The profile's callers table. 937 calls of `Processor.query`, each calling `parseQuery`, and `translateQuery` another 3.9 s.
3. A probe that counted the texts: 937 calls, 30 distinct texts.
4. A prototype that translated each distinct text once. The test went from 13.2 s to 1.8 s with the same result, and the whole suite from 427 s to 128 s.

**What the store does.** The same twenty-line constraint query, run for one focus node (experiment E5).

| Way of running it | Milliseconds per run |
|---|---|
| rdflib, text each time | 20.4 |
| rdflib, prepared once with `prepareQuery` | 0.48 |
| Oxigraph, text each time (parse and run) | 0.17 |

**Why.** `rdflib/plugins/sparql/processor.py`, `SPARQLProcessor.query` (line 144). For a `str` it evaluates `translateQuery(parseQuery(strOrQuery), base, initNs)`, and for an already translated query it skips both. The grammar is `pyparsing`, in Python. We did not read Oxigraph's parser. Its figure is consistent with a compiled one.

Parsing and translating is most of what a SHACL-SPARQL validation costs on rdflib (TSD-23 says why it happens so often). This is not a property of SPARQL or of SHACL, and a different engine or validator may not have the cost.

### TSD-23. pySHACL runs a SPARQL constraint once per focus node

**Evidence:** Source (pySHACL 0.40.1) and Observed, R-D. A property of pySHACL.

**Context.** TSD-22 asked why a validation issued 937 queries.

**What the tool does.** One constraint, 40 focus nodes, a shapes graph with a single `sh:sparql` constraint: 40 calls of `Graph.query`, all with one text. We counted them by wrapping `Graph.query`.

**Why.** `pyshacl/constraints/sparql/sparql_based_constraints.py`, `_evaluate_sparql_constraint` (line 113), loops over the focus nodes. For each it calls `sparql_query_helper.py`, `pre_bind_variables` (line 280), which runs `check_invalid_sparql` (a set of regular-expression checks of the text, about 0.4 ms a call in the profile of TSD-22) and returns `$this` as an initial binding, and then `_validate_sparql_query` (line 169) calls `Graph.query(text, initBindings=...)`. The SHACL specification defines a SPARQL-based constraint by its result for one focus node, with `$this` pre-bound, and says nothing about batching. Running once per node is pySHACL's choice.

The cost of a node shape is therefore the number of its focus nodes times the cost of one run, and a shape that targets a common class has one focus node per instance of that class in the data. A rule that targeted `skos:Concept` ran 15,713 times over 21 validations. Whether Jena SHACL or another validator also runs once per node is not tested (TSD-Q14).

### TSD-24. The PREFIX block pySHACL writes changes order between validations

**Evidence:** Source (pySHACL 0.40.1) and Observed, R-D. A property of pySHACL.

**Context.** After TSD-22's cache went in, one group of tests still made 512 parses, and 511 of the texts were distinct.

**What the tool does.** pySHACL writes the constraint's `PREFIX` declarations in front of its `sh:select` text. Twelve validations of one shapes document, parsed afresh each time, wrote the same five prefixes in two different orders (nine times and three times). A text is therefore not a stable cache key.

**Why.** `pyshacl/helper/sparql_query_helper.py`, `__init__` (line 57), starts a dict with `rdf`, `rdfs` and `owl`, and adds each `sh:declare` it finds by iterating the shapes graph. `apply_prefixes` (line 200) writes the dict in that order. We did not trace why the order changes. The likely cause is that the declarations are blank nodes, whose labels differ between parses, and that the graph yields triples in the order of its indexes (Reasoned).

### TSD-25. rdflib fixes the order of a group's patterns before it knows the initial bindings

**Evidence:** Source (rdflib 7.6.0) and Observed on both stores, R-D. A property of rdflib's evaluator. Oxigraph showed no sensitivity.

**Context.** Two shape queries cost far more than the work they did. A reference-code uniqueness query took 2.0 s over 405 focus nodes, and a documentation rule spent 0.7 ms of its 1.4 ms on a single type test.

**What the store does.** A uniqueness test on nodes of one scheme, in two forms with the same solutions (experiment E2). Milliseconds per focus node, with `$this` as the focus.

```sparql
# naive: join every other node of the scheme
SELECT … WHERE { $this ex:inScheme ex:S ; ex:code ?c .
                 ?o ex:inScheme ex:S ; ex:code ?c . FILTER (?o != $this) }
# improved: look the other node up by the value, then test its scheme
SELECT … WHERE { $this ex:inScheme ex:S ; ex:code ?c .
                 FILTER EXISTS { ?o ex:code ?c . FILTER (?o != $this) FILTER EXISTS { ?o ex:inScheme ex:S } } }
```

| Nodes | rdflib naive | rdflib improved | Oxigraph naive | Oxigraph improved |
|---|---|---|---|---|
| 200 | 3.5 | 0.21 | 0.058 | 0.063 |
| 400 | 7.2 | 0.21 | 0.052 | 0.067 |
| 800 | 13.8 | 0.22 | 0.058 | 0.065 |

Doubling the nodes doubles the naive form's cost per focus node on rdflib, so its total is quadratic. Neither the improved form nor either form on Oxigraph grows. A second case (E1) types a variable bound by an earlier pattern. Its cost on rdflib grows with the number of nodes of that type, and `FILTER EXISTS` removes it.

| Schemes (400 focus nodes) | rdflib pattern | rdflib `FILTER EXISTS` | Oxigraph pattern | Oxigraph `FILTER EXISTS` |
|---|---|---|---|---|
| 16 | 0.23 | 0.21 | 0.061 | 0.062 |
| 64 | 0.61 | 0.14 | 0.038 | 0.039 |
| 256 | 2.26 | 0.14 | 0.038 | 0.039 |

**Why.** `rdflib/plugins/sparql/algebra.py`, `simplify` (line 779) calls `reorderTriples` (line 122) on each basic graph pattern when the query is translated. It sorts the patterns by `_knownTerms` (line 104), the number of variable terms not yet bound by the patterns before it. At translation `$this` is an ordinary variable, because initial bindings arrive only when the query runs, so `?s a ex:Scheme` (one unknown term) sorts before `$this ex:inScheme ?s` (two). Then `evalBGP` (`evaluate.py`, line 77) runs the patterns in that order as nested loops, and the first one scans every node of the type. `FILTER EXISTS` is evaluated for each solution of its group with that solution's values substituted (`operators.py`, `Builtin_EXISTS`, line 580), so inside it `?s` is bound and the same pattern is a lookup. The two forms mean the same by the specification, which defines `EXISTS` by substitution (SPARQL 1.1 Query §8.1, and the evaluation of `EXISTS` in §18.6).

SPARQL does not fix the order in which an engine matches the patterns of a group. Oxigraph, which showed no difference, orders them itself. We did not read its planner. That its naive forms are already fast is Observed. The rewrite is harmless elsewhere, since it means the same, but on an optimising engine it bought nothing we measured.

### TSD-26. A chain of three or more groups is joined by evaluating the later ones whole

**Evidence:** Source (rdflib 7.6.0) and Observed, R-D. A property of rdflib's evaluator. Not measured on Oxigraph.

**Context.** A parent-code query joined `?parent skos:notation ?parentCode` after a `UNION` group, and cost as much as the uniqueness join of TSD-25 although it never named another node of the scheme.

**What the store does.** A two-part group passes the left side's bindings into the right side. A group of three or more parts does not. Counting `Graph.triples` lookups over 300 `ex:has` edges:

| Query | Lookups | Scans with an unbound subject |
|---|---|---|
| `ex:root ex:has ?a . ?a ex:name ?n . ?n ex:kind ?k` (one pattern) | 601 | 0 |
| `ex:root ex:has ?a . { ?a ex:name ?n . ?n ex:kind ?k }` (two parts) | 601 | 0 |
| `ex:root ex:has ?a . { ?a ex:name ?n } { ?n ex:kind ?k }` (three parts) | 302 | 1 |

**Why.** `algebra.py`, `analyse` (line 792) marks a `Join` lazy only when none of its operands is itself a join. `evaluate.py`, `evalJoin` (line 156) then either pushes the left side's bindings into the right (`evalLazyJoin`, line 141) or evaluates the right side whole into a set and hash-joins (`_join`). A chain of three parts is left-deep, so its outer join has a join for an operand and is not lazy. Evaluating an operand whole is cheaper than one lookup per left row when the left side is large. It is expensive when the left side is one row, as it is for every constraint query, because `$this` is pre-bound: the operand's whole extent (here, every notation of the scheme) is built for each focus node.

What this does not explain. Moving the identity lookup of a pair-enumerating query, which we label W8, ahead of its pair enumeration took that query from 67 ms to 32 ms, and by this mechanism the join stays non-lazy either way. We did not isolate why it helped (TSD-Q15). TSD-Q1 asks about the order of a lazy join's solutions, which this finding does not answer.

### TSD-27. A `FILTER` is applied after its group's patterns, and rdflib does not move it earlier

**Evidence:** Source (rdflib 7.6.0) and Observed on both stores, R-D. The scope is the specification's (§4.3). The cost is the evaluator's.

**Context.** A slot-overlap query put three cheap guards (every variant has a condition, every condition is an interval condition, no variant has two) in the group that then enumerates candidate points. It took 266 ms per slot.

**What the store does.** Guards that reject 90% of the focus nodes, in the group of an enumeration or in a group of their own (experiment E3). Milliseconds per focus node, 200 focus nodes.

| Values per node | rdflib same group | rdflib own group | Oxigraph same group | Oxigraph own group |
|---|---|---|---|---|
| 10 | 9.6 | 0.51 | 0.090 | 0.069 |
| 20 | 38.4 | 1.4 | 0.103 | 0.072 |
| 30 | 81.9 | 3.5 | 0.127 | 0.099 |

On two real slot queries the gain was 266 ms to 132 ms for overlap and 119 ms to 82 ms for coverage, smaller than the synthetic gain, which rejects 90% of the nodes. The gain follows the share of focus nodes the guards reject, so it is large only when they reject most.

**Why.** A `FILTER` applies to the whole group it is written in (§4.3). rdflib wraps the whole group in one `Filter` node (`algebra.py`, `translateGroupGraphPattern`, around line 343), and `evalFilter` (`evaluate.py`, line 208) tests each solution of `evalPart(ctx, part.p)`, so every solution is built before any guard runs. In the synthetic case a guard in its own group is the left operand of a lazy join (TSD-26), so a node it rejects never reaches the right operand. We did not establish that every real query meets that condition, and the real gain is smaller. Oxigraph orders filters itself, and its two forms differ by 1.3 to 1.5 times.

The sub-group is exactly equivalent when the guards read only variables the sub-group binds, so the change is safe to make and to check by replaying recorded validations.

### TSD-28. Presence and absence tests: the forms differ little

**Evidence:** Observed on both stores, R-D. Not explained from source.

**Context.** A documentation rule counted English notes with `OPTIONAL`, `GROUP BY` and `HAVING (COUNT(DISTINCT ?n) < 1)`. We asked whether another form was cheaper.

**What the store does.** The three forms, over 600 focus nodes with a note on five in six, in milliseconds per focus node. Only rdflib was timed, since Oxigraph rejects the `GROUP BY` form when the adapter substitutes `$this`.

| Form | rdflib |
|---|---|
| `OPTIONAL`, `GROUP BY`, `HAVING (COUNT(DISTINCT ?n) < 1)` | 0.178 |
| `OPTIONAL`, `FILTER (!BOUND(?n))` | 0.130 |
| `FILTER NOT EXISTS` | 0.126 |

Experiment E4 compares the last two on both stores: 1.0 to 1.2 times on rdflib and 1.1 to 1.2 times on Oxigraph, which is noise. On a real fixture the first form cost 1.19 ms and `FILTER NOT EXISTS` 0.85 ms (29% less). Turning two pure existence patterns of another query into `FILTER EXISTS` saved 12%.

### TSD-29. Two parses of one document never give equal triple sets

**Evidence:** Observed, R-D. Not a store property. A parser mints blank nodes (the RDF 1.1 Turtle and N-Triples specifications scope blank-node labels to a document), so this holds for any parser.

**Context.** A test fixture of seven Turtle files was parsed afresh for each of twenty tests. Two tests that validated the same unchanged fixture never shared a validation, although the validation cache keys on a graph's content.

**What happens.** The fixture has 768 blank-node terms. Two parses compared as sets differ, and they are isomorphic. A copy of one parse (`Graph() + graph`) keeps the labels, so two copies compare equal as sets. A cache keyed on triple content cannot hit across parses. Building a fixture once and giving each test a copy cost 0.14 s against 0.28 s to parse.

### TSD-30. A query's undeclared prefixes resolve from the data graph's bindings

**Evidence:** Source (rdflib 7.6.0) and Observed, R-D. A property of rdflib.

**Context.** The first version of the translation cache of TSD-22 keyed on all of a graph's namespace bindings, and missed: 1,258 parses for 94 distinct texts in one test file.

**What the store does.** `g.query("SELECT ?s WHERE { ?s ex:p ?o }")` on a graph with `ex` bound gives its rows, and without the binding raises `Unknown namespace prefix : ex`.

**Why.** `rdflib/graph.py`, `Graph.query` (line 1716): `initNs = initNs or dict(self.namespaces())`. So a translation depends on the text and on the graph's bindings for the prefixes the text uses and does not declare. A prefix the text declares itself wins over the graph's. A cache key therefore holds the text, the base and the bindings of the undeclared prefixes the text uses, and replaying a recorded validation needs the data graph's bindings restored. Whether Oxigraph has a fallback was not tested.

### TSD-31. pySHACL copies the data graph on every validation unless told not to

**Evidence:** Source (pySHACL 0.40.1) and Observed, R-D. A property of pySHACL.

**What the tool does.** `validate(..., inplace=False)` (`pyshacl/entrypoints.py`, line 40) clones the data graph (`rdfutil/load.py`, `clone_graph`). In a profile of 24 validations of a 5,000 to 14,000 triple graph, the clones took 2.2 s, about 0.09 s each. That is a fixed cost per validation that grows with the size of the data, about 9% of a validation in that profile. `inplace=True` would remove it, and pySHACL then may change the graph (inference, rules). Whether that is safe with graphs shared between tests is TSD-Q16.

### TSD-32. A constant `FILTER` whose value is false is dropped by rdflib

**Evidence:** Source (rdflib 7.6.0) and Observed on both stores, R-D. A defect in rdflib. Oxigraph is correct.

**Context.** A benchmark's test of its own pass criterion used `FILTER (false)` for a deliberately wrong query, and the check did not fail.

**What the store does.** Rows returned by `SELECT ?s WHERE { ?s ex:p ?o FILTER (<constant>) }` over two triples.

| Constant | rdflib | Oxigraph | Correct |
|---|---|---|---|
| `false`, `0`, `""`, `0.0` | 2 | 0 | 0 |
| `true`, `1`, `"x"` | 2 | 2 | 2 |
| `!true`, `1 = 2`, `true && false`, `false || false` | 0 | 0 | 0 |

The same drop occurs inside a `UNION` branch and a sub-group, and it inverts `EXISTS` and `NOT EXISTS`: `FILTER NOT EXISTS { ?s ex:p ?x FILTER (false) }` returns 0 rows on rdflib where 2 are correct.

**Why.** `rdflib/plugins/sparql/algebra.py`, `collectAndRemoveFilters` (line 278) returns `and_(*filters)`, which for one filter is that filter itself (`operators.py`, `and_`, line 975). `translateGroupGraphPattern` then tests `if filters:` and builds the `Filter` node only when that is true. A lone constant whose Python truth value is false (`Literal(False)`, `Literal(0)`, `Literal("")`) fails the test, and the algebra has no `Filter` node. A compound expression is an object that is always true, which is why `true && false` works.

Because rdflib ignores a lone constant false filter, a probe that must fail on any engine should break a triple pattern instead.

### TSD-33. On Oxigraph, `COUNT(*)` over a statically false filter returns no row

**Evidence:** Observed, R-D. Not explained from source. A probable defect in Oxigraph 0.5.11.

**What the store does.** `SELECT (COUNT(*) AS ?n) WHERE { ?s ex:p ?o FILTER (<constant>) }`.

| Filter | rdflib | Oxigraph | Correct |
|---|---|---|---|
| `FILTER (1 = 2)`, a pattern that matches nothing, `FILTER (?o = ex:zz)` | one row, `n = 0` | one row, `n = 0` | one row, `n = 0` |
| `FILTER (false)` | one row, `n = 2` (TSD-32) | no row | one row, `n = 0` |
| `FILTER (true && false)` | one row, `n = 0` | no row | one row, `n = 0` |

An aggregate query without `GROUP BY` always has exactly one solution (SPARQL 1.1 Query §11, Aggregates), so no row is wrong. It happens when the engine can decide the filter is false before it runs, and not when it has to evaluate it. A caller that reads the first row of such a `COUNT` should expect none. The mechanism is open (TSD-Q17).

### TSD-34. rdflib evaluates a `FILTER NOT EXISTS` in a `GRAPH` block against the wrong graph for some solutions

**Evidence:** Source (rdflib 7.6.0) and Observed on both stores, R-F and R-G. A defect in rdflib. Oxigraph is correct. We first put this down to initial bindings, which this finding corrects. Reported upstream as [RDFLib/rdflib#3585](https://github.com/RDFLib/rdflib/issues/3585). The Why was corrected 2026-10-20 (§7.5).

**Context.** A read of the members of a version over a long chain is slow on rdflib. A form with the nearest-checkpoint test moved into a sub-select took 0.15 s where the original took about 100 s, but its result kept members that a later version had dropped. We took the cause to be rdflib ignoring `initBindings` inside the sub-select, and recorded that as the reason the form was not used.

**How we found it.**

1. *Initial bindings in a sub-select.* We ran `SELECT ?m WHERE { GRAPH <g> { { SELECT ?m WHERE { $v <p> ?m } } } }` with `v` as an initial binding on rdflib and as text on Oxigraph, and variants with the variable projected, unprojected, under `LIMIT`, under an aggregate, and inside `FILTER NOT EXISTS { SELECT ... }`. Every variant applied the value on both stores. The first cause was wrong.
2. *The members query.* We rebuilt the sub-select form on a six version chain. rdflib kept a dropped member and Oxigraph did not, with the checkpoint test in the sub-select. Moving the drop test into a sub-select instead gave the right answer on both. Replacing the sub-select by a pattern that returns the same rows also gave the right answer.
3. *Bisecting.* Cutting the query down, the wrong answer needed all of a sub-select, a `UNION` and a `FILTER NOT EXISTS` with no `GRAPH` of its own, in one `GRAPH` block. Dropping any one gave the right answer.
4. *The seed.* The same query gave a different answer in different runs. Sweeping `PYTHONHASHSEED` over 32 child processes gave the wrong answer for 13 seeds and the right one for 19, with a constant in place of the parameter, and 15 and 17 with the parameter. So a parameter plays no part.
5. *The graph.* We traced the `NOT EXISTS` body. For the wrong solution its context's graph was the `Dataset` and not the named graph, so the body, which has no `GRAPH`, searched the default graph and found nothing.
6. *The line.* Replacing the two lines of `evalGraph` that reset the graph with `pass` gave the right answer for all 8 seeds we tried, where the stock code gave the wrong answer for 6 of them. **Corrected 2026-10-20 (R-G):** it gives the right answer on all 32 seeds, but it is not a fix. It breaks a `FILTER EXISTS` outside the block on every seed (Why).

**What the store does.** Data in `<g>` is a chain `v3 prev v2 prev v1` where `v1` has members `a` and `b`, `v2` drops `a` and adds `c`. The members of `v3` are `b` and `c`.

```sparql
SELECT ?m WHERE { GRAPH <g> {
  { SELECT ?cp WHERE { ?cp <cp> ?t } }
  <v3> <prev>* ?w . ?w <prev>* ?cp .
  { ?w <has> ?m } UNION { ?w <adds> ?m }
  FILTER NOT EXISTS { ?x <drops> ?m ; <prev> ?z . ?z <prev>* ?w . <v3> <prev>* ?x }
} }
```

| Form | rdflib, over 32 seeds | Oxigraph | Correct |
|---|---|---|---|
| as written, constant `<v3>` | `b c` for 19 seeds, `a b c` for 13 | `b c` | `b c` |
| as written, `$v` as an initial binding (text on Oxigraph) | `b c` for 17, `a b c` for 15 | `b c` | `b c` |
| the sub-select replaced by `?cp <cp> ?t .` | `b c` for all 32 | `b c` | `b c` |
| the sub-select kept, no `UNION` (`?w <has> ?m`) | `b` for every seed we tried | `b` | `b` |

**Jena ARQ 5.1.0 (R-X, 2026-10-27).** The query as written, with a constant `<v3>`, gives `b c` and the control with the sub-select replaced gives `b c`, as TSD-53 recorded. Jena evaluates each in one run with no hash seed, so there is no sweep to make. The defect is rdflib's alone among the three engines. Whether Fuseki over TDB2 shows it is TSD-Q19's remainder.

**Why.** *Corrected 2026-10-20 (R-G, §7.5). The first text had `evalGraph` reset the graph after it yields a solution, and took step 6's change for the fix.* `rdflib/plugins/sparql/evaluate.py`, `evalGraph` (line 220), evaluates the block's pattern in a context whose graph is the named graph. Before it yields each solution it sets `x.ctx.graph = prev_graph` (lines 242 and 251), the enclosing graph. `Builtin_EXISTS` (`operators.py`, line 580) is the only code that reads a solution's own context. It thaws that context and evaluates the body in it. The reset makes an `EXISTS` outside the block read the enclosing graph, and for the solution being yielded it does.

A solution's `ctx` is the context object it was made in, and solutions made without a new binding scope share one, so the reset also reaches solutions the block has not yet produced. `evalFilter` (line 208) evaluates a filter inside the block on each solution as the generator produces it. Once the first solution has left the block, the shared context's graph is the dataset, which here reads the default graph (`default_union` is false), so the next `NOT EXISTS` body finds nothing and keeps the member.

Which solution comes first decides how many are affected. A sub-select joined to a `UNION` is a non-lazy join (`evalJoin`, line 156), whose right side is built in a Python `set`, so the order follows the hash seed (TSD-01). `Dataset` is created with `default_union` false. A body that has a `GRAPH` of its own does not depend on the context's graph, and putting one in the body gave the right answer for all 32 seeds. We did not isolate why the sub-select matters and the `UNION` alone does not (TSD-Q19). A plain `FILTER EXISTS` is affected too. `GRAPH <g1> { { SELECT ?o WHERE { ?a <p> ?o } LIMIT 1 } { ?s <p> ?o } UNION { ?s <r> ?o } FILTER EXISTS { ?s <q> ?x } }` gave 15 different wrong answers over 32 seeds and the right one for none, both adding and dropping rows.

**The fix (R-G).** Removing the reset (step 6) is not one. It gives the right answer inside the block, and the wrong one on every seed for an `EXISTS` outside it, after `GRAPH <iri>`, after `GRAPH ?g` and after a nested `GRAPH`. Yielding `FrozenBindings(ctx, x.items())`, a new solution on `evalGraph`'s own context, whose graph is already the enclosing one, mutates no shared context and was right in every case on every seed. With that change, rdflib's own SPARQL, W3C, dataset and conjunctive-graph tests at `main` `62bf240` give the same result as without it, with the same W3C outcomes test by test. None of them covers the defect. It reproduces on 7.6.0, on `main` (7.7.0a0, `62bf240`) and on `next` (8.0.0a0, `0fdac39`), and [RDFLib/rdflib#3585](https://github.com/RDFLib/rdflib/issues/3585) reports it with a standalone harness of these cases and proposes the change.

**What this means for a workaround.**

- Initial bindings inside a sub-select work on both stores. The form with the sub-select is still not usable on rdflib.
- **Added 2026-10-20.** The sub-select form with a `GRAPH` inside each `NOT EXISTS` body is right. It read every version of 24 random histories (checkpoint every 2, 3 and 4 versions, stray adds) as a reference model gives, on rdflib under 16 hash seeds in child processes and on Oxigraph. The read of version 100 of a set of 500 took 1.28 s on rdflib, where the form without a sub-select took 98.6 s, and 0.005 s on Oxigraph, where it took 1.7 s.
- The read without a sub-select showed no wrong answer in any history we built, on 192 runs over 16 seeds. Its two `NOT EXISTS` bodies depend on solution variables, so it is the one form where the defect could change an outcome.
- A fast form on rdflib should put a `GRAPH` inside each `FILTER [NOT] EXISTS` body, or avoid a sub-select beside a `UNION` in one `GRAPH` block, and be tested on a sweep of hash seeds against a reference model.
- A test of a `FILTER [NOT] EXISTS` inside `GRAPH` on rdflib must sweep seeds in child processes. One run in the test process measures luck.

**Which queries can show the defect.** A scan of the rendered text of the update operations we generate found many with a `FILTER NOT EXISTS` with no `GRAPH` of its own inside a `GRAPH` block, and none with a `FILTER EXISTS`. For most of them the body mentions only `$root`, one value in every solution of the block, and the solutions of a row block do share one context on rdflib. We counted the contexts of the yielded solutions with a row of three heads and three current versions. One replace yielded three solutions in one context, and an append yielded three in each of three. The `OPTIONAL` that reads the head does it, so a sub-select is not needed for the sharing (the sub-select's own part stays open, TSD-Q19).

A write guard of that kind still cannot be wrong, for a reason that does not depend on how many solutions share a context. `evalGraph` resets the context's graph only when a solution leaves the block (wording corrected 2026-10-20, §7.5), and a body that mentions only `$root` gives the same answer for every solution. If the first is dropped nothing is yielded and nothing is reset. If the first is kept, all are kept, and the wrong graph keeps what the right graph keeps. The defect can only keep a solution wrongly after another was kept rightly, which needs a body that depends on a solution variable. Our test on 28 such operations used a tombstoned row, three heads and three current versions, 16 seeds in child processes and Oxigraph once, with a live row as the control. The same sweep still passes when the `GRAPH` is taken out of a template, so only a text scan guards against that.

The read with bodies that depend on solution variables passed a sweep of 192 random histories (checkpoint every 2, 3 and 4 versions, 16 seeds) and a nine version history with stray adds on the text that had no `GRAPH`. In that read the solutions did not share a context. We put the `GRAPH` in anyway, so that no rule has an exception and a later rdflib cannot expose the defect.

### TSD-35. A literal as the graph of a `GRAPH` block is refused by Oxigraph and parsed by rdflib

**Evidence:** Observed on both stores, 2026-10-21.

**What the store does.** A caller that binds a graph parameter to a literal, for example `GRAPH "g" { ... }` after substitution, gives a text the SPARQL 1.1 grammar refuses, since a `GRAPH` block takes a variable or an IRI (`VarOrIri`). Oxigraph refuses it as a syntax error when it parses the update. rdflib parses it, the block matches no graph, and the update writes nothing. A guarded write that is given a literal for a graph writes nothing on both stores, by different routes, so the outcome a test asserts is the same. A test that expects the request to be accepted and do nothing holds on rdflib only.

### TSD-36. A bound object does not give the seek a bound subject gives

**Evidence:** Observed on Oxigraph 0.5.13, run R-I, 2026-10-24 and repeated 2026-10-27, probing a posting-cost benchmark. Not tested on rdflib, so it is a hypothesis there.

**Context.** The benchmark's checkpointed reads find the latest checkpoint of an account at or before a read point, then fold the postings after it. Partitioning the postings into a graph per period made the fold flat in the history, after which this lookup was the only term still growing. It rose from 0.04 ms at 2 closes an account to 1.06 ms at 200, so it grew with the number of closes and so with time.

**How we found it.** Three forms of the same lookup were timed against the same store, at 1,000, 20,000 and 100,000 events, which is 2, 40 and 200 closes for each account. All three returned the same balance. The median of 40 runs is reported.

| Form | What is bound | 2 closes | 40 closes | 200 closes |
|---|---|---|---|---|
| A | the account, as an object, with `FILTER(?pos <= p)`, `ORDER BY DESC(?pos)` and `LIMIT 1` | 0.040 ms | 0.224 ms | 1.059 ms |
| B | the account and the exact position, both as objects | 0.032 ms | 0.114 ms | 0.485 ms |
| C | the checkpoint itself, as the subject | 0.020 ms | 0.020 ms | 0.023 ms |

**What the store does.** Form B binds every term that identifies the row and still grows linearly in the account's checkpoints, at about half of form A's cost. Removing the sort and the filter therefore accounts for half of the cost and the scan for the other half. Only form C, which names the subject, is flat.

```sparql
# B, both objects bound, still scans the account's checkpoints
SELECT ?b WHERE { ?c ex:account <urn:acct:a0> ; ex:position 100000 ; ex:balance ?b }
# C, the subject bound, seeks
SELECT ?b WHERE { <urn:checkpoint:100000:a0> ex:balance ?b }
```

**Why.** The planner picks one pattern as the entry point and joins the rest to it. With `?c` unbound it enters on a predicate-object match, here `ex:account <urn:acct:a0>`, which yields every checkpoint of that account, and tests each against the remaining patterns. Binding the position does not make the planner enter there, so the selectivity of the second pattern is not used. We read the behaviour from the timings rather than from the planner, so the mechanism is inferred and the measurement is not.

### TSD-37. Oxigraph refuses an IRI with two fragment separators and rdflib accepts it

**Evidence:** Observed on both stores, 2026-10-24, loading a corpus of 270 ontology documents into Oxigraph for an index. 269 of 270 documents loaded. The exception was one Turtle file of test data.

**What the store does.** That file's subjects concatenate two absolute IRIs, each with its own `#`, for example `http://example.org/ns#http://example.org/examples/Contract#acceptingParty` (the shape of the IRIs, with the host names replaced). A second `#` is not a legal IRI code point, so Oxigraph refuses the document outright with a syntax error naming the line and column, and loads none of it. rdflib parses the same document and returns 190 triples, with the malformed text as the subject IRI. Loading the file with `pyoxigraph.Store().load(path=..., format=RdfFormat.TURTLE)` raises `SyntaxError`, and `rdflib.Graph().parse(..., format="turtle")` returns the 190 triples.

### TSD-38. Oxigraph's read-only open costs a fraction of a read-write open, and a query over the whole corpus is sub-millisecond

**Evidence:** Measured 2026-10-24 on macOS (Darwin 27, Apple silicon), pyoxigraph 0.5.13, for an index of ontology documents. The store held the corpus in a named graph per document plus a synthetic index graph of 16,800 quads, 72,832 quads and 23.7 MB on disk in total, built in 1.17s.

**What the store does.** `Store(path)` opens read-write in 141 ms cold and about 32 ms warm, because RocksDB recovers its write-ahead log and may compact. `Store.read_only(path)` opens in 23.8 ms, repeatably, doing neither. Queries themselves are then far cheaper than either open: a property-path traversal two hops out took 0.1 ms, a two-tag conjunctive lookup 0.3 ms, a `CONTAINS` filter over every `rdfs:label` in every graph 0.6 ms, and a `GROUP BY` histogram over 16,800 quads 0.9 ms. A whole process, counting interpreter start, importing pyoxigraph, opening read-only and running a query, costs 50 ms end to end. To repeat it, build a store with the corpus, then time `pyoxigraph.Store.read_only(path)` against `pyoxigraph.Store(path)` and the queries above. The open is a fixed cost and the queries are not, so the result may change at ten times the quads.

### TSD-39. One Oxigraph bulk load per document fragments the store past a default open-file limit

**Evidence:** Observed 2026-10-25 on macOS, pyoxigraph 0.5.13, building an index of ontology documents. A build failed with `Too many open files` on an SST file numbered above 2,300. Reproduced at `ulimit -n 256`.

**What the store does.** Each `Store.bulk_load` call writes SST files of its own and ingests them, and `Store.optimize()` does not merge them back. Loading 270 small documents with one `bulk_load` each left 1,016 SST files after compaction. A query, or a `Store.read_only` open, has to open them, so it exceeds macOS's default soft limit of 256 open files. Parsing each document with `pyoxigraph.parse` and writing all of them in one `bulk_extend` leaves 9 files, takes the same 2.1 seconds, and gives an identical graph: 56,032 quads and 5,173 blank nodes, none shared across documents, with `rename_blank_nodes=True` keeping each document's blank nodes its own as a per-document load did. The build passed where the limit was 1,048,576 and failed in a terminal where it was 256, so a tool that opens many files must be tested at the default limit and not only in an agent's shell. To reproduce it, run `ulimit -n 256`, bulk load each of the documents separately into one store, then query it.

### TSD-40. A zero-or-more property path's cost changed between Oxigraph 0.5.11 and 0.5.13

**Evidence:** Observed on Oxigraph 0.5.11 and 0.5.13, run R-I, 2026-10-27, measuring a posting-cost benchmark's subtree fold. Not tested on rdflib.

**Context.** The benchmark's committed figures were taken on 0.5.13 on 2026-10-24. Repeating the run on 2026-10-27, in a checkout whose environment had 0.5.11, read one root's subtree in 148.93 ms where the record said 43.89 ms, and another's in 127.52 ms where the record said 0.95 ms. The figures looked irreproducible, and the engine version was the only difference.

**How we found it.** Three forms of the same fold over one root's subtree, 56 accounts and 10,063 postings, on one store, each returning the identical sum and count. The two forms that do not use a path are the controls.

| Form | 0.5.11 | 0.5.13 |
|---|---|---|
| `?acc ex:partOf* <root>`, the subtree reached by a path | 178.88 ms | **73.74 ms** |
| the 56 accounts enumerated in a `VALUES` block | 73.92 ms | 73.34 ms |
| `ex:partOf/ex:partOf` and `ex:partOf` in a `UNION`, the depth written out | 147.27 ms | 147.40 ms |

**What the store does.** The path form is 2.4 times faster on 0.5.13, where neither control moves. On 0.5.13 the path costs what enumerating the same accounts costs, so the path is no longer the expensive part. Writing the depth out as a `UNION` of fixed-length paths is twice the cost of either on both versions, so it is not an optimization.

**Why.** We did not read Oxigraph's source for this. The controls hold the machine, the data and the query shape fixed, so the change is in how the engine evaluates `*`, and the mechanism is inferred rather than observed. A cost measured for a property path is therefore a cost for one patch version and not for the engine, and enumerating the accounts is the stable choice, since it measured the same on both versions.

### TSD-41. An aggregate over an expression that errors on one row of a group is unbound on Oxigraph and skips the row on rdflib

**Evidence:** Source and Observed, run R-J, on rdflib 7.6.0 and Oxigraph 0.5.11 and 0.5.13, 2026-10-27. The specification text is SPARQL 1.1 Query §18.5.1, read from the W3C Recommendation. Oxigraph's source is `lib/spareval/src/eval.rs` at v0.5.13, read on GitHub. Answers TSD-Q20. Corrected 2026-10-27, see §7.6, since the first version of this entry blamed the `UNION` and the nested sub-selects. Retitled 2026-10-27 from "A `GROUP_CONCAT` over a `UNION` of nested aggregate sub-selects drops one group's contribution on Oxigraph", since the minimal reproducer needs no `UNION` and no sub-select, so the aggregate over an expression that errors is the better characterisation.

**Context.** Generated SPARQL had run on rdflib alone, with no engine abstraction. Giving it one, so that a conformance task could run it on Oxigraph too, surfaced one disagreement in a suite of 126 tests, not a defect in the new wrapper: the wrapper's round-trip of every other binding in every other test matched rdflib exactly. The test checked a query that builds a string with `GROUP_CONCAT` over the rows of a record, one row per condition, and it failed every run on Oxigraph.

**How we found it.** In order.

1. Running the whole suite on Oxigraph gave one failure, every time. Running the one generated query, for a profile with two conditions over four records, on both engines gave the same `decision` for every record and a different `closures` for one. That record relies on the closure through one condition alone, so one of its two condition rows carries a closure and the other none. rdflib named it. Oxigraph left `closures` unbound.
2. Each condition's branch alone, in the outer aggregate, agreed on both engines. So did both branches' rows with the outer aggregate removed. The rows were identical, so the disagreement was in the outer `GROUP_CONCAT`, not in the sub-selects, the `UNION` or the idiom that produces them.
3. Dropping `DISTINCT`, then `STR`, still disagreed. Wrapping the argument in `COALESCE(STR(?relied), "")` agreed.
4. The same disagreement without a `UNION`, a sub-select or a `GROUP BY`, in one pattern: `VALUES ?x { <urn:a> UNDEF }`. The same for `SUM`, `AVG`, `MIN`, `MAX`, and for `COUNT` over an expression, but not for `COUNT(?x)`, `COUNT(*)` or `SAMPLE`.
5. Reading each engine's aggregate code (below).

**What the store does.** The smallest query, over a solution with `?x` bound and one without.

```sparql
SELECT (GROUP_CONCAT(STR(?x)) AS ?g) WHERE { VALUES ?x { <urn:a> UNDEF } }
```

| Aggregate over `<urn:a>` and an unbound `?x` | Specification (§18.5.1) | rdflib 7.6.0 | Oxigraph 0.5.11 and 0.5.13 |
|---|---|---|---|
| `GROUP_CONCAT(STR(?x))`, with or without `DISTINCT`, and `GROUP_CONCAT(?x)` | an error, so `?g` is unbound | ✘ `"urn:a"`, the row is skipped | ✔ unbound |
| `SUM(?x)`, `AVG(?x)` over `1` and an unbound | an error | ✘ `1` | ✔ unbound |
| `MIN(?x)`, `MAX(?x)` over `1` and an unbound | `MIN` unbound. `MAX` unbound or `1`, since §15.1 orders no value lowest and the text does not say whether an error element is no value (TSD-43) | `1` | unbound |
| `COUNT(STR(?x))` | `1`, since `Count` removes errors | ✘ `2`, it counts the error | ✘ unbound |
| `COUNT(?x)`, `COUNT(*)`, `SAMPLE(?x)` | `1`, `2`, any bound value | ✔ | ✔ |
| `GROUP_CONCAT(COALESCE(STR(?x), ""))` | `"urn:a "` or `" urn:a"`, by the order of the group | ✔ | ✔ |
| `GROUP_CONCAT(STR(?x))` over an empty group | `""` | ✔ | ✔ |

In the generated query the group is a record's rows, one per condition. A condition that did not rely on a closure leaves `?closure` unbound, and a record that relied through one condition has one row with a closure and one without. Oxigraph turns that mix into an unbound `?closures`. A record whose rows all rely, or none does, agrees on both engines. The generated query's `UNION`, nesting and the idiom that leaves a variable unbound only produce the unbound row. `COUNT(DISTINCT ?x)` and `SAMPLE` are safe on both. A `GROUP_CONCAT(DISTINCT COALESCE(STR(?x), ""))` also agrees, but puts the empty element at either end by the group's order, which differs between engines, and needs a trim. A string built instead from one coalesced `SUM` flag per distinct member, in IRI order, with no `GROUP_CONCAT`, returned the same strings on both engines.

**Why.** The specification defines an aggregate over `Flatten(M)`, a multiset of lists in which `ListEval` keeps an error, and says "`ListEval((unbound), μ) = (error)`" (§18.5.1). `Count` removes the error elements before counting. `Sum` and `GroupConcat` do not. `GroupConcat(S, sep) = CONCAT(S0, sep, ...)` over a sequence with an error element is an error, and an aggregate whose value is an error leaves its variable unbound in the row. So the specification gives unbound for `GROUP_CONCAT` and `SUM`, and Oxigraph follows it. Its `AccumulatorWrapper::Expression` and `DistinctExpression` (`eval.rs`, `accumulate`) set the accumulator to `None` the first time the argument's evaluator returns `None`, which is an error or an unbound value, and `finish` then returns no value. That is the poisoning the specification asks for in `GROUP_CONCAT`, `SUM` and `AVG`. It is also applied to `COUNT` over an expression that is not a plain variable (`CountAccumulator` is built inside the same wrapper, while `COUNT(?x)` takes the `CountInternal` path that skips a missing value), where the specification says to remove the error. That one is a departure from the specification on Oxigraph's side.

rdflib's `GroupConcat.update` (`rdflib/plugins/sparql/aggregates.py`) catches the unbound value as an `NotBoundError` value and returns without appending, with the comment "skip UNDEF". `Sum`, `Average`, `Minimum` and `Maximum` skip it the same way, and `Counter` counts it when the expression is not a bare variable. A different error, such as division by zero, is appended as its message (`GROUP_CONCAT(STR(?x/0))` gives `"divide by 0"`). So rdflib's `GROUP_CONCAT` and `SUM` are the lenient departure, and its `COUNT(STR(?x))` over-counts. Corrected 2026-10-27 by TSD-43: `MIN` unbound is what the specification gives on either reading, so rdflib's skip departs and Oxigraph conforms. `MAX` is the open one, and Jena ARQ answers as Oxigraph does.

The first version of this entry guessed that the order of `GROUP_CONCAT` (TSD-19) or the idiom that leaves a variable unbound made the engines take different paths through the `UNION`. That was wrong. Neither the order nor the `UNION` matters, and the rows the two engines feed to the aggregate are identical.

A query written to run on rdflib may rely on its leniency without knowing. A possible upstream report, not filed: Oxigraph's `COUNT(expr)` over an erroring expression returns an unbound value where §18.5.1.2 says to count the rest. Jena ARQ 5.1.0 counts the rest (TSD-43). TSD-43 works through every aggregate and four remedies, and shows that the coalesce this entry first recommended changes the meaning of `SUM` and `AVG`.

---

### TSD-42. Oxigraph reads every graph for a `GRAPH ?g` whose `?g` is bound outside, a computed name on every version and a constant one inside an `OPTIONAL` from 0.5.13

**Evidence:** Observed. The constant forms on Oxigraph 0.5.11, 0.5.12 and 0.5.13, run R-K, 2026-10-27, restated with a store-probe benchmark on those versions and on rdflib 7.6.0, run R-S, and on Apache Jena ARQ 5.1.0, run R-W, the same day. The computed forms and the generated replace on Oxigraph 0.5.11 to 0.5.13 and rdflib 7.6.0, run R-M, and on Jena 5.1.0 and RDF4J 6.1.0, run R-N, 2026-10-28. Found twice, on 2026-10-27 and 2026-10-28, and first recorded as two findings, of which TSD-45 now points here. The mechanism is not read from source (TSD-Q24).

**Context.** Raising the pyoxigraph lock to 0.5.13, the floor TSD-40 set, made probe P3 fail. P3 is TSD-04's measure, `OPTIONAL { GRAPH ?g { ?s ?p ?o } }` with `?g` bound outside, timed over 100 graphs of 3,000 triples against 1 graph, and its ratio rose from about 1 to between 68 and 98 against a bound of 8. The first question was whether the failure was 0.5.13's or the probe's form. The second, once the first was answered, was whether a generator's updates pay for it.

**How we found it.**

1. *Observed, R-K, R-S and R-W.* Four forms with a constant `?g`, each counting the 3,000 triples of one graph, timed over 100 graphs against 1, best of five, on each version.

| Form | 0.5.11 | 0.5.12 | 0.5.13 |
|---|---|---|---|
| `BIND(<g> AS ?g) OPTIONAL { GRAPH ?g { ?s ?p ?o } }` | 1.0 | 1.0 | **73 to 78** |
| `VALUES ?g { <g> } OPTIONAL { GRAPH ?g { ?s ?p ?o } }` | 1.0 | 1.0 | **73 to 78** |
| `BIND(<g> AS ?g) GRAPH ?g { ?s ?p ?o }`, a join | 1.0 | 1.0 | 1.0 |
| `GRAPH <g> { ?s ?p ?o }`, a constant | 1.0 | 1.0 | 1.0 |

The store-probe benchmark reproduces the table in run R-S (macOS arm64, best of five, 100 graphs of 3,000 triples against 1). Its ratios are a hypothesis about one machine, and the rdflib column is new evidence. rdflib 7.6.0 reads the one graph under every form, with ratios between 1.4 and 2.5 that come from a larger dataset and not from a scan, since the constant form, which cannot scan, has the highest.

| Form | rdflib 7.6.0 | 0.5.11 | 0.5.12 | 0.5.13 |
|---|---|---|---|---|
| bind-optional | 1.4 to 1.7 | 1.0 | 1.0 | **79** |
| values-optional | 1.4 | 1.0 | 1.0 | **82** |
| join | 1.8 | 1.0 | 1.0 | 1.0 |
| constant | 2.4 to 2.5 | 1.0 | 1.0 | 1.0 |

Jena ARQ 5.1.0 in run R-W (one run, 100 graphs of 3,000 triples against 1, best of five, the JVM with its full compiler). Each cell is the ratio, with the one-graph and the 100-graph time in milliseconds. The times include the pipe to the JVM and the JSON answer, so they say nothing about Jena's speed against the in-process engines.

| Form | Jena ARQ 5.1.0 |
|---|---|
| bind-optional | 1.0 (7.7 to 7.3 ms) |
| values-optional | 1.0 (6.7 to 6.4 ms) |
| join | 1.0 (5.4 to 5.2 ms) |
| constant | 0.8 (4.6 to 3.7 ms) |

*Observed, R-M, the probe's own ratio.* Three runs of P3's own ratio in a scratch environment per version. 0.5.11 gave 1.0, 1.8 and 1.0, 0.5.12 gave about 1, and 0.5.13 gave 98.5, 81.8 and 84.7. The engine version alone moved the ratio.

2. *Observed, R-M.* The probe's query and its neighbours, `COUNT(*)` over 100 graphs of 3,000 triples against 1 graph, the best of three, the ratio of the two. The count is 3,000 in every cell, so the result is right. `computed` is `IRI(CONCAT("urn:g:", ENCODE_FOR_URI(STR("0")), ""))`, the shape of a generated graph name.

   | Form | 0.5.11 | 0.5.12 | 0.5.13 |
   |---|---|---|---|
   | constant `BIND(<g0> AS ?g) OPTIONAL { GRAPH ?g { … } }` (the probe) | 1.0 | 1.1 | **75** |
   | constant `VALUES ?g { <g0> } OPTIONAL { GRAPH ?g { … } }` | 1.0 | 1.0 | **45** |
   | constant `BIND`, one group, no `OPTIONAL` | 0.9 | 1.0 | 1.0 |
   | constant `VALUES`, one group, no `OPTIONAL` | 1.0 | 1.0 | 1.0 |
   | **computed** `BIND(… AS ?g) OPTIONAL { GRAPH ?g { … } }` (what a generator emits) | **51** | **65** | **67** |
   | **computed** `BIND`, one group, no `OPTIONAL` | **99** | **91** | **85** |
   | `GRAPH <g0> { … }`, a constant | 1.3 | 1.0 | 1.1 |
   | `GRAPH ?g { … }`, nothing bound (the scan, for scale) | 80 | 109 | 82 |

   rdflib 7.6.0 gives 1.0 to 1.3 for both the constant and the computed `OPTIONAL` form.
3. *Observed, R-M.* A generated named-graph replace, guards off, run on a store holding the root's graph and ballast aggregates of 100 triples each, the best of three replaces, with the graph name computed in the query (`query`, the default) and supplied by the caller (`caller`).

   | Quads in other graphs | 0.5.11 query / caller (ms) | 0.5.12 query / caller (ms) | 0.5.13 query / caller (ms) | rdflib query / caller (ms) |
   |---|---|---|---|---|
   | 0 | 1.0 / 0.9 | 0.9 / 0.8 | 1.4 / 1.0 | 32 / 27 |
   | 10,000 | 6.6 / 0.8 | 7.9 / 1.4 | 6.0 / 0.9 | 30 / 24 |
   | 100,000 | 67 / 1.0 | 64 / 1.5 | 90 / 1.4 | 48 / 26 |
   | 1,000,000 | 700 / 0.9 | 687 / 1.0 | 707 / 0.9 | not run |
   | 3,000,000 | 2,176 / 1.1 | 2,029 / 1.5 | 1,861 / 1.5 | not run |

4. *Observed, R-N.* The same forms and the same generated replace, rendered by the Python benchmark and run unchanged on Jena's in-memory dataset, Jena's in-memory TDB2 store and RDF4J's `MemoryStore`. Every form read one graph, and the unbound scan read all of them.

   | Form (ratio of 100 graphs to 1) | Jena in-memory | Jena TDB2 | RDF4J |
   |---|---|---|---|
   | constant `BIND`, `OPTIONAL` | 1.0 | 1.5 | 1.6 |
   | constant `VALUES`, `OPTIONAL` | 1.2 | 1.0 | 1.0 |
   | **computed `BIND`, `OPTIONAL`** (the generated form) | **1.8** | **0.9** | **1.3** |
   | computed `BIND`, one group | 0.5 | 1.1 | 1.2 |
   | constant graph in the text | 1.6 | 1.1 | 1.0 |
   | nothing bound (the scan, for scale) | 16.5 | 84.6 | 48.3 |

   The generated replace, `query` against `caller`, took 3 to 8 ms on all three stores at 0, 10,000, 100,000 and 1,000,000 quads in other graphs (for example 3.8 and 3.6 ms on Jena in-memory, 4.1 and 4.8 ms on Jena TDB2, and 3.3 and 2.9 ms on RDF4J, at 1,000,000). These figures are from the run with a 10 GB heap. With a 4 GB heap for each measurement, in its own JVM, only Jena's in-memory TDB2 store at 1,000,000 quads did not finish, and every other row agreed. The first attempt measured every store in one JVM at 4 GB and lost every store after the first to run out of memory, since a JVM does not get that heap back, so the benchmark now runs each measurement in a child JVM with its own cap.

**What the store does.**

- **Oxigraph never passes a graph name computed by an expression into a `GRAPH ?g`,** in an `OPTIONAL` or in the same group, on any of the three versions. It reads every graph and joins afterwards. About 0.7 ms per 1,000 quads in other graphs, and the generated replace pays it.
- **A constant `?g` is passed in on 0.5.11 and 0.5.12 by an `OPTIONAL` as by the same group,** and on 0.5.13 only by the same group. 0.5.13 stopped passing a constant bound by `BIND` or `VALUES` into the right side of an `OPTIONAL`. That is the change TSD-04's probe caught. It does not touch the generated replace, which was already scanning.
- **Jena (both stores) and RDF4J pass a computed name in,** and the generated replace is flat in the size of the dataset on all three (step 4). Of the stores measured, Oxigraph is the only one that does not.
- **A constant graph name in the query text is read as one graph on all three Oxigraph versions,** which is what the caller-named form renders once the name is substituted.
- **rdflib passes the binding in for both,** and the generated replace is flat within the spread of its runs, 25 to 50 ms from no ballast to 100,000 quads, for `query` and `caller` alike. The benchmark's three runs of it order the two namings differently, so the 30 to 48 ms between 0 and 100,000 quads in step 3's table is noise. Jena ARQ in run R-W reads one graph under the four constant forms too, so the constant form's departure is one release's.
- **On Oxigraph, every named-graph replace and tombstone under the default `query` naming costs time in the size of the whole dataset,** whatever the version: 6 ms at 10,000 quads in other graphs, 65 to 90 ms at 100,000, 0.7 s at 1,000,000. The caller-named form is flat at about 1 ms at every size. A form that names its data graph by a bound constant, and a scan whose `VALUES` sits in the same group, are not affected. The other generated forms were not run.
- **The cost of the computed form is a property of the store, and four engines have been measured.** Oxigraph scans, and rdflib, Jena and RDF4J do not, so the computed form is portable in cost across the stores measured except Oxigraph, and not across all stores. The caller-named form was no slower than the computed form on any of them, within the spread of a run (step 3 and step 4), so it bounds the cost from below. Jena on disk, Fuseki over HTTP, RDF4J's `NativeStore`, GraphDB, Virtuoso and Neptune were not measured (TSD-Q25).
- The benchmark on 0.5.13 on 2026-10-28 gave 51 ms (`query`) and 0.6 ms (`caller`) at 100,000 quads, and 717 ms and 0.4 ms at 1,000,000.
- **The constant form's departure is reported** as [oxigraph/oxigraph#2008](https://github.com/oxigraph/oxigraph/issues/2008). The computed form, which no Oxigraph version passes in, is not yet in that report (TSD-Q24). A release that restores the constant form shows as a ratio near 1 in both benchmarks (TSD-Q22). A cost is a hypothesis across patch versions of one engine (TSD-40).

**Why.** Not read. A constant `BIND` is most likely folded into the pattern by the optimizer, which a function call cannot be, and 0.5.13 changed how an `OPTIONAL`'s right side is optimized. The Oxigraph changelog that we fetched lists no 0.5.12 or 0.5.13 entry, and the Python binding does not expose a query plan, so this is a hypothesis. It may be the same change that made TSD-40's path faster.

TSD-04's Oxigraph half was true of a constant `?g` only, and the probe tested that form. A generator that computes `?g` from `$root` never met it on Oxigraph, so the probe measured a form the generator does not emit. The result of such a replace is right, and only its cost differs.

### TSD-43. What an aggregate does with a row that has no value or errors, for every aggregate, and what each remedy does

**Evidence:** Source, Observed and Documented, run R-L, on rdflib 7.6.0, Oxigraph 0.5.13 and Apache Jena ARQ 5.1.0, 2026-10-27. Jena's column was re-run as an executed suite, run R-X, and the specification text of `Min` and `Max` was read again in the SPARQL 1.1 Recommendation and the SPARQL 1.2 working draft, run R-Y. The specification text is SPARQL 1.1 Query §15.1 and §18.5.1, read from the W3C Recommendation. rdflib's source is `rdflib/plugins/sparql/aggregates.py` and `evaluate.py` at 7.6.0, read locally. Oxigraph's accumulators are as TSD-41 read them at v0.5.13, and Jena's source was not read, so its column is Observed only. Extends TSD-41, which probed five aggregates in one row state on two engines. Narrows TSD-Q21.

**Context.** TSD-41 led to a rule that says to coalesce the argument of an aggregate. That was challenged as not worked through for every aggregate and scenario, since a coalesce changes what the group means. This entry sets out every aggregate against every row state, says what the specification prescribes in each cell, and probes each remedy on each engine, so a rule can be derived from the evidence.

**How we found it.** In order.

1. Read §18.5.1 and §15.1 again for each set function. The result is the specification table below.
2. Wrote one data state per row state and one query per aggregate. A group is the subjects of `?s a <urn:T>` with `OPTIONAL { ?s <urn:p> ?x }`, which is how a generated query leaves a variable unbound. Every query also projects a constant, because rdflib drops a result row whose projected variables are all unbound (TSD-10), which would otherwise make an unbound aggregate look like no row.
3. Ran the 13 aggregates over the seven states on rdflib and Oxigraph through a Python wrapper, and on Jena ARQ 5.1.0 through a single-file Java program. 91 cells per engine.
4. Added the remedies, 252 more queries over the same states (36 forms), and nine queries over three groups where one group has no value.
5. Read the aggregate classes of rdflib for each result that differs from the specification.

The run is pinned for rdflib, Oxigraph and Jena in a test suite. Jena's column was first recorded from a one-off runner and is now executed by the suite through the Java harness, and all 352 cells came out as recorded. A conformance run of the suite (R-X) passed 55 tests, with the Jena package's own, and every cell is as recorded for each of the three engines, so Jena's column above is executed and not only recorded.

**What the store does.** The states. `all bound` is two rows with `?x` 1 and 2. `one unbound` adds a third row with no `?x`. `one IRI` and `one blank node` add a third row whose `?x` is `<urn:a>` or a blank node. `all unbound` is two rows with no `?x`. `empty` is no row and no `GROUP BY`. `empty, grouped` is no row with `GROUP BY ?s`. The aggregate is over `?x`, or over `STR(?x)` where the row says `expr`, which errors for an unbound variable and for a blank node and not for an IRI. `GROUP_CONCAT` uses the separator `" "` and its elements are sorted before they are compared, since their order is the engine's. `unbound` is a row whose aggregate has no value, `none` is no row. `a member` is any value of the group, which is all `SAMPLE` promises.

What SPARQL 1.1 prescribes, by subsection.

| Aggregate | all bound | one unbound | one IRI | one blank node | all unbound | empty | empty, grouped |
|---|---|---|---|---|---|---|---|
| `COUNT(?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `none` |
| `COUNT(expr)` | `2` | `2` | `3` | `2` | `0` | `0` | `none` |
| `COUNT(*)` | `2` | `3` | `3` | `3` | `2` | `0` | `none` |
| `COUNT(DISTINCT ?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `none` |
| `COUNT(DISTINCT expr)` | `2` | `2` | `3` | `2` | `0` | `0` | `none` |
| `SUM` | `3` | `unbound` | `unbound` | `unbound` | `unbound` | `0` | `none` |
| `AVG` | `1.5 dec` | `unbound` | `unbound` | `unbound` | `0` | `0` | `none` |
| `MIN` | `1` | `unbound` | `<urn:a>` | `_:b` | `unbound` | `unbound` | `none` |
| `MAX` | `2` | `2 or unbound` | `2` | `2` | `unbound` | `unbound` | `none` |
| `SAMPLE` | `a member` | `a member or unbound` | `a member` | `a member` | `unbound` | `unbound` | `none` |
| `GROUP_CONCAT(expr)` | `1 2` | `unbound` | `1 2 urn:a` | `unbound` | `unbound` | `""` | `none` |
| `GROUP_CONCAT(?x)` | `unbound or 1 2` | `unbound` | `unbound or 1 2 urn:a` | `unbound` | `unbound` | `""` | `none` |
| `GROUP_CONCAT(DISTINCT expr)` | `1 2` | `unbound` | `1 2 urn:a` | `unbound` | `unbound` | `""` | `none` |

Reading of the table. `COUNT` removes error elements before it counts (§18.5.1.2), so a row whose argument is unbound or errors is not counted, and `COUNT(*)` counts rows and never looks at an argument. `Sum` is an error when any element is (§18.5.1.3, `op:numeric-add` of an error). `Avg` is `0` when `Count` is 0 and `Sum / Count` otherwise (§18.5.1.4), so over an all-unbound group the first clause gives `0` and over a group with one unbound row `Sum` gives an error. `Min` and `Max` order the flattened values, and the Recommendation orders "no value assigned to the variable or expression in this solution" lowest, then blank nodes, IRIs and literals (§15.1). Read that way a no-value element sorts first, so `Min` is that element and the aggregate is unbound, and `Max` skips it and gives `2`. Read as the other aggregates read an error, `Max` is unbound too. The text does not say which, so the `Max` cell allows both. Read again (R-Y), §18.5.1.5 and §18.5.1.6 define `Min` and `Max` as the first element of `Flatten(M)` ordered by `ORDER BY ASC` and `DESC`, `Min({})` and `Max({})` are errors, and §15.1 puts "no value assigned to the variable or expression in this solution" lowest. §18.5.1.2 says "remove error elements" for `Count`, which implies that `Flatten(M)` can hold error elements, and nothing says what `ORDER BY` does with one that is an error and not a missing value. The SPARQL 1.2 working draft (§18.6.1.6, fetched 2026-10-27) words `Max` through a list ordered by `ORDER BY DESC` in the same way and adds no rule for an error element. So the text supports `2` only if an error element counts as "no value", and supports unbound if an error element is an error as for `Sum`. The cell stays open and the specification does not decide it. A probe pins what the engines do, `2` on rdflib and unbound on Oxigraph and Jena. `Min({})` and `Max({})` are errors (§18.5.1.5, §18.5.1.6), so unbound. `Sample` is any element of `Flatten(M)` (§18.5.1.8), which may include the error, so the `one unbound` cell allows both, and `Sample({})` is an error. `GroupConcat` is `CONCAT` over the sequence (§18.5.1.7) and `CONCAT` accepts string literals (§17.4.3.12), so an error element is an error and read strictly a bare `?x` of numbers or an IRI is a type error too, which engines treat differently, so those cells allow both. An empty group without `GROUP BY` is the one group of `Group((1), Ω)` (§18.2.4.1), so `COUNT` is 0 and `SUM` is 0. With `GROUP BY` there is no group, so no row. `STR` of a blank node is an error (§17.4.2.5 defines it for literals and IRIs only).

What each engine returned. A cross marks a departure from the table above.

**rdflib 7.6.0**

| Aggregate | all bound | one unbound | one IRI | one blank node | all unbound | empty | empty, grouped |
|---|---|---|---|---|---|---|---|
| `COUNT(?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `a row ✘` |
| `COUNT(expr)` | `2` | `3 ✘` | `3` | `3 ✘` | `2 ✘` | `0` | `a row ✘` |
| `COUNT(*)` | `2` | `3` | `3` | `3` | `2` | `0` | `a row ✘` |
| `COUNT(DISTINCT ?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `a row ✘` |
| `COUNT(DISTINCT expr)` | `2` | `3 ✘` | `3` | `3 ✘` | `2 ✘` | `0` | `a row ✘` |
| `SUM` | `3` | `3 ✘` | `raises ✘` | `raises ✘` | `0 ✘` | `0` | `a row ✘` |
| `AVG` | `1.5 dec` | `1.5 dec ✘` | `1.5 dec ✘` | `1.5 dec ✘` | `0` | `0` | `a row ✘` |
| `MIN` | `1` | `1 ✘` | `urn:a ✘` | `_:b` | `unbound` | `unbound` | `a row ✘` |
| `MAX` | `2` | `2` | `2` | `2` | `unbound` | `unbound` | `a row ✘` |
| `SAMPLE` | `a member` | `a member` | `a member` | `a member` | `unbound` | `unbound` | `a row ✘` |
| `GROUP_CONCAT(expr)` | `1 2` | `1 2 ✘` | `1 2 urn:a` | `1 2 _:b ✘` | ` ✘` | `""` | `a row ✘` |
| `GROUP_CONCAT(?x)` | `1 2` | `1 2 ✘` | `1 2 urn:a` | `1 2 _:b ✘` | ` ✘` | `""` | `a row ✘` |
| `GROUP_CONCAT(DISTINCT expr)` | `1 2` | `1 2 ✘` | `1 2 urn:a` | `1 2 _:b ✘` | ` ✘` | `""` | `a row ✘` |

54 of 91 cells conform.

**Oxigraph 0.5.13**

| Aggregate | all bound | one unbound | one IRI | one blank node | all unbound | empty | empty, grouped |
|---|---|---|---|---|---|---|---|
| `COUNT(?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `none` |
| `COUNT(expr)` | `2` | `unbound ✘` | `3` | `unbound ✘` | `unbound ✘` | `0` | `none` |
| `COUNT(*)` | `2` | `3` | `3` | `3` | `2` | `0` | `none` |
| `COUNT(DISTINCT ?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `none` |
| `COUNT(DISTINCT expr)` | `2` | `unbound ✘` | `3` | `unbound ✘` | `unbound ✘` | `0` | `none` |
| `SUM` | `3` | `unbound` | `unbound` | `unbound` | `unbound` | `0` | `none` |
| `AVG` | `1.5 dec` | `unbound` | `unbound` | `unbound` | `unbound ✘` | `0` | `none` |
| `MIN` | `1` | `unbound` | `<urn:a>` | `_:b` | `unbound` | `unbound` | `none` |
| `MAX` | `2` | `unbound` | `2` | `2` | `unbound` | `unbound` | `none` |
| `SAMPLE` | `a member` | `a member` | `a member` | `a member` | `unbound` | `unbound` | `none` |
| `GROUP_CONCAT(expr)` | `1 2` | `unbound` | `1 2 urn:a` | `unbound` | `unbound` | `""` | `none` |
| `GROUP_CONCAT(?x)` | `unbound` | `unbound` | `unbound` | `unbound` | `unbound` | `""` | `none` |
| `GROUP_CONCAT(DISTINCT expr)` | `1 2` | `unbound` | `1 2 urn:a` | `unbound` | `unbound` | `""` | `none` |

84 of 91 cells conform.

**Jena ARQ 5.1.0**

| Aggregate | all bound | one unbound | one IRI | one blank node | all unbound | empty | empty, grouped |
|---|---|---|---|---|---|---|---|
| `COUNT(?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `none` |
| `COUNT(expr)` | `2` | `2` | `3` | `3 ✘` | `0` | `0` | `none` |
| `COUNT(*)` | `2` | `3` | `3` | `3` | `2` | `0` | `none` |
| `COUNT(DISTINCT ?x)` | `2` | `2` | `3` | `3` | `0` | `0` | `none` |
| `COUNT(DISTINCT expr)` | `2` | `2` | `3` | `3 ✘` | `0` | `0` | `none` |
| `SUM` | `3` | `unbound` | `unbound` | `unbound` | `unbound` | `0` | `none` |
| `AVG` | `1.5 dec` | `unbound` | `unbound` | `unbound` | `unbound ✘` | `0` | `none` |
| `MIN` | `1` | `unbound` | `<urn:a>` | `_:b` | `unbound` | `unbound` | `none` |
| `MAX` | `2` | `unbound` | `2` | `2` | `unbound` | `unbound` | `none` |
| `SAMPLE` | `a member` | `a member` | `a member` | `a member` | `unbound` | `unbound` | `none` |
| `GROUP_CONCAT(expr)` | `1 2` | `unbound` | `1 2 urn:a` | `1 2 _:b ✘` | `unbound` | `""` | `none` |
| `GROUP_CONCAT(?x)` | `1 2` | `unbound` | `1 2 urn:a` | `1 2 _:b ✘` | `unbound` | `""` | `none` |
| `GROUP_CONCAT(DISTINCT expr)` | `1 2` | `unbound` | `1 2 urn:a` | `1 2 _:b ✘` | `unbound` | `unbound ✘` | `none` |

84 of 91 cells conform.

One departure is about a function and not an aggregate. rdflib and Jena return the label for `STR` of a blank node, where the specification has an error, which is the cause of the crosses in the `one blank node` column of the `expr` rows for them. That column tests `STR`.

Oxigraph's `COUNT(expr)` is reported upstream as [oxigraph/oxigraph#2009](https://github.com/oxigraph/oxigraph/issues/2009), fixed by the merged [oxigraph/oxigraph#2025](https://github.com/oxigraph/oxigraph/pull/2025), commit 96e22c9, after 0.5.13 and not in a release by 2026-11-12. A source build of that commit, in memory, gives 1 for `COUNT(STR(?x))`, `COUNT(DISTINCT STR(?x))` and `COUNT(LCASE(STR(?x)))` over one bound and one unbound row, where 0.5.13 gives unbound. The report as filed expected 1 for `COUNT(?x + 0)` over `<urn:a>` and an unbound row, which is wrong, since `<urn:a> + 0` is a type error too and the count is 0, as the fixed build gives. Over numeric rows the fixed build gives 1. The other departures below are not filed. They are Oxigraph's `AVG` over an all-unbound group, Jena's `AVG` over the same, Jena's `STR` of a blank node, rdflib's `STR` of a blank node, rdflib skipping or counting error rows, rdflib's `SUM` over an IRI raising, and rdflib's grouped query over no rows. Jena's `GROUP_CONCAT(DISTINCT)` over an empty group is already reported upstream as apache/jena#4240, with a fix proposed in #4243, and rdflib's grouped query over no rows has an open pull request, RDFLib/rdflib#3498.

Summary of the aggregate departures.

| Engine | Departure |
|---|---|
| rdflib | skips an unbound or erroring row for `SUM`, `AVG`, `MIN`, `GROUP_CONCAT`, where the specification gives an error. Counts it for `COUNT(expr)`. Over an all-unbound group gives `0` for `SUM` and `""` for `GROUP_CONCAT`. `SUM` over an IRI or a blank node raises (the query fails with an `AttributeError`), `AVG` over them skips them. Returns one row for a grouped query over no rows. `MIN` over IRIs returns a plain literal (TSD-16). Gives `Max` `2` over a group with an unbound row, which the ordering reading allows |
| Oxigraph | `COUNT(expr)` and `COUNT(DISTINCT expr)` are unbound when any row errors, where §18.5.1.2 removes it. `AVG` over an all-unbound group is unbound where §18.5.1.4's first clause gives `0`. Bare `GROUP_CONCAT(?x)` of numbers is unbound, which is the strict reading. Unbound `Max` over a group with an unbound row is one of the two readings. Otherwise conforms |
| Jena ARQ | `COUNT(expr)` removes the row as §18.5.1.2 asks. `AVG` over an all-unbound group is unbound as Oxigraph's. `GROUP_CONCAT(DISTINCT expr)` over an empty group is unbound where the specification gives `""`. `STR` of a blank node gives its label. Unbound `Max` as Oxigraph. Otherwise conforms |

Remedies. Each form is probed on every state. A slash separates the results of rdflib, Oxigraph and Jena where they differ, and one value means they agree. Only the states that mean something for a remedy are discussed in the text.

| Remedy | Result on the four aggregates that matter |
|---|---|
| (a) `FILTER(BOUND(?x))` in the group | Gives the same answer on all three engines in the states `all bound`, `one unbound`, `all unbound` and `empty` for every aggregate except bare `GROUP_CONCAT(?x)` of numbers (unbound on Oxigraph, the strict reading) and `GROUP_CONCAT(DISTINCT ...)` over an empty group (unbound on Jena). It does not remove a row that is bound and of the wrong type, so `SUM` over an IRI is still an error (unbound on Oxigraph and Jena, a raise on rdflib). A `FILTER(isNumeric(?x))` does remove it, and `SUM`, `AVG`, `MIN` and `MAX` then agree on every engine in every state. The filter removes the row from `COUNT(*)` as well (3 becomes 2). It also removes a subject whose rows all go, so under `GROUP BY ?s` a group with no value is absent from the result and not a group with `SUM` 0 |
| (b) coalesce to the neutral element | `SUM(COALESCE(?x, 0))` agrees on all three engines wherever the values are numbers and equals the filtered sum, so it cannot tell a missing weight from a zero. `AVG(COALESCE(?x, 0))` gives `1` over 1, 2 and a missing row where the filter gives `1.5`, so it changes the denominator. `MAX(COALESCE(?x, 0))` is right only where 0 is below every value. `MIN` has no neutral element. `GROUP_CONCAT(COALESCE(STR(?x), ''))` gives ` 1 2`, an empty element and a stray separator, on every engine (an all-unbound group gives a single space), `SUM(COALESCE(?x, 0))` over an IRI is still an error. `COUNT(COALESCE(STR(?x), ''))` counts the missing row, so it agrees on all three engines and is `COUNT(*)` |
| (c) detect with `COUNT(*) - COUNT(?x)` | The number of rows with no value agrees on all three engines in every state (0, 1, 0, 0, 2, 0). `COUNT(*) - COUNT(STR(?x))` does not, since `COUNT(expr)` differs (TSD-41, above). `IF(COUNT(?x) = COUNT(*), SUM(COALESCE(?x, 0)), 1/0)` is the sum when no row is missing and unbound otherwise, on all three engines, and `0` for an empty group. It propagates the unknown where a coalesce would hide it. It does not catch a bound value of the wrong type |
| (d) a sub-select per row | Computing `?v` with `BIND(?x + 0 AS ?v)` or `BIND(STR(?x) AS ?v)` in a sub-select and aggregating `?v` outside is the bare aggregate again, since `?v` is unbound on the row. Oxigraph and Jena are unbound where the group has a missing row, and rdflib skips it. A `FILTER(BOUND(?v))` outside the sub-select is remedy (a) |

Three groups at once, `GROUP BY ?s`, one with two values, one with none and one with one value. Bare `SUM` is 3, then `0` on rdflib and unbound on Oxigraph and Jena, then 5. The filtered `SUM` is 3 and 5 with no row for the group with no value, on all three engines. `SUM(COALESCE(?x, 0))` is 3, 0, 5 on all three. The detecting `IF` is 3, unbound, 5 on all three. `AVG(COALESCE(?x, 0))` is 1.5, 0, 5 on all three.

**Why.** Specification and source.

- Oxigraph follows §18.5.1 as TSD-41 describes, through `AccumulatorWrapper` setting its accumulator to `None` on the first argument that evaluates to nothing. That gives unbound for `SUM`, `AVG`, `MIN`, `MAX`, `GROUP_CONCAT` and the departures above for `COUNT(expr)`. Its `AVG` over an all-unbound group takes the same path, so it does not reach §18.5.1.4's first clause.
- rdflib's `Sum.update` catches `NotBoundError` and passes ("skip UNDEF") and does not catch `SPARQLTypeError`, which is what an IRI raises from `numeric()`. The error surfaces as an `AttributeError` from the result object, because the evaluator's generator fails inside `SPARQLResult`. `Average.update` catches both and skips. `Extremum.update` catches both and skips ("skip UNDEF or BNode => SPARQLTypeError"), and `set_value` wraps the value in `Literal`, which is why `MIN` over an IRI is a plain literal (TSD-16). `Counter.update` skips a `NotBoundError` and counts any other error, so `COUNT(STR(?x))` counts the row. `evalAggregateJoin` ends with "there were no matches" and yields one empty row whether or not there is a `GROUP BY`, so a grouped query over no rows returns a row.
- Jena's `GROUP_CONCAT(DISTINCT)` over an empty group, and `STR` of a blank node, are observed and not explained.

No single rule fits every aggregate. A row with no value can mean "not a member of the group" (filter), "contributes the neutral element" (coalesce), or "the answer is unknown" (detect and propagate), and each aggregate has the choices the table shows. A coalesce is correct only where the aggregate has a neutral element and the meaning is that absence contributes nothing. `FILTER(BOUND(?x))` removes a group as well as a row. `COUNT(?x)` over a bare variable and `COUNT(*)` agree on all three engines and are the safe pair for detection, while `COUNT(expr)` is not portable, since each engine differs from the others (rdflib counts the row, Oxigraph is unbound, Jena removes the row, which §18.5.1.2 asks for). A grouped query over no rows returns a row on rdflib and none elsewhere. `SUM` over a term that is not a number raises on rdflib and is unbound elsewhere.

### TSD-50. On Jena ARQ in memory a failed request is rolled back, and CLEAR GRAPH of an absent graph fails where DROP GRAPH does not

**Evidence:** Observed on Apache Jena ARQ 5.1.0, in memory, run R-T for the request and run R-U for the departure, 2026-10-27. The specification text is SPARQL 1.1 Update §3.1.5 (CLEAR) and §3.2.2 (DROP), read from the W3C Recommendation. Jena's source was not read. A first answer to TSD-Q13 for Jena, for the in-memory dataset only.

**Context.** TSD-06 asked each store whether a request whose second operation fails keeps its first, because a two-operation replace needs the answer. TSD-Q13 asks it of Jena TDB2. Joining Jena to a conformance run made probe P2 ask it of Jena ARQ. **This is an in-memory dataset, `DatasetFactory.createTxnMem()`, and says nothing yet about TDB2.**

**How we found it.** P2 sends `INSERT DATA { GRAPH <urn:g> { <urn:s> <urn:p> <urn:o> } } ; <a failing operation>` through a Java harness that runs each request in one write transaction, and reads back. The failing operations that Oxigraph and rdflib answer to were tried in turn, and the departure was then isolated in a Java program on `jena-arq` alone, drafted for upstream and not filed.

**What the store does.**

| Second operation | The request | The first insert |
|---|---|---|
| `LOAD <urn:no-such>` | fails | rolled back |
| `CLEAR GRAPH <urn:absent>` | fails, "No such graph" | rolled back |
| `ADD`, `MOVE` or `COPY` from `<urn:absent>` | fails, "No such graph" | rolled back |
| `INSERT ... WHERE { SERVICE <http://127.0.0.1:1/sparql> { ... } }` | fails | rolled back |
| `DROP GRAPH <urn:absent>` | succeeds | kept |
| `CREATE GRAPH <urn:new>` | succeeds, and the graph is not there afterwards | kept |
| `CLEAR SILENT GRAPH <urn:absent>`, `CLEAR DEFAULT`, `CLEAR ALL` on an empty dataset | succeed | not applicable |

The dataset does not record an empty graph. `CREATE GRAPH <g> ; CLEAR GRAPH <g>` fails, and so does `CLEAR GRAPH <g>` after the last triple of `<g>` was deleted. `DROP GRAPH <g>` succeeds in both cases. `CLEAR SILENT GRAPH` is accepted by all three engines.

**Why.** Not read in Jena's source. Each request is one write transaction and an exception aborts it, which is consistent with the rollback and is the same as what Oxigraph does (TSD-06). That `CLEAR` checks for the graph and `DROP` does not is observed only.

**Against the specification.** §3.1.5 (CLEAR) and §3.2.2 (DROP) say a store that records empty graphs SHOULD fail by default on a graph that does not exist, and that "stores that do not record empty graphs will always return success". Jena's dataset does not record them, so `CLEAR GRAPH` should succeed, as `DROP GRAPH` does. Departure, drafted for upstream and not filed. `ADD`, `MOVE` and `COPY` MAY fail on an absent source (§3.2.3 to §3.2.5), so they conform. A two-operation replace is therefore atomic on Jena in memory, as on Oxigraph and unlike rdflib. Whether TDB2 does the same is TSD-Q13.

---

### TSD-51. Jena ARQ matches a zero-length path from a term in no triple with the term itself

**Evidence:** Observed on Apache Jena ARQ 5.1.0 in memory, run R-T, 2026-10-27. Extends TSD-08 and narrows TSD-Q3.

**What the store does.**

```sparql
# the graph <urn:h> holds only <urn:a> <urn:p> <urn:b>
SELECT ?x WHERE { GRAPH <urn:h> { <urn:lonely> <urn:p>* ?x } }
SELECT ?x WHERE { GRAPH <urn:h> { <urn:lonely> <urn:p>+ ?x } }
```

| Store | `*` | `+` |
|---|---|---|
| rdflib 7.6.0 | `<urn:lonely>` | not tested |
| Oxigraph (TSD-08) | no rows | not tested |
| Jena ARQ 5.1.0 | `<urn:lonely>` | no rows |

Two of three engines match the term, which supports TSD-08's reading and leaves Oxigraph as the outlier, though TSD-Q3 is still unanswered from the specification's text.

**Addendum, 2026-11-01.** A sweep's path alone, with its root in no triple, yields the root on Jena TDB2, Fuseki over TDB2 and RDF4J 6.1.0 too, and still nothing on Oxigraph 0.5.13 (TSD-65). Five engines of six match the term. The sweep is still unaffected, since with `?s ?p ?o` it yields nothing on all six.

---

### TSD-52. Jena ARQ keeps xsd:long, counts distinct terms, groups arithmetic from the left and divides integers into a decimal

**Evidence:** Observed on Apache Jena ARQ 5.1.0 in memory, run R-T, 2026-10-27. Extends TSD-07, TSD-17 and TSD-18.

**What the store does.** The probes of those entries, on Jena.

| Probe | Jena ARQ | Oxigraph | rdflib |
|---|---|---|---|
| `"1"^^xsd:long` stored, `DATATYPE` of a constant, a substituted parameter, a `VALUES` row and the stored value | `xsd:long` in all four, and the stored value equals the constant | `xsd:integer` (TSD-07) | `xsd:long` |
| `COUNT(DISTINCT ?o)` over `1^^long`, `1^^integer`, `2^^long` | 3 | 2 (TSD-18) | 3 |
| the same over a `VALUES` row of `1^^long` and `1^^integer` | 2 | 1 | 2 |
| `10 - 3 + 2`, `10 - 3 - 2` | `9`, `5` as `xsd:integer` | `9`, `5` from 0.5.12 | `9`, `5` |
| `8 / 4 / 2` | `"1.0"^^xsd:decimal` | `1` | `1` |

The last row is the specification's. A division of two integers is an `xsd:decimal` (§17.3), and Jena writes the lexical form `1.0`. A test that reads the result with `int(...)` of the term fails on `1.0`, so it must read the number with `int(float(...))` for every engine. The three values `[9, 5, 1]` are as strict as before. Jena departs from the specification in none of these. Oxigraph's canonicalisation is the departure, recorded in TSD-07.

---

### TSD-53. Jena ARQ applies a DELETE/INSERT in the specification's order, skips an unbound template graph and tests the right graph in TSD-34's form

**Evidence:** Observed on Apache Jena ARQ 5.1.0 in memory, run R-T, 2026-10-27. Extends TSD-01, TSD-05 and TSD-34.

**What the store does.**

| Probe | Specification | Jena ARQ 5.1.0 |
|---|---|---|
| P1, `DELETE { ?d } INSERT { ?i } WHERE { VALUES ... }` where one solution deletes the triple another inserts | every deletion, then every insertion | the triple survives with the inserting row first and with the deleting row first, as on Oxigraph from 0.5.12 |
| P4, `INSERT { GRAPH ?g { ... } } WHERE {}` with `?g` unbound | the quad is skipped | nothing is written, as on Oxigraph |
| TSD-34, `FILTER NOT EXISTS` with no `GRAPH` of its own inside a `GRAPH` block that holds a sub-select and a `UNION` | tests the block's graph | `b` and `c` with a constant and with a parameter, with and without the sub-select, as on Oxigraph |

Jena evaluates each in one run, with no hash seed. The rdflib columns that vary with `PYTHONHASHSEED` have no counterpart.

---

### TSD-60. An aggregate over IF of an unbound variable raises on rdflib and is unbound on Oxigraph and Jena

**Evidence:** Source and Observed, run R-V, on rdflib 7.6.0, pyoxigraph 0.5.13 and Apache Jena ARQ 5.1.0, 2026-10-27. rdflib's source is `rdflib/plugins/sparql/aggregates.py` at 7.6.0, read locally. The specification text is SPARQL 1.1 Query §18.5.1. Extends TSD-43 to an argument that is a conditional.

**Context.** A read set aggregates `IF(?decision = "Permitted", 1, 0)` and two similar expressions over a record's per-value rows. It relies on `?decision` never being unbound. An audit predicted that an unbound `?decision` would make the aggregate an error on Oxigraph and Jena and a skipped row on rdflib. We probed it on all three.

**How we found it.** A probe runs the three aggregate expressions of the generated query over `VALUES ?c { 7 "abc" }` with `BIND(IF(<test on ?c>, "Permitted", "Denied") AS ?decision)`, where the test is an error for `"abc"`.

| Aggregate, with `?decision` unbound for one of two rows | rdflib 7.6.0 | Oxigraph 0.5.13 | Jena ARQ 5.1.0 |
|---|---|---|---|
| `SUM(IF(?decision = "Permitted", 1, 0))`, the error being `?c + 1 > 5` | ✘ `AttributeError` when the result is read | unbound | unbound |
| the second flag, with `&& COALESCE(STR(?diagnostic), "") = ""` | ✘ `AttributeError` | unbound | unbound |
| `MAX(IF(?decision = "Permitted", COALESCE(STR(?diagnostic), "z"), ""))` | ✘ no row | unbound | unbound |
| `SUM(IF(COALESCE(?decision, "") = "Permitted", 1, 0))` | `1` | `1` | `1` |

**What the store does.** Oxigraph and Jena follow §18.5.1, an error in the argument makes `SUM` and `MAX` an error, and the projected value is unbound. rdflib's `Sum.update` receives the `SPARQLTypeError` object that the evaluated `IF` returns, treats it as a literal and fails at `value.datatype` (`aggregates.py`, line 133). Because the query is evaluated lazily, the error surfaces on the first read of the result and not from `query()`. The audit's own error, `"abc" >= 5`, does not reach this on rdflib, since rdflib answers it (TSD-61).

Oxigraph and Jena agree in every cell, so the dependence on `?decision` is a property of the query and not of one engine. On rdflib a malformed value would crash the query where the other two engines return an unbound count. `COALESCE(?decision, "")` gives `1` on all three engines for the arithmetic error, which makes the row count as none of the outcomes. A standalone failing test is written up and not filed upstream.

---

### TSD-61. rdflib orders a string against a number where the specification gives a type error

**Evidence:** Observed, run R-V, on rdflib 7.6.0, pyoxigraph 0.5.13 and Apache Jena ARQ 5.1.0, 2026-10-27. The specification text is SPARQL 1.1 Query §17.3, whose operator mapping defines `<`, `>`, `<=` and `>=` for pairs of one kind. rdflib's code was not read.

**What the store does.** `BIND(("abc" >= 5) AS ?r)` is `true` on rdflib, `"abc" < 5` is `false` and `5 < "abc"` is `true`. Oxigraph and Jena leave `?r` unbound. `"abc" = 5` is `false` on all three, as the specification says. A string against a string orders the same on all three. A test such as a containment check `?candLower >= 5` therefore decides on rdflib where a candidate value is a string, and drops the row on Oxigraph and Jena. This is the divergence an audit saw and attributed to the aggregate. It is the comparison. A query that orders a value of unchecked type is guarded with `isNumeric`. A standalone failing test is written up and not filed upstream.

---

### TSD-54. A blank node label loaded twice is one node on rdflib and Jena with labels kept, and two on Oxigraph

**Evidence:** Observed, run R-X, on rdflib 7.6.0, pyoxigraph 0.5.13 and Apache Jena ARQ 5.1.0, 2026-10-27. Found when a Java harness loaded data in chunks. Extends TSD-29.

**Context.** The harness writes a batch of quads as N-Quads and loads it, so two calls that name `_:b` should meet at one node, as an Oxigraph caller who builds a node with `BlankNode("b")` expects. Jena's parser gave two nodes.

**What the engine does.** The same line, `_:b <urn:p> "x" .`, loaded twice into one store, then the distinct subjects counted.

| Engine | Nodes after two loads |
|---|---|
| rdflib 7.6.0, `Dataset.parse(format="nquads")` twice | 1 |
| pyoxigraph 0.5.13, `Store.load` twice | 2 |
| Jena ARQ 5.1.0, `RDFParser` with its default label handling, twice (a Java program) | 2 |
| Jena ARQ 5.1.0, `RDFParser` with `labelToNode(LabelToNode.createUseLabelEncoded())` | 1 |

A test that adds quads in several calls and refers to a blank node by label gets one node on rdflib and two on Oxigraph, so it must not rely on either. Passing `createUseLabelEncoded()` for every load makes a label mean the same node across loads, as in rdflib, and that is a choice and not Jena's default. TSD-29 holds on every engine for a parse that is meant to be independent.

---

### TSD-55. rdflib's n3 writes a multi-line literal in triple quotes, which N-Quads refuses

**Evidence:** Observed, run R-X, on rdflib 7.6.0, pyoxigraph 0.5.13 and Apache Jena ARQ 5.1.0, 2026-10-27. Found when a Java harness wrote N-Quads from rdflib terms.

**What happens.** `Literal("a\nb").n3()` is `"""a<newline>b"""`, the Notation3 and Turtle long form. An N-Quads line built from it is refused by pyoxigraph (`SyntaxError`) and by Jena (a parse error). rdflib's `Graph.serialize(format="nt")` writes the same literal as `"a\nb"` and is correct. `n3()` is a Notation3 writer and not an N-Quads one, so nothing here departs from a specification. Code that builds N-Quads from rdflib terms must escape a literal itself or serialise with the `nt` writer.

---

### TSD-56. Jena ARQ evaluates a sub-select on its own and orders IRIs as IRIs

**Evidence:** Observed, run R-X, on Apache Jena ARQ 5.1.0, 2026-10-27. Extends TSD-15 and TSD-16, and answers their part of TSD-Q12 for in-process ARQ.

**What the engine does.** The queries of TSD-15 and TSD-16, with the same data.

| Query | Specification | rdflib | Oxigraph | Jena ARQ |
|---|---|---|---|---|
| the count with `?s` bound outside the sub-select | 3 | 1 | 3 | 3 |
| the count inside `GRAPH <urn:g1>` | 2 | 2 | 2 | 2 |
| `MIN` and `MAX` over `<urn:o:2>`, `<urn:o:10>`, `<urn:o:1>` | the lowest and highest IRI | the literals `"urn:o:1"` and `"urn:o:2"` | `<urn:o:1>` and `<urn:o:2>` | `<urn:o:1>` and `<urn:o:2>` |
| `IRI(MIN(STR(?o)))` | an IRI | `<urn:o:1>` | `<urn:o:1>` | `<urn:o:1>` |

TSD-17 and TSD-18 were run on Jena (TSD-52), and probes repeat them on the three engines. Jena agrees with Oxigraph and with the specification where rdflib departs. Whether Fuseki differs from in-process ARQ is TSD-Q12's remainder.

---

### TSD-57. Jena ARQ shows none of the growth that TSD-25 to TSD-27 record on rdflib

**Evidence:** Observed with a query-cost benchmark, run R-W, on rdflib 7.6.0, pyoxigraph 0.5.13 and Apache Jena ARQ 5.1.0, 2026-10-27, twice, with the same shape both times. Answers TSD-Q18 for in-process, in-memory ARQ.

**Context.** TSD-25 to TSD-27 measure how the order of a group's patterns and the place of a `FILTER` change the cost of a SHACL-SPARQL constraint on rdflib. The rules built on them assume only rdflib is sensitive. The benchmark's engine list now has Jena, which runs each query through a harness with the focus node substituted into the text, as for Oxigraph. Every call crosses a pipe to the JVM, which costs about 0.15 ms and sets Jena's floor. The JVM runs with its full compiler.

**What the engine does.** Milliseconds per focus node, the naive form over the improved form, at the smallest and largest size (the second run, the first was within 10%).

| Experiment | rdflib | Oxigraph | Jena ARQ |
|---|---|---|---|
| E1, typing a bound variable (16 and 256 schemes) | 1.6x and 14.9x | 1.0x and 1.0x | 1.8x and 1.1x |
| E2, uniqueness by a join (200 and 800 nodes) | 15.7x and 61.1x | 1.0x and 1.0x | 3.4x and 2.7x |
| E3, guards beside an enumeration (10 and 30 values) | 16.2x and 20.8x | 1.1x and 1.3x | 0.9x and 1.1x |
| E4, absence as `OPTIONAL` and `!BOUND` (600 and 1200 nodes) | 1.2x and 1.0x | 1.0x and 1.0x | 1.6x and 1.2x |
| E5, from text on every run, in milliseconds | 12.7 (0.28 prepared) | 0.105 | 0.526 |

The growth exponents of the time per focus node with size are about 1 on rdflib for the naive forms of E1 and E2 and 2 for E3, and between -0.5 and 0.06 on Jena for both forms. The first size on Jena is inflated by the JVM warming up (E1 at 16 schemes costs 0.68 ms against 0.17 at 256).

In-process ARQ does not show TSD-25 to TSD-27's sensitivity. The one difference is E2, where Jena's naive form is 2 to 3 times the improved one at every size, a constant factor and not growth. Jena's absolute times are dominated by the pipe, so the ratios are the evidence and not the milliseconds. The measure is for ARQ over an in-memory dataset. Whether Fuseki over TDB2 differs is TSD-Q18's remainder. A cost is a hypothesis across engines.

---

### TSD-45. Oxigraph passes a constant graph variable into an `OPTIONAL` before 0.5.13, and a computed one never

This finding is recorded with TSD-42, which is the earlier record of the same behaviour. It was found again on 2026-10-28 from the failing probe, and its account of the computed form, which Oxigraph never passes in, and its measurements of the generated replace on Oxigraph, rdflib, Jena and RDF4J (runs R-M and R-N) are carried into TSD-42. The identifier stays, since a store finding is never removed.

### TSD-48. RDF4J counts 0 for `COUNT(*)` over a pattern with no variable that matches

**Evidence:** Observed on RDF4J 6.1.0 `MemoryStore`, run R-N, 2026-10-28. Not tested on other RDF4J versions or stores, nor on rdflib, Oxigraph or Jena. The mechanism is not read from source.

**Context.** Building the Jena and RDF4J side of a graph-naming benchmark (TSD-42), a check of the form `SELECT (COUNT(*) AS ?n) WHERE { GRAPH <g> { <s> <p> "v2" } }` was meant to confirm that a replace had written one triple. It passed on Jena and failed on RDF4J, although a dump of the store showed the triple present.

**How we found it.**

1. *Observed.* The replace was run on RDF4J and the whole store listed. The triple was there.
2. *Observed.* Four counts over a store holding `GRAPH <urn:g> { <urn:s> <urn:p> "v2" }`.

   | Query | RDF4J 6.1.0 |
   |---|---|
   | `COUNT(*)` over `GRAPH <urn:g> { <urn:s> <urn:p> "v2" }` | **0** |
   | `COUNT(*)` over `GRAPH <urn:g> { <urn:s> <urn:p> ?o FILTER(?o = "v2") }` | 1 |
   | `COUNT(*)` over `GRAPH <urn:g> { <urn:s> <urn:p> "absent" }` | 0 |
   | `COUNT(*)` over `<urn:s> <urn:p> "v2"`, no `GRAPH` | **0** |

**What the store does.** SPARQL 1.1 evaluates a basic graph pattern with no variable to one empty solution when it matches and to none when it does not, so `COUNT(*)` is 1 and 0. RDF4J gives 0 in both cases. A pattern with one variable gives the right count. A check that counts over a pattern with no variable therefore cannot tell a match from a miss on RDF4J. Binding a variable and filtering on it, or using `ASK`, avoids it.

**Why.** Not read. The matching case may be evaluated as a boolean test and the count taken over no projected variable.

### TSD-62. Fuseki on TDB2 applies concurrent updates one at a time, and a read does not wait for them

**Evidence:** Observed on Apache Jena Fuseki 6.2.0 with a TDB2 dataset on macOS, 2026-10-28, choosing how many store writers an application runs. Not read from Jena's source, though Jena documents TDB2's transactions as multiple readers and a single writer.

**Context.** The application routes every write through one writer per partition of workspaces, and the number of writers is a setting. Whether more writers write faster depends on whether the store runs their updates in parallel.

**How we found it.** Eight `INSERT DATA` requests of 20,000 triples each, into eight graphs of one dataset, sent one after another and then all at once from eight threads, twice, with the graphs dropped between runs. Then one read (`ASK`) sent while a 200,000-triple insert ran.

| Run | Sequential | Concurrent | Ratio |
|---|---|---|---|
| 1 | 3.09 s | 2.91 s | 0.94 |
| 2 | 2.66 s | 2.82 s | 1.06 |

The read answered in 8 ms and 3 ms while the insert ran.

**What the store does.** Concurrent updates to one dataset take as long as the same updates in sequence, so they are applied one at a time. A read is not blocked by a write in progress, which is what a reader working on the last committed state gives.

### TSD-63. rdflib rewrites an `xsd:dateTime`'s `Z` as `+00:00` when it parses

**Evidence:** Observed on rdflib 7.6.0, 2026-10-28, when a writer compared a job graph a worker sent back with the one the service wrote. Not tested on Oxigraph.

**Context.** A service writes a job node with `"2026-10-28T08:37:17Z"^^xsd:dateTime`. A worker reads the job graph with rdflib and sends it back with its status. The service's writer refused the update as a change to the service's statements, which it was not.

**How we found it.** Comparing the statements of the job node in the store and in the worker's message, term by term. Every statement was the same except the time, which came back as `"2026-10-28T08:37:17+00:00"`.

**What the store does.** rdflib normalises the lexical form of an `xsd:dateTime` when it parses one, so a graph read and written by rdflib holds a different term with the same value. A comparison by term, such as Jena's isomorphism, sees a change. To see it, run `Graph().parse(data='<urn:a> <urn:p> "2026-10-28T08:37:17Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> .', format="turtle")` and serialise it. A check that a graph round-tripped through rdflib is unchanged must compare literals by value (Jena's `Node.sameValueAs`) and not by term, and an identity, a hash or a canonical form taken over such a literal must fix its lexical form first.

### TSD-44. A small update on Fuseki TDB2 costs its commit, so batching updates is the lever for write throughput

**Evidence:** Observed on Apache Jena Fuseki 6.2.0 with a TDB2 dataset on macOS (APFS), 2026-10-28, following TSD-62. Not read from Jena's source. Not measured on Linux or Windows, whose file systems sync differently.

**Context.** TSD-62 showed that TDB2 applies one update at a time. Whether the cost of each is the work or the commit decides whether batching helps.

**How we found it.** 200 updates shaped like a save of one workspace, each dropping one graph and inserting 50 triples into it, sent four ways, twice, with the graphs dropped between runs.

| Form | Run 1 | Run 2 | Per save |
|---|---|---|---|
| one request each, in sequence | 13.25 s | 13.75 s | 66 to 69 ms |
| one request each, from 8 threads | 12.85 s | 12.72 s | 64 ms |
| 10 requests of 20 operations | 0.80 s | 0.84 s | 4 ms |
| 1 request of 200 operations | 0.18 s | 0.18 s | 0.9 ms |

**What the store does.** Nearly all of a small update's cost is fixed per request, which Fuseki runs as one write transaction and TDB2 commits to disk, about 65 ms here. The operations inside a request cost under a millisecond each. On TDB2, write throughput is therefore about 15 transactions a second, however many writers send them, and merging the updates waiting into one request multiplies that by the batch size. A batch shares one transaction, so it commits or fails as one.

**Why.** A Jena dataset's transactions are multiple readers and a single writer, which is why concurrent updates queue (TSD-62), and that is Jena's transaction model, not TDB2's alone, since Jena's in-memory dataset has it too. The fixed cost is TDB2's: a commit makes its journal durable before it answers. We infer this from the measurements, and did not read the source or measure the in-memory dataset.

**Addendum, 2026-10-31.** An application's own updates, logged by Fuseki 6.2.0 on the same kind of machine, took 52 ms to 104 ms each on TDB2 whatever their size up to 20,000 characters, and 1 ms to 9 ms each on Fuseki's in-memory dataset, which confirms the commit as the fixed cost. A save of 1,000 triples took 121 ms on TDB2. Still not measured on Linux, where a sync costs less, so the floor here is a hypothesis for a server.

### TSD-64. A cast lookup key joins a stored integer by value on both stores, and Oxigraph joins `xsd:long` with `xsd:integer` too

**Evidence:** Observed on Oxigraph 0.5.13 and rdflib 7.6.0, 2026-10-29, with the probe below. Not read from either engine's source.

**Context.** A lookup's default comparison casts the source value with `STRDT` to the reference data's datatype and joins the result as a term, so an index can serve it. Whether the join is by term or by value decides what an author must name as that datatype.

**What the store does.** Two reference triples, `<urn:a> <urn:n> "7"^^xsd:integer` and `<urn:b> <urn:n> "7"^^xsd:long`, and a pattern `?s <urn:n> ?c` after `BIND (STRDT(text, datatype) AS ?c)`. For example `SELECT ?s WHERE { BIND (STRDT("007", xsd:integer) AS ?c) ?s <urn:n> ?c }`, with each cast, on each store.

| Cast | Oxigraph matches | rdflib matches |
|---|---|---|
| `"7"` to `xsd:integer` | a, b | a |
| `"007"` to `xsd:integer` | a, b | a |
| `"7"` to `xsd:long` | a, b | b |

**Why.** Not read. Oxigraph stores every integer-derived literal as an `xsd:integer` value (TSD-07), so a cast to either type joins both. rdflib joins two literals of one numeric datatype by value, so `"007"` finds 7, and keeps the derived types apart. A cast lookup must therefore name the reference data's own datatype. Oxigraph forgives naming a sibling integer type and rdflib does not, and leading zeros never stop a numeric cast lookup from matching on either store.

### TSD-65. A `DELETE`/`INSERT` fills every template quad once per solution on every engine measured, whether or not the quad is then skipped, and only Jena applies a quad with no variable once per operation

**Evidence:** Observed on Apache Jena 5.1.0 in memory, TDB2 5.1.0 on disk, Fuseki main 5.1.0 over HTTP on TDB2, RDF4J 6.1.0 MemoryStore, Oxigraph 0.5.13 and rdflib 7.6.0, 2026-10-31, on an Apple arm64 laptop. Source for Jena: `org.apache.jena.sparql.modify.UpdateEngineWorker.visit(UpdateModify)` and `TemplateLib.calcQuads` at the tag `jena-5.1.0`. Source for Oxigraph: TSD-01. Extends TSD-02, which measured the composite replace on rdflib and Oxigraph. This measures the named-graph replace on six engines and separates the payload's cost from the patch log's.

**Context.** A generated replace sweeps the aggregate's graph in its `WHERE`, one solution per stored triple (M), and its `INSERT` template holds the payload (N), the patch log's delta (D, in two blocks whose graphs are computed by `BIND`) and the row, claim and receipt (k, about 12). We asked which of four forms is linear and where. The forms are these.

- **F0.** The replace as generated, with the whole payload and the delta in the `INSERT` template.
- **F2′.** The payload and every other `INSERT` block under a graph variable bound in one branch of a `UNION`, so that the sweep's solutions leave them unbound and the specification skips them.
- **F1′.** Two operations, the guarded delete and then the guarded insert.
- **F2.** One operation, the payload and the delta carried as `VALUES` rows in `UNION` branches, so the template holds three single quads and k.

Each form replaced M stored triples by a payload of N = M that kept half of them and changed half, with the real delta in the slots, three times, best time kept, and the result checked as sets after each. Two families were measured, a named-graph replace and a composite replace whose sweep follows an owned property path.

**How we found it.**

1. *Source, Jena.* `visit(UpdateModify)` collects every binding into a `DataBag`, runs `execDelete` over all of them and then `execInsert` over all of them. Each splits its template into quads with no variable, applied once when the `WHERE` has a solution, and quads with a variable, instantiated once per binding by `calcQuads`, which substitutes the binding into every template quad and drops a quad that is not concrete.
2. *Observed.* The four forms above.

**What the store does.** Milliseconds, best of three, at M = N.

| Form | M | Jena in memory | Jena TDB2 on disk | Fuseki over HTTP | Oxigraph 0.5.13 | rdflib 7.6.0 | RDF4J 6.1.0 |
|---|---|---|---|---|---|---|---|
| F0, real delta | 1,000 | 2,313 | 1,821 | 2,205 | 527 | 10,785 | 328 |
| F0, real delta | 3,000 | 27,986 | 17,380 | 17,172 | 6,466 | 95,133 | 2,397 |
| F0, empty delta | 1,000 | 62 | 128 | 127 | 253 | 5,722 | 124 |
| F0, empty delta | 3,000 | 155 | 209 | 239 | 2,647 | 49,314 | 1,084 |
| F2′, payload under a variable graph | 3,000 | 878 | 1,007 | 1,039 | 1,296 | not run, per solution | not run, per solution |
| F2′ | 10,000 | 8,829 | 9,113 | 10,962 | 14,235 | | |
| F1′, two operations | 3,000 | 168 | 184 | 180 | 12 | 16,794 | 142 |
| F1′ | 10,000 | 278 | 385 | 401 | 44 | 186,344 | 1,368 |
| F2, `VALUES` rows | 3,000 | 425 | 438 | 504 | 78 | not run, per solution | not run, per solution |
| F2 | 10,000 | 907 | 1,245 | 1,178 | 271 | | |

F0 at 10,000 was not run, since TSD-02 recorded it not finishing on Oxigraph in 8 GB. Every run that ran left exactly the payload, the delta in the add and del graphs, the row at the next sequence and nothing else changed. The second run of the JVM table moved two cells by more than a factor of two, Jena in memory F0 with an empty delta at 3,000 (155 to 338 ms) and F2′ at 1,000 (159 to 408 ms), so the small Jena cells are a hypothesis about one machine, and the growth from 1,000 to 3,000 and from 3,000 to 10,000 is what the table shows.

*The composite family, 2026-11-01.* A composite replace over an owned path, with a bystander aggregate in the same data graph, M = 2 + 2K triples, half the members kept. The same three forms, derived by the same split. Every form left the bystander untouched at every size. The RDF4J column is TSD-67's addendum.

| Form | M | Jena in memory | Jena TDB2 on disk | Fuseki over HTTP | Oxigraph 0.5.13 | rdflib 7.6.0 | RDF4J 6.1.0 |
|---|---|---|---|---|---|---|---|
| F0, real delta | 1,000 | 1,974 | 1,863 | 1,824 | 821 | 10,219 | wrong |
| F0, real delta | 3,000 | 24,824 | 16,705 | 15,828 | 7,872 | 89,737 | wrong |
| F0, empty delta | 3,000 | 165 | 231 | 266 | 3,450 | 47,560 | wrong |
| F1′ | 3,000 | 187 | 251 | 264 | 16 | 16,976 | wrong |
| F1′ | 10,000 | 469 | 664 | 654 | 54 | not finished in 900 s | wrong |
| F2 | 3,000 | 346 | 430 | 460 | 81 | not run, per solution | not run, per solution |
| F2 | 10,000 | 1,021 | 1,361 | 1,408 | 271 | | |
| the sweep alone, `SELECT`, with the root's members | 3,000 | 18 | 12 | 19 | 2 | 34 | 38 |
| the sweep alone | 10,000 | 41 | 22 | 35 | 6 | 102 | 92 |

The sweep is never the cost. At 10,000 it is under 1% of F0 at 3,000 on every engine.

*The empty cases, 2026-11-01.* Five cases per form per family, each on a fresh store, checked as sets: E1 from an empty aggregate to 50 triples, E2 from 50 to empty, E3 from empty to empty, E4 an identical re-save of 50, E5 the composite's create with its root in no triple. F0, F1′ and F2 each left the same result wherever the form runs, on all six engines for F0 and on the four snapshot engines for the candidates: E1 and E5 create, E2 leaves the graph empty, E3 and E4 move the row and write a receipt and two empty delta graphs. The one exception is RDF4J on the composite family's F0 in E2 and E4, the failure of TSD-67's addendum, and E1, E3 and E5 are right there. After E2 the three Jena engines no longer list the data graph, since the dataset does not record an empty graph (TSD-50), and Oxigraph and rdflib still do.

*The zero-length path, 2026-11-01.* With the root in no triple, the composite sweep yields 0 solutions on all six engines. The path alone, without `?s ?p ?o`, yields the root on Jena in memory, TDB2, Fuseki, rdflib and RDF4J, and nothing on Oxigraph 0.5.13 (TSD-08, TSD-51).

**Why.**

- *F0 is quadratic on every engine, and on Jena it is the delta that costs.* On rdflib, Oxigraph and RDF4J the whole `INSERT` template is filled once per solution, as TSD-02 found, so F0 is M × (N + D + k). On Jena the payload is ground once the parameters are substituted, so it is applied once, and F0 with an empty delta is linear (155 ms at 3,000, a growth of 2.5 for 3.3 times the size). The two delta blocks name their graphs by `?addGraph` and `?delGraph`, computed by `BIND`, so they are template quads and are instantiated once per binding: M × D, which at D = N is 28 s at 3,000.
- *F2′ is quadratic on every engine.* The specification's definition is that each template is filled once per solution. A quad whose graph is unbound is skipped, as TSD-53 and TSD-66 say, but it is substituted and tested first. F2′ makes every `INSERT` quad a template quad, so every engine does M × (N + D + k) substitutions and discards them, at about 45 ns each on Jena and 70 ns on Oxigraph (8.8 s and 14.2 s at 10,000, which is 200 million). That is 20 to 70 times cheaper than F0's insertions and still quadratic. A form that keeps the payload in a template filled by M solutions cannot be linear on an engine that follows the definition, whatever names its graphs.
- *F1′ and F2 are linear, because neither fills the payload per sweep solution.* F1′'s first operation has M solutions and one template quad, and its second has one solution. F2 carries the payload in the solutions, so its template is 3 + k quads filled M + N + 2D + 1 times. F2 costs three to six times F1′ at 10,000, which is those k quads per solution and the parse of three `VALUES` blocks, and both grow linearly from 3,000 to 10,000 on every engine.

The cause of the quadratic cost is therefore the same on every engine and named: the payload, or on Jena the patch log's delta, sits in a template that M solutions fill. The two linear forms are F1′, which needs the request to be one transaction (TSD-66 for Jena, TSD-06 for Oxigraph's failure half), and F2, which needs every deletion applied before any insertion (P1, TSD-53, TSD-66, TSD-01 from Oxigraph 0.5.12). Neither is safe on rdflib or RDF4J. On Jena alone, F0 with the delta's graphs ground would be linear, but that is Jena's shortcut and not the specification, so it is not a form.

---

### TSD-66. Jena TDB2 and Fuseki over it apply an update as ARQ in memory does, roll back a request whose second operation fails, and apply a request the client abandoned

**Evidence:** Observed on Apache Jena 5.1.0, the in-memory dataset, TDB2 on disk in a temporary directory, and Fuseki main 5.1.0 in process over that TDB2 store driven over HTTP, 2026-10-31. Source for the first claim: `org.apache.jena.tdb2.modify.UpdateEngineTDB` at the tag `jena-5.1.0` extends `UpdateEngineMain` and overrides nothing but its constructor and its factory's `accept`, so TDB2 runs ARQ's `UpdateEngineWorker`, and Fuseki serves the dataset's engine. Answers the Jena half of TSD-Q13.

**Context.** TSD-50 and TSD-53 recorded ARQ in memory, and an application's store may be Fuseki over TDB2. A linear replace that is one operation needs the order (P1) and the skip (P4) there, and one that is two operations needs the request to be one transaction (P2).

**What the store does.** Each probe gave the same answer on all three.

| Probe | In memory | TDB2 on disk | Fuseki over HTTP |
|---|---|---|---|
| P1, `DELETE { ?d } INSERT { ?i } WHERE { VALUES ... }`, both row orders | the triple survives in both | the same | the same |
| P4, `INSERT { GRAPH ?g { ... } } WHERE { }` with `?g` unbound | nothing written | nothing written | nothing written |
| P2, `INSERT DATA { ... } ; LOAD <urn:no-such>` | the request fails and the insert is rolled back | the same | HTTP 500, and the insert is rolled back |
| P6, a blank node in an `INSERT` template over 3 solutions | 3 distinct blank nodes, 6 triples | the same | the same |
| P7, a replace at M = 3,000 sent over HTTP and abandoned by the client after 52 ms | | | at 2 s the graph is the old state, and at 22 s the new state |

The Jena engines ran P2 inside `Txn.executeWrite`, as a store layer runs every request.

**Why.** The engine is the same class on all three (source). P2 and P7 are the transaction, a request is one write transaction that an exception aborts and that a client going away does not, which TDB2's documentation says and the source was not read for. P6 is `TemplateLib.calcQuads`, which maps the template's blank nodes afresh for each binding, as the specification says.

What TSD-53 found for ARQ in memory therefore holds for Fuseki over TDB2, by source and by observation. A client that loses its connection during an update learns nothing from the failure, since the update is applied all the same, 22 seconds later at this size. A payload with a blank node is written once per solution of the operation that carries it, so a replace whose `WHERE` has one solution per stored triple would leave M copies of each blank node's structure.

---

### TSD-67. RDF4J 6.1.0's MemoryStore applies a `DELETE`/`INSERT` one solution at a time, writes a template quad whose graph is unbound, and rolls back a request whose second operation fails

**Evidence:** Observed on RDF4J 6.1.0, `MemoryStore` through `SailRepository`, 2026-10-31, with no transaction opened by the caller, so under the store's own default. Its source was not read: `SailUpdateExecutor` could not be fetched at that tag.

**What the store does.**

| Probe | RDF4J 6.1.0 MemoryStore |
|---|---|
| P1, both row orders | the triple is lost with the inserting row first and kept with the deleting row first, as Oxigraph 0.5.11 did (TSD-01) |
| P4, `?g` unbound in a template | one quad written, as rdflib does (TSD-05) |
| P2, `INSERT DATA { ... } ; LOAD <urn:no-such>` | the request fails and the insert is rolled back |

The generated named-graph replace F0 is right on RDF4J, since it relies on neither the order nor the skip, and it is quadratic there as on every per-solution store (TSD-65). A one-operation linear form is not safe on RDF4J. A two-operation form has the failure half of request atomicity, and its isolation half is not probed.

**Addendum, 2026-11-01. The generated composite replace F0 is wrong on RDF4J 6.1.0.** Every composite F0 of a non-empty aggregate, at M = 100 to 3,000 and in the edge cases E2 and E4 (TSD-65), leaves the old members in the data graph beside the new, the old head beside the new, and the add and del graphs empty, while the new payload, the new row and the claim are written. F1′ on the same store deletes nothing in its first operation and is otherwise right, and the named-graph family, whose sweep has no property path, is right in every row. The same `WHERE` run as a `SELECT *` binds every variable in every solution, the four sweep rows and `?addGraph`, `?delGraph`, `?prevRev`, `?txnKey` and `?now` among them. The update behaves as if every variable were unbound in every solution: the template quads with a variable in a triple are skipped, and the two blocks under `GRAPH ?addGraph` and `GRAPH ?delGraph` and the constant triples of the block under the log-graph variable are written into the default graph, which is where P4's quad goes. A diagnostic at M = 4 isolated the trigger. Removing the `OPTIONAL` around the sweep changes nothing, and running the update inside `begin()` and `commit()` changes nothing. Replacing the owned path by a plain `?s ?p ?o`, or by its first alternative alone, `$root ex:hasMilestone ?s`, gives the right result in every graph. So the trigger is a property path with `?` or `*` in an update's `WHERE`, on RDF4J 6.1.0, and `+` was not tested. The cause inside RDF4J is open (TSD-Q36). No generated composite operation, whose sweep is such a path, is right on RDF4J today, and the named-graph family is right because its sweep has none.

---

### TSD-68. Oxigraph refuses a prologue after the `;` of an update request

**Evidence:** Observed on Oxigraph 0.5.13 and rdflib 7.6.0, 2026-11-01, with the probe below, while building a bulk load. Jena ARQ in memory accepted the request in the same run. Not read from either engine's source.

**Context.** A bulk load and a write that records its state digest join several generated operations, each rendered with its own `PREFIX` lines, into one update request.

**What the store does.** SPARQL 1.1 Update's grammar lets each operation of a request carry a prologue (`Update ::= Prologue ( Update1 ( ';' Update )? )?`).

| Request | Oxigraph | rdflib | Jena ARQ |
|---|---|---|---|
| `PREFIX a: <urn:a#> INSERT DATA {...} ; PREFIX b: <urn:b#> INSERT DATA {...}` | refused, "expected one of CREATE, DELETE, INSERT" at the second `PREFIX` | applies both | applies both |
| the same with both prefixes before the first operation | applies both | applies both | applies both |

To see it, run `pyoxigraph.Store().update("PREFIX a: <urn:a#>\nINSERT DATA { GRAPH <urn:g> { a:x a:y a:z } } ;\nPREFIX b: <urn:b#>\nINSERT DATA { GRAPH <urn:g> { b:x b:y b:z } }")`.

### TSD-69. Jena keeps no empty named graph from a TriG body

**Evidence:** Observed on Jena 5 (a shaded writer) on 2026-11-01, when a browser suite saved a part by a patch that only added triples. Not read from Jena's source.

**Context.** A `PATCH` of a part carries two named graphs in TriG, the triples added and the triples removed, and an empty side was written as `<urn:example:patch:del> { }`.

**What the store does.** Parsed into a Jena `Dataset`, an empty graph block leaves no graph behind, so `containsNamedModel` answers false for it. A dataset has no way to hold a named graph that holds no triple, and Fuseki's datasets behave the same. `RDFParser.fromString("<urn:g> { }", Lang.TRIG).toDataset().containsNamedModel("urn:g")` answers false.

### TSD-70. No store compares an `owl:rational` literal by value

**Evidence:** Observed on rdflib 7.6.0, Oxigraph 0.5.13 and Jena ARQ 5.1.0 in memory, 2026-11-08, with the probe below, while choosing how a ledger records an exact proportion. Not read from any engine's source.

**Context.** OWL 2 defines `owl:rational`, whose lexical form is a fraction such as `"1/3"`, and a record that keeps an exact share would state it so, if a store could compare it.

**What the store does.** All three parse the literal, keep its lexical form and datatype, and write it back unchanged. None treats it as a number.

| Probe, over `"1/3"`, `"2/6"` and `"1/2"`, each `^^owl:rational` | rdflib | Oxigraph | Jena ARQ |
|---|---|---|---|
| parse, then write and read again | lexical form and datatype kept | lexical form and datatype kept | lexical form and datatype kept |
| `FILTER (?o = "1/3"^^owl:rational)` | matches `"1/3"` only | matches `"1/3"` only | matches `"1/3"` only |
| `FILTER (?o < "1/2"^^owl:rational)` | matches nothing | matches nothing | matches nothing |
| rdflib `Literal.eq` between `"1/3"` and `"2/6"` | raises `TypeError` | | |

So `"1/3"` and `"2/6"` are different terms and never equal values, and an order comparison is an error that drops the solution. A shape or query that must compare or sum a proportion cannot use the literal, and two `xsd:integer` values, a numerator and a denominator, compare by cross-multiplication on every store.

To see it, load the three triples `<urn:a> <urn:p> "1/3"^^<http://www.w3.org/2002/07/owl#rational>` (and `"2/6"`, `"1/2"`) into each store and run the two filters.

### TSD-71. An `OPTIONAL` join and a `UNION` that stands for it cost differently on each engine

**Evidence:** Observed on rdflib 7.6.0, Oxigraph 0.5.13 and Jena ARQ 5.1.0 in memory, 2026-11-11, Python 3.14.7 on an arm64 laptop, by a benchmark of a ledger's balance reads. No query plan was read, so the mechanism is not known (TSD-Q37).

**Context.** An account's balance is a sum over its postings in a set of named graphs, and a credit counts only if its kind is one the account accepts. The kind is an optional property of a posting, absent on a debit. A read joins to it either by `OPTIONAL` or by a `UNION` of the rows that need no kind and the rows that have one.

**How we found it.** The first full run used `OPTIONAL` on every engine. The kind-filtered read cost 4 times the plain sum on Oxigraph and about 1.2 times on the others. A run with the `UNION` form on every engine reversed it on rdflib. Each engine then read with its cheaper form, and both forced runs were kept for comparison.

**What the store does.** Inside `{ VALUES ?g { … } GRAPH ?g { ?p :position ?pos ; :direction ?d ; :amount ?a . FILTER(?pos <= N) JOIN } }`, summed with `SUM`, where JOIN is one of the two forms. Factor of the 27 reads against the same sum without the join, 20,000 postings, 30% credits:

| JOIN | rdflib | Oxigraph | Jena ARQ |
|---|---|---|---|
| `OPTIONAL { ?p :kind ?k }` | 1.2 | 4.1 | 1.4 |
| `{ ?p :direction :Debit } UNION { ?p :kind ?k }` | 6.0 | 1.7 | 1.6 |

A single read of one subtree on Oxigraph, outside the committed run, took about 24 ms for the sum, 199 ms with `OPTIONAL` and 33 ms with `UNION`.

**The two forms are not equivalent.** The `UNION` above drops a posting that is neither a debit nor has a kind, a credit with no kind, where `OPTIONAL` keeps it with `?k` unbound. The figures were measured on data in which every credit has a kind, so they compare like with like there, and a form that keeps such a credit, for example a third branch `{ ?p :direction :Credit . FILTER NOT EXISTS { ?p :kind ?z } }`, is being measured.

**What it means for a project.** The cheaper form of an optional join is a property of the engine, so a generated read that must run on several engines either chooses its form per engine or accepts a factor of 4 to 6 on one of them. Check that a `UNION` written for an `OPTIONAL` keeps every row the `OPTIONAL` keeps.

**Addendum, 2026-11-11, the corrected form and a second instance.** With a third branch keeping a credit that has no kind, `{ ?p :direction :Credit . FILTER NOT EXISTS { ?p :kind ?z } }`, the `UNION` form costs 0.2 to 0.4 of the plain read more than before, and each engine's cheaper form is unchanged. Factor against the plain read, 5,000 postings, 30% credits: rdflib `OPTIONAL` 1.7 and `UNION` 6.6, Oxigraph 4.1 and 2.1, Jena ARQ in memory called from Java 1.3 and 2.1, Jena TDB2 called from Java 1.3 and 2.5. The same benchmark found a second instance on Oxigraph: an ordered read with `OPTIONAL { ?p :applied ?ap }` gained almost nothing from a checkpoint that cut every other read on every engine to 0.02 to 0.05 of its cost, and a minimal probe confirmed the cause on 0.5.13: `VALUES ?g { <g> } GRAPH ?g { ?s :p ?o OPTIONAL { ?s :q ?x } }` cost 100 times as much over a store of 100 graphs as over one, though it reads one graph and returns the same rows, where the same query with no `OPTIONAL`, with a constant graph or with a `UNION` in its place did not grow. **Corrected 2026-11-11**, the same day: this is not Oxigraph's issue 2008, as first written. The same probe on 0.5.11 and 0.5.12 gives the same ratio of about 100, where issue 2008's shape regressed in 0.5.13 alone. Read from the 0.5.13 source, the optimizer rewrites the left join to a LATERAL, and the fitness check that would let the outer join with `VALUES ?g` pass `?g` in tests the rewritten join's right side against its own empty left side, finds a conflict that is not there, and falls back to a hash join that reads every graph. Moving `VALUES ?g` inside the block, or substituting `?g` before planning, removed the growth on all three versions, as that reading predicts. The upstream report, not yet filed, is LATTICE's `oxigraph-optional-inside-graph-reads-every-graph`. The rdflib case is still unexplained (TSD-Q37).

**Addendum, 2026-11-12, the fix built and checked.** The one-line change the reading suggests, checking the LATERAL's right side against the types its left side gives instead of the outer input types, was built on top of Oxigraph v0.5.13 with the in-memory store (rustc 1.95.0, release). The probe's ratio fell from about 100 to 1.0, with every result count unchanged across the eight forms the upstream report tabulates. No regression suite was run on it, since the optimizer crate has no unit tests of its own and the W3C suite needs the RocksDB build. The merged [oxigraph/oxigraph#2025](https://github.com/oxigraph/oxigraph/pull/2025), which fixes TSD-43's `COUNT(expr)`, does not touch the optimizer and leaves this at about 100. Neither change affects issue 2008's shape, about 77 on every build. This answers TSD-Q37 for Oxigraph's `OPTIONAL`, and rdflib's `UNION` stays open.

**Reproduce it.** `mise run check:ledger-credit-kinds` in LATTICE, with `LEDGER_KINDS_FORM=optional` or `union` to force one form on every engine.

### TSD-72. A running balance clamped at a ceiling is not one SPARQL query, and the ordered read that replaces it

**Evidence:** Reasoned from SPARQL 1.1, which has no window functions and whose aggregates are defined over a multiset with no order, and Observed for the cost on rdflib 7.6.0, Oxigraph 0.5.13 and Jena ARQ 5.1.0 in memory, 2026-11-11, by the benchmark of TSD-71.

**Context.** A credit never lifts an account above its stated amount, so where a ceiling can bind, an account's balance is a running balance applied in order with each credit clamped, and not a sum.

**What the store does.** No SPARQL 1.1 query computes it. A sum ignores order, and a clamp applied to the sum differs from a clamp applied at each step whenever a credit is clamped and a later debit follows. The form that works on every engine is `SELECT ?pos ?mp ?d ?a WHERE { … } ORDER BY ?pos ?mp`, folded by the caller. Its cost against the plain `SUM` of the same rows, 30% credits, for 1,000, 5,000 and 20,000 postings:

| | rdflib | Oxigraph | Jena ARQ, through a JSON pipe to Python |
|---|---|---|---|
| ordered read and fold | 1.56, 1.57, 1.21 | 1.90, 1.97, 1.95 | 3.43, 4.49, 4.89 |

The Jena figure includes every row crossing a pipe between processes, which a caller in the JVM would not pay, so it is an upper bound until a native run is recorded.

**What it means for a project.** A read that must apply a ceiling step by step moves every row it folds out of the store. On rdflib and Oxigraph that costs about what a filtered aggregate costs. A checkpoint bounds the rows the same way it bounds a sum.

**Addendum, 2026-11-11, a caller in the JVM.** Called natively from Java, the ordered read and fold costs 1.9, 2.4 and 2.6 times the plain sum on Jena ARQ in memory and 1.7, 1.8 and 2.0 times on Jena TDB2, for 1,000, 5,000 and 20,000 postings, about half what the pipe gave. The transfer of rows into Java took 2 to 3 ms at 20,000 postings, and the fold loop under a millisecond on every engine and caller, so the cost is the engine's ordered query.

**Reproduce it.** As TSD-71.

### TSD-73. Oxigraph on disk does not make concurrent updates wait for each other, so a guarded update loses writes, and Oxigraph in memory does

**Evidence:** Observed on pyoxigraph 0.5.13 with Python 3.14.7 on an 8-core arm64 laptop running macOS, 2026-11-12, by two independent probes. Source, read in full on 2026-11-12 in a checkout of the tag `v0.5.13` (`rocksdb_wrapper.rs`, `storage/mod.rs`, and the transaction, update and server paths of `rocksdb.rs`, `memory.rs`, `store.rs`, `sparql/update.rs` and `cli/src/main.rs`), and compared with `v0.4.11` and with `main` at `78734be`. Documented for what the store promises and for the design behind it. Not measured: Oxigraph's server over HTTP, any other version, and any other store.

**Context.** A ledger's writer reads the balances on a posting's path and then writes the posting. Two writers that both read and then both write can each act on a stale balance. The guard that closes the race is one revision triple moved by a `DELETE`/`INSERT`/`WHERE` on its expected value, so a stale writer matches nothing and writes nothing. The guard only works if the store either applies update requests one at a time or refuses the second of two that rewrite the same statement. We needed to know whether Oxigraph does.

**How we found it.**

1. *A benchmark's stress.* Threads in one process shared one `pyoxigraph.Store`, and each wrote postings through the guard, confirming a write by asking for its own posting. On the in-memory store 9 of 9 runs (2, 4 and 8 threads, 3 runs each, 1,000 requests) left one commit at each revision. On the on-disk store 8 of 9 left two commits at some revision, 2 to 32 of them a run, and both writers' confirmations succeeded.
2. *A minimal probe, written apart from the benchmark.* A counter triple and nothing else. Each thread reads the counter `N`, sends the guarded update below with its own marker, and asks whether its marker exists. It stops at 1,000. A second form increments in the store, with no read by the caller.
3. *The same probe with one lock.* A `threading.Lock` held around `Store.update` alone, with the reads and the confirmation outside it.
4. *Source.* `lib/oxigraph/src/storage/memory.rs`, `start_transaction`, takes `self.transaction_lock.lock()` and keeps the guard in the transaction until it commits or is dropped, under the comment "We ensure there is only one transaction running". `lib/oxigraph/src/storage/rocksdb_wrapper.rs` opens a plain RocksDB with `rocksdb_open_column_families`, never an optimistic or pessimistic transaction database. Its `start_readable_transaction` takes `rocksdb_create_snapshot` and an indexed write batch, and its `commit` calls `rocksdb_write_writebatch_wi` with no lock, no sequence check and no retry.
5. *Documentation.* The `Store` documentation for 0.5.13 promises the "repeatable read" isolation level and atomic transactions. It says nothing about two writers.
6. *The design, found 2026-11-12.* The behaviour is a trade-off the project made on purpose. The changelog for 0.5.0-beta.1 says that RocksDB transactions moved from `TransactionDB` to `WriteBatchWithIndex` and that some write-write conflicts are no longer detected, issue [oxigraph/oxigraph#1310](https://github.com/oxigraph/oxigraph/issues/1310) calls the result nearly serializable, and the project's Architecture wiki page says some read/write conflicts are not detected when a write lands between a transaction's snapshot and its batch. At `v0.4.11` the wrapper opened a `rocksdb_transactiondb` and `Db::transaction` ran its closure again when a commit reported a conflict, which we read and did not run.
7. *The update's path and the server, by source.* A request whose first operation is a `DELETE`/`INSERT`/`WHERE` and whose others read nothing takes a write-only batch, and `WriteOnlyUpdateEvaluator::eval_delete_insert` evaluates its `WHERE` on `storage.snapshot()`. Every other reading request takes the readable transaction. Both have the window. The server's `evaluate_sparql_update` calls `on_store(store).execute()` on the request's thread with no lock, so two HTTP clients are enough by the source. `main` has the same code.

**What the store does.**

```sparql
# stored beforehand: <urn:c> <urn:v> 0 . A writer that read N sends, with its own marker <urn:w:t:i>:
DELETE { <urn:c> <urn:v> N }
INSERT { <urn:c> <urn:v> N+1 . <urn:w:t:i> <urn:at> N+1 }
WHERE  { <urn:c> <urn:v> N }
```

Markers confirmed, where 1,000 is correct, 3 runs a cell.

| Threads | In memory | On disk | On disk, a lock around `update` |
|---|---|---|---|
| 1 | 1,000 | 1,000 | not run |
| 2 | 1,000, 1,000, 1,000 | 1,576, 1,607, 1,539 | 1,000, 1,000, 1,000 |
| 4 | 1,000, 1,000, 1,000 | 1,611, 1,549, 1,542 | 1,000, 1,000, 1,000 |
| 8 | 1,000, 1,000, 1,000 | 1,368, 1,597, 1,308 | 1,000, 1,000, 1,000 |

On disk 270 to 607 revisions a run carried more than one marker. The counter itself ended at 1,000 as one triple, so nothing in the final state shows the loss except the markers.

```sparql
# the increment in the store, 500 times from each thread
DELETE { <urn:k> <urn:v> ?n } INSERT { <urn:k> <urn:v> ?m } WHERE { <urn:k> <urn:v> ?n . BIND(?n + 1 AS ?m) }
```

In memory the counter ended at threads times 500 as one triple, in every run. On disk it ended near 500 whatever the number of threads, and as several triples at once, from 1 to 60 of them, for example 502 and 503 together after two threads.

**Why.** In memory a write transaction holds a lock from its start to its commit, so a second update waits and evaluates its `WHERE` on the committed result of the first. On disk each update evaluates its `WHERE` on a snapshot taken at its start and then writes its batch. Nothing makes a second update wait and nothing compares its snapshot with what was committed since, so two updates that read the same revision both write. Each write is atomic and each read is repeatable, which is what the documentation promises. A lost update is outside that promise.

**What it means for a project.** A guard on an expected value, a counter in the store, and any check-then-write in one request are safe on Oxigraph in memory and unsafe on Oxigraph on disk, unless the caller sends updates one at a time. One lock around the update call restores the guard, and reads need not take it. A caller who treats Oxigraph as a store that serialises its writers is right for the memory store and wrong for the on-disk one at this version. The confirmation step of an optimistic write does not detect the loss, since both writers find their own write. Whether the server behaves the same over HTTP is not measured, and its update handler calls the same `Store` with no lock (step 7), so treat it as unsafe until probed. Since the project chose this, expect it to stay until the design changes, and do not wait for a patch release. A report with a proposed writer lock is drafted in LATTICE's upstream reports note and not filed. This answers the isolation half of TSD-Q4 for Oxigraph. TSD-62 answers it for Fuseki on TDB2 by timing.

**Reproduce it.**

```python
import collections, tempfile, threading
import pyoxigraph as ox

def run(store, threads, target=1000):
    store.update("INSERT DATA { <urn:c> <urn:v> 0 }")
    def work(t):
        i = 0
        while True:
            n = int(next(iter(store.query("SELECT ?n WHERE { <urn:c> <urn:v> ?n }")))[0].value)
            if n >= target:
                return
            i += 1
            store.update(f"DELETE {{ <urn:c> <urn:v> {n} }} INSERT {{ <urn:c> <urn:v> {n + 1} . <urn:w:{t}:{i}> <urn:at> {n + 1} }} WHERE {{ <urn:c> <urn:v> {n} }}")
    pool = [threading.Thread(target=work, args=(t,)) for t in range(threads)]
    [t.start() for t in pool]
    [t.join() for t in pool]
    per = collections.Counter(r[0].value for r in store.query("SELECT ?x WHERE { ?w <urn:at> ?x }"))
    return sum(per.values()), sum(c > 1 for c in per.values())  # markers, revisions with more than one

print("memory", run(ox.Store(), 4))
with tempfile.TemporaryDirectory() as d:
    print("disk", run(ox.Store(d), 4))
```

A correct store prints 1,000 markers and 0 revisions with more than one. The result on disk varies from run to run, so a test of it asserts the memory store and reports the disk store.

### TSD-74. Jena in memory and TDB2, called in process, make a second write transaction wait, so a guarded update holds

**Evidence:** Observed on Apache Jena 5.1.0 called from Java 25 on an 8-core arm64 laptop running macOS, 2026-11-12, by a benchmark's probe and by a second probe written apart from it. Documented, since Jena describes a dataset's transactions as multiple readers and a single writer. The class members that hold the writer lock were listed from the 5.1.0 jars with `javap`, and the source was not read. Not measured: a guarded update sent to Fuseki over HTTP (TSD-62 has Fuseki by timing), several processes on one TDB2 directory, and any other version.

**Context.** TSD-73 found that Oxigraph on disk loses guarded writes. The same guard, one revision triple moved by a `DELETE`/`INSERT`/`WHERE` on its expected value, had to be probed on Jena before a design rested on it there.

**How we found it.**

1. *The probe of TSD-73, in Java.* Threads in one JVM share one dataset, `DatasetFactory.createTxnMem()` or `TDB2Factory.connectDataset` on a temporary directory. Each thread reads the counter `N` in a read transaction, sends the guarded update with its own marker in a write transaction of its own (`Txn.executeWrite`), and asks in a read transaction whether its marker exists. It stops at 1,000 in memory and at 100 on TDB2, where every commit is made durable (TSD-44). 1, 2, 4 and 8 threads, three runs a cell at two threads or more.
2. *The increment in the store,* with no read by the caller, 500 times a thread in memory and 50 on TDB2.
3. *A ledger writer through the same guard.* 1,000 requests in memory and 200 on TDB2 from 1, 2, 4 and 8 threads, each store then exported and replayed in commit order. Every guarded run, 10 in memory and 10 on TDB2, held one commit at each revision and equalled its replay. The same writer with no guard left 484 to 776 revisions of 1,000 with two commits in memory and 100 to 175 of 200 on TDB2, and raised no error.
4. *A second probe, written apart from the benchmark,* the program under Reproduce it, run three times. All 9 runs in memory confirmed 1,000 markers of 1,000 and all 9 on TDB2 confirmed 60 of 60, with no revision carrying more than one.
5. *The jars.* `javap -p` on `org.apache.jena.dboe.transaction.txn.TransactionCoordinator` (jena-dboe-transaction 5.1.0, which TDB2 uses) lists a `java.util.concurrent.Semaphore writersWaiting` with `acquireWriterLock(boolean)` and `releaseWriterLock()`. On `org.apache.jena.sparql.core.mem.DatasetGraphInMemory` (jena-arq 5.1.0) it lists a `transactionLock` and a `systemLock` beside `_begin(TxnType, ReadWrite)`.

**What the store does.**

```sparql
# stored beforehand: <urn:c> <urn:v> 0 . A writer that read N sends, with its own marker <urn:w:t:i>:
DELETE { <urn:c> <urn:v> N }
INSERT { <urn:c> <urn:v> N+1 . <urn:w:t:i> <urn:at> N+1 }
WHERE  { <urn:c> <urn:v> N }
```

Markers confirmed in the benchmark's probe, 3 runs a cell, where the target is correct, and the updates that found the counter already moved and wrote nothing.

| Threads | In memory, target 1,000 | lost races | TDB2, target 100 | lost races |
|---|---|---|---|---|
| 1 | 1,000 | 0 | 100 | 0 |
| 2 | 1,000, 1,000, 1,000 | 997, 999, 998 | 100, 100, 100 | 100, 100, 100 |
| 4 | 1,000, 1,000, 1,000 | 2,904, 2,979, 2,958 | 100, 100, 100 | 300, 300, 300 |
| 8 | 1,000, 1,000, 1,000 | 6,778, 6,574, 6,850 | 100, 100, 100 | 700, 700, 700 |

No revision carried more than one marker in any of the 20 runs, and the counter ended as one triple. The increment in the store ended at threads times the count as one triple in every run, for example 4,000 after eight threads of 500 in memory. The second probe lost 60, 180 and 420 races on TDB2 at 2, 4 and 8 threads in each of its three runs, and 987 to 993, 2,515 to 2,729 and 2,022 to 2,838 in memory.

**Why.** A Jena dataset admits one write transaction at a time. A second one waits at its start until the first has committed, so an update evaluates its `WHERE` on the first's result, and a stale guard matches nothing. This is Jena's documented transaction model, and the members listed in step 5 are where each dataset holds the lock. TDB2 loses exactly threads less one races a revision in both probes, which is what writers queued in arrival order behind one lock give, since every thread that read `N` sends its update and one of them wins. We did not read the source, so the fairness of the queue is inferred from that count.

**What it means for a project.** A guard on an expected value, a counter in the store, and a check-then-write in one request are safe on Jena in memory and on TDB2 called in process, as they are on Oxigraph in memory and are not on Oxigraph on disk (TSD-73). Two writes of the same statement do not conflict on Jena, since they never run at once, so a writer with no guard overwrites silently and nothing is raised. On TDB2 a commit costs 84 to 98 ms here, as TSD-44 found through Fuseki, so a guarded writer commits about ten times a second whatever the number of threads, and more threads only add lost races. A caller in process could instead hold one write transaction across its reads and its write, which needs no guard and no retry and is not available to a caller that speaks the SPARQL protocol. We did not measure that form. This answers the isolation half of TSD-Q4 for Jena in memory and TDB2 in process, and the identical-statement half for Jena.

**Reproduce it.** With Jena 5.1.0 (`jena-tdb2` and its dependencies) on the class path, run this as a single source file.

```java
import java.nio.file.Files;
import java.util.concurrent.atomic.AtomicInteger;
import org.apache.jena.query.*;
import org.apache.jena.system.Txn;
import org.apache.jena.tdb2.TDB2Factory;
import org.apache.jena.update.UpdateExecution;

public class Probe {
    static long one(Dataset ds, String q, String v) {
        return Txn.calculateRead(ds, () -> { try (QueryExecution qe = QueryExecution.dataset(ds).query(q).build()) { return qe.execSelect().next().getLiteral(v).getLong(); } });
    }
    static void update(Dataset ds, String u) { Txn.executeWrite(ds, () -> UpdateExecution.dataset(ds).update(u).execute()); }

    static void run(String name, Dataset ds, int threads, int target) throws Exception {
        update(ds, "INSERT DATA { <urn:c> <urn:v> 0 }");
        AtomicInteger lost = new AtomicInteger();
        Thread[] pool = new Thread[threads];
        for (int t = 0; t < threads; t++) {
            int id = t;
            pool[t] = new Thread(() -> {
                for (int i = 0; ; i++) {
                    long n = one(ds, "SELECT ?n WHERE { <urn:c> <urn:v> ?n }", "n");
                    if (n >= target) return;
                    String m = "<urn:w:" + id + ":" + i + ">";
                    update(ds, "DELETE { <urn:c> <urn:v> " + n + " } INSERT { <urn:c> <urn:v> " + (n + 1) + " . " + m + " <urn:at> " + (n + 1) + " } WHERE { <urn:c> <urn:v> " + n + " }");
                    if (one(ds, "SELECT (COUNT(*) AS ?c) WHERE { " + m + " <urn:at> ?x }", "c") == 0) lost.incrementAndGet();
                }
            });
            pool[t].start();
        }
        for (Thread th : pool) th.join();
        System.out.println(name + " threads " + threads + " markers " + one(ds, "SELECT (COUNT(?m) AS ?c) WHERE { ?m <urn:at> ?x }", "c") + " of " + target + ", revisions with more than one "
                + one(ds, "SELECT (COUNT(*) AS ?c) WHERE { SELECT ?x WHERE { ?m <urn:at> ?x } GROUP BY ?x HAVING (COUNT(?m) > 1) }", "c") + ", lost races " + lost.get());
        ds.close();
    }

    public static void main(String[] args) throws Exception {
        for (int threads : new int[] {2, 4, 8}) {
            run("memory", DatasetFactory.createTxnMem(), threads, 1000);
            run("tdb2", TDB2Factory.connectDataset(Files.createTempDirectory("probe-tdb2-").toString()), threads, 60);
        }
    }
}
```

A store that keeps the guard prints the target as its markers and 0 revisions with more than one. A test of it asserts both.

### TSD-75. On rdflib a pattern inside a named graph scans the whole store for its predicate, so a read over many graphs costs graphs times rows

**Evidence:** Source, read from rdflib 7.6.0, `rdflib/plugins/stores/memory.py`, `Memory.triples`. Observed twice. By a probe of a benchmark of a ledger's balance reads on rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph`, 2026-11-16, Python 3.14.10 on a 4-core x86_64 Linux machine, five reads a cell after one warm-up. And by a program written apart from it, under Reproduce it, on the same versions, 2026-11-16, Python 3.14.7 on an arm64 laptop running macOS, three reads a cell after one warm-up. Not measured: Jena, a store other than rdflib's `Memory`, and a pattern with a bound subject or object.

**Context.** A ledger's postings sat in named graphs, one for each group of accounts and period, and a balance was a sum over every graph a read covers, listed by `VALUES ?g`. After a change to the generated data the same number of rows sat in 1.59 times as many graphs. The read then took 1.55 times as long on rdflib and did not move on Oxigraph or Jena. We needed to know whether rdflib's cost was the rows or the graphs, since a partition is chosen to bound a read.

**How we found it.**

1. *The partition varied with the rows fixed.* The same 20,000 postings were stored with a period of 100, 200, 320 and 640 passes, which puts them in 969, 486, 306 and 156 named graphs, and the sum over all of them was read on rdflib and on Oxigraph. The rows folded are 20,000 in every cell.
2. *A program written apart from the benchmark,* with 6,000 and then 12,000 rows of four triples each in 30, 120 and 480 graphs, to see whether the cost of a graph is fixed or follows the rows.
3. *The source.* `Memory.triples` takes a pattern and a context. Only a pattern with nothing bound uses the index of a context's own triples. With the predicate bound and the subject and object unbound it walks `pos[predicate]`, every triple of that predicate in the whole store, and keeps a triple where `__triple_has_context` finds the context asked for.

**What the store does.**

```sparql
SELECT (SUM(?signed) AS ?sum) (COUNT(?p) AS ?n) WHERE {
  VALUES ?g { <urn:g:0> <urn:g:1> <urn:g:2> }     # every graph the read covers
  GRAPH ?g { ?p :position ?pos ; :micro ?mp ; :direction ?d ; :amount ?a . FILTER(?pos <= 20000) }
  BIND(IF(?d = :Debit, -?a, ?a) AS ?signed)
}
```

The benchmark's probe, 20,000 rows folded in every cell, median of five reads in ms:

| Named graphs | rdflib | ms a graph | Oxigraph |
|---|---|---|---|
| 156 | 12,159 | 78 | 245 |
| 306 | 20,708 | 68 | 214 |
| 486 | 32,059 | 66 | 229 |
| 969 | 59,000 | 61 | 343 |

A line through the four rdflib cells is 58 ms a graph and 0.16 ms a row, and it gives each cell to within 3%.

The second program, median of three reads in ms:

| Rows | Named graphs | rdflib | Oxigraph |
|---|---|---|---|
| 6,000 | 30 | 529 | 8.5 |
| 6,000 | 120 | 842 | 8.1 |
| 6,000 | 480 | 2,077 | 8.3 |
| 12,000 | 30 | 1,149 | 15.6 |
| 12,000 | 120 | 1,993 | 15.9 |
| 12,000 | 480 | 4,981 | 16.3 |

The cost of one more graph is 3.4 ms at 6,000 rows and 8.5 ms at 12,000, so it grows with the rows of the whole store, a little faster than in proportion here. Oxigraph follows the rows and not the graphs.

**Why.** rdflib evaluates the `GRAPH ?g` block once for each graph in the `VALUES` list. For the first triple pattern, whose predicate alone is bound, the memory store walks every triple of that predicate in every graph and tests each for membership of the graph asked for, as step 3 reads. So one graph costs the predicate's triples in the whole store, and a read over `G` graphs of a store holding `R` such rows costs about `G` times `R`, where an engine with an index that leads with the graph costs about `R`. The patterns after the first have their subject bound and are looked up by subject. We did not profile a run, so that the first pattern is where the time goes is read from the source and the two tables, and the small excess over proportion at 12,000 rows is not explained.

**What it means for a project.** On rdflib's memory store a partition into named graphs does not bound a read, and a finer partition makes a read that covers the whole history dearer though it folds the same rows. A read from a checkpoint lists few graphs and pays little. A cost measured on rdflib for a read over named graphs is a hypothesis for any other engine, and the reverse. Where rdflib is the test engine and another store is the production one, choose the partition on the production store.

**Reproduce it.** With `rdflib` and `pyoxigraph` installed, run this with a row count.

```python
import statistics, sys, time
import rdflib, pyoxigraph as ox

N = "urn:x:"
def rows(n, graphs):
    lit = lambda v: f'"{v}"^^<http://www.w3.org/2001/XMLSchema#integer>'
    out = []
    for i in range(n):
        g, p = f"<urn:g:{i * graphs // n}>", f"<urn:p:{i}>"
        d = "Debit" if i % 3 else "Credit"
        out.append(f"{p} <{N}position> {lit(i + 1)} {g} .\n{p} <{N}micro> {lit(0)} {g} .\n"
                   f"{p} <{N}direction> <{N}{d}> {g} .\n{p} <{N}amount> {lit(1 + i % 7)} {g} .\n")
    return "".join(out)
def query(n, graphs):
    listed = " ".join(f"<urn:g:{k}>" for k in range(graphs))
    return (f"SELECT (SUM(?s) AS ?sum) (COUNT(?p) AS ?n) WHERE {{ VALUES ?g {{ {listed} }} GRAPH ?g {{ ?p <{N}position> ?pos ; "
            f"<{N}micro> ?mp ; <{N}direction> ?d ; <{N}amount> ?a . FILTER(?pos <= {n}) }} BIND(IF(?d = <{N}Debit>, -?a, ?a) AS ?s) }}")
def timed(run):
    run()
    times = []
    for _ in range(3):
        start = time.perf_counter()
        result = run()
        times.append((time.perf_counter() - start) * 1000)
    return statistics.median(times), result
n = int(sys.argv[1]) if len(sys.argv) > 1 else 6000
for graphs in (30, 120, 480):
    data, q = rows(n, graphs), query(n, graphs)
    ds = rdflib.Dataset()
    ds.parse(data=data, format="nquads")
    store = ox.Store()
    store.load(data.encode(), format=ox.RdfFormat.N_QUADS)
    t_rdflib, a = timed(lambda: [tuple(int(x) for x in row) for row in ds.query(q)])
    t_oxigraph, b = timed(lambda: [tuple(int(x.value) for x in row) for row in store.query(q)])
    assert a == b and a[0][1] == n
    print(f"graphs {graphs} rows {a[0][1]} rdflib {t_rdflib:.0f} ms oxigraph {t_oxigraph:.1f} ms")
```

A store whose cost follows the graphs prints a time that rises with them at one row count, and a cost for each graph that rises with the row count.

### TSD-76. Jena overwrites a time set in advance for `NOW()`, once for each operation of an update request

**Evidence:** Source, read from the Apache Jena ARQ 6.2.0 jar's classes. Observed on ARQ 6.2.0 in memory (`DatasetGraphFactory.createTxnMem()`), called from OpenJDK 25.0.5 on an x86_64 Linux container, 2026-11-19, by a test of three cases run twice. Not measured: TDB2, Fuseki, and any other version.

**Context.** A simulator ran generated updates over a small dataset, to show what a write would do, and each step had to give the same result whenever it ran, at a time the step states. The generated updates read the clock with `NOW()`, for a stored time and for the month in the name of a graph. So we needed to know whether Jena lets a caller say what time `NOW()` returns.

**How we found it.**

1. *A probe.* One request of three `INSERT` operations, each binding `NOW()`, one naming a graph from `SUBSTR(STR(NOW()), 1, 7)`, run three ways with the time `2026-03-31T23:59:58Z` set in advance as `ARQConstants.sysCurrentTime`: on the execution with `UpdateExec.dataset(ds).update(req).set(...)`, on the dataset's context, and on the execution inside a write transaction. In every case each `NOW()` returned the clock, and the graph named was the current month's, not `2026-03`.
2. *The times.* The three operations of one request recorded three different times, for example `16:35:37.365`, `.422` and `.425`, and so in each of three runs.
3. *The classes.* `ExprSystem.eval`, which `E_Now` calls, reads `sysCurrentTime` from the context and fails where it is absent or not a node. `Context.setCurrentDateTime` writes it from `NodeFactoryExtra.nowAsDateTime()` without looking for a value already there. `UpdateProcessorBase` and `UpdateProcessorStreamingBase` call it, `UpdateEngineBase.setupContext` sets it again, and `QueryExecDataset.init` and `QueryEngineBase` call it for the `WHERE` of each operation. The parser builds `NOW()` as `E_Now`, not as a function the function registry looks up.

**What the store does.**

```sparql
INSERT { GRAPH <urn:g:one> { <urn:s> <urn:now> ?t } } WHERE { BIND(NOW() AS ?t) } ;
INSERT { GRAPH ?g { <urn:s> <urn:now> ?t } } WHERE { BIND(NOW() AS ?t) BIND(IRI(CONCAT("urn:g:log/", SUBSTR(STR(NOW()), 1, 7))) AS ?g) } ;
INSERT { GRAPH <urn:g:three> { <urn:s> <urn:now> ?t } } WHERE { BIND(NOW() AS ?t) }
```

Run with `2026-03-31T23:59:58Z` set as the current time on the execution or the dataset: three times read from the clock, each a few milliseconds after the last, and the graph `urn:g:log/` followed by the clock's month.

**Why.** Jena sets the current time in the context itself before each operation's evaluation, overwriting whatever a caller set, so `NOW()` always reads the clock at that operation's start. SPARQL 1.1 Query says every call of `NOW()` in one query execution returns the same value, and the Update recommendation does not say whether the operations of one request share one, so Jena is within the specification.

**What it means for a project.** A time cannot be given to `NOW()` through Jena's context, so an update that reads `NOW()` cannot be replayed at a stated time, and a test of it depends on the clock. The operations of one request read different times, so a request that runs across midnight at a month's end can name two months' graphs, and two stored times of one write can differ. A generated update that must be repeatable takes its time as a parameter. A caller that cannot change the update can replace each `E_Now` in the parsed request with a constant before running it, which changes what runs from the text it was given and should be shown as such.

**Reproduce it.** With Jena ARQ 6.2.0 on the class path, run this as a single source file. A Jena that honours a stated time prints `2026-03` for the month and the stated time three times.

```java
import org.apache.jena.graph.*;
import org.apache.jena.sparql.ARQConstants;
import org.apache.jena.sparql.core.*;
import org.apache.jena.sparql.exec.UpdateExec;
import org.apache.jena.sparql.expr.NodeValue;
import org.apache.jena.update.UpdateFactory;

public class Probe {
    public static void main(String[] args) {
        DatasetGraph ds = DatasetGraphFactory.createTxnMem();
        String req = """
            INSERT { GRAPH <urn:g:one> { <urn:s> <urn:now> ?t } } WHERE { BIND(NOW() AS ?t) } ;
            INSERT { GRAPH ?g { <urn:s> <urn:now> ?t } } WHERE { BIND(NOW() AS ?t) BIND(IRI(CONCAT("urn:g:log/", SUBSTR(STR(NOW()), 1, 7))) AS ?g) } ;
            INSERT { GRAPH <urn:g:three> { <urn:s> <urn:now> ?t } } WHERE { BIND(NOW() AS ?t) }
            """;
        Node pin = NodeValue.makeDateTime("2026-03-31T23:59:58Z").asNode();
        UpdateExec.dataset(ds).update(UpdateFactory.create(req)).set(ARQConstants.sysCurrentTime, pin).build().execute();
        ds.find(Node.ANY, Node.ANY, NodeFactory.createURI("urn:now"), Node.ANY).forEachRemaining(q -> System.out.println(q.getGraph() + " " + q.getObject().getLiteralLexicalForm()));
    }
}
```

### TSD-77. A decimal sum or product keeps its scale on rdflib and is canonical on Oxigraph

**Evidence:** Observed on rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph`, Python 3.14.10 on an x86_64 Linux container, 2026-11-24, by a compiler's tests that run a derived value on both engines and by a probe written apart from them. Source not read.

**Context.** A compiled mapping wrote a value derived by arithmetic, a monthly price times the periods in a year, onto each instance, and its tests ran it on both engines. The two engines wrote the same value under different terms.

**What the store does.**

```sparql
SELECT ?v WHERE { BIND(29.50 * 12 AS ?v) }
SELECT ?v WHERE { BIND(1.10 + 2.20 AS ?v) }
```

| Store | `29.50 * 12` | `1.10 + 2.20` |
|---|---|---|
| rdflib 7.6.0 | `"354.00"^^xsd:decimal` | `"3.30"^^xsd:decimal` |
| Oxigraph 0.5.13 | `"354"^^xsd:decimal` | `"3.3"^^xsd:decimal` |

**Why.** Not read. rdflib's result keeps the scale of its operands, as Python's `Decimal` arithmetic does, and Oxigraph writes the canonical form of the value, with no trailing zero. The two terms are equal values and different RDF terms.

**What it means for a project.** A value derived by arithmetic compares equal by value on both engines and differs as a term, so anything that compares terms differs: `sameTerm`, `DISTINCT`, a graph's isomorphism, a canonical serialisation and a digest of one. A test of a derived decimal compares values, and a digest over a derived decimal is taken of a canonical form the project writes itself, never of the engine's term.

**Reproduce it.** With `rdflib` and `pyoxigraph` installed, run each query above with `rdflib.Graph().query(q)` and `pyoxigraph.Store().query(q)`, and print the bound term's N-Triples form.

### TSD-78. A float or double divided by zero is unbound on rdflib and infinity on Oxigraph

**Evidence:** Observed on rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph`, Python 3.14.10 on an x86_64 Linux container, 2026-11-24, by a compiler's tests and by a probe written apart from them. Documented, since SPARQL 1.1 takes `/` from XPath's `op:numeric-divide`, under which a float or double divided by zero is an infinity or NaN and a decimal or integer divided by zero is an error. Source not read.

**Context.** A compiled quotient had to say what a division by zero gives, and its tests ran it on both engines.

**What the store does.**

```sparql
SELECT ?v WHERE { BIND("1.0"^^xsd:double / "0"^^xsd:double AS ?v) }
SELECT ?v WHERE { BIND(1.0 / 0 AS ?v) }
```

| Store | double or float by zero | decimal by zero |
|---|---|---|
| specification | `INF` | error, so unbound |
| rdflib 7.6.0 | unbound | unbound |
| Oxigraph 0.5.13 | `"INF"^^xsd:double`, and `"INF"^^xsd:float` for a float | unbound |

**Why.** Not read. Oxigraph follows XPath's division. rdflib raises an error for every numeric type, so it departs from the specification for a float or a double.

**What it means for a project.** A query that divides floats or doubles answers differently on the two engines where the divisor is zero. A project that wants one answer guards the divisor, for example `?n / IF(?d != 0, ?d, ?undefined)`, which leaves the result unbound on both. The departure is rdflib's to report upstream, if anyone does.

**Reproduce it.** As TSD-77, with the two queries above.

### TSD-79. rdflib evaluates a sub-select with the outer query's bindings, where SPARQL evaluates it on its own

**Evidence:** Observed on rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph`, Python 3.14.10 on an x86_64 Linux container, 2026-11-24, by a compiler's test of a join that keeps an instance only when its value names one match, and by a probe written apart from it. Documented, since SPARQL 1.1 evaluates a sub-select bottom up, so a variable the sub-select does not project is local to it. Source not read.

**Context.** A compiled join kept an instance only where its value named exactly one instance of a second class, with a grouped sub-select counting the matches. As first written, the sub-select reused the outer query's variable names, and on rdflib an instance whose value named two matches was linked to both.

**What the store does.**

```sparql
# data: <o1> <code> "C1" . <o2> <code> "C2" . <a> <id> "C1" . <b> <id> "C1" . <c> <id> "C2" .
SELECT ?o ?c WHERE {
  ?o <urn:code> ?code . ?c <urn:id> ?code .
  { SELECT ?o WHERE { ?o <urn:code> ?code . ?c <urn:id> ?code } GROUP BY ?o HAVING (COUNT(?c) = 1) }
}
```

| Store | Rows |
|---|---|
| specification | `(o2, c)` alone, since `o1`'s code names two |
| rdflib 7.6.0 | `(o1, a)`, `(o1, b)`, `(o2, c)` |
| Oxigraph 0.5.13 | `(o2, c)` |

**Why.** Not read. rdflib's rows are what a sub-select gives when each outer solution's `?c` and `?code` are fed into it, so each group counts one match. Oxigraph evaluates the sub-select on its own and joins on `?o` alone.

**What it means for a project.** A sub-select that counts or groups gives a different answer on rdflib wherever it reuses the name of an outer variable it does not project. Name a sub-select's own variables apart from the outer query's, which gives the specification's answer on both engines. The departure is rdflib's to report upstream, if anyone does.

**Reproduce it.** With `rdflib` and `pyoxigraph` installed, load the five triples above, with `urn:` IRIs, and run the query on `rdflib.Graph()` and `pyoxigraph.Store()`.

### TSD-80. A later operation of one update request sees what an earlier one wrote, so a receipt written first can gate the rest, on rdflib, Oxigraph and Jena in memory

**Evidence:** Observed, by three conformance tests of LATTICE's persistence compiler, `test_store_probes.py`, on rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena ARQ 5.1.0 in memory, 2026-11-24, Python 3.14.7 on an arm64 laptop running macOS. Observed again on 2026-11-25 on the same laptop: on Fuseki over TDB2 by HTTP at Jena 5.1.0 and 6.2.0, five repetitions a form, with a control whose later operations do not require the receipt, and on Oxigraph 0.5.13 on disk by one client, read again after the store was reopened. Not measured: two requests at once.

**Context.** A command that writes several rows must apply whole or not at all. Its operations cannot share one `WHERE`, since two of them end in an `OPTIONAL` that sweeps a graph and two sweeps in one pattern multiply. We wanted to know whether one request can instead write a receipt first, under a guard over every row the command touches, and have each later operation require that receipt beside its own row guard.

**How we found it.**

1. *A receipt first, then two operations.* One request of three operations, on a store holding two rows. The first inserts the receipt where both rows are at the revision planned and no receipt exists. The second and third each move one row where the receipt exists and the row is at its revision. Run with the rows as planned, and with one row moved.
2. *A guard over a list of rows.* The same request with the guard written as a `VALUES` list inside `FILTER NOT EXISTS`, so one pattern says every listed row is at its revision and every row to create is absent. Run with every row as planned, one moved, one missing, and one that should be absent present.
3. *The size of the list.* Thirty listed rows among a thousand others, and once among five thousand.

**What the store does.**

```sparql
INSERT { GRAPH <urn:r> { <urn:unit> <urn:p> <urn:receipt> } }
WHERE {
  FILTER NOT EXISTS { VALUES (?root ?seq) { (<urn:a> 1) (<urn:b> 4) }
                      FILTER NOT EXISTS { GRAPH <urn:m> { ?root <urn:seq> ?seq } } }
  FILTER NOT EXISTS { VALUES ?new { <urn:c> } GRAPH <urn:m> { ?new <urn:seq> ?any } }
  FILTER NOT EXISTS { GRAPH <urn:r> { <urn:unit> ?p ?o } }
} ;
DELETE { GRAPH <urn:m> { <urn:a> <urn:seq> 1 } }
INSERT { GRAPH <urn:m> { <urn:a> <urn:seq> 2 ; <urn:done> <urn:yes> } }
WHERE { GRAPH <urn:r> { <urn:unit> <urn:p> <urn:receipt> } GRAPH <urn:m> { <urn:a> <urn:seq> 1 } } ;
DELETE { GRAPH <urn:m> { <urn:b> <urn:seq> 4 } }
INSERT { GRAPH <urn:m> { <urn:b> <urn:seq> 5 ; <urn:done> <urn:yes> } }
WHERE { GRAPH <urn:r> { <urn:unit> <urn:p> <urn:receipt> } GRAPH <urn:m> { <urn:b> <urn:seq> 4 } }
```

On all three engines, with every row as planned the receipt is written and both rows move. In every other case, a row moved, a row missing or a row to create already present, the receipt is not written and neither row moves. The later operations see the receipt the first wrote in the same request, and see its absence.

Thirty listed rows among a thousand gave the same answers on each engine. Among five thousand, observed once and not a benchmark, the request took 0.01 s on Oxigraph, 0.11 s on Jena and 31.5 s on rdflib.

**Why.** SPARQL 1.1 Update has the operations of a request take effect in the order they are written, each on the store the one before it left. The three engines keep that for an operation that reads a graph an earlier operation of the request wrote. rdflib's cost follows TSD-75, a pattern inside a named graph scanning the store for its predicate.

**What it means for a project.** A command over several rows can be lowered to one request, its receipt first under a joint guard and every other operation requiring the receipt, where the store applies a request as one transaction (TSD-06, TSD-66). The guard decides once, so no later operation can apply alone. Each operation keeps its own `WHERE`, so no two sweeps meet in one pattern. It does not by itself hold against a second writer on a store that lets concurrent updates through (TSD-73). On rdflib keep the listed rows and the store small in a test.

**Reproduce it.** Load two rows, `<urn:a> <urn:seq> 1` and `<urn:b> <urn:seq> 4`, into graph `<urn:m>`, send the request above, and read graphs `<urn:r>` and `<urn:m>`. Then change `<urn:b>` to 5 before sending and read them again.

### TSD-81. dotNetRDF returns the one empty solution when a filter that names no variable is in or beside a pattern that matches nothing

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-04, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (the algebra for group graph patterns) gives `Join(Z, {})` as empty. Source not read. **Widened 2026-12-04.** The first text named `FILTER(true)` alone. It now says which filters fire, that the form beside a pattern that matches nothing and the form after a ground failure in a block are one finding, and that the row is returned where a `BIND` follows the block.

**Context.** dotNetRDF was added as a fourth engine to a project's SPARQL conformance probes. The probes run each case on rdflib, Oxigraph, Jena and dotNetRDF, and each cell where dotNetRDF differs is recorded as a finding. A persistence suite that generates guards meets this one.

**What the store does.** A group `{ FILTER(true) }` is the identity solution, and joined with a pattern that matches nothing it has no solution (SPARQL 1.1, the algebra for group graph patterns, `Join(Z, {})` is empty).

```sparql
SELECT * WHERE { { FILTER(true) } ?s ?p "nomatch" }
```

| Store | Rows |
|---|---|
| specification | none |
| rdflib, Oxigraph and Jena | none, with the pattern in a `GRAPH` block as well |
| dotNetRDF 3.5.2 (Leviathan) | one row with no bindings |

dotNetRDF does the same when the filter is inside the block after the failing pattern, as in the query below, where a ground match and then a ground failure make the block empty, so the query has no row.

```sparql
SELECT ?x WHERE { GRAPH <urn:g> { <urn:s> <urn:q> "3" . <urn:s> <urn:p> "nomatch" FILTER(true) } BIND(1 AS ?x) }
```

The filter that fires is one that names no variable: `FILTER(true)`, `FILTER EXISTS { <urn:s> <urn:q> "3" }` and `FILTER NOT EXISTS { <urn:s> <urn:z> "t" }`, and dotNetRDF returns one row for each. It agrees with the others for `FILTER(false)`, for a `NOT EXISTS` that names a variable, and for no filter at all, and with the failing pattern first. The row is returned where a `BIND` follows the block, and a persistence suite meets it in generated guards of that shape.

**Why.** Our reading is that a filter with no variable is evaluated as a solution of its own that survives the join, and we have not read the engine's source to confirm it.

**What it means for a project.** A generated guard written with a filter that names no variable fails open on dotNetRDF, since a row stands where there should be none. A guard puts its pattern before its filter, makes the filter name a variable the pattern binds, or tests the engine before it relies on the form.

**What a guard needs on dotNetRDF, as rules. Added 2026-12-05.** A guard here is a ground pattern that must match, a row at an expected sequence, with `FILTER NOT EXISTS` tests over ground patterns beside it, and before them a group that tests the parameters with a `FILTER` alone. The probes write one triple under each arrangement, for a case that should write and five that should not (a stale sequence, a deleted row, both, no row, and a claim already made), with nothing, a `BIND`, a pattern, an `OPTIONAL` or a `UNION` after the guard, 432 cells an engine. rdflib, Oxigraph and Jena write for the right case alone in every cell. dotNetRDF does the same when three rules hold.

1. **A group that holds a filter alone also binds a variable**, as in `{ BIND(1 AS ?anchor) FILTER(...) }`. Without the `BIND` dotNetRDF writes for failing cases wherever what follows the guard does not start with a `BIND`.
2. **A `FILTER NOT EXISTS` over a ground pattern never stands inside the `GRAPH` block whose patterns it guards.** Inside the block dotNetRDF writes for a stale sequence whatever else holds. It stands after the block, at the top of the `WHERE` or with the block in a group of their own, and dotNetRDF reads both alike.
3. **A group that holds the block and its tests needs no `BIND` of its own**, since it holds a pattern. A variable it binds is seen after it.

Rule 1 matters more with the group of rule 2. Where the parameter group has no `BIND`, the tests at the top of the `WHERE` let a stale sequence and a missing row through, and the tests in a group of their own let every failing case through. Why a project would choose the group is TSD-93.

**Reproduce it.** Run each query above on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and count the rows. The first needs a dataset that holds no literal `"nomatch"`, and the second one whose graph `<urn:g>` holds `<urn:s> <urn:q> "3"`. The probes that hold it are in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9`. The probe of the rules is `MSC5-30` in the same package on branch `spi/multi-store-architecture`.

### TSD-82. dotNetRDF returns a language-tagged literal with no text for ENCODE_FOR_URI

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-03, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `d415a0dd` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (17.4.3.11, ENCODE_FOR_URI) has `ENCODE_FOR_URI` encode every character outside the unreserved set. Source, read at dotNetRDF's tag `v3.5.2` on 2026-12-04, which gives the cause in **Why**. The entry first held the cause as a hypothesis from the result alone.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** `ENCODE_FOR_URI("a b/c:d")` is `"a%20b%2Fc%3Ad"` on rdflib, Oxigraph and Jena, which is what SPARQL 1.1 (17.4.3.11, ENCODE_FOR_URI) gives, every character outside the unreserved set encoded. dotNetRDF returns a literal whose value is empty and whose language tag is `a%20b/c:d`.

| Store | `ENCODE_FOR_URI("a b/c:d")` |
|---|---|
| specification, rdflib, Oxigraph and Jena | `"a%20b%2Fc%3Ad"` |
| dotNetRDF 3.5.2 (Leviathan) | a literal with an empty value and the language tag `a%20b/c:d` |

**Why.** The cause is read from the engine's source at its tag `v3.5.2`, where `ProcessEncodeForUriFunction` in `BaseExpressionProcessor.cs` builds the node with no value and the encoded text as its language tag, and encodes with a method that keeps reserved characters. The line is unchanged on its main branch at commit `2dba3ad` of 2026-11-15.

**What it means for a project.** A generated query does not build an IRI or a key with `ENCODE_FOR_URI` on dotNetRDF. The engine's result is not usable, and a project's conformance probes record it as it is.

**Reproduce it.** Evaluate `ENCODE_FOR_URI("a b/c:d")` in a `SELECT` expression on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and read the term each returns, its value and its language tag.

**Addendum, 2026-12-05, the function called by its XPath IRI, and what the empty value does in a query.** Observed on dotNetRDF 3.5.2, rdflib 7.6.0 and Oxigraph 0.5.13, by the program of TSD-94. Called by the IRI of the XPath function, the namespace `www.w3.org/2005/xpath-functions#` with `encode-for-uri` after it, as in `<IRI>(?x)`, dotNetRDF returns the plain string `"a%20b/c:d"` and not the empty literal, so its length is 9 and its language is empty. It encodes the space and leaves `/` and `:`, where the specification gives `"a%20b%2Fc%3Ad"`. rdflib returns no row for the function and Oxigraph refuses it as an unsupported custom function, so the comparison is the specification alone. The source has both forms call `Uri.EscapeUriString`, and only the keyword form builds the node with the encoded text as its language (`Query/BaseExpressionProcessor.cs`, lines 1750 to 1754 for the keyword form and 3096 to 3100 for the XPath form).

The empty value then fails in places beyond the result row. Each query below ran over one subject with the label `"a b/c:d"`, and rdflib and Oxigraph agree with each other.

| Query | rdflib and Oxigraph | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT (STRLEN(ENCODE_FOR_URI(?x)) AS ?n) ...` | `13` | a row with `?n` unbound |
| `SELECT (STR(ENCODE_FOR_URI(?x)) AS ?n) ...` | `"a%20b%2Fc%3Ad"` | `""` |
| `GROUP BY (ENCODE_FOR_URI(?x) AS ?g)` | one group, `"a%20b%2Fc%3Ad"` | one group, the language-tagged literal |
| `GROUP BY (STRLEN(ENCODE_FOR_URI(?x)) AS ?g)` and `GROUP BY (UCASE(ENCODE_FOR_URI(?x)) AS ?g)` | one group each, `13` and `"A%20B%2FC%3AD"` | `NullReferenceException` |
| `GROUP BY (CONCAT(ENCODE_FOR_URI(?x), "!") AS ?g)` | `"a%20b%2Fc%3Ad!"` | `"!"` |
| `GROUP BY (STR(ENCODE_FOR_URI(?x)) AS ?g)` | `"a%20b%2Fc%3Ad"` | `""` |
| `HAVING (ENCODE_FOR_URI(MIN(?x)) = "a%20b%2Fc%3Ad")` | one row | no row |
| `INSERT { ?s <urn:out> ?e } WHERE { ?s <urn:lbl> ?x . BIND(ENCODE_FOR_URI(?x) AS ?e) }`, and the same through a sub-select | inserts `"a%20b%2Fc%3Ad"` | `ArgumentException`, the language specifier `a%20b/c:d` does not conform to the Turtle 1.1 grammar |

`GROUP BY ENCODE_FOR_URI(?x)` with no `AS` and `ORDER BY ENCODE_FOR_URI(?x)` agree with the others. `GROUP BY (STRLEN(<XPath IRI>(?x)) AS ?g)` does not fail, since the XPath form has a value. A project that corrects the keyword form by rewriting the query has to reach each of these places, and TSD-98 says which of them an algebra optimiser cannot reach.

### TSD-83. dotNetRDF evaluates an aggregate inside an expression once for each solution, and COUNT(DISTINCT) over no rows has no row

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-04, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (18.2.4.1, grouping and aggregation) makes a select with an aggregate in an expression one group. Source not read. **Extended 2026-12-04** with the groups that have rows and an unbound counted variable, and `HAVING`.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena, among them the aggregate-error probes.

**What the store does.** SPARQL 1.1 (18.2.4.1, grouping and aggregation) makes a select with an aggregate in an expression, such as `SELECT (COUNT(*) + 1 AS ?n)`, one group and so one row.

| Store | Rows for `SELECT (COUNT(*) + 1 AS ?n)` over two default-graph triples |
|---|---|
| specification, rdflib, Oxigraph and Jena | one row |
| dotNetRDF 3.5.2 (Leviathan) | two rows, each of 3 |

dotNetRDF returns the row once for each solution of the pattern, so two default-graph triples give two rows of 3. `COUNT(DISTINCT ?o)` over no rows is 0 on the others, and dotNetRDF returns an unbound result. Forms that detect an error with `IF(COUNT(...))` are unbound in every group, and some aggregate-error cells return no row where Jena returns 0. The aggregate probes record each cell under TSD-83 or TSD-84 in `aggregate_error_expected.py`, in `tools/testing/sparql_probes`.

The same holds where a group has rows and each leaves the counted variable unbound, as with an `OPTIONAL` that found nothing. `SELECT ?s (COUNT(DISTINCT ?o) AS ?n) WHERE { ?s <urn:p> ?v OPTIONAL { ?s <urn:none> ?o } } GROUP BY ?s` gives 0 on the others and an unbound `?n` on dotNetRDF, and adding `HAVING (COUNT(DISTINCT ?o) != 5)` drops the group there, since the comparison is an error. `COUNT(?o)` without `DISTINCT` is 0 on all four.

**Why.** We read the grouping as not applied to an expression that wraps an aggregate, and `COUNT(DISTINCT)` as unbound when it has no value to count, as hypotheses.

**What it means for a project.** A generated aggregate keeps its aggregate as the whole of the projected expression, and wraps it in a sub-select or in the consumer, never in the same select, where dotNetRDF would otherwise repeat the row. A count of distinct values that a `HAVING` or a test reads uses `COUNT` without `DISTINCT` where the value is known to be unique, or reads an unbound count as 0 in the consumer.

**Reproduce it.** Load two triples into the default graph, run `SELECT (COUNT(*) + 1 AS ?n) WHERE { ?s ?p ?o }` on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and count the rows. Then run `COUNT(DISTINCT ?o)` over a pattern that matches nothing.

### TSD-84. dotNetRDF skips a row whose value is an error in SUM and GROUP_CONCAT, where the specification makes the aggregate an error

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-03, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `d415a0dd` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (18.5.1, the aggregate algebra) keeps an error from an expression in the list handed to a set function, and then `COUNT` removes error elements (18.5.1.2), `SUM` is an error (18.5.1.3) and `GROUP_CONCAT` is an error (18.5.1.7, with `CONCAT` in 17.4.3.12). The text does not decide `MAX` and `MIN` (TSD-43). **Corrected 2026-12-04.** The first text said that `COUNT(expr)` departs, and that Oxigraph and Jena return an unbound result for it. 18.5.1.2 removes the error element, so dotNetRDF's `COUNT(expr)` and Jena's agree with the text, and the story is in 7.9.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena, among them the aggregate-error probes.

**What the store does.** SPARQL 1.1 (18.5.1.3, 18.5.1.7) makes `SUM` and `GROUP_CONCAT` an error when an expression errors for a row, which leaves the result unbound. Oxigraph and Jena return an unbound result for them, and rdflib skips the row (TSD-43). dotNetRDF skips the row in every form, so `SUM`, `Max`, `GROUP_CONCAT` and `COUNT(expr)` give the value of the rows that remain, and `Min` is unbound where `Max` skips. For `SUM` and `GROUP_CONCAT` that is a departure. For `COUNT(expr)` it is what 18.5.1.2 asks, as on Jena, where Oxigraph 0.5.13 returns an unbound result and rdflib counts the row (TSD-43). `Max` skipping and `Min` unbound is the reading of TSD-43 in which a missing value sorts lowest, one of the two the text allows, so neither is a departure. The cells are in `aggregate_error_expected.py`, in `tools/testing/sparql_probes`, each marked with this number.

**Why.** No cause is recorded.

**What it means for a project.** A `SUM` or `GROUP_CONCAT` over a value that may be an error is not read as a signal that a row was in error, on dotNetRDF or rdflib, since the row is skipped and the aggregate has a value. A `COUNT(expr)` counts the rows whose expression has a value on dotNetRDF and Jena, and the tests that expect an unbound count mark Oxigraph as the one that differs. The decision-read-set and aggregate-error probes of nebularis/lattice record each form on every engine.

**Reproduce it.** Group rows of which one has a value that errors in the aggregate's expression, run each of `SUM`, `MAX`, `MIN`, `GROUP_CONCAT` and `COUNT(expr)` over it on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and compare the value each returns. The cases are in `aggregate_error_cases.py` in `tools/testing/sparql_probes`.

### TSD-85. dotNetRDF does not show a BIND the variable of a VALUES block before it

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-03, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `d415a0dd` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (18.2.2, the translation of a group) joins the VALUES block in the order the group gives. Source not read.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena, among them the decision-read-set probes.

**What the store does.** In the query below, the translation of a group (SPARQL 1.1, 18.2.2.6) joins the VALUES block in the order the group gives, so the BIND sees `?c` and returns 8.

```sparql
SELECT ?d WHERE { VALUES ?c { 7 } BIND(?c + 1 AS ?d) }
```

| Store | `?d` |
|---|---|
| specification, rdflib, Oxigraph and Jena | 8 |
| dotNetRDF 3.5.2 (Leviathan) | unbound |

The decision-read-set forms that bind a decision from a VALUES block therefore give 0 or unbound on dotNetRDF in every form, which has nothing to do with how it reads the error in the arithmetic.

**Why.** We read the BIND as scoped to the patterns before it and the VALUES block as joined after, as a hypothesis.

**What it means for a project.** A generated query puts a VALUES block in a sub-select or before the group, never as a sibling that a later BIND reads.

**Reproduce it.** Run the query above on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and read `?d`.

### TSD-86. dotNetRDF refuses a BIND that follows a triple pattern with no full stop

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-03, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `d415a0dd` on branch `claude/dotnet-engine-kit`. Documented, since the SPARQL 1.1 grammar (19.8) allows a GraphPatternNotTriples after a TriplesBlock with no `.`.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** The query below is accepted by rdflib, Oxigraph and Jena, since the grammar's GroupGraphPatternSub allows a GraphPatternNotTriples after a TriplesBlock with no `.` (SPARQL 1.1, 19.8 grammar).

```sparql
SELECT ?s WHERE { ?s ?p ?o BIND(1 AS ?x) }
```

| Store | Result |
|---|---|
| specification, rdflib, Oxigraph and Jena | accepted |
| dotNetRDF 3.5.2 (Leviathan) | the parser raises an error. It accepts `?o . BIND(...)` |

**Why.** No cause is recorded.

**What it means for a project.** Generated SPARQL writes a full stop before a BIND, which the other engines accept as well. LATTICE's driver of the dotNetRDF kit does so in `quads()`.

**Reproduce it.** Parse the query above with dotNetRDF 3.5.2, then parse it again with a full stop after `?o`.

### TSD-87. dotNetRDF divides two integers to an integer when the division is exact

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-03, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `d415a0dd` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (17.3, operator mapping) gives the quotient of two `xsd:integer` as `xsd:decimal`.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** SPARQL 1.1 (17.3 operator mapping) gives the quotient of two `xsd:integer` as `xsd:decimal`, so `6 / 3` is `2` with the decimal type.

| Store | `6 / 3` |
|---|---|
| specification, rdflib, Oxigraph and Jena | `2`, an `xsd:decimal` |
| dotNetRDF 3.5.2 (Leviathan) | an `xsd:integer` when the division is exact, a decimal otherwise |

**Why.** No cause is recorded.

**What it means for a project.** A projection's derived value of a division is the same number and a different term on dotNetRDF, as TSD-77 shows for a decimal sum, so a comparison is made as values and a digest is taken of a canonical form the project writes.

**Reproduce it.** Evaluate `6 / 3` in a `SELECT` expression on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and read the datatype of the result.

### TSD-88. dotNetRDF never passes the filter of an OPTIONAL that names a variable bound by a BIND over an unbound variable

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-04, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (the algebra's `LeftJoin`) makes the filter of an `OPTIONAL` a condition of the left join, which sees the variables of the left side. Source not read.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** The filter of an `OPTIONAL` is a condition of the left join and sees the variables of the left side (SPARQL 1.1, the algebra's `LeftJoin`). In the query below `?u` is bound nowhere, so `?l` is 1, the filter passes and `?o` is `"4"`.

```sparql
SELECT ?l ?o WHERE { ?s <urn:p> ?v . BIND(COALESCE(?u, 1) AS ?l) OPTIONAL { ?s <urn:q> ?o FILTER(?l = 1) } }
```

| Store | `?o` |
|---|---|
| specification, rdflib, Oxigraph and Jena | `"4"` |
| dotNetRDF 3.5.2 (Leviathan) | unbound, as if the filter had failed |

dotNetRDF agrees with the others when the `BIND` is a constant, `BIND(1 AS ?l)`, or an expression of a variable that is bound, `BIND(STRLEN(?v) AS ?l)`.

**Why.** Our reading is that the variable of an expression over something unbound is not seen by the filter inside the optional part, and we have not read the engine's source to confirm it.

**What it means for a project.** A generated optional part with a filter does not name a variable that a `BIND` over a possibly unbound variable introduces, on dotNetRDF. It moves the condition into the pattern, or binds the variable to a constant where it can. A test suite that runs generated queries on dotNetRDF can list the tests this fails under this number.

**Reproduce it.** Run the query above on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, over a dataset in which one subject has a `<urn:p>` value and `<urn:q> "4"`, and read `?o`. Then replace the `BIND` by `BIND(1 AS ?l)` and by `BIND(STRLEN(?v) AS ?l)`.

### TSD-89. dotNetRDF refuses a BIND over an unbound variable when a later pattern uses the variable the BIND introduces

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-04, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9` on branch `claude/dotnet-engine-kit`. Documented, since the SPARQL 1.1 grammar of a group graph pattern lets a pattern follow a `BIND`, with the rule that the variable a `BIND` introduces must not be used earlier in the group. Source not read.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** A `BIND` ends the pattern before it, and a pattern after it may use the variable it introduced, which the grammar allows (SPARQL 1.1, the grammar of a group graph pattern, and the rule that the variable of a `BIND` must not be used earlier in the group).

```sparql
SELECT ?g ?s WHERE { BIND(COALESCE(?x, "2") AS ?g) ?s <urn:p> ?g }
```

| Store | Result |
|---|---|
| specification, rdflib, Oxigraph and Jena | one row |
| dotNetRDF 3.5.2 (Leviathan) | an error that says it cannot create an `Extend` |

dotNetRDF does the same for `SELECT DISTINCT ?g ?s WHERE { BIND(COALESCE(?x, <urn:g>) AS ?g) GRAPH ?g { ?s <urn:p> ?o } }`. A second form, `SELECT ?g ?s WHERE { ?s <urn:p> ?x . BIND(STR(?x) AS ?g) ?s <urn:p> ?g }`, where `?x` is bound before the `BIND`, is refused with another message, that the variable has previously been used in the query. It accepts a `BIND` of a constant, and `<urn:s> <urn:p> ?x . BIND(STR(?x) AS ?g) ?s <urn:p> ?g` with a constant subject.

**Why.** Our reading is that the translation of the group splits it at the `BIND` and checks the variable against the pattern after the split, as a hypothesis.

**What it means for a project.** A generated query does not put a pattern that uses a bound variable after the `BIND` that introduces it, on dotNetRDF. It binds the variable in a sub-select, or with `VALUES`, and joins the pattern to that. A test suite that runs generated queries on dotNetRDF can list the tests that raise it under this number.

**Reproduce it.** Run each query above on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, and read the rows or the error.

### TSD-90. dotNetRDF matches a node after an earlier step of a sequence path of three steps or more that ends in an optional step, when the object is bound

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-04, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (the evaluation of property paths) gives a sequence path with an optional last step the nodes reached by the steps in order. Source not read.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** A sequence path `<urn:a>/<urn:b>/<urn:c>?` from `<urn:n6>` over the chain `n6 a n7`, `n7 b n8`, `n8 c n9` reaches `n8`, where the optional step takes zero steps, and `n9`, where it takes one, and never `n7`, which is one step in (SPARQL 1.1, the evaluation of property paths). All four engines return `n8` and `n9` for the first query below.

```sparql
SELECT ?o WHERE { <urn:n6> <urn:a>/<urn:b>/<urn:c>? ?o }
```

Where the object is bound, by `VALUES ?o { <urn:n7> }` before the path or by `FILTER(?o = <urn:n7>)` after it, the engines differ.

| Store | Rows with `?o` bound to `<urn:n7>` |
|---|---|
| specification, rdflib, Oxigraph and Jena | none, and none for `n6` |
| dotNetRDF 3.5.2 (Leviathan) | a row for `n7` and for `n6`, with the `*` form of the path too |

The form a generated guard takes, below, returns no row on dotNetRDF, since every node counts as reachable, and returns `n1`, `n6` and `n7` on the others, which is what `MINUS` gives on dotNetRDF too.

```sparql
SELECT DISTINCT ?s WHERE { ?s ?p ?o FILTER NOT EXISTS { <urn:n6> <urn:a>/<urn:b>/<urn:c>? ?s } }
```

The two-step path `<urn:a>/<urn:b>?`, the free object and the path in a sub-select agree on all four.

**Why.** Our reading is that with a bound object the engine evaluates the steps from the object backwards and stops early on the optional step, which we hold as a hypothesis.

**What it means for a project.** A generated guard over a path of three steps or more that ends in an optional or repeated step uses `MINUS`, or a sub-select that leaves the object free and filters outside it, on dotNetRDF, and never `FILTER NOT EXISTS` or `VALUES` over the path. A test suite that runs generated queries on dotNetRDF can list the tests this fails under this number.

**Reproduce it.** Load the chain `n6 a n7`, `n7 b n8`, `n8 c n9` and run each query above on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena. For the second, bind `?o` once by `VALUES` and once by `FILTER`. The guard needs further nodes `n1` and others in the dataset to show the difference.

**Addendum, 2026-12-05.** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, in the four modes of TSD-104 (case D6 there). The rows also come back several times, and the same happens with `*` and with a `FILTER` in place of `VALUES`. The data is the chain `ex:n0 skos:broader ex:n1`, then `ex:n1` to `ex:n2`, `ex:n2` to `ex:n3` and `ex:n3` to `ex:n4`, and `P` is `skos:broader/skos:broader/skos:broader?`.

| Query | Expected | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT ?o WHERE { VALUES ?o { ex:n1 } ex:n0 P ?o }` | no row | `ex:n1` four times, in all four modes |
| `SELECT ?o WHERE { VALUES ?o { ex:n3 } ex:n0 P ?o }` | `ex:n3` once | `ex:n3` six times |
| the same with `skos:broader/skos:broader/skos:broader*` and `ex:n1` | no row | `ex:n1` twice |
| the same with `*` and `ex:n4` | `ex:n4` once | `ex:n4` three times |
| `SELECT ?o WHERE { ex:n0 P ?o . FILTER(?o = ex:n1) }` | no row | `ex:n1` four times when the algebra optimiser is on (`default`, `no-query-opt`), right when it is off, since it moves the filter into the pattern |
| `VALUES ?o { ex:n1 } ex:n0 skos:broader/skos:broader ?m . ?m skos:broader? ?o` | no row | `ex:n1` twice, in all four modes |
| `SELECT ?s WHERE { VALUES ?s { ex:n1 ex:n2 } FILTER NOT EXISTS { ex:n0 P ?s } }` | `ex:n1` | no row, in all four modes |

The path in a sub-select joined with `VALUES`, `{ SELECT ?o WHERE { ex:n0 P ?o } } VALUES ?o { ex:n1 }`, gave the expected rows, and so did the same for `*` with `ex:n4`. Splitting at the star, `ex:n0 skos:broader/skos:broader ?m . ?m skos:broader* ?o . VALUES ?o { ex:n4 }`, passes for `*` and not for `?`, as the sixth row shows. `MINUS` in place of `FILTER NOT EXISTS` gave `ex:n1`.

### TSD-91. dotNetRDF adds no solution for an empty group that is a branch of a UNION when the other branch has solutions

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, up to 2026-12-04, by the probes in `tools/testing/sparql_probes` of nebularis/lattice at `45c483d9` on branch `claude/dotnet-engine-kit`. Documented, since SPARQL 1.1 (the algebra of group graph patterns and union) gives the empty group one solution. Source not read.

**Context.** Found by the probes of TSD-81, which run dotNetRDF beside rdflib, Oxigraph and Jena.

**What the store does.** The empty group `{ }` has one solution, the identity of a join, and a union has the solutions of both branches, so `{ A } UNION { }` has the solutions of `A` and one empty one (SPARQL 1.1, the algebra of group graph patterns and union).

```sparql
SELECT ?s ?x WHERE { ?s <urn:p> "2" { ?x <urn:q> ?z } UNION { } }
```

| Store | Rows |
|---|---|
| specification, rdflib, Oxigraph and Jena | two, one with `?x` bound and one with it unbound |
| dotNetRDF 3.5.2 (Leviathan) | the first only |

`SELECT (COUNT(*) AS ?n) WHERE { { } UNION { } }` is 2 on the others and 0 on dotNetRDF. A branch that holds a `BIND`, `{ BIND(1 AS ?w) }`, counts as a solution on all four, so the departure is the branch with no pattern at all. rdflib drops a row that is wholly unbound (TSD-10), so each probe projects a bound variable.

**Why.** Our reading is that the empty group is turned into a pattern that matches nothing in a union, as a hypothesis.

**What it means for a project.** A generated union does not rely on an empty branch for the case where nothing matched, on dotNetRDF. It states that case as a branch with a `BIND` or a `VALUES` row. A test suite that runs generated queries on dotNetRDF can list the tests this fails under this number.

**Reproduce it.** Run each query above on dotNetRDF 3.5.2 in memory and on rdflib, Oxigraph or Jena, over a dataset in which one subject has `<urn:p> "2"`, and count the rows.

### TSD-92. A group of constant tests in the `WHERE` of an update adds no measurable time on Oxigraph and Jena

**Evidence:** Observed on Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena 5.1.0 in memory, Python 3.14.7 on an arm64 macOS machine with 8 logical cores, 2026-12-05, on the named-graph replaces that nebularis/lattice generates at `e6ca24b4`. Not specified, since the cost is the evaluator's.

**Context.** A generated update holds its guards as one group at the top of its `WHERE`, a `FILTER` over tests of the parameters. TSD-81 gives that group a `BIND` of a constant so that dotNetRDF reads it, and we needed to know what the group and the `BIND` cost elsewhere.

**What the store does.** One replace of a graph of M triples with no guard group, with a group that holds one `FILTER` of four constant tests, and with the same group led by `BIND("1"^^xsd:integer AS ?guardAnchor)`. The best of 7 runs in milliseconds, the three texts interleaved.

| Store | Replace | M | No group | `FILTER` | `BIND` and `FILTER` |
|---|---|---|---|---|---|
| Oxigraph | whole state in the template | 100 | 5.50 | 5.55 | 5.54 |
| Oxigraph | whole state in the template | 300 | 45.20 | 44.40 | 45.99 |
| Oxigraph | whole state in the template | 1,000 | 476.76 | 474.89 | 481.91 |
| Oxigraph | a delta of one triple | 3,000 | 0.16 | 0.18 | 0.19 |
| Jena | whole state in the template | 100 | 55.04 | 55.05 | 55.31 |
| Jena | whole state in the template | 300 | 447.38 | 447.14 | 448.35 |
| Jena | whole state in the template | 1,000 | 5,342.68 | 5,417.51 | 5,380.13 |
| Jena | a delta of one triple | 3,000 | 1.24 | 1.34 | 1.36 |

Each text with a group is within 2 per cent of the text with none on the whole-state replace, and they move both ways. On the delta replace the group reads 0.02 to 0.12 ms higher, which is the resolution of the measurement.

**Why.** Our reading is that a group with no pattern over the store has one solution, so its tests run once whatever the update writes, as a hypothesis.

**What it means for a project.** A guard group of constant tests is free at these sizes on both stores, with or without a constant `BIND`, so the form a third engine needs can be chosen for that engine alone. A guard that reads the store is another matter (TSD-93). The replace of an aggregate owned through a property was not timed.

**Reproduce it.** Render a generated replace with no guards, add each group as the first element of its `WHERE`, and time each text on a fresh store after one create, interleaved.

### TSD-93. On Oxigraph a `FILTER NOT EXISTS` at the top of a group that also holds a large `UNION` adds 3 to 5 per cent to an update, and none in a group of its own

**Evidence:** Observed on Oxigraph 0.5.13 through `pyoxigraph`, Python 3.14.7 on an arm64 macOS machine with 8 logical cores, 2026-12-05, on the rows replaces that nebularis/lattice generates at `e6ca24b4` and at its parent, whose texts differ by the place of one filter. Not specified, since the scope of a filter is its group (SPARQL 1.1, 5.2.2) and the cost is the evaluator's. Source not read. Jena 5.1.0 timed in the note of 2026-12-05 below. rdflib and dotNetRDF not timed.

**Context.** TSD-81 moves a `FILTER NOT EXISTS` out of a `GRAPH` block to the top of the `WHERE`, which changes no result on any store. The same `WHERE` holds a union whose branches carry a payload as `VALUES` rows, about three solutions for each triple of the graph replaced.

**What the store does.** One replace of M triples, checked after each run, with the filter inside the `GRAPH` block that binds its variables (before) and at the top of the `WHERE` beside the union (after). A second filter of the same kind stands at the top in both. The median of the best of three replaces in milliseconds, 40 rounds to 1,000 triples, 30 at 3,000 and 12 at 10,000, the texts in rotated order, and the median of the paired differences as a share.

| Aggregate | M | Before | After | Difference | Two copies of the text before |
|---|---|---|---|---|---|
| a named graph | 100 | 2.36 | 2.45 | +3.9% | +0.1% |
| a named graph | 300 | 6.81 | 7.05 | +3.5% | 0.0% |
| a named graph | 1,000 | 23.34 | 24.19 | +3.7% | +0.1% |
| a named graph | 3,000 | 70.01 | 72.72 | +4.6% | +1.1% |
| a named graph | 10,000 | 233.80 | 242.55 | +3.7% | +0.1% |
| owned through a property | 100 | 2.68 | 2.79 | +4.1% | 0.0% |
| owned through a property | 300 | 7.65 | 7.94 | +3.9% | 0.0% |
| owned through a property | 1,000 | 25.92 | 26.88 | +3.6% | +0.1% |
| owned through a property | 3,000 | 79.43 | 82.17 | +3.0% | -0.2% |
| owned through a property | 10,000 | 269.35 | 276.27 | +3.3% | -1.2% |

The text after was slower in at least 38 of 40, 26 of 30 and 11 of 12 rounds, and the 95 per cent interval of each difference excludes zero. With the moved filter taken out, the text after took the time of the text before, within 0.4 per cent at 300 and 3,000 triples, over 25 and 20 rounds. With both filters and the pattern that binds their variables in a group of their own before the union, it took 2.7 to 3.5 per cent less than the text before at those sizes, faster in 44 of 45 rounds for each aggregate.

**Added 2026-12-05, the group as a generator writes it.** nebularis/lattice then generated the group, and the same runs gave the generated text 1.8 to 3.2 per cent less than the text before on Oxigraph at 100 to 10,000 triples, against 3.6 to 4.7 per cent more for the filter at the top. The 95 per cent interval of the group's difference is below zero in nine cells of ten and reaches zero for a named graph at 10,000 triples, so that cell shows the group no slower and does not show it faster. On Jena 5.1.0 in memory, one replace a run over 10 to 15 rounds at 300 to 3,000 triples, the filter at the top cost nothing, within 0.8 per cent either way, and the group took 7.3 to 9.0 per cent less than the text before. The four engines read the group alike (TSD-81, its rules).

**Why.** The cost grows with the union's solutions and goes when the filter leaves the union's group, so our reading is that Oxigraph tests a filter at the top of a group against each solution of the group and does not move it ahead of a union, as a hypothesis. TSD-27 measured the same order of difference for a plain filter in a query.

**What it means for a project.** A guard that reads the store, written at the top of a group beside a pattern with many solutions, is paid for once a solution on Oxigraph. Where a few per cent matters, put the guards and the pattern that binds their variables in a group of their own, which is the same query when the guards read only what that group binds (TSD-27), and probe the form on every engine the project runs before relying on it.

**Reproduce it.** Render the generated rows replace at both commits, fill each with the same payload, and time them on a fresh store after one create, interleaved, with a second copy of one text as the control.

### TSD-94. dotNetRDF leaves the optional part unbound when the filter of an OPTIONAL is an EXISTS over a pattern that names a variable the optional part does not bind

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph` run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by a small C# program that parsed each query with `SparqlQueryParser`, ran it with `LeviathanQueryProcessor` over one in-memory graph and printed the rows, and a Python script that ran the same text on the other two. Neither is kept in this record. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`, as a fault of any `EXISTS` in an `OPTIONAL` filter. Our re-run narrowed it to the form below. Documented, since SPARQL 1.1 makes the filter of an `OPTIONAL` a condition of `LeftJoin` and evaluates `EXISTS` for each solution with that solution substituted into the pattern (17.4.1.4). Source read at dotNetRDF's tag `v3.5.2` for the filter of a left join (`Query/Algebra/BaseMultiset.cs`, lines 193 to 405) and for `EXISTS` (`Query/LeviathanExpressionProcessor.cs`, lines 103 to 251). It gives a mechanism that fits and not a traced cause.

**Context.** A project corrects TSD-82 on dotNetRDF by rewriting its queries, and the spike put `FILTER EXISTS` in the filter of an `OPTIONAL` among its cases. It found that the optional variable stayed unbound, with no function in the query. We varied the pattern of the `EXISTS` to see what the fault needs.

**What the store does.** Over the graph below, the filter holds for both subjects, so `?o` is bound in both rows.

```
<urn:s1> <urn:p> "a" ; <urn:q> "4" ; <urn:kind> "k1" .
<urn:s2> <urn:p> "b" ; <urn:q> "5" ; <urn:kind> "k2" .
```

```sparql
SELECT ?s ?o WHERE { ?s <urn:p> ?v OPTIONAL { ?s <urn:q> ?o FILTER EXISTS { ?s <urn:kind> ?k } } }
```

| Store | Rows |
|---|---|
| specification, rdflib and Oxigraph | two, with `?o` `"4"` for `<urn:s1>` and `"5"` for `<urn:s2>` |
| dotNetRDF 3.5.2 (Leviathan) | two, with `?o` unbound in both |

The departure depends on the variables the pattern of the `EXISTS` names. dotNetRDF agrees with the others when the pattern names no variable, or only variables that the optional part's own pattern binds, and departs when it names one the optional part does not bind, including one that the left side binds.

| `EXISTS` in the filter of the optional part `?s <urn:q> ?o` | dotNetRDF |
|---|---|
| `EXISTS { ?s <urn:kind> "k1" }`, `NOT EXISTS { ?s <urn:kind> "k1" }`, `EXISTS { <urn:s1> <urn:kind> "k1" }`, `EXISTS { ?s <urn:p> "a" }`, `EXISTS { ?s <urn:kind> "k1" . ?s <urn:p> "a" }` | agrees |
| `EXISTS { ?s <urn:q> ?o }`, which names `?o`, bound by the optional pattern | agrees |
| the optional pattern extended to `?s <urn:q> ?o . ?s <urn:kind> ?k`, with `EXISTS { ?s <urn:kind> ?k }`, and likewise for `?s <urn:p> ?v2` and `?v` | agrees |
| `EXISTS { ?s <urn:kind> ?k }`, and the same in parentheses as `FILTER(EXISTS { ... })` | departs |
| `EXISTS { ?s <urn:kind> ?k FILTER(?k = "k1") }` | departs, `?o` unbound for `<urn:s1>` as well |
| `NOT EXISTS { ?s <urn:kind> ?k FILTER(?k = "k9") }`, which holds for both | departs |
| `EXISTS { <urn:s1> <urn:kind> ?k }`, `EXISTS { ?z <urn:kind> ?k }` | departs |
| `EXISTS { ?s <urn:p> ?v }`, where `?v` is bound on the left side only | departs |
| `EXISTS { ?s <urn:kind> ?k . ?s <urn:q> ?o }`, `EXISTS { ?s <urn:p> ?v2 }` | departs |
| the optional pattern extended to `?s <urn:q> ?o . ?s <urn:kind> ?k`, with `EXISTS { ?s <urn:kind> ?k . ?s <urn:p> ?v }`, which also names `?v` | departs |

dotNetRDF also agrees where the same `EXISTS` stands outside the `OPTIONAL` (`?s <urn:p> ?v FILTER EXISTS { ?s <urn:kind> ?k } OPTIONAL { ?s <urn:q> ?o }`) and where the optional filter is no `EXISTS` (`FILTER(?v = "a")`). Parsing the query with `QueryOptimisation = false` changes nothing.

**Why.** The source shows how an error would give this result and we did not observe one. `BaseMultiset.LeftJoin` (line 193) and `EvalLeftJoin` (line 343) evaluate the filter for each joined solution in a context made over the multiset being joined (line 202), built by a constructor that sets the binder and the options and no query and no dataset (`Query/SparqlEvaluationContext.cs`, lines 85 to 91). An exception from the filter is caught, the joined solution is dropped and the left solution is kept with nothing added (`BaseMultiset.cs`, lines 397 to 405), which is the rows we see. `EXISTS` evaluates its pattern against that context (`EvaluateExistsPattern`, `LeviathanExpressionProcessor.cs`, lines 137 to 251). Our reading is that this step throws for the departing forms. We did not catch the exception and do not know why the forms that name only variables of the optional part avoid it (TSD-Q38).

**What it means for a project.** A generated optional part with an `EXISTS` or `NOT EXISTS` in its filter names in the `EXISTS` pattern only variables that its own pattern binds, as the agreeing forms do. A test suite that runs generated queries on dotNetRDF can list the tests this fails under this number.

**Reproduce it.** Load the graph above. Run each query on dotNetRDF 3.5.2 in memory and on rdflib or Oxigraph and read `?o` in each row.

### TSD-95. dotNetRDF evaluates a FILTER inside EXISTS without the variables bound outside the EXISTS

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph` run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-94 and the graph given there. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`. Documented, since SPARQL 1.1 evaluates `EXISTS` with the current solution substituted into the pattern (17.4.1.4), so a filter inside the pattern reads the variables bound outside it. Source read at dotNetRDF's tag `v3.5.2`, `Query/LeviathanExpressionProcessor.cs`, lines 103 to 251.

**Context.** The spike found that a filter inside an `EXISTS` returned nothing when it named a variable bound outside the `EXISTS`. It is not tied to any function, and a project that puts a test of an outer variable inside an `EXISTS` meets it.

**What the store does.** The outer pattern binds `?x`, and the filter inside tests it. The filter holds for `<urn:s1>` alone, so the query has one row.

```sparql
SELECT ?s WHERE { ?s <urn:p> ?x FILTER EXISTS { ?s <urn:kind> ?k FILTER(STR(?x) = "a") } }
```

| Store | Rows |
|---|---|
| specification, rdflib and Oxigraph | `<urn:s1>` |
| dotNetRDF 3.5.2 (Leviathan) | none |

The filter fails on dotNetRDF whatever it does with the outer variable, as if the variable were unbound.

| Filter inside the `EXISTS` | specification, rdflib and Oxigraph | dotNetRDF |
|---|---|---|
| `FILTER(?x = "a")` | `<urn:s1>` | none |
| `FILTER(?k = "k1" && ?x = "a")` | `<urn:s1>` | none |
| `FILTER(BOUND(?x))` | `<urn:s1>` and `<urn:s2>` | none |
| `FILTER(?y = "a")`, with `BIND("a" AS ?y)` outside the `EXISTS` | `<urn:s1>` and `<urn:s2>` | none |
| `FILTER(STR(?x) = "a")` in a `NOT EXISTS` | `<urn:s2>` | `<urn:s1>` and `<urn:s2>` |
| `FILTER(?k = "k1")`, which names only a variable of the pattern | `<urn:s1>` | `<urn:s1>` |
| `?s <urn:kind> ?k . ?s <urn:p> ?x FILTER(STR(?x) = "a")`, the pattern binds `?x` itself | `<urn:s1>` | `<urn:s1>` |

**Why.** `EvaluateExistsPattern` turns the pattern into algebra and evaluates it once for the whole input (`LeviathanExpressionProcessor.cs`, lines 137 to 160), then matches its solutions to the input solutions on the variables they share (lines 163 to 249). It does not substitute each solution into the pattern. Our reading is that a filter inside the pattern therefore sees only the variables the pattern binds, as a hypothesis, since we did not trace the evaluation of the filter.

**What it means for a project.** A generated `EXISTS` or `NOT EXISTS` does not name an outer variable in a filter inside its pattern on dotNetRDF. It binds the variable again inside the pattern with a triple pattern, as the last row does, or tests it in a filter outside the `EXISTS`.

**Reproduce it.** Load the graph of TSD-94. Run each query on dotNetRDF 3.5.2 in memory and on rdflib or Oxigraph, and list the subjects.

### TSD-96. dotNetRDF orders strings by the current culture in MIN and MAX and by code point in ORDER BY

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph` run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-94, with the current culture the invariant culture and the platform's globalisation library on. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`. Documented, since SPARQL 1.1 maps `<` on two strings to `fn:compare` (17.3) and takes `MAX` from the order of `ORDER BY` (TSD-43). rdflib, Oxigraph and dotNetRDF's own `ORDER BY` order strings by code point. Source read at dotNetRDF's tag `v3.5.2` and named in **Why**.

**Context.** The spike compared `MIN` and `MAX` of plain strings, found them off and had no reference for them. We compared them with rdflib and Oxigraph and with dotNetRDF's own `ORDER BY`.

**What the store does.** Code point order puts `"B"` before `"Z"`, `"Z"` before `"a"` and `"a"` before `"b"`.

```sparql
SELECT (MIN(?x) AS ?lo) (MAX(?x) AS ?hi) WHERE { VALUES ?x { "B" "a" "Z" "b" } }
```

| Store | `?lo`, `?hi` |
|---|---|
| specification, rdflib and Oxigraph | `"B"`, `"b"` |
| dotNetRDF 3.5.2 (Leviathan) | `"a"`, `"Z"` |

Over `"a" "B" "_" "Ab" "ab" "é" "e" "f"` the others give `"Ab"` and `"é"`, and dotNetRDF gives `"_"` and `"f"`. dotNetRDF's own `ORDER BY ?x`, `ORDER BY STR(?x)` and `ORDER BY DESC(?x)` over the same values agree with the others, as does `?x < "b"`, so its aggregate disagrees with its ordering. Language-tagged strings agree in `MIN` and `MAX` too, `"B"@en` and `"b"@en`. With the .NET globalisation-invariant mode on (`DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`), dotNetRDF gives `"B"` and `"b"`, so the order is the platform's culture order. The invariant, `en-US` and `sv-SE` cultures gave the same result on these values.

**Why.** `ProcessMax` and `ProcessMin` sort the values with `new SparqlOrderingComparer(culture, options)` (`Query/LeviathanAggregateProcessor.cs`, lines 292 and 318), the options being ordinal by default (`Core/Options.cs`, line 285). The values are `IValuedNode`, so the sort calls the `Compare(IValuedNode, IValuedNode)` overload (`Query/SparqlOrderingComparer.cs`, line 228). It compares two `xsd:string` values with `string.CompareTo` (line 315), which uses the current culture and ignores the comparer's options. `ORDER BY` compares `INode` values (`Query/LeviathanQueryProcessor.cs`, lines 1849 and 1892), which reach the overload that applies the options (`SparqlOrderingComparer.cs`, line 114). A language-tagged string has no supported datatype, and falls to node ordering, which is by code point.

**What it means for a project.** A `MIN` or `MAX` over strings does not give the same row on dotNetRDF as on the other stores, and the row depends on the machine's culture and globalisation setting. A generated query takes the least or the greatest string with `ORDER BY` and `LIMIT 1`, or compares in a form that reaches the ordinal comparer, until the engine is changed.

**Reproduce it.** Run the query above on dotNetRDF 3.5.2 in memory and on rdflib or Oxigraph, with the same values in an `ORDER BY`. Run dotNetRDF again with `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`.

### TSD-97. dotNetRDF evaluates a BIND that is not the first after a pattern without the variables bound before it, when query optimisation is off in the parser

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph` run beside it, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-94 with each query parsed twice, by `SparqlQueryParser` with its default and with `QueryOptimisation = false`, and by the algebra that `SparqlQuery.ToAlgebra()` prints for each. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`, whose variant parsed with `QueryOptimisation = false` had ten cases fail on engine faults. Documented, since SPARQL 1.1 translates a `BIND` to an `Extend` over the pattern before it (18.2.2.6). Source read at dotNetRDF's tag `v3.5.2`, `Parsing/SPARQLQueryParser.cs`, lines 3557 to 3567.

**Context.** A project that avoids the engine's own placement of filters and binds parses its queries with `QueryOptimisation = false`, a setting of the parser that rdflib and Oxigraph have no counterpart of.

**What the store does.** Each `BIND` extends what stands before it, so `?b` is 2.

```sparql
SELECT ?b WHERE { BIND(1 AS ?a) BIND(?a + 1 AS ?b) }
```

| Store | Parse | `?b` |
|---|---|---|
| specification, rdflib and Oxigraph | no such setting | `2` |
| dotNetRDF 3.5.2 (Leviathan) | default | `2` |
| dotNetRDF 3.5.2 (Leviathan) | `QueryOptimisation = false` | unbound |

The algebra shows why. The default parse gives `Extend(Extend(BGP(), 1 AS ?a), ?a + 1 AS ?b)`. With optimisation off it gives `Join(Extend(BGP(), 1 AS ?a), Extend(BGP(), ?a + 1 AS ?b))`, where the second `BIND` extends an empty pattern. These forms fail with optimisation off and agree with the others by default.

- A third `BIND` that uses the second, and a second `BIND` after a triple pattern, `?s <urn:p> ?v . BIND(1 AS ?a) . BIND(?a + 1 AS ?b)`.
- A `BIND` after a group, `{ ?s <urn:p> ?v } BIND(STR(?v) AS ?w)`.
- A `BIND` after a pattern that follows an earlier `BIND`, `?s <urn:p> ?v . BIND(1 AS ?a) . ?s <urn:q> ?o . BIND(STR(?o) AS ?w)`.
- A `BIND` after a group that holds a `VALUES` block, `{ VALUES ?c { 7 } } BIND(?c + 1 AS ?d)`.

A single `BIND` straight after the pattern, `?s <urn:p> ?v . BIND(STR(?v) AS ?w)`, and a `FILTER` after it agree in both parses. `VALUES ?c { 7 } BIND(?c + 1 AS ?d)` in one group fails in both parses (TSD-85).

**Why.** With `QueryOptimisation` off the parser stores a `BIND` among the triple patterns where it stands and breaks the basic graph pattern after it (`SPARQLQueryParser.cs`, lines 3557 to 3567, whose comment says that no placement is done). Each break is a child pattern that the algebra joins to the rest, and a `BIND` that opens a new child extends an empty pattern. Our reading of the printed algebra is that this is the whole cause, as a hypothesis.

**What it means for a project.** A generated query that keeps the parser's optimisation off puts at most one `BIND` in a group, straight after the pattern whose variables it uses. Any other chain of binds is parsed with the default, or the later `BIND` goes in a sub-select that binds what it uses.

**Reproduce it.** Parse each query above with `new SparqlQueryParser { QueryOptimisation = false }` and with the default, run both on dotNetRDF 3.5.2 in memory, and run the text on rdflib or Oxigraph. Print `query.ToAlgebra()` for the algebra.

### TSD-98. dotNetRDF reads GROUP BY, HAVING and ORDER BY from the query and not from the algebra, and builds the pattern of an EXISTS with no optimiser applied

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by a second C# program that wired algebra optimisers (`IAlgebraOptimiser`) of its own into a `LeviathanQueryProcessor` and a `LeviathanUpdateProcessor`, one that records the algebra it is given and one that puts a node of its own in place of a solution-modifier node. It is not kept in this record. Not specified, since algebra optimisers are an extension point of dotNetRDF, so no other store is compared. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`, which corrects TSD-82 by such a rewrite. Source read at dotNetRDF's tag `v3.5.2`, file and line named in **Why**.

**Context.** A project that corrects an engine fault by rewriting the parsed algebra needs to know what the rewrite can reach. Where it cannot reach, the project has to refuse the query or accept the fault.

**What the store does.** An optimiser that replaces the `OrderBy`, `Having` or `GroupBy` node of the algebra with one built from a different clause runs, and the engine goes on with the clause of the query. The table shows the optimiser run on each query and counts the nodes it replaced.

| Query, over the graph of TSD-94 and `<urn:s3> <urn:str> "B", "a", "Z", "b"` | Node put in place | Result with the node replaced |
|---|---|---|
| `SELECT ?x WHERE { <urn:s3> <urn:str> ?x } ORDER BY ?x` | `ORDER BY DESC(?x)` | ascending, `"B"`, `"Z"`, `"a"`, `"b"`, as with an empty optimiser list |
| `SELECT ?s (COUNT(*) AS ?n) WHERE { ?s <urn:p> ?v } GROUP BY ?s HAVING (COUNT(*) > 0)` | `HAVING(false)` | two rows, as with an empty list |
| `SELECT ?s (COUNT(*) AS ?n) WHERE { ?s ?p ?o } GROUP BY ?s` | `GROUP BY ?o` | three rows, `<urn:s1>` 3, `<urn:s2>` 3, `<urn:s3>` 4, as with an empty list |
| `SELECT ?x WHERE { { SELECT ?x WHERE { <urn:s3> <urn:str> ?x } ORDER BY ?x LIMIT 4 } }` | `ORDER BY DESC(?x)` in the sub-query | ascending, as with an empty list |
| `INSERT { <urn:z> <urn:out> ?x } WHERE { { SELECT ?x WHERE { <urn:s3> <urn:str> ?x } ORDER BY ?x LIMIT 1 } }` | `ORDER BY DESC(?x)` in the sub-query | `"B"` inserted, the first in ascending order, as with an empty list |

The properties of the query that hold the clauses cannot be set from outside, since `SparqlQuery.GroupBy`, `Having`, `OrderBy` and `Bindings` have internal setters.

The pattern of an `EXISTS` or `NOT EXISTS` never reaches an optimiser. For `SELECT ?s WHERE { ?s <urn:p> ?v FILTER EXISTS { ?s <urn:kind> ?k . BIND(1 AS ?z) FILTER(?k = "k1") } }` the optimiser is called once and is given `Select > Filter > Bgp` holding a match pattern alone. The `BIND` and the `FILTER` of the `EXISTS` appear in no node it sees. The same `BIND` and `FILTER` outside an `EXISTS` appear in the node it is given. The engine builds the pattern's algebra when it evaluates, and `exists.Pattern.ToAlgebra()` gives `Filter > Extend > Bgp`. A rewrite reaches an `EXISTS` only by changing the pattern object in place, which `EncodeFix.cs` of the spike does.

**Why.** `ProcessGroupBy` takes `context.Query.GroupBy` when the query has one, and the node's own grouping only otherwise (`Query/LeviathanQueryProcessor.cs`, lines 1018 to 1024). `ProcessHaving` applies `context.Query.Having` and the node's clause only when there is no query (lines 1205 to 1212), and `ProcessOrderBy` the query's `OrderBy` ahead of the node's (lines 1806 to 1816). A sub-query is its own `SparqlQuery`, so the same holds in it (`LeviathanQueryProcessor.cs`, lines 2394 and 3307). `EvaluateExistsPattern` has `// REQ: Optimise the algebra here` on the line before `exists.Pattern.ToAlgebra()` (`Query/LeviathanExpressionProcessor.cs`, lines 150 and 151). The setters are at `Query/SPARQLQuery.cs`, lines 244 to 262.

**What it means for a project.** A correction by an algebra optimiser does not reach an expression in `GROUP BY`, `HAVING` or `ORDER BY`, in the query or in a sub-query of an update, and reaches an `EXISTS` only by changing its pattern in place. A project that corrects an engine fault this way checks each query for the construct in those places before running it, and refuses the query where it finds one. It does not read an unchanged result as a sign that the correction held.

**Reproduce it.** Write an `IAlgebraOptimiser` whose `Optimise` walks `IUnaryOperator` and `IAbstractJoin` nodes and returns `new OrderBy(inner, new OrderByVariable("x") { Descending = true })` for an `OrderBy` node. Give it to `new LeviathanQueryProcessor(dataset, o => o.AlgebraOptimisers = [it])` and run the first query above. Do the same with `Having` and a constant false filter, and with `GroupBy` and `new GroupByVariable("o")`. Record the nodes the optimiser is given with a second one that prints `IBgp.TriplePatterns` types.

### TSD-99. dotNetRDF applies a different list of algebra optimisers to a query, to the WHERE of an update, to a sub-query and to a command run alone, and discards what an optimiser throws

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-98, which counts the calls of an optimiser that does nothing (`A`, and `B` where two are used) for each way of wiring a list. Not specified, since algebra optimisers are an extension point of dotNetRDF, so no other store is compared. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`, whose `Bypass.cs` runs the same wirings with a rewrite in place of the counter. Source read at dotNetRDF's tag `v3.5.2`, file and line named in **Why**.

**Context.** A project that wants every query and update it runs to pass a correction must know which list reaches which part, and what becomes of a refusal made by throwing.

**What the store does.** `A` is the optimiser in the list named. The table shows whether it is called for the top-level pattern, and says where it is not.

| Wiring | `A` is called |
|---|---|
| a query, `AlgebraOptimisers` of the processor's options | yes |
| a query, `SparqlQuery.AlgebraOptimisers` (local) and the processor's list | both, the local one first |
| a query, `AlgebraOptimisation = false`, with a list or a local list | no |
| a query, the processor's list set to null | the local list, then `SparqlOptimiser.Default`'s four optimisers in place of the processor's eight |
| `LeviathanOptimiser.AddOptimiser`, then `IGraph.ExecuteQuery(text)`, `InMemoryManager.Query(text)`, `ExplainQueryProcessor` or a `LeviathanQueryProcessor` built with no options | yes, since each builds a processor with the default options and the global list, and none takes options per call |
| `SparqlOptimiser.Default.AddOptimiser`, a query on a default processor | no |
| an update, `SparqlUpdateCommandSet.AlgebraOptimisers`, `ProcessCommandSet` | yes for the top-level `WHERE`, before the engine's defaults |
| an update, `SparqlOptimiser.Default.AddOptimiser`, `ProcessCommandSet` or `InMemoryManager.Update(text)` | yes, after the command set's list |
| an update, `LeviathanOptimiser.AddOptimiser` | no |
| an update, the processor's options list | no for the top-level `WHERE`, yes for a sub-query |
| an update, `AlgebraOptimisation = false` or the processor's list null | yes for the top-level `WHERE`, and no for a sub-query when `AlgebraOptimisation` is false |
| an update, `ProcessCommand` for each command, `TripleStore.ExecuteUpdate(text)` or `ExecuteUpdate(commandSet)` | no list reaches the `WHERE`, and the processor's list still reaches a sub-query |

The command set's list reaches the top-level `WHERE`, and a sub-query is optimised with the processor's list alone. On an update with a sub-query, `A` in the command set's list was called once and `B` in the processor's list once.

An exception from an optimiser does not reach the caller. With a list of one optimiser that throws and one that counts, a query runs, the thrower is called once and the counter once, whether the list is the processor's or the query's local list. An update whose command set's list holds the thrower runs and inserts what it inserts with no optimiser. An optimiser whose `IsApplicable` throws ends the list at that point, so the optimiser after it is called no time, and again the query and the update run.

**Why.** A query calls `query.ToAlgebra(_options.AlgebraOptimisation, _options.AlgebraOptimisers)` (`Query/LeviathanQueryProcessor.cs`, line 213, and for sub-queries lines 2394 and 3307), where `ToAlgebra` takes `SparqlOptimiser.Default.AlgebraOptimisers` for a null list (`Query/SPARQLQuery.cs`, line 810). The options default to `LeviathanOptimiser.AlgebraOptimisers`, which holds `PropertyFunctionOptimiser`, `AskBgpOptimiser`, `LazyBgpOptimiser`, `StrictAlgebraOptimiser`, `OrderByDistinctOptimiser`, `IdentityFilterOptimiser`, `ImplicitJoinOptimiser` and `FilteredProductOptimiser` (`Query/LeviathanQueryOptions.cs`, line 80). `SparqlOptimiser.Default` holds the first, fourth, fifth and sixth of them. An update's `WHERE` is `cmd.WherePattern.ToAlgebra()`, optimised only through `context.Commands.ApplyAlgebraOptimisers(where)` and only `if (context.Commands != null)` (`Update/LeviathanUpdateProcessor.cs`, lines 562 to 564, 932 to 934 and 1311 to 1313). That method applies the command set's list and then `SparqlOptimiser.Default`'s when no list is passed (`Update/SparqlUpdateCommandSet.cs`, lines 235 to 270, and 252). `ProcessCommandSet` builds the context with the command set (`LeviathanUpdateProcessor.cs`, line 472) and `ProcessCommand` does not (line 362), and `TripleStore.ExecuteUpdate` calls `ProcessCommand` for each command (`Core/TripleStore.cs`, lines 463 to 471). `InMemoryManager.Update` calls `ProcessCommandSet` (`Storage/InMemoryManager.cs`, lines 397 and 398). The query and the update catch an exception from each optimiser and go on with the algebra unchanged (`SPARQLQuery.cs`, lines 953 to 987, with the comment `Ignore errors - if an optimiser errors then we leave the algebra unchanged`, and `SparqlUpdateCommandSet.cs`, lines 235 to 270). The `IsApplicable` call stands in the outer `try`, whose `catch` returns the algebra and ends the list.

**What it means for a project.** A correction by an optimiser is set for a query in the local list of each `SparqlQuery`, which runs whatever processor runs it unless `AlgebraOptimisation` is false. For an update it is set in the command set's list and runs the commands with `ProcessCommandSet`, never one at a time, and in the processor's list too if the update has sub-queries. A project that wraps the engine gives its callers no entry point that skips them. A refusal cannot be made by throwing from an optimiser, since the exception is discarded and the query runs. It is made before the query runs, by a check of the parsed query or update.

**Reproduce it.** Write an `IAlgebraOptimiser` that counts its `Optimise` calls and one that throws. Wire each as the table says, run `SELECT ?s ?w WHERE { ?s <urn:p> ?v . BIND(STR(?v) AS ?w) }` and `INSERT { ?s <urn:out> ?w } WHERE { ?s <urn:p> ?v . BIND(STR(?v) AS ?w) }` over the graph of TSD-94, and read the counts and the result.

### TSD-100. dotNetRDF shows an algebra optimiser a BIND and a FILTER as patterns in a BGP or as Extend and Filter nodes, by the optimiser's place in the list

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-98, with an optimiser that records the node types and the types of the triple patterns in a `Bgp` it is given. Not specified, since algebra optimisers are an extension point of dotNetRDF. First reported by the spike `spikes/encode-for-uri-algebra-rewrite/` of the public repository hyperthunk/obrys at commit `325f843`, which saw the two forms and put them down to the difference between a query and an update. Source read at dotNetRDF's tag `v3.5.2`, `Query/Optimisation/StrictAlgebraOptimiser.cs`, lines 48 to 120.

**Context.** A rewrite that looks for a function inside a `BIND` or a `FILTER` has to know the node that holds it. The spike found `Extend` in a query and a basic graph pattern holding the `BIND` in an update.

**What the store does.** The optimiser is given the algebra of the query or update below, and the table lists what it sees.

```sparql
SELECT ?s ?w WHERE { ?s <urn:p> ?v . BIND(STR(?v) AS ?w) FILTER(?w = "a") }
```

| Where the optimiser stands | What it is given |
|---|---|
| a query, the processor's list is the optimiser alone | `Select > Bgp(Match, BindAssignment, Filter)` |
| a query, the engine's list in front (`LeviathanOptimiser.AlgebraOptimisers`) | `Select > Filter > Extend > Bgp(Match)` |
| an update with the same `WHERE`, the command set's list alone, which runs first | `Bgp(Match, BindAssignment, Filter)` |
| an update, the command set's list with the engine's in front | `Filter > Extend > Bgp(Match)` |
| a query parsed with `QueryOptimisation = false`, the optimiser alone | `Select > Filter > Bgp(Match, BindAssignment)` |
| `ASK { ?s <urn:p> ?v FILTER(?v = "a") }`, the engine's list in front | `AskBgp(Match, Filter)` |

A query and an update with the same `WHERE` give the same forms, so the form depends on the place in the list and not on the kind of operation. Which `Bgp` class carries a pattern also depends on the list. With the engine's list in front, `SELECT ?s WHERE { ?s <urn:p> ?v } LIMIT 1` gives `Slice > Select > LazyBgp` and `ASK { ?s <urn:p> ?v }` gives `AskBgp`, and the optimiser alone is given `Bgp` for both.

**Why.** `StrictAlgebraOptimiser` rewrites the `BIND` and `FILTER` patterns of a `Bgp` into `Extend` and `Filter` nodes in order, and leaves alone any other `IBgp` that is not a `Bgp` or a subclass of it (lines 61 and 62), such as `AskBgp`, which is why the last row keeps its filter as a pattern. It stands in both default lists. `AskBgpOptimiser` and `LazyBgpOptimiser` stand in `LeviathanOptimiser`'s list alone (TSD-99). An optimiser that runs before them sees the patterns inside the `Bgp`, and one that runs after sees the nodes, and the other `Bgp` classes.

**What it means for a project.** A rewrite handles both forms, a `BindPattern` or `FilterPattern` inside `IBgp.TriplePatterns` and an `Extend` or `Filter` node, and every `Bgp` class (`Bgp`, `LazyBgp`, `AskBgp`), or it is put at a fixed place in the list and handles one. The wirings of TSD-99 decide which place that is.

**Reproduce it.** Write an optimiser that records the type name of each node and, for an `IBgp`, the `PatternType` of each triple pattern. Give it to `new LeviathanQueryProcessor(dataset, o => o.AlgebraOptimisers = [it])` and again as `[.. LeviathanOptimiser.AlgebraOptimisers, it]`, and run the query above. Set it as `SparqlUpdateCommandSet.AlgebraOptimisers` for the update form.

### TSD-101. dotNetRDF evaluates a call of an unclaimed function to unbound with no error, a setting that refuses it does not reach every place, and a custom function must report its variables

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph` run beside it for the first table, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by a small C# program that parsed each text with `SparqlQueryParser` or `SparqlUpdateParser`, ran it with `LeviathanQueryProcessor` or `LeviathanUpdateProcessor` over a small in-memory graph and printed the rows, and a short Python script for the other two. Neither is kept in this record. Not specified, since the parser settings and the expression interface are the engine's own. First reported by the spike `spikes/encode-for-uri-extension-function/` of the public repository hyperthunk/obrys at commit `161d1d6`, which we also ran from a copy, and which gave the totals quoted below the last table. Source read at dotNetRDF's tag `v3.5.2`, file and line named in **Why**.

**Context.** A project that replaces a faulty built-in such as `ENCODE_FOR_URI` (TSD-82) by a function of its own under an IRI needs three answers. What the engine does with a call it cannot resolve, whether a setting turns that into an error everywhere, and what the function object has to report for the engine to place it.

**What the store does.** The graph is `<urn:s1> <urn:p> "abc" . <urn:s2> <urn:p> "x y" .` and `<urn:example:fn:shout>` is an IRI no factory claims.

| Query | rdflib 7.6.0 | Oxigraph 0.5.13 | dotNetRDF 3.5.2, default parser |
|---|---|---|---|
| `?s <urn:p> ?x . BIND(<urn:example:fn:shout>(?x) AS ?e)` | two rows, `?e` unbound | an error, the custom function is not supported | two rows, `?e` unbound |
| the same with `BIND(COALESCE(<urn:example:fn:shout>(?x), "none") AS ?e)` | `"none"` in both rows | the same error | `"none"` in both rows |
| `?s <urn:p> ?x . FILTER(<urn:example:fn:shout>(?x) = "SHOUT:ABC")` | no row | the same error | no row |

dotNetRDF also gives no row for the negated filter `FILTER(!(<urn:example:fn:shout>(?x) = "SHOUT:ABC"))`. The default of both parsers is `AllowUnknownFunctions = true`, which parses the call to an `UnknownFunction` node that evaluates to no value. With the property false on a `SparqlQueryParser` the first query fails at parse with an `RdfParseException` saying that no custom expression factory can generate an expression from the IRI, which is Oxigraph's outcome. The next table shows where the setting does and does not reach.

| Where the call stands | `AllowUnknownFunctions = false` refuses it |
|---|---|
| the projection, `GROUP BY` or `ORDER BY` of a query, and a `BIND` or `FILTER` in its groups | yes |
| the pattern of `FILTER EXISTS { … }` or `FILTER NOT EXISTS { … }` written with no brackets, and one written so inside another | yes |
| the pattern of `FILTER(EXISTS { … })`, `FILTER(NOT EXISTS { … })`, `FILTER(true && EXISTS { … })`, `IF(EXISTS { … }, …)`, `BIND(EXISTS { … } AS ?b)`, or an `EXISTS` in a projection, `ORDER BY` or `HAVING` | no |
| a sub-query, in its `FILTER` or its projection | no, the projection is unbound |
| the `WHERE` of an update on a `SparqlUpdateParser` with the property false, and a sub-select in it | no |

For the update, `INSERT { ?s <urn:out> ?e } WHERE { ?s <urn:p> ?x . BIND(COALESCE(<urn:example:fn:shout>(?x), "none") AS ?e) }` inserts `"none"` for both subjects with the property false. The global `Options.QueryAllowUnknownFunctions`, which is marked obsolete, set to false before the parsers are made gives the same two outcomes, a refused query and an update that runs.

A function that is claimed, here one of our own that returns `"SHOUT:"` with its argument in upper case and is registered globally (TSD-102), meets a second condition. The engine reads the `Variables` of an expression to place it. The graph adds `<urn:s1> <urn:q> "k1" . <urn:s2> <urn:q> "k2" .`, `fn` stands for `<urn:example:fn:shout>`, and the function reports either the variables of its argument or an empty list.

| Group pattern | `Variables` right | `Variables` empty |
|---|---|---|
| `?s <urn:p> ?x . BIND(fn(?x) AS ?e)` | two rows, `?e` `"SHOUT:ABC"` and `"SHOUT:X Y"` | two rows, `?e` unbound |
| `?s <urn:p> ?x . BIND(fn(?x) AS ?e) ?s <urn:q> ?y` | two rows, `?e` bound | two rows, `?e` unbound |
| `?s <urn:p> ?x . BIND(fn(?x) AS ?e) FILTER(?e = "SHOUT:ABC")` | one row | no row |
| `?s <urn:p> ?x . OPTIONAL { ?s <urn:q> ?y } BIND(fn(?y) AS ?e)` | two rows, `?e` bound | two rows, `?e` unbound |
| `?s <urn:p> ?x . ?s <urn:q> ?y . BIND(fn(?y) AS ?e) FILTER(fn(?x) = "SHOUT:ABC")` | one row | no row |
| `?s <urn:p> ?x . FILTER(fn(?x) = "SHOUT:ABC")` | one row | one row, the same |

Two other queries, a `FILTER` over a join of two groups and a `BIND` over `STR(?s)` beside `FILTER(?s = <urn:s1>)`, gave the same rows either way. An update, `INSERT { ?s <urn:out> ?e } WHERE { ?s <urn:p> ?x . BIND(fn(?x) AS ?e) ?s <urn:q> ?y }`, inserts both subjects with the right list and none with the empty one. The spike's 262 cases pass 261 of 262 with the right list and 158 with an empty one, and the one other failure is the same in every run.

The other members of the interface changed no result. With `Arguments` returning an empty list and with `CanParallelise` false, the eight queries above gave the rows they give with the right values, and so did the spike's 262 cases, with 261 of 262 passing in each run. The engine did not call `Arguments` in the eight queries. A `Transform` that throws changed no result either. The engine called it in two of seven queries we wrote for that, `{ ?s <urn:p> ?x } { ?s <urn:q> ?y } BIND(fn(STR(?s)) AS ?e) FILTER(?s = <urn:s1>)` and `?s <urn:p> ?x . FILTER(?s = <urn:s1>) FILTER(fn(?x) = "SHOUT:ABC")`, where an optimiser puts the IRI of the filter in place of the variable (`Query/Optimisation/VariableSubstitutionTransformer.cs`, lines 192 to 200), and the exception did not reach the caller (TSD-99).

**Why.** Every parser builds an `UnknownFunction` for an IRI no factory claims, since the default of the property is true (`Query/Expressions/SPARQLExpressionFactory.cs`, lines 182 to 195, with the default at `Parsing/SPARQLQueryParser.cs`, line 167, `Parsing/SparqlUpdateParser.cs`, line 129, and `Query/SPARQLExpressionParser.cs`, line 129). Its processor method returns null (`Query/BaseExpressionProcessor.cs`, lines 3437 to 3440), which a `BIND` leaves unbound and a `FILTER` treats as an error. With the property false the factory throws instead (line 197). A query parser hands the property to its own expression parser (`SPARQLQueryParser.cs`, line 275). A sub-query's context builds a new expression parser that has the default (`Parsing/Contexts/SparqlQueryParserContext.cs`, lines 104 to 118), and so does the context an `EXISTS` inside an expression is parsed with (`Query/SPARQLExpressionParser.cs`, lines 822 to 824). The update parser sets the property on the expression parser of its own context (`SparqlUpdateParser.cs`, lines 194 to 197 and 261), while each `WHERE` and template is parsed from a new `SparqlQueryParserContext` (lines 557, 585, 714, 732 and 901) by a query parser built with its defaults (`Parsing/Contexts/SparqlUpdateParserContext.cs`, line 62). A `BindPattern` and a `FilterPattern` read the `Variables` of their expression once, when they are built (`Query/Patterns/BindPattern.cs`, line 50, and `Query/Patterns/FilterPattern.cs`, line 52). The optimiser puts a `BIND` after the first pattern that has bound the variables it needs, and at the start of the group when it needs none, which it reads as a constant (`Query/Optimisation/BaseQueryOptimiser.cs`, lines 361 to 376), so with an empty list the `BIND` runs before `?x` is bound. It places a filter by the same rule (line 324).

**What it means for a project.** A project that replaces a faulty built-in by a function of its own registers it globally before any parse (TSD-102), replaces the call before parsing, and checks the parsed query or update for a built-in or an unknown function before running it. The check is a walk of the parsed object, since the setting is not one. It leaves out an update, a sub-query and a bracketed `EXISTS`, and a call to an IRI nobody claimed is otherwise a silent unbound, as it is on rdflib. The function reports every variable of its arguments in `Variables`, and a test of a `BIND` before a later pattern and of a filter on the bound variable, the second and third rows of the last table, catches a function that does not.

**Reproduce it.** Parse the first query with a default `SparqlQueryParser` and with `AllowUnknownFunctions = false`, and run the first on `LeviathanQueryProcessor`. Put the call of an unclaimed IRI in each place of the second table, in a query parsed with the property false and in an update parsed with it false, and see which parse fails. Write a class that implements `ISparqlExpression` with a `Variables` that returns `[]`, register its factory with `SparqlExpressionFactory.AddCustomFactory`, and run the second and third rows of the last table with the right list and with the empty one.

### TSD-102. dotNetRDF cannot have a built-in function replaced by a registered factory, and reaches a per-parser factory in a query but not in an update or a bracketed EXISTS

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), with rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph` run beside it for the nested `EXISTS`, Python 3.14.10 on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-101, which also registered a factory that claims the XPath and the sparql namespace spellings of `ENCODE_FOR_URI` and marks what it returns. Not specified, since expression factories are the engine's own extension point. First reported by the spike `spikes/encode-for-uri-extension-function/` of the public repository hyperthunk/obrys at commit `161d1d6`. Source read at dotNetRDF's tag `v3.5.2`, file and line named in **Why**.

**Context.** A project that replaces `ENCODE_FOR_URI` (TSD-82) by a function of its own registers a factory for it. We needed to know which factories the engine asks and in which order, whether a factory can take over a built-in's own IRI or keyword, and which parts of a query or an update a factory given to one parser reaches.

**What the store does.** The order is the cast IRIs, then the global list, which starts with the four built-in factories (`SparqlBuiltInFunctionFactory`, `XPathFunctionFactory`, `LeviathanFunctionFactory` and `ArqFunctionFactory`) and holds a factory added later after them, then the factories of the parser. Each query below was `SELECT ?e WHERE { <urn:s1> <urn:p> ?x . BIND(… AS ?e) }` over the label `"a b/c:d"`, before and after registering a factory that claims two spellings in any case. The XPath IRI is the namespace `www.w3.org/2005/xpath-functions#` with `encode-for-uri` after it, and the namespace IRI is `www.w3.org/ns/sparql#` with the name of a built-in after it. The results were the same both times.

| Spelling of the call | Result |
|---|---|
| `ENCODE_FOR_URI(?x)`, in upper or lower case, with a space before the bracket or not | the language-tagged empty literal of TSD-82 |
| `<XPath IRI>(?x)`, and `fn:encode-for-uri(?x)` with the prefix bound to the namespace | `"a%20b/c:d"` |
| `<namespace IRI>(?x)` with `ENCODE_FOR_URI` as the name, in upper, lower or mixed case | the language-tagged empty literal |
| `<namespace IRI>(?x)` with `ENCODE-FOR-URI` as the name | unbound, an IRI nobody claims (TSD-101) |
| `<urn:example:fn:shout>(?x)`, an IRI no built-in claims | the marked string `"SHOUT:A B/C:D"` |

The namespace spelling is a third way to call any built-in, and the engine takes it in any case. The namespace IRI with `CONCAT` as the name and the arguments `(?x, "!")` gave `"a b/c:d!"`, and with `strlen` and `(?x)` it gave 7. The same factory given to a parser changed nothing for the keyword. A factory that claimed the IRI of the `xsd:integer` cast did not change a call of `xsd:integer("12")` written with that IRI.

`SparqlExpressionFactory` has `AddCustomFactory`, `CreateExpression` and `Factories` as its public static members, so a registration cannot be taken back. `AddCustomFactory` ignores a factory whose class is already in the list. Registering a second `ShoutFactory` for another IRI left the count where it was, and a call of that IRI was unbound. `Factories` returns the list itself, a `List<ISparqlCustomExpressionFactory>`. Inserting the claiming factory at index 0 through a downcast made the XPath form and the namespace form return the marked string and left the keyword form as it was, which relies on the implementation.

`CALL(<iri>, args)` is accepted only when the parser has the Extended syntax, and the default syntax refuses it. Its function is built when the query runs. A query parsed with `CALL(<urn:example:fn:late>, ?x)` before any registration gave `?e` unbound, with no error, and the same parsed query gave the marked string after the factory was registered, on the same processor and on a new one. A computed IRI, `CALL(IRI(CONCAT("urn:example:fn:", "shout")), ?x)`, worked. `CALL(<XPath IRI>, ?x)` gave `"a%20b/c:d"` and the namespace IRI with `encode_for_uri` gave the empty literal, so a call by `CALL` is not replaced either, and a parsed query cannot say what it will call.

A factory given to one parser reaches the following. The graph is `<urn:s1> <urn:p> "abc" . <urn:s2> <urn:p> "x y" .` and the pattern inside each `EXISTS` is `?s <urn:p> ?y . FILTER(fn(?y) = "SHOUT:ABC")`, which holds for `<urn:s1>` when the factory is applied.

| Where the call stands | Factory given to `SparqlQueryParser.ExpressionFactories` |
|---|---|
| a projection, `GROUP BY`, a `BIND` or a `FILTER` in a query | applied |
| `FILTER EXISTS { … }` and `FILTER NOT EXISTS { … }` with no brackets, and one inside another | applied |
| a sub-query, in its `FILTER`, its projection or an `EXISTS` | applied |
| `FILTER(EXISTS { … })`, `FILTER(NOT EXISTS { … })`, `FILTER(true && EXISTS { … })`, `IF(EXISTS { … }, …)`, `BIND(EXISTS { … } AS ?b)`, an `EXISTS` in a projection, in `ORDER BY` or in `HAVING` | not applied, the call is unbound, so the `EXISTS` is false for both subjects |
| any place in an update, with the factory given to `SparqlUpdateParser.ExpressionFactories` | not applied |

The first `EXISTS` row gave `<urn:s1>` for `FILTER EXISTS` and `<urn:s2>` for `FILTER NOT EXISTS`, and the bracketed forms gave no row for `EXISTS` and both rows for `NOT EXISTS`. An `ORDER BY (EXISTS { … })` gave `<urn:s1>` and then `<urn:s2>`, where an applied factory would have put `<urn:s2>` first. A factory registered globally reached every place, and with it an update inserted `"SHOUT:ABC"` and `"SHOUT:X Y"`, also with `AllowUnknownFunctions` false on the update parser.

The same fresh context has a second effect. A bracketed `EXISTS` or `NOT EXISTS`, in a `FILTER(…)` or a `BIND(…)`, whose pattern holds another bracketed one is refused at parse with `Unable to parse an EXISTS/NOT EXISTS as there is no Query Parser to call into`.

| Query, after `?s <urn:p> ?x .` | dotNetRDF 3.5.2 |
|---|---|
| `FILTER(EXISTS { ?s <urn:q> ?y . FILTER(NOT EXISTS { ?s <urn:r> ?z }) })` | refused |
| `FILTER(NOT EXISTS { ?s <urn:q> ?y . FILTER(NOT EXISTS { ?s <urn:r> ?z }) })` | refused |
| `FILTER(EXISTS { ?s <urn:q> ?y . BIND(EXISTS { ?s <urn:r> ?z } AS ?b) })`, and the same with `OPTIONAL { … FILTER(EXISTS { … }) }` as the inner part | refused |
| `BIND(EXISTS { ?s <urn:q> ?y . FILTER(EXISTS { ?s <urn:r> ?z }) } AS ?b)` | refused |
| `FILTER EXISTS { ?s <urn:q> ?y . FILTER(NOT EXISTS { ?s <urn:r> ?z }) }`, and `FILTER NOT EXISTS { … FILTER NOT EXISTS { … } }` | parsed |
| `FILTER(EXISTS { ?s <urn:q> ?y . FILTER NOT EXISTS { ?s <urn:r> ?z } })` | parsed |
| `FILTER(EXISTS { { SELECT ?s WHERE { ?s <urn:q> ?y . FILTER(NOT EXISTS { ?s <urn:r> ?z }) } } })` | parsed |

The first query was also refused in the `WHERE` of an update. rdflib and Oxigraph parsed the first and the fourth query and returned both subjects.

**Why.** `SparqlExpressionFactory.CreateExpression` tests the cast IRIs first (`Query/Expressions/SPARQLExpressionFactory.cs`, line 116), then the global list in order (line 164), then the factories it was given (line 174), then builds an `UnknownFunction` or throws (lines 182 to 197). The global list is a private `List` that starts with the four built-in factories and has no lock (lines 57 to 62), `AddCustomFactory` appends only when no factory of the same type is in it (lines 203 to 212), and `Factories` returns it as it is (lines 217 to 222). `SparqlBuiltInFunctionFactory` takes any IRI that begins with the namespace `www.w3.org/ns/sparql#` and upper-cases the rest (`Query/Expressions/SparqlBuiltInFunctionFactory.cs`, lines 55 and 71). The parser turns the keyword of a built-in into its expression with no factory (`Query/SPARQLExpressionParser.cs`, lines 387 and 676 to 677). `ProcessCallFunction` calls `CreateExpression` with the factories of the query, `context.Query?.ExpressionFactories`, with unknown functions refused, and keeps null for a function it could not build, so the call is unbound (`Query/BaseExpressionProcessor.cs`, lines 2136 to 2166, and `Query/LeviathanExpressionProcessor.cs`, lines 70 to 73). The query parser copies its factories into the query (`Parsing/SPARQLQueryParser.cs`, line 303), and a sub-query's context takes those of its parent (`Parsing/Contexts/SparqlQueryParserContext.cs`, line 112). `SparqlUpdateParser` keeps its factories in a field that only its own property reads and writes (`Parsing/SparqlUpdateParser.cs`, lines 49 and 90 to 101) and builds its context with none (lines 194 to 197), so the list every `WHERE` and template is parsed with stays empty (lines 255 to 260, 559 and 560, 587 and 588, 716 and 717, 734 and 735, 903 and 904). The expression parser meets an `EXISTS` in a bracketed expression and parses it from a new `SparqlQueryParserContext` that has no factories, and whose own expression parser has no query parser, so a bracketed `EXISTS` met inside it reaches the check at line 799 and throws (`Query/SPARQLExpressionParser.cs`, lines 799 and 822 to 824). An `EXISTS` written with no brackets as a filter is parsed by the query parser itself, whose context has the factories and the query parser.

**What it means for a project.** A built-in is not replaced by registering a factory, since the keyword asks none and the XPath and namespace spellings are claimed by the built-in factories first. A project registers its function under an IRI of its own and replaces each call of the built-in before the text is parsed (TSD-103 for how to find the call). It registers the factory globally before any parse, since a per-parser factory does not reach an update or a bracketed `EXISTS`, and a global one reaches every place. It registers each class once, and never relies on removing it. It treats `CALL` as a call it cannot see, and refuses a parsed query that holds one. It checks the parsed query or update for a built-in or an unknown function before running it. A generated query avoids a bracketed `EXISTS` inside a bracketed `EXISTS`, and writes the inner one as `FILTER NOT EXISTS { … }` with no brackets or in a sub-select, where a nested test is needed.

**Reproduce it.** Register a factory with `SparqlExpressionFactory.AddCustomFactory` that returns an expression of your own for the XPath IRI and for the namespace IRI with `ENCODE_FOR_URI` as its name, and run the five spellings of the first table. Give a factory for an IRI of your own to `SparqlQueryParser.ExpressionFactories` and to `SparqlUpdateParser.ExpressionFactories` and run the table of places, the query with `FILTER EXISTS { … }` and with `FILTER(EXISTS { … })`. Parse the nested queries of the last table.

### TSD-103. dotNetRDF formats some queries so that they do not read back the same, and its tokeniser gives the exact span of each token

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15), on an x86_64 Linux container with 4 logical cores, on 2026-12-05, by the program of TSD-101, which printed each query with `SparqlFormatter.Format` and with `SparqlQuery.ToString()`, parsed the text again and ran it over the graph below, and listed the tokens of `SparqlTokeniser`. Not specified, since the formatter and the tokeniser are the engine's own interfaces, so no other store is compared. First reported by the spike `spikes/encode-for-uri-extension-function/` of the public repository hyperthunk/obrys at commit `161d1d6`, whose methods d and e replace a call by printing and parsing again and by cutting the text at token spans. Source read at dotNetRDF's tag `v3.5.2`, file and line named in **Why**.

**Context.** A project that replaces a call before the text is parsed (TSD-102) can do it by parsing, changing the query and printing it again, or by cutting the text where the tokeniser finds the call. We ran both to see which one keeps every other part of the query.

**What the store does.** The graph is `<urn:s1> <urn:p> "abc"`, `"de"` and `"fgh"` as three triples, `<urn:s2> <urn:p> "x y" .` and `<urn:s1> <urn:q> "k" .`. The first query is below, and the others are in the table by their aggregate.

```sparql
SELECT (GROUP_CONCAT(?x; SEPARATOR="|") AS ?g) WHERE { <urn:s1> <urn:p> ?x }
```

| Query | Original | After `Format` and parse | After `ToString` and parse |
|---|---|---|---|
| the query above | `"abc\|de\|fgh"` | `"abc de fgh"`, the default separator | `"abc\|de\|fgh"` |
| `COUNT(DISTINCT STRLEN(?x))` | 2 | refused, `DISTINCTSTRLEN` is not valid as a QName | 2 |
| `COUNT(DISTINCT ?x)` | 4 | 4, printed as `DISTINCT?x` | 4 |
| `SUM(DISTINCT STRLEN(?x))` | 5 | 11, printed without `DISTINCT` | 5 |
| `AVG(DISTINCT STRLEN(?x))` | 2.5 | 2.75, printed without `DISTINCT` | 2.5 |
| `?s <urn:q> ?k . BIND("a\nb" AS ?l)`, the length of `?l` | 3 | 5, the second line indented by two spaces | printed as `Format` does |
| the same with `"a\n\nb"`, `"a\nb\n"` and `"\n"` | 4, 4 and 1 | 5, 8 and 3 | not run |
| `FILTER EXISTS { ?s <urn:q> ?y . FILTER NOT EXISTS { ?s <urn:r> ?z } }` | three rows | refused, no Query Parser to call into | refused, the same |

`Format` also printed `MAX(DISTINCT …)` and `GROUP_CONCAT(DISTINCT ?x)` without `DISTINCT`, which changed no value over this graph. The line-break literal changes only in a group beside a triple pattern, and a `BIND` that is alone in its group came back unchanged. `Format` printed the nested `EXISTS` as `FILTER(EXISTS { … FILTER(NOT EXISTS { … }) })`, which is valid SPARQL, and the parser refuses it and a query written by hand in the same form (TSD-102), so the printing is not at fault. `ToString` keeps the separator and `DISTINCT`, and prints the literal with a line break and the nested `EXISTS` as `Format` does.

The tokeniser reports where each token stands, and the positions cut the text exactly. The text was `SELECT ?s # hi`, a line break, `WHERE { <urn:a> ?p "x" . ?s a:b """l`, a line break and `m""" }`.

| Token | Line and position, start to end | Text the span covers |
|---|---|---|
| `SELECT` | 1:1 to 1:7 | `SELECT` |
| `?s` | 1:8 to 1:10 | `?s` |
| the comment | 1:11 to 1:15 | `# hi`, a token of its own |
| `<urn:a>` | 2:10 to 2:15 | `urn:a`, with the angle brackets outside the span |
| `"x"` | 2:20 to 2:23 | `"x"`, with the quotes |
| `a:b` | 2:29 to 2:32 | `a:b`, a name token with the prefix and the local part |
| the long literal | 2:33 to 3:5 | `"""l`, a line break and `m"""`, over two lines |

Lines and positions start at 1, and the end position is one past the last character. A begin token, from 1:1 to 1:1, comes first and an end token last. The offset of a token is the offset of the start of its line plus the position minus 1, and the span is the text between that and the same for the end. That held for every token of the text above. It held in a second text with a carriage return and a line feed, a tab, and a literal that holds an emoji and an accented letter, where a position counts UTF-16 code units and the span of `"😀é"` was 5 long. A lone carriage return started a new line, and the token after it was on line 2.

**Why.** `FormatAggregate` prints the aggregate's functor and its `Arguments`, and nothing else (`Writing/Formatting/SparqlFormatter.cs`, lines 907 to 945). Only the `COUNT` aggregates have `DISTINCT` among their `Arguments`, as a `DistinctModifier` put first (`Query/Aggregates/Sparql/CountDistinctAggregate.cs`, lines 95 to 102), which the loop prints with no comma after it and no space (`SparqlFormatter.cs`, line 934, and `Query/Expressions/Primary/DistinctModifier.cs`, line 110). The separator of `GROUP_CONCAT` is held apart from `Arguments`, and the aggregate's own `ToString` prints it (`Query/Aggregates/Sparql/GroupConcatAggregate.cs`, lines 91 to 97), which is why `ToString` keeps it. The patterns of a group are written with `AppendLineIndented`, which splits a string at each line break, drops a line that is blank and puts the indent before every other line, so the second line of a literal holding a line break is indented (`Core/Extensions.cs`, lines 784 to 802, and `SparqlFormatter.cs`, line 419). The tokeniser's position starts at 1, is reset when a token starts and ends one past the token (`Parsing/Tokens/BaseTokeniser.cs`, lines 75, 117 to 126 and 216 to 242), and it counts a line feed, a carriage return, a carriage return and a line feed, and a line feed and a carriage return as one line break each (lines 348 to 392). The last of these we read and did not run.

**What it means for a project.** A project that changes a call in a query does not print the parsed query with `SparqlFormatter` and read it back, since the result can differ in value, in the separator of a `GROUP_CONCAT`, the `DISTINCT` of a `SUM`, and a literal that holds a line break, or fail to parse. It cuts the original text at the spans the tokeniser gives for the call, and so leaves a string or a comment that holds the same words alone, and it replaces the spans from the end of the text backward or in one pass over a list ordered by position. It still checks the parsed result for a built-in or an unknown function before running it (TSD-101). `ToString` keeps the separator and `DISTINCT` and has the other faults.

**Reproduce it.** Parse each query of the table, print it with `new SparqlFormatter().Format(query)` and with `query.ToString()`, parse the text again and run it over the graph. For the tokeniser, run `new SparqlTokeniser(new StringReader(text), SparqlQuerySyntax.Sparql_1_1)`, call `GetNextToken()` until the end token and cut the text with the line and position of each token as above.

### TSD-104. dotNetRDF leaves the start node out of `+` when a cycle or a self-loop leads back to it

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Also seen by the spike `spikes/graph-api-versus-sparql/` of the same repository at commit `95e2861`. Documented, since SPARQL 1.1 section 18.4 gives `ex:a skos:broader+ ?o` the nodes of ALP from each node one step away, so the start node is in the result when a path of one step or more leads back to it.

**Context.** Found by the matrix of path forms of the property path spike, where the form `skos:broader+` passed 52 of its 70 cases. The graph API spike counted the same fault in 15 of 186 ancestor cases and in 3 of 8 subclass cases when it used `+` to walk a hierarchy that holds a cycle or a self-loop.

**What the store does.** The data is `ex:a skos:broader ex:b . ex:b skos:broader ex:a . ex:s skos:broader ex:s .` and the result is the same in all four modes.

| Query | Expected | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT ?o WHERE { ex:a skos:broader+ ?o }` | `ex:a`, `ex:b` | `ex:b` |
| `SELECT ?o WHERE { ex:s skos:broader+ ?o }` | `ex:s` | no row |
| `ASK { ex:s skos:broader+ ex:s }` | true | false |
| `SELECT ?s WHERE { ?s skos:broader+ ?s }` | `ex:a`, `ex:b`, `ex:s` | `ex:s` |
| `SELECT ?o WHERE { ex:a (skos:broader/skos:broader)+ ?o }` | `ex:a` | no row |

`*` is correct on the same data, and the cycle and the self-loop ended in every case of both spikes.

**Why.** No cause is recorded.

**What it means for a project.** Where the start node may be in the answer, a project writes `SELECT DISTINCT ?o WHERE { ex:a skos:broader/skos:broader* ?o }`, one step and then `*`. It gave the expected rows in all four queries above and in the `ASK`, and also for `?s skos:broader/skos:broader* ?s`. The `DISTINCT` is needed because `/` keeps duplicates. A test for a cycle through a node never uses `p+`.

**Reproduce it.** Load the data above and run each query on dotNetRDF 3.5.2 in memory. Or run `dotnet run --project spikes/property-paths-skos-hierarchy` from the root of hyperthunk/obrys at `fdf2f69` and read the reproduction D1.

### TSD-105. dotNetRDF ignores a constant start or end of a negated property set

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, since SPARQL 1.1 section 18.4 evaluates `!(p)` over the triples that match the terms or variables as written, so a constant restricts them.

**Context.** Found by the form `!(rdf:type)`, which passed 27 of its 70 cases.

**What the store does.** The data is `ex:a ex:p ex:b . ex:c ex:p ex:d . ex:a ex:q ex:e . ex:z ex:r ex:a . ex:z2 ex:r ex:a .` and the engine returns the objects or subjects of every triple whose predicate is not in the set. The result is the same in all four modes.

| Query | Expected | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT ?o WHERE { ex:a !(ex:q) ?o }` | `ex:b` | `ex:b`, `ex:d`, `ex:a` twice |
| `SELECT ?s WHERE { ?s !(ex:q) ex:d }` | `ex:c` | `ex:a`, `ex:c`, `ex:z`, `ex:z2` |
| `ASK { ex:a !(ex:q) ex:d }` | false | true |

The form also multiplies rows when it follows a pattern that binds its start. `SELECT ?x ?o WHERE { ?x ex:r ?s . ?s !(ex:q) ?o }` gives each of its two rows twice with the parser's `QueryOptimisation` false (`no-query-opt` and `both-off`) and the right rows in `default` and `no-algebra-opt`. The path written first, and the same query with a plain predicate, are right in all four modes. In the matrix, `!(rdf:type)` failed with a constant start (0 of 12), a constant end (0 of 7) and each of the four positions where a neighbouring pattern binds the start or the end (0 of 1 each) in `default` mode.

**Why.** No cause is recorded.

**What it means for a project.** A project never gives a negated property set a constant end or start. It filters after the path, `?s !(ex:q) ?o . FILTER(?s = ex:a)`, or binds the start with `VALUES ?s { ex:a } ?s !(ex:q) ?o`, or uses a variable predicate, `ex:a ?p ?o . FILTER(?p != ex:q)`. All three gave the expected rows in all four modes.

**Reproduce it.** Load the data above and run each query. Or run the spike of TSD-104 and read the reproduction D2.

### TSD-106. dotNetRDF gives a zero-length row to a `VALUES` term that is not in the graph

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, with a reading that is arguable. SPARQL 1.1 section 18.4 gives the pairs of `?s p* ?o` over the nodes of the active graph, and `VALUES` is joined with that, so a term outside the graph has no partner. A constant written in the pattern is another case, where the term is its own zero-length match even outside the graph (TSD-08, TSD-51, TSD-Q3).

**Context.** Found by the `VALUES` column of the matrix, which `*`, `?`, `(a|b|c)*` and `^p*` failed.

**What the store does.** The data is `ex:a ex:p ex:b .`. The engine substitutes the term, as it does for a constant, in all four modes.

| Query | Specification, our reading | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT ?s ?o WHERE { VALUES ?s { ex:z } ?s ex:p* ?o }` | no row | `ex:z`, `ex:z` |
| `SELECT ?s ?o WHERE { VALUES ?s { ex:z } ?s ex:p? ?o }` | no row | `ex:z`, `ex:z` |
| `SELECT ?o WHERE { ex:z ex:p* ?o }` | `ex:z` | `ex:z` |

The same behaviour showed under `OPTIONAL` with the start bound by `VALUES`. We hold the specification's reading as the stricter one and the engine's as a choice an implementation may make, so this is a departure to know about more than a fault.

**Why.** No cause is recorded.

**What it means for a project.** A project that needs no row for a term outside the graph puts the path in a sub-select joined with the table, `{ SELECT ?s ?o WHERE { ?s ex:p* ?o } } VALUES ?s { ex:z }`, or filters after the path, `?s ex:p* ?o . FILTER(?s IN (ex:z))`. Both gave no row in all four modes.

**Reproduce it.** Load the data above and run each query. Or run the spike of TSD-104 and read the reproduction D3.

### TSD-107. dotNetRDF counts 0 for `COUNT(*)` over a pattern with no variable that matches

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, since a pattern with no variable that matches gives one empty solution, which SPARQL 1.1 section 18.5 counts as 1 (the spike's citation). Extends TSD-48, which records the same on RDF4J 6.1.0.

**Context.** Found by the `count` column of the matrix, a `SELECT (COUNT(*) AS ?n)` over a pattern with both ends constants.

**What the store does.** The data is `ex:a ex:p ex:b .` and the result is the same in all four modes.

| Query | Expected | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT (COUNT(*) AS ?n) WHERE { ex:a ex:p ex:b }` | 1 | 0 |
| `SELECT (COUNT(*) AS ?n) WHERE { ex:a ex:p+ ex:b }` | 1 | 0 |

A plain triple pattern shows it, so it is not about paths. `SELECT *` gives one row with no binding and `ASK` is right. In the matrix the `count` column passed for `^skos:narrower`, `skos:broader/skos:broader` and `ex:type/skos:broader*` (10 of 10) and failed for the other forms, and we do not know why.

**Why.** No cause is recorded.

**What it means for a project.** A project that counts a match with no variable adds one, `ex:a ex:p+ ex:b . VALUES ?one { 1 }`, which gave 1, or uses `ASK` or `SELECT *`.

**Reproduce it.** Load the data above and run each query. Or run the spike of TSD-104 and read the reproduction D4.

### TSD-108. dotNetRDF gives the wrong number of rows for `?` and `|` when an earlier pattern binds the start

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, since SPARQL 1.1 sections 9.3, 9.4 and 18.4 make `?` a set and `|` a union, so a join does not change the number of rows a node gives.

**Context.** Found by the join positions of the matrix, which `skos:broader?` and `(skos:broader|^skos:narrower)` failed in all four.

**What the store does.** The data is `ex:a ex:type ex:s . ex:s skos:broader ex:s . ex:b ex:type ex:d . ex:d skos:broader ex:t . ex:t skos:narrower ex:d .` and the result is the same in all four modes.

| Query | Expected | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT ?a ?x WHERE { ?a ex:type ?t . ?t skos:broader? ?x }` | (a,s) (b,d) (b,t) | (a,s) four times, (b,d), (b,t) |
| `SELECT ?a ?x WHERE { ?a ex:type ?t . ?t (skos:broader\|^skos:narrower) ?x }` | (a,s) (b,t) (b,t) | (a,s), (b,t) four times |

With `QueryOptimisation` false the late form `?t skos:broader? ?x . ?a ex:type ?t` is right, and the default parser reorders it into the wrong one. Six matrix cases with the path written before the typing pattern (forms `?`, `!(p)` and the one-step alternative) differ between modes for this reason, which TSD-105 shows for `!(p)`.

**Why.** No cause is recorded.

**What it means for a project.** A project puts the path in a sub-select that is joined with the typing pattern, `{ SELECT ?t ?x WHERE { ?t skos:broader? ?x } } ?a ex:type ?t`, and writes `|` as an explicit `UNION`, `{ ?t skos:broader ?x } UNION { ?x skos:narrower ?t }`. Each gave the expected rows in all four modes.

**Reproduce it.** Load the data above and run each query in the default parse and with `QueryOptimisation = false`. Or run the spike of TSD-104 and read the reproduction D5.

### TSD-109. dotNetRDF multiplies the rows of a sub-select that holds a path when the algebra optimiser is off

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, since SPARQL 1.1 section 18.5 (the spike's citation, Project and Join) gives a sub-select once and a join that keeps each asset once for its type.

**Context.** Found by the case `in/subquery-star`, which passed in `default` and failed in `no-algebra-opt` and `both-off`. On the 50-asset data of the spike, the assets under one concept gave 78 rows where 20 are right.

**What the store does.** The data is `ex:x1 ex:type ex:c . ex:x2 ex:type ex:c . ex:y ex:type ex:o . ex:c skos:broader ex:top . ex:o skos:broader ex:other .`.

| Query | Expected | `default`, `no-query-opt` | `no-algebra-opt`, `both-off` |
|---|---|---|---|
| `SELECT ?a WHERE { ?a ex:type ?t . { SELECT ?t WHERE { ?t skos:broader* ex:c } } }` | `ex:x1`, `ex:x2` | as expected | `ex:x1`, `ex:x2`, `ex:x1`, `ex:x2` |
| the same with `?t skos:broader+ ex:top` | `ex:x1`, `ex:x2` | as expected | each twice |
| the same with a plain triple pattern `?t skos:broader ex:top` | `ex:x1`, `ex:x2` | as expected | as expected |

Only a path in the sub-select, joined with a pattern written before it, shows it.

**Why.** No cause is recorded.

**What it means for a project.** A project that sets `AlgebraOptimisation` false writes the sub-select first, `{ SELECT ?t WHERE { ?t skos:broader* ex:c } } ?a ex:type ?t`, or uses `?a ex:type ?t . FILTER EXISTS { ?t skos:broader* ex:c }`, or no sub-select, `?a ex:type ?t . ?t skos:broader* ex:c`. Each gave the expected rows in all four modes.

**Reproduce it.** Load the data above, parse each query and run it with `new LeviathanQueryProcessor(dataset, o => o.AlgebraOptimisation = false)`. Or run the spike of TSD-104 and read the reproduction D7.

### TSD-110. dotNetRDF leaves a `BIND(IF(BOUND(…)))` after an `OPTIONAL` unbound when the parser's optimisation is off

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, since SPARQL 1.1 section 18.5 (the spike's citation, Extend) extends each solution of the pattern before it. Not about paths. We have not checked whether it is the effect of TSD-97 or of TSD-100, which the spike asked of TSD-100.

**Context.** Found by the three-valued classification of the 50 assets, whose forms `three/if-exists` and `three/optional-bound` passed in `default` and failed in `no-query-opt`.

**What the store does.** The data is `ex:x a ex:Asset . ex:x ex:type ex:c . ex:y a ex:Asset .` and the query is below.

```sparql
SELECT ?a ?c WHERE { ?a a ex:Asset . OPTIONAL { ?a ex:type ?t } BIND(IF(BOUND(?t), "typed", "untyped") AS ?c) }
```

| Mode | Rows |
|---|---|
| expected, and `default`, `no-algebra-opt`, `both-off` | (x, "typed") (y, "untyped") |
| `no-query-opt` | (x) (y), with `?c` unbound |

A full stop after the `OPTIONAL` and a group of its own around the `OPTIONAL` gave the same wrong rows in `no-query-opt`. The same query without the `BIND` is right. We ran no other expression inside the `BIND`.

**Why.** No cause is recorded.

**What it means for a project.** A project that parses with `QueryOptimisation = false` writes the classification as a `UNION` of a `FILTER EXISTS` branch and a `FILTER NOT EXISTS` branch, which gave the expected rows in all four modes. See also TSD-97.

**Reproduce it.** Parse the query with `new SparqlQueryParser { QueryOptimisation = false }` and with the default, and run both. Or run the spike of TSD-104 and read the reproduction D8.

### TSD-111. dotNetRDF prints a grouped path as another path

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. Documented, since the SPARQL 1.1 grammar (section 19.8, the rules Path, PathSequence, PathEltOrInverse and PathPrimary) keeps the modifier and the inverse of a group in parentheses. The printers are the ones TSD-103 reports on for other faults.

**Context.** Each case of the spike also ran once more from the text of `ToString()` of its parsed query. Six cases read back to another result.

**What the store does.** The data is the chain `ex:n0 skos:broader ex:n1`, then `ex:n1` to `ex:n2`, `ex:n2` to `ex:n3`, `ex:n3` to `ex:n4`, and `ex:n0 ex:r ex:y`.

| Path as written | `ToString()` prints | Read back |
|---|---|---|
| `(skos:broader/skos:broader)*` | `skos:broader / skos:broader*` | other rows |
| `(skos:broader/skos:broader)+` | `skos:broader / skos:broader+` | other rows |
| `^(skos:broader/skos:broader)` | `^ skos:broader / skos:broader` | other rows |
| `(skos:broader*)*` | `skos:broader**` | parse refused |
| `!(skos:broader\|^ex:r)` | `!(skos:broader \| ex:r)` | other rows |

`SparqlFormatter.Format` keeps the groups and still loses the inverse inside the negated set. The forms `*`, `+`, `?`, `^`, `/`, `|` between steps, a group of alternatives under `*`, `!(p)` and a sequence of two paths survived both printers, with the same rows after the read-back and the same text when printed twice.

**Why.** No cause is recorded.

**What it means for a project.** A project that rewrites a query never prints a parsed query that holds a path of these forms and parses it again. It edits the original text, as TSD-103 recommends.

**Reproduce it.** Parse `SELECT ?o WHERE { ex:n0 (skos:broader/skos:broader)* ?o }`, print it with `ToString()`, parse the text and run both. Or run the spike of TSD-104 and read the reproduction D9.

### TSD-112. dotNetRDF returns one row with the variable unbound for `+` with a constant end when nothing matches, so `EXISTS` and `NOT EXISTS` are wrong

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. The data and queries below are `Repro.cs` of that spike, run in the four modes of TSD-104, with the same result in all four. Documented, since SPARQL 1.1 section 18.4 gives `?o skos:broader+ ex:a` no solution when nothing leads to `ex:a`. Source not read.

**Context.** Found while comparing the graph API with SPARQL on hierarchy walks. It accounts for 110 of the 186 descendant cases and 145 of the 186 `skos:narrower` ancestor cases that failed when the plain `+` form was used. The property path spike did not report it at first because its harness gave no row and one row with nothing bound the same key (§7.10).

**Note, 2026-12-05.** Re-run with a strict comparison on macOS arm64, the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `4f12aa8`, shows the fault in three cases of its matrix, `?s skos:broader+ ex:Postgres`, `?s skos:broader+ ex:a09` and `?s skos:broader+ ex:Nowhere`, in all four modes, and its reproduction N1 adds `ASK { ?s ex:p+ ex:a }`, true where false is due. On that reproduction's data, `ex:a ex:p ex:b . ex:b ex:p ex:c .`, `SELECT ?x WHERE { VALUES ?x { ex:q } FILTER NOT EXISTS { ?s ex:p+ ex:a } }` gave `ex:q` and `SELECT ?x WHERE { VALUES ?x { ex:a ex:c } FILTER EXISTS { ?s ex:p+ ?x } }` gave `ex:c`, both right, where `ASK { FILTER NOT EXISTS { ?o skos:broader+ ex:a } }` above is wrong. We have not found what separates the two (TSD-Q41). The rewrites `?s ex:p/ex:p* ex:a` with `DISTINCT`, also inside `FILTER EXISTS`, and `?s ex:p+ ?o . FILTER(?o = ex:a)` gave no row.

**What the store does.** The data is `ex:a skos:broader ex:b . ex:b skos:broader ex:c .`.

| Query | Expected | dotNetRDF 3.5.2 |
|---|---|---|
| `SELECT ?o WHERE { ex:a ^skos:broader+ ?o }` | no row | one row, `?o` unbound |
| `SELECT ?o WHERE { ?o skos:broader+ ex:a }` | no row | one row, `?o` unbound |
| `ASK { FILTER NOT EXISTS { ?o skos:broader+ ex:a } }` | true | false |
| `ASK { FILTER EXISTS { ?o skos:broader+ ex:a } }` | false | true |
| `ASK { FILTER NOT EXISTS { ex:a ^skos:broader+ ?o } }` | true | false |

`SELECT (COUNT(*) AS ?n) WHERE { ?o skos:broader+ ex:a }` and `COUNT(?o)` give 0, which is right. These are right too. `ex:b ^skos:broader+ ?o` and `ex:c ^skos:broader+ ?o` give the rows that exist. `ex:a ^skos:broader/^skos:broader* ?o` and `?o skos:broader/skos:broader* ex:a` give no row. `ex:a skos:broader+ ?o` and `ex:a ^skos:narrower+ ?o` are right. `?s ^skos:broader+ ?o` with both ends variables is right. `ASK { ex:a ^skos:broader+ ex:b }` is false. `FILTER NOT EXISTS { ?o skos:broader+ ex:b }` is false, as it should be. `FILTER NOT EXISTS { ?o skos:broader/skos:broader* ex:a }` and `FILTER NOT EXISTS { ex:a ^skos:broader/^skos:broader* ?o }` are true. `SELECT ?x WHERE { VALUES ?x { ex:a ex:b ex:c } FILTER NOT EXISTS { ?o skos:broader+ ?x } }` gave `ex:a`, with and without `FILTER(BOUND(?o))` inside.

A later probe of 2026-12-05 on dotNetRdf.Core 3.5.2, not kept in a repository, found the variable form right. With the candidate bound by the outer pattern, `EXISTS { ?target <broader>+ ?candidate . FILTER (?target IN (<X>)) }` gave the right answer for every row, as an `IF(EXISTS …)` in a `BIND`, as `FILTER EXISTS` and as `FILTER NOT EXISTS`, on a chain top, eng, ceng, leaf with a sibling and one candidate outside the data (X is `ceng`, true for top and eng and false for the rest). A nested decision of four `EXISTS` in nested `IF`, written with full IRIs, gave the expected value for all six candidates. So the fault needs the constant written in the path itself.

**Why.** The engine yields a row for the start with no end, which is the output of `Repro.cs`. No cause is recorded.

**What it means for a project.** A project never puts `+` with a constant end, or `^p+` with a constant start, inside `EXISTS` or `NOT EXISTS`. It writes one step and then `*`, `?o skos:broader/skos:broader* ex:a`, which also avoids TSD-104. A form with the constant bound by `VALUES` or by the outer pattern and a `FILTER … IN` is not affected as measured.

**Reproduce it.** Load the data above and run each query. Or run `DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_NOLOGO=1 mise exec dotnet@10.0 -- dotnet run --project spikes/graph-api-versus-sparql -c Release` from the root of hyperthunk/obrys at `95e2861` and read the reproduction of the inverse one-or-more path. Or run `dotnet run --project spikes/property-paths-skos-hierarchy -c Release` at `4f12aa8` and read reproduction N1.

### TSD-113. Which SPARQL 1.1 path forms and positions dotNetRDF evaluated as the specification says

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `fdf2f69`, run in four modes of one parser and processor, `default`, `no-query-opt` (the parser's `QueryOptimisation` false), `no-algebra-opt` (the processor's `AlgebraOptimisation` false) and `both-off`. No other engine was run and the library source was not read for this finding. 886 cases, 770 in a matrix of 11 forms in 13 columns and 116 written by hand. Each case has an expected result derived from hand-written closure tables that a self test checks against a walk of the edge lists, and the engine is never asked for an expected value. Corrected 2026-12-05. Re-run on macOS arm64 at commit `4f12aa8` with a comparison that tells no row from one row with nothing bound, the `default` mode passed 737 and failed 149, `no-query-opt` passed 741, `no-algebra-opt` 738 and `both-off` 744, and every one of the 149 is explained by TSD-104 to TSD-108, TSD-90 and TSD-112. The first run passed 752 in `default`, because its comparison let no row and one row with nothing bound pass for each other (§7.10).

**Context.** A project needs to know what it may rely on and not only what departs.

**What the store does.** Each cell is the cases passed out of the cases run in `default` mode, over the positions of the spike. The `all` column is out of 70.

| Form | Path | Passed |
|---|---|---|
| F1 | `skos:broader*` | 60 |
| F2 | `skos:broader+` | 47 (TSD-104, TSD-112) |
| F3 | `skos:broader?` | 59 (TSD-106, TSD-108) |
| F4 | `^skos:narrower` | 70 |
| F5 | `(skos:broader\|^skos:narrower)*` | 60 |
| F6 | `skos:broader/skos:broader` | 70 |
| F7 | `(skos:broader\|skos:broadMatch\|skos:exactMatch)*` | 60 |
| F8 | `^skos:broader*` | 62 |
| F9 | `!(rdf:type)` | 17 (TSD-105) |
| F10 | `ex:type/skos:broader*` | 70 |
| F11 | `(skos:broader\|^skos:narrower)` | 64 (TSD-108) |

The positions are both ends variables, the start bound by `VALUES`, a constant start, a constant end, both ends constants as `SELECT *`, as `COUNT(*)` and as `ASK`, a term in no triple, the start or the end bound by a pattern before or after the path, and `INSERT … WHERE` run through `LeviathanUpdateProcessor` with both ends variables and with a constant at either end. `^skos:narrower`, `skos:broader/skos:broader` and `ex:type/skos:broader*` passed in every position. `*` forms passed everywhere except the `count` column (TSD-107) and the `VALUES` column (TSD-106), and 9 of 10 in the `zero` column, where the failure is `COUNT(*)` over `ex:Nowhere` with itself (TSD-107). The strict comparison changed the verdict of 15 cases, each from pass to fail in all four modes and none the other way. Three are F2 with a constant end that nothing reaches (TSD-112), two are F2 with both ends the node of the cycle or the self-loop, where one empty solution is due and none came (TSD-104), and ten are F9 with both ends constants and no triple between them, where one empty solution came (TSD-105). No expected value changed. The cases written by hand passed in these groups, with the same counts as the first run.

| Group | Cases passed | What it shows |
|---|---|---|
| duplicates | 11 of 11 | `*` and `+` give no duplicates on the diamond, `/` and `|` keep them, and `(skos:broader\|skos:broader)+` gives none |
| graph | 18 of 18 | `GRAPH ?g` and `GRAPH <iri>` count the nodes of that graph alone for the zero-length match, `FROM` and `FROM NAMED` are honoured, and a union default graph is searched across graphs |
| three-valued | 4 of 4 | in `default`, `FILTER EXISTS` and `NOT EXISTS`, `OPTIONAL` with `BIND(IF(…))`, `MINUS` and `UNION` gave 20 matching, 19 not matching and 11 undetermined assets (TSD-110 for the mode that fails) |
| bind | 5 of 5 | a `BIND` before and after a path |
| subproperty | 8 of 8 | a sub-property of `skos:broader` used in data |
| match-links | 6 of 6 | a `skos:broadMatch` and a `skos:exactMatch` |
| aggregate | 14 of 15 | the one failure is TSD-104 |
| inside | 9 of 11 | the failures are TSD-104 and TSD-106 |
| cycle | 10 of 15 | the failures are TSD-104 |
| chain | 6 of 12 | the failures are TSD-90 |
| empty-solution | 7 of 11 | the failures are TSD-107 |

The cycle and the self-loop terminated in every case, and the guard of 4 seconds a case was never needed.

Timings are observations of one run, the median of 5 after one warm-up, on a generated tree of 2,000 concepts to depth 8 and 5,000 assets chosen by a seeded generator. Every count was checked against a count made without the engine, and all 34 checks passed. The query with both ends variables, `?t skos:broader+ ?anc` with 12,537 pairs, took 158 ms in `default` and 178 ms in `both-off`. A constant object end, `?a ex:type/skos:broader* K`, took 16 to 54 ms whatever the size of the subtree, which suggests it visits every typed concept. A constant subject end, `K ^skos:broader*/^ex:type ?a`, followed the size of the subtree and took 0 ms for a leaf. For the root (2,000 concepts, 5,000 assets) the four forms took, as `default / both-off`, 54 / 49, 33 / 36, 34 / 56 and 18 / 14 ms. None of this is near a problem at this size.

**Why.** Not applicable, since this finding records agreement.

**What it means for a project.** A compiled query may use the three forms that passed everywhere, and the `*` forms where TSD-106 and TSD-107 are avoided. The spike's reproduction L1 ran the forms of a compiled hierarchical decision on small data. `EXISTS { ?candidate <p>* ?target . FILTER (?target IN (…)) }` and the same with `+` gave the right rows in `default` with the candidate bound by an outer pattern, as did a sequence of a forward and an inverse step and `a/rdfs:subClassOf*`. `EXISTS { ?target <p>+ ?candidate . FILTER (?target IN (…)) }` was wrong where the relation has a cycle (TSD-104) and for a solution that leaves `?candidate` unbound (TSD-123). Nothing was tested with `SERVICE`, inference, `CONSTRUCT` or `DESCRIBE` with a path, `DELETE … INSERT` with `USING`, `GRAPH` with the graph variable bound by an earlier pattern, blank nodes or literals as path nodes, a graph large enough to separate the forms by cost, concurrent use, or the other algebra optimisers one at a time.

**Reproduce it.** Run `dotnet run --project spikes/property-paths-skos-hierarchy -c Release` from the root of hyperthunk/obrys at `4f12aa8` and read the table of path forms by position and the verdicts the strict comparison changed. At `fdf2f69` it gives the first run's figures.

### TSD-114. dotNetRDF's graph API and its SPARQL engine use the same indexes, and removing the pair indexes slows both

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Source read at dotNetRDF's tag `v3.5.2`, the files and lines in **What the store does**. Observed by a wrapper around the dataset that counts the calls the engine makes, and by timings of one run on three index variants. Not specified, since the indexes are the library's own.

**Context.** Whether the graph API (`IGraph`, `ITripleStore`, `ISparqlDataset`) bypasses indexes that SPARQL uses, or the other way round.

**What the store does.** `Graph` hands its lookups to the triple collection (`Core/Graph.cs`, lines 413 and 435). The default collection is `TreeIndexedTripleCollection`, with one index each for subject, predicate and object (`Core/TreeIndexedTripleCollection.cs`, line 45) and one each for the pairs subject-predicate, subject-object and predicate-object (line 51), each an AVL `MultiDictionary` of `HashSet<Triple>` built in the constructor (lines 110 to 160). The constructor with `fullTripleIndexing` false leaves the pair indexes out (line 71), and `WithSubjectPredicate` then takes `WithSubject` and filters (lines 437 to 452), so the lookup stays correct and slower. `NonIndexedGraph` builds on a plain `TripleCollection` (`Core/NonIndexedGraph.cs`, lines 35 to 42). `TripleStore` calls the same lookup on each graph (`Core/TripleStore.cs`, lines 122 to 160) and `ITripleStore.GetQuads` adds no index (`Core/BaseTripleStore.cs`, lines 293 to 328).

The engine gives a triple pattern an `IndexType` from its fixed terms (`Query/Patterns/TriplePattern.cs`, lines 71 to 88) and `SparqlEvaluationContext` calls the matching dataset method (`Query/SparqlEvaluationContext.cs`, lines 366 to 477). Paths call `GetTriplesWithPredicate`, `GetTriplesWithPredicateObject` for the reverse and `GetTriplesWithSubjectPredicate` for the forward step (`Query/LeviathanQueryProcessor.cs`, lines 1649 to 1726). Join order is a comparer with no statistics, where fewer variables go first (`Query/Patterns/BaseTriplePattern.cs`, lines 100 to 125), so the time can differ between forms of one question.

| Query | Dataset calls counted |
|---|---|
| `?a ex:type/skos:broader* ex:Technology` | `WithPredicate` x1, `WithSubjectPredicate` x56 |
| `ex:Postgres skos:broader+ ?o` | `WithSubjectPredicate` x4 |
| `ex:Technology ^skos:broader+ ?o` | `WithPredicate` x1, `WithSubjectPredicate` x98 |
| `?a ex:type ?t . ?t skos:broader ?p` | `WithPredicate` x1, `WithSubjectPredicate` x22 |
| `?s skos:broader ex:Technology` | `WithPredicateObject` x1 |
| `ex:Postgres ?p ?o` | `WithSubject` x1 |
| `?s skos:broader ?o` | `WithPredicate` x1 |
| `?s ?p ?o` | `Triples`, a full scan, x1 |
| `ASK { ex:Postgres skos:broader ex:RelationalDatabase }` | `ContainsTriple` x1 |

The timings are milliseconds on one machine, the median of 5 runs after one warm-up (2 runs with no index), over a generated tree of 2,000 concepts to depth 8 and 5,000 assets seeded with 20261205. Every answer was checked against the count from the generating arrays. The graph walk is our own breadth-first walk with a visited set.

| Question | Full indexing, walk / SPARQL | No pair indexes, walk / SPARQL | No index, walk / SPARQL |
|---|---|---|---|
| ancestors of every asset's type, 36,334 pairs | 85.2 / 471.7 | 39.4 / 379.2 | not run |
| concepts under the root | 2.9 / 9.6 | 260.3 / 248.3 | 4000.3 / 3640.7 |
| assets under the root | 4.1 / 50.3 | 1156.9 / 45.3 | not run |
| concepts under the largest child | 2.8 / 6.1 | 175.4 / 188.3 | 2689.9 / 3147.3 |
| concepts under the largest at depth 4 | 0.1 / 0.6 | 20.7 / 21.9 | 387.3 / 361.2 |
| assets under the largest at depth 4 | 0.1 / 35.8 | 165.4 / 33.5 | 847.6 / 25753.7 |
| concepts under a leaf at depth 8 | 0.0 / 0.1 | 0.1 / 0.2 | 2.3 / 2.4 |
| assets under a leaf at depth 8 | 0.0 / 24.0 | 0.7 / 21.9 | 4.7 / 24742.4 |

With the pair indexes removed, the walk and SPARQL slow down together on the concept questions, by about 90 times for the walk and 26 for SPARQL on the root. With no index they are slower again by about 15 times. The assets-under questions for the root and the largest child under no index did not finish one run in 8 and 12 minutes in earlier attempts, and were not run. Where one SPARQL form is fast while the walk is slow, the form calls other methods. `?a ex:type/skos:broader* K` calls no `WithPredicateObject`, so it does not need that pair index, and our walk and the inverse form `K ^skos:broader*/^ex:type ?a` call it and pay for its absence. With full indexing the walk was faster than SPARQL by 3 to over 300 times, which is the cost of the engine around the same lookups, and we did not profile where it goes.

**Why.** We found no bypass in either direction, in the source or in the counts.

**What it means for a project.** A project keeps full indexing. The graph API and SPARQL are served by one set of indexes, so a choice between them is a choice of cost around the lookups and not of index. See TSD-Q39 for the assets-under form that took 24 to 36 ms for a tiny answer.

**Reproduce it.** Run the spike of TSD-112 and read the calls table and the timings. The run takes about 5 minutes, most of it in the timings with no index.

### TSD-115. dotNetRDF's SKOS reasoner keeps one parent for a concept, so on a diamond the first triple asserted decides which is copied

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Observed by `Reasoners.cs` of that spike. Source read at dotNetRDF's tag `v3.5.2`, `dotNetRdf.Inferencing/Query/Inference/SKOSReasoner.cs`, lines 116 to 158 and 142 to 150.

**Context.** The walks over SKOS hierarchies did not work consistently in earlier projects, and we looked for a reason that reproduces.

**What the store does.** `StaticSkosReasoner.Initialise` sets the parent of a concept from a `skos:broader` or `skos:narrower` triple only when none is stored, so the first triple read wins. The data has `ex:a28 ex:type ex:DiaBottom` and `ex:DiaBottom skos:broader ex:DiaLeft` and `ex:DiaRight`, all concepts. After `new SkosReasoner().Apply(g)`:

| Asserted first | `ex:a28` typed `ex:DiaLeft` | `ex:a28` typed `ex:DiaRight` |
|---|---|---|
| the triple to `ex:DiaLeft` | yes | no |
| the triple to `ex:DiaRight` | no | yes |

Sixteen fresh processes gave the same result as the first row each time. On the whole data the reasoner added 73 `ex:type` triples, and `ex:DiaRight` was the one SKOS item of 9 that stayed wrong with the graph API after `Apply`.

**Why.** The code above.

**What it means for a project.** A project walks the asserted `skos:broader` triples with a visited set and never depends on the reasoner for a diamond. The result of the reasoner can differ between two loads of the same data in another order.

**Reproduce it.** Assert the two `skos:broader` triples in each order into a `Graph` that holds the concepts and the asset, call `Apply`, and ask which of `ex:DiaLeft` and `ex:DiaRight` the asset is typed with. Or run the spike of TSD-112.

### TSD-116. dotNetRDF's SKOS reasoner copies match links up the hierarchy and does not infer the closure of `skos:broader`

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Observed by `Reasoners.cs` of that spike. Source read at dotNetRDF's tag `v3.5.2`, `dotNetRdf.Inferencing/Query/Inference/SKOSReasoner.cs`, lines 76 to 110 and line 83.

**Context.** The same as TSD-115.

**What the store does.** `Apply` copies each non-hierarchy triple whose object is a concept up the stored parents. Predicates other than `skos:broader` and `skos:narrower` are copied too, so `skos:exactMatch` and `skos:broadMatch` are included. After `SkosReasoner.Apply` on the data of the spike, `ex:DeployedPostgres skos:exactMatch ex:Postgres` also held the same link to `ex:Database`, `ex:RelationalDatabase` and `ex:Technology`. Of the triples added, 73 were `ex:type`, 3 `skos:exactMatch` and 1 `skos:broadMatch`. The closure of `skos:broader` itself is not inferred, so the walk or the path was needed after `Apply` too.

**Why.** The code above.

**What it means for a project.** A project that reads match links after `Apply` gets links it never asserted. It walks from the asserted data.

**Reproduce it.** Run `new SkosReasoner().Apply(g)` over a graph with a match link from one concept to another that has a `skos:broader` parent and list the match triples. Or run the spike of TSD-112.

### TSD-117. dotNetRDF's SKOS reasoner does not end on a cycle or a self-loop

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Observed by `Reasoners.cs` of that spike, in a child process with a heap limit and a time limit so that the run itself survives. Source read at dotNetRDF's tag `v3.5.2`, `dotNetRdf.Inferencing/Query/Inference/SKOSReasoner.cs`, lines 86 to 100.

**Context.** The same as TSD-115.

**What the store does.** `Apply` copies triples up the stored parents in a loop that has no visited set (lines 76 to 110), and a cycle never ends the loop. On the data with the cycle `ex:CycA` and `ex:CycB` and the self-loop, with a heap limit of 256 MB (`DOTNET_GCHeapHardLimit=0x10000000`) and a limit of 30 seconds, the child process ended with `OutOfMemoryException` after 2,202 ms. We did not run it with the default heap.

**Why.** The code above.

**What it means for a project.** A project does not call the SKOS reasoner on data that may hold a cycle or a self-loop.

**Reproduce it.** Load the cycle and the self-loop into a `Graph`, set the heap limit in the environment of a child process and call `new SkosReasoner().Apply(g)`.

### TSD-118. dotNetRDF's reasoners infer nothing if attached before the load or not initialised, once, and never retract

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Observed by `Reasoners.cs` of that spike. Source read at dotNetRDF's tag `v3.5.2`, `InferencingTripleStore.cs` lines 49 to 73 and 126 to 129, `SKOSReasoner.cs` lines 116 to 175 and `RDFSReasoner.cs` lines 86 to 259 (the `Initialise` of the static one at line 155).

**Context.** The same as TSD-115. SKOS has 9 items and RDFS 8, each answered like a hand oracle.

**What the store does.** `InferencingTripleStore.ApplyInference` runs when a graph is added. Nothing runs again when a triple is asserted afterwards. `SkosReasoner` calls `Initialise` on each `Apply`, and `StaticSkosReasoner` and `StaticRdfsReasoner` need the caller to call it. The table gives the items answered like the oracle by the one-step lookup of the graph API.

| Setup | SKOS | RDFS |
|---|---|---|
| no reasoner | 0 of 9 | 4 of 8 |
| `Auto.Apply(g)` after load | 8 of 9 | 8 of 8 |
| `Static.Apply(g)`, no `Initialise` | 0 of 9 (175 to 175 triples) | 4 of 8 (20 to 29) |
| `Static.Initialise(g)`, then `Apply(g)` | 8 of 9 | 8 of 8 |
| store with `Auto`, added before load | 0 of 9 (175 to 175) | 4 of 8 (20 to 20) |
| store with `Auto`, added after load | 8 of 9 | 8 of 8 |
| store with `Static`, added before load | 0 of 9 | 4 of 8 |
| store with `Static`, added after load | 0 of 9 (175 to 175) | 4 of 8 (20 to 29) |
| graph built, then `store.Add(g)` | 8 of 9 | 8 of 8 |
| `Auto.Apply(g, inferredGraph)`, read through the graph on `g` | 0 of 9 | 4 of 8 |
| the same, read through the store methods | 8 of 9 | 8 of 8 |
| the same, dataset with no union default graph | 0 of 9 | 4 of 8 |
| the same, dataset with the union | 8 of 9 | 8 of 8 |

The walk and the path answered 9 of 9 and 8 of 8 in every setup. Inference is one-shot. After a store with `SkosReasoner` was loaded, `ex:a99 ex:type ex:Postgres` asserted later was not typed `ex:Technology` by the graph API or by a plain SPARQL pattern, and was by the path and by our walk, and was by the graph API after `store.ApplyInference(g)`. For RDFS, `ex:i8` typed `ex:LinuxServer` asserted later was not typed `ex:Asset` by the graph API or the plain pattern and was by the path. Inference is never retracted, since the output goes into the same graph. After `ex:Hybrid rdfs:subClassOf ex:Device` was retracted and the same `RdfsReasoner` applied again, the instances of `ex:Device` were `ex:i3` and `ex:i4` by the graph API and by the path, where `ex:i3` alone is right, and a fresh `RdfsReasoner` left `ex:i4` typed. A `StaticRdfsReasoner` initialised before `ex:Tiny rdfs:subClassOf ex:LinuxServer` and `ex:i9` typed `ex:Tiny` were asserted did not type `ex:i9` as `ex:Server` after `Apply`, and an `RdfsReasoner` applied afterwards did. With the output in a separate graph, 175 triples stayed in `g` and 77 went to the named graph for SKOS.

**Why.** The code above. For the separate graph, see TSD-119.

**What it means for a project.** What a lookup returns depends on when the reasoner ran. A project does not use a reasoner for a closure, and walks the asserted triples.

**Reproduce it.** Run the spike of TSD-112 and read the reasoner matrix.

### TSD-119. dotNetRDF's dataset without a union default graph sees only the default graph, and a lookup on one graph sees that graph alone

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Source read at dotNetRDF's tag `v3.5.2`, `Query/Datasets/InMemoryDataset.cs` lines 49 to 80 and `Query/Datasets/BaseDataset.cs` lines 767 to 811. Observed by the six views of the spike.

**Context.** The same data was read through six views to see where the answer depends on the view.

**What the store does.** `InMemoryDataset` wraps a store and takes a flag for the union default graph. Without it a query sees the default graph only, and the dataset methods apply the active or default graph and otherwise fan out. The data is split into a scheme graph, an asset graph and a decoy `skos:broader` triple in the default graph.

| View | What the walk reads |
|---|---|
| `FLAT/IGraph` | one graph holding everything |
| `SPLIT/TripleStore` | the store methods, over every graph |
| `SPLIT/GetQuads` | `ITripleStore.GetQuads`, over every graph |
| `SPLIT/dataset-union` | an `ISparqlDataset` with the union default graph |
| `SPLIT/dataset-default-only` | the same dataset without the union, which finds the decoy and nothing else |
| `SPLIT/scheme-graph` | the scheme graph alone, which has no assets |

The walk matched the oracle in every closure case in each view that holds the data. The inferred graph of TSD-118 is seen by the store methods and the union dataset, and not by the graph on `g` or the dataset without the union.

**Why.** The flag and the choice of graph, in the code above.

**What it means for a project.** A project that splits data across graphs reads it through `new InMemoryDataset(store, true)` or the store methods, and never a dataset without the union or a single `IGraph`.

**Reproduce it.** Load a scheme graph and an asset graph into a `TripleStore`, with a triple in the default graph, and run one query through `new InMemoryDataset(store, false)` and `new InMemoryDataset(store, true)`.

### TSD-120. dotNetRDF compares a literal by lexical form in `Strict` mode and by value in `Loose` mode, and under `Loose` the index disagrees with `Equals`

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Source read at dotNetRDF's tag `v3.5.2`, `Core/EqualityHelper.cs` lines 47 and 157 to 163, `Core/BaseUriNode.cs` lines 55 and 101 to 114, `Core/BaseBlankNode.cs` lines 60 and 79. Observed by `Loading.cs` of that spike.

**Context.** Whether a node made by a parser, by the graph or by our code finds the same triples, and what the literal mode changes.

**What the store does.** The mode is one static property of the process. The hash of a literal is lexical and the comparison under `Loose` is by value. The columns are the index lookup, a scan with `Equals`, `ContainsTriple`, a SPARQL constant, and `FILTER(?o = term)`.

| Stored, lookup | Strict, all but the filter | Strict, the filter | Loose, index | Loose, scan |
|---|---|---|---|---|
| `"1"^^integer`, the same | yes | yes | yes | yes |
| `"01"^^integer`, `"+1"^^integer` | no | yes | no | yes |
| `"1.0"^^decimal` against integer 1 | no | yes | no | no |
| `"1.00"^^decimal`, stored `"1.0"` | no | yes | no | yes |
| plain `"x"` and `"x"^^xsd:string` | yes | yes | yes | yes |
| `"x"` against `"x"@en` | no | no | no | no |
| `"x"@en` and `"x"@EN` | yes | yes | yes | yes |

Under `Loose`, `"01"^^integer`, `"+1"^^integer` and `"1.00"^^decimal` are found by the scan and by `FILTER`, and not by the index or a SPARQL constant. A literal that is an IRI by its text is not an IRI node (an IRI-looking literal equals the IRI node: false), so a walk filters its objects with `IsUri`. A literal subject is accepted by `Assert`.

**Why.** The code above.

**What it means for a project.** A project leaves the mode `Strict`, treats it as global to the process, and compares numbers by `FILTER` where a value match is meant.

**Reproduce it.** Assert the stored literals and ask for each lookup by the index, by a scan with `Equals` and by SPARQL, under each mode.

### TSD-121. dotNetRDF throws when a triple is asserted while a lookup of the graph is enumerated

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on Linux, on 2026-12-05, by the spike `spikes/graph-api-versus-sparql/` of the public repository hyperthunk/obrys at commit `95e2861`. Observed by `Mutation.cs` of that spike. Not specified.

**Context.** A walk that changes the graph while it reads.

**What the store does.** The lookup returns the live `HashSet<Triple>` of the index. A count taken from it moved from 1 to 2 when a triple was asserted, so it is not a snapshot.

| Action during the enumeration | Result |
|---|---|
| retract while enumerating a lookup | no exception |
| retract while enumerating `g.Triples` | no exception, 178 of 178 triples visited |
| assert a new `skos:broader` triple while enumerating `GetTriplesWithPredicate(broader)` | `InvalidOperationException`, "Collection was modified; enumeration operation may not execute." |
| assert while reading a SPARQL result of a path | no exception, 23 asserted while reading 23 rows, since the result is materialised first |

A parsed query and a processor run before, after adding and after removing an edge gave 6, 7 and 6 rows, so nothing is kept between runs. Eight threads reading with our walk made 69,600 walks in 534 ms with 0 differences from the oracle and 0 exceptions, and four threads on one shared dataset with a new processor per query made 320 queries in 54 ms and 0 differences. There was no writer (TSD-Q40).

**Why.** The lookup hands out the live set of the index (TSD-114).

**What it means for a project.** A project takes `.ToList()` before any change while it walks, since the cases that did not throw are not a guarantee.

**Reproduce it.** Enumerate `g.GetTriplesWithPredicate(p)` and assert a triple with that predicate inside the loop.

### TSD-122. dotNetRDF's parser throws `NullReferenceException` for an `EXISTS` inside an expression when an expression inside it uses a prefixed name

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on 2026-12-05, first by a scratch probe and then by tests in `tests/Obrys.Store.Tests` of the public repository hyperthunk/obrys at commit `21b8d25`, which corrected the first reproduction recorded here. Not specified. The cause is not read from source.

**Context.** Found while writing a compiled decision as an `IF(EXISTS …)` in a `BIND`. A `FILTER` inside the `EXISTS` used a prefix declared by the query. TSD-102 records that an `EXISTS` inside an expression is parsed with a fresh context, to which no factory of the parser is given, and that a nested one is refused with "no Query Parser to call into". It does not record this exception, and the cause may be the same, which is a hypothesis.

**What the store does.** The data is `ex:q1 ex:cand ex:top . ex:eng skos:broader ex:top .`.

```sparql
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX ex: <http://example.org/>
SELECT ?q ?d WHERE { ?q ex:cand ?c . BIND(IF(EXISTS { ?c skos:broader+ ?t FILTER(?t != ex:none) }, "above", "no") AS ?d) }
```

`SparqlQueryParser.ParseFromString` throws `System.NullReferenceException`, not an `RdfParseException`, in `TryParseBindAssignment` and then `TryParseExpression`. The prefixed name that matters is the one in the expression, here `ex:none` in the `FILTER`. A prefixed name in a triple pattern of the same `EXISTS`, such as `skos:broader`, parses, so `BIND(IF(EXISTS { ?t skos:broader+ ?c }, …))` is accepted, which the first version of this entry had wrong. With every IRI inside the `EXISTS` written in full the query parses and gives the right rows. The same `EXISTS` with prefixed names as `FILTER EXISTS { … }` at pattern level parses and evaluates correctly. An update's `WHERE` behaves as the query does.

**Why.** No cause is recorded.

**What it means for a project.** A generator writes full IRIs inside any `EXISTS` that sits in an expression, and a caller catches more than `RdfParseException` from the parser.

**Note, 2026-12-05.** The heading named a `BIND`. The spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `4f12aa8` found the same exception for `SELECT ?t WHERE { VALUES ?t { ex:d } FILTER(EXISTS { ?t ex:p ?u FILTER(?u = ex:top) }) }`, where the `EXISTS` is a function in a `FILTER` expression (reproduction L1.8, all four modes), so the heading now names any expression (§7.11). `FILTER EXISTS { … }` at the level of the pattern, with the same prefixed name, parses and runs.

**Reproduce it.** Parse the query above, then with `ex:none` written as `<http://example.org/none>`, then with the `FILTER` removed.

### TSD-123. dotNetRDF gives `EXISTS` the wrong answer for a solution that leaves one of its variables unbound, and the answer depends on the other solutions

**Evidence:** Observed on dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404) on macOS arm64, on 2026-12-05, by the spike `spikes/property-paths-skos-hierarchy/` of the public repository hyperthunk/obrys at commit `4f12aa8`, reproduction N2 of `Repro.cs`, run in the four modes of TSD-104. Documented, since SPARQL 1.1 section 18.6 substitutes each solution into the pattern of `EXISTS` on its own, so a variable the solution leaves unbound stays a variable and may match any term. Source not read. Not about property paths.

**Context.** Found while running the forms of a compiled hierarchical decision on small data (TSD-113). An asset with no type gave "no" for `IF(EXISTS { ?u <p>+ ?t FILTER(?u IN (…)) }, "yes", "no")`, and "yes" once another asset typed by a node the pattern reaches was added to the data.

**What the store does.** The data is `ex:y a ex:Asset . ex:y ex:type ex:o . ex:z a ex:Asset . ex:x a ex:Asset . ex:x ex:type ex:o2 . ex:o ex:p ex:o2 .`. `ex:z` leaves `?t` unbound, and the only `ex:p` triple ends at `ex:o2`.

| Query | Expected | dotNetRDF 3.5.2, `default` |
|---|---|---|
| `SELECT ?a ?r WHERE { ?a a ex:Asset FILTER(?a != ex:x) OPTIONAL { ?a ex:type ?t } BIND(IF(EXISTS { ?u ex:p ?t }, "yes", "no") AS ?r) }` | `ex:y` "no", `ex:z` "yes" | `ex:y` "no", `ex:z` "no" |
| the same without `FILTER(?a != ex:x)` | `ex:y` "no", `ex:z` "yes", `ex:x` "yes" | as expected |
| the first with `EXISTS { ?u ex:p+ ?t FILTER(?u IN (<http://example.org/ns#o>)) }` | `ex:y` "no", `ex:z` "yes" | `ex:y` "no", `ex:z` "no" |
| `SELECT ?a WHERE { ?a a ex:Asset FILTER(?a != ex:x) OPTIONAL { ?a ex:type ?t } FILTER EXISTS { ?u ex:p ?t } }` | `ex:z` | no row, in all four modes |

The answer for `ex:z` is wrong when no other solution binds `?t` to `ex:o2` and right when `ex:x` does. The solutions that bind the variable got the right answer in every case we ran. In a `BIND` the fault shows in `default` and `no-algebra-opt`, and `no-query-opt` leaves the `BIND` unbound (TSD-110). A reduction that gives the solutions by `VALUES` shows nothing about this, since a `BIND` after a `VALUES` block does not see its variables (TSD-85).

**Why.** No cause is recorded. Our hypothesis, which fits every case we ran, is that the engine matches the unbound variable only against the values the other solutions give it.

**What it means for a project.** A generated query keeps a solution that leaves a variable unbound from reaching an `EXISTS` that names it, by a guard in the expression, `IF(!BOUND(?t), "Undetermined", IF(EXISTS { … }, …))`, which gave the right rows in `default` (reproduction N2.R1), or by a count of candidates that selects another branch. We did not test a guard for `FILTER EXISTS` at the level of the pattern.

**Reproduce it.** Load the data above and run each query. Or run `dotnet run --project spikes/property-paths-skos-hierarchy -c Release` from the root of hyperthunk/obrys at `4f12aa8` and read reproduction N2.

### TSD-124. dotNetRDF's default in-memory graph takes about 1.28 KB of heap a triple, 6.0 GiB at 5 million triples, and a peak working set of 7.0 to 8.2 GiB while loading

**Evidence:** Observed on dotNetRdf.Core 3.5.2 (the in-memory `TripleStore` and `Graph`) on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. The collection is the one TSD-114 read from source. Not specified, since the collections are the library's own.

**Context.** Whether the in-memory graph is workable at one to five million triples, and what a host has to provide for it.

**What the store does.** The default collection of `new Graph()` is `TreeIndexedTripleCollection` with six indexes (subject, predicate, object and the three pairs). Bytes per triple are the managed heap after two forced full, compacting collections, less the heap before the load, over the final triples. A MiB is 1,048,576 bytes. The runs used workstation, concurrent GC, with one node object per distinct term.

| Triples | Loaded by | Heap | Bytes per triple | Working set | Peak working set |
|---|---|---|---|---|---|
| 1,000,009 | log replay | 1,258 MiB | 1,319 | 1,618 MiB | 1,653 MiB |
| 1,000,009 | library N-Quads | 1,359 MiB | 1,425 | 1,542 MiB | 1,545 MiB |
| 1,000,009 | binary snapshot | 1,255 MiB | 1,317 | 1,742 MiB | 1,743 MiB |
| 2,500,009 | log replay | 3,055 MiB | 1,282 | 3,555 MiB | 3,788 MiB |
| 2,500,009 | library N-Quads | 3,313 MiB | 1,390 | 3,597 MiB | 3,652 MiB |
| 2,500,009 | binary snapshot | 3,053 MiB | 1,281 | 4,030 MiB | 4,049 MiB |
| 5,000,009 | log replay | 6,098 MiB | 1,279 | 6,996 MiB | 7,467 MiB |
| 5,000,009 | library N-Quads | 6,617 MiB | 1,388 | 7,110 MiB | 7,143 MiB |
| 5,000,009 | binary snapshot | 6,096 MiB | 1,279 | 8,268 MiB | 8,277 MiB |

Memory grows linearly. The working set after a load from a stream stays above the heap, since the collector keeps memory it freed during the load, and the binary load ends 2 GiB above its heap at 5 million. Nothing failed on memory at any size. The largest process peaked at 8.2 GiB, and the machine had 15.7 GiB installed with 10,255 MiB reported by the runtime as available to it.

**Why.** Each triple is held in six indexes (TSD-114). We did not break the bytes down further.

**What it means for a project.** A project budgets about 1.3 KB of live heap a triple for the default collection on data like this, which is 6.0 GiB of heap for 5 million triples and a peak working set of 7.0 to 8.2 GiB while loading. A host that cannot give a process 9 GiB cannot hold 5 million triples in the default collection. The cheaper collections are in TSD-126.

**Limits.** One run for each cell. The data is uniform and invented, with ten triples an asset, unique labels and serial numbers, no blank nodes and no long literals, so a real store with skew, long literals or blank nodes can differ. The figure is a live heap after a forced collection and leaves out the collector's own overhead. We did not run under a smaller memory limit, so a container limit may behave differently from what we saw.

**Reproduce it.** Run the spike's `all` command from `spikes/five-million-triples/` of the repository and read the memory lines of each load. One size takes `all --sizes 1000000`.

### TSD-125. dotNetRDF's in-memory graph takes about twice the heap when each triple has its own node objects instead of one node per distinct term

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified.

**Context.** The loaders we wrote share one node object per distinct term through a dictionary, and we asked what the sharing is worth.

**What the store does.** Replaying the log of 1,000,009 quads without the dictionary, so that each triple has its own nodes, left a heap of 2,383 MiB (2,499 bytes a triple) and a peak working set of 2,982 MiB. The replay with shared nodes (TSD-124) left 1,258 MiB (1,319 bytes a triple) and a peak working set of 1,653 MiB. Holding the replay's term dictionary after the load added 53 MiB at 1 million triples, 125 MiB at 2.5 million and 252 MiB at 5 million. The library's own N-Quads parser ended 8 percent above the shared form (TSD-124), and we did not inspect how much it shares.

**Why.** Our hypothesis is that the graph keeps the node objects it is given, so a node made again for each triple is kept again for each triple. We did not read the library's code for this.

**What it means for a project.** A project that builds triples itself makes one node object for each distinct term and reuses it. A project that keeps the dictionary to share nodes with later writes pays for it, 252 MiB at 5 million in our data.

**Limits.** The unshared form ran once, at 1 million triples only. The same uniform invented data as TSD-124, with small pools of owners, sites and statuses, so the saving depends on how often terms repeat in other data.

**Reproduce it.** After `gen 1000000`, `load 1000000 log indexed --reads none` and the same with `--intern off`, and compare the heap.

### TSD-126. dotNetRDF's cheaper triple collections take 509, 737 or 295 bytes a triple at 5 million against 1,279, and each makes a different lookup scan the store

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. The constructors are in the spike's `Loaders.cs`. Not specified.

**Context.** Whether a setting with fewer indexes saves enough memory to matter, and what a reader loses.

**What the store does.** Each row held the same quads, which a digest of every quad confirmed. All were loaded from the binary snapshot. Bytes per triple are at 1, 2.5 and 5 million triples.

| Collection | Indexes | Bytes per triple | Load at 5 million | What a reader loses |
|---|---|---|---|---|
| `indexed`, the default | six, AVL trees | 1,317 / 1,281 / 1,279 | 58.9 s | nothing |
| `three`, `TreeIndexedTripleCollection(false)` | subject, predicate, object | 516 / 511 / 509 | 25.9 s | a pair lookup scans one single-term index |
| `pairs`, `TreeIndexedTripleCollection(false, false, false, true, false, true, MultiDictionaryMode.Avl)` | subject-predicate and predicate-object | 770 / 738 / 737 | 34.6 s | a lookup by subject alone or by object alone scans the store |
| `none`, `NonIndexedGraph` | none | 305 / 294 / 295 | 12.7 s | every lookup scans |

Median milliseconds of one read at 5 million triples. The `indexed` column is the store loaded from the snapshot. These runs took few samples and no warm-up, the level 2 row is one concept for `three` and `pairs` where `indexed` took 30 concepts, and `none` took three samples and no wide subtree, so compare the order of magnitude only.

| Read | `indexed` | `three` | `pairs` | `none` |
|---|---|---|---|---|
| ancestors of a concept | 0.082 | 0.100 | 0.149 | 14,798 |
| assets under a level 7 concept | 0.115 | 87.9 | 0.104 | 8,724 |
| assets under a level 4 concept | 1.610 | 1,564 | 1.828 | not run |
| assets under a level 2 concept | 22.2 | 43,132 | 64.9 | not run |
| subject and predicate | 0.007 | 0.018 | 0.014 | 1,083 |
| predicate and object, owner | 0.019 | 53.8 | 0.076 | 2,148 |
| predicate and object, `classifiedAs` | 0.014 | 71.4 | 0.026 | 2,082 |
| subject alone, an asset | 0.009 | 0.012 | 1,340 | 1,217 |
| object alone, a concept | 0.017 | 0.020 | 2,636 | 2,360 |

The `three` setting keeps about 40 percent of the default's memory and still scans for the pair lookups a walk down a hierarchy makes, so the top subtree took 43 s at 5 million. The `pairs` setting keeps 58 percent and answered every walk and pair lookup of the spike in the same order of magnitude as the default or a few times slower, with the single-term lookups the cost, 1.3 s by subject and 2.6 s by object. With no index a single lookup at 5 million takes about a second. The runs at 1 and 2.5 million followed the same pattern, and we did not copy them here.

**Why.** The lookups follow the indexes the library has, as TSD-114 read from source. The `three` setting is the one that TSD-114 calls "no pair indexes".

**What it means for a project.** A project whose reads are all by subject and predicate or by predicate and object can take the `pairs` collection, 3.4 GiB of heap at 5 million against 6.0 GiB. A project that also looks up by subject alone or by object alone keeps the default. The `three` collection is the worse of the two cheaper settings for reads that use pairs. The full set of a project's lookups has to be known first, and we checked only the reads of one evaluator.

**Limits.** One run for each cell, the light read protocol above, and the uniform invented data of TSD-124.

**Reproduce it.** `load 5000000 bin pairs --reads full` after `gen 5000000`, with the collection name from the table.

### TSD-127. dotNetRDF's scapegoat trees for the pair indexes gain nothing over the default AVL trees and take more memory

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified.

**Context.** The `TreeIndexedTripleCollection` takes a mode for its multi-dictionaries, and we tried the scapegoat mode in place of AVL for the pair indexes.

**What the store does.** Loaded from the binary snapshot with six indexes, the `scapegoat` collection (`MultiDictionaryMode.Scapegoat`, full indexing) took 1,392, 1,355 and 1,352 bytes a triple at 1, 2.5 and 5 million, where the default took 1,317, 1,281 and 1,279. The load at 5 million took 62.1 s against 58.9 s, so it was no faster. A reader loses nothing and gains nothing.

**Why.** Not read from source.

**What it means for a project.** A project leaves the mode at its default.

**Limits.** One run for each cell, and only the load and the memory were compared. The record gives no read figures for it.

**Reproduce it.** `load 5000000 bin scapegoat --reads none` after `gen 5000000`.

### TSD-128. dotNetRDF rebuilds 5 million triples in about 80 s from a log, 129 s from N-Quads and 59 s from a binary snapshot, in time that is linear in the triples

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified.

**Context.** How long a process takes to rebuild the in-memory graph at start, from a log of changes and from a snapshot.

**What the store does.** Each load ran in its own process into the default collection with workstation, concurrent GC. The log is a file of entries `BEGIN n`, lines `+` or `-` for each quad and `COMMIT n`, with batches of 1 to about 500 quads and about 3 percent of its lines removals. Replay shares one node per distinct term, and calls `Assert` and `Retract`. The N-Quads were read by the library's `NQuadsParser`. The binary snapshot is our own, a term dictionary followed by four varint term numbers a quad. For every row the loaded store held exactly the generated quads, by count and a digest of every quad.

| Triples | From | Time | Final triples per second | GC pause in it | File |
|---|---|---|---|---|---|
| 1,000,009 | log (8,159 entries, 1,030,203 asserts, 30,194 retracts) | 15.5 s | 64,400 (68,300 lines/s) | 7.8 s | 143.0 MiB |
| 1,000,009 | N-Quads, library parser | 24.8 s | 40,300 | 12.1 s | 132.9 MiB |
| 1,000,009 | binary snapshot | 10.8 s | 92,300 | 4.3 s | 16.7 MiB |
| 2,500,009 | log (20,589 entries, 2,575,067 asserts, 75,058 retracts) | 40.7 s | 61,500 (65,200 lines/s) | 20.5 s | 359.0 MiB |
| 2,500,009 | N-Quads, library parser | 63.7 s | 39,300 | 31.9 s | 333.6 MiB |
| 2,500,009 | binary snapshot | 27.8 s | 89,900 | 12.6 s | 41.3 MiB |
| 5,000,009 | log (40,927 entries, 5,150,087 asserts, 150,078 retracts) | 79.8 s | 62,700 (66,500 lines/s) | 39.1 s | 719.2 MiB |
| 5,000,009 | N-Quads, library parser | 128.7 s | 38,900 | 63.6 s | 668.2 MiB |
| 5,000,009 | binary snapshot | 58.9 s | 84,900 | 24.8 s | 82.4 MiB |

The library's N-Quads parser was the slowest of the forms. Load time scales linearly with the triples under every setting we ran. The gzipped forms are in TSD-129, and the time by GC setting in TSD-131.

**Why.** TSD-130 says where the time goes.

**What it means for a project.** A project plans a start-up of about 80 s for 5 million triples by replay with the default settings, 61,000 to 64,000 final triples a second, and does not use the library's N-Quads parser for a large start-up.

**Limits.** One run for each cell, and we did not repeat a load to see its spread. The log was read from a file, so a log in a relational database adds the cost of reading rows and decoding values, which we did not measure, and our own line parser is much cheaper than the graph. The log held no history beyond the removals above. The quads were asserted in ascending order of asset number, and another order may change the speed of the tree indexes, which we did not try. The uniform invented data of TSD-124.

**Reproduce it.** `gen 5000000` and then `load 5000000 log` and the sources `nq` and `bin` of the README.

### TSD-129. A binary snapshot loads dotNetRDF's graph about 1.3 times faster than a replay of the same state, and gzip changes the time of none of the forms

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified.

**Context.** Whether a snapshot is worth keeping beside a log, and whether compressing it costs time.

**What the store does.** At 5,000,009 triples the binary snapshot loaded in 58.9 s against 79.8 s for the log replay of the same final state (TSD-128), so it was about 1.3 times faster. Under server GC the figures were 40.3 s against 50.8 s (TSD-131). Both end in the same assertions into the same indexes. The gzipped forms followed the plain ones.

| Triples | N-Quads | gzip N-Quads | binary snapshot | gzip binary snapshot |
|---|---|---|---|---|
| 1,000,009 | 24.8 s | 24.4 s | 10.8 s | 10.7 s |
| 2,500,009 | 63.7 s | 62.0 s | 27.8 s | 27.1 s |
| 5,000,009 | 128.7 s | 127.6 s | 58.9 s | 61.5 s |

The file at 5 million is 82.4 MiB for the binary snapshot, 29.0 MiB gzipped, 668.2 MiB for N-Quads and 39.5 MiB for gzipped N-Quads. Reading and decoding the log lines and making the nodes, with no graph, took 2.3 s at 1 million, 4.7 s at 2.5 million and 9.0 s at 5 million, between 457,000 and 590,000 lines a second.

**Why.** TSD-130.

**What it means for a project.** A snapshot saves the history a log carries and not the loading. The replay time rises by about 15 s for each million lines on the default collector and about 10 s under server GC, so replay is bounded by the length of the log and not by the state. A log ten times longer than the state would take about 13 minutes at 5 million triples on the default collector, by that rate, which we did not run. That is the case for a snapshot. A snapshot at an entry number plus a replay of the tail after it bounds the start-up by the tail, which we did not run either. Compress a snapshot to save space and not to save time.

**Limits.** One run for each cell, and a single measurement for the figure of 1.3 times, at 5 million triples. The log of 5 million triples had about as many lines as the final quads, so the long log above is an extrapolation. The log was read from a file (TSD-128).

**Reproduce it.** Load the sources `log`, `bin` and `bingz` of the README at one size and compare.

### TSD-130. Most of the time of an indexed load of dotNetRDF's graph is index building and garbage collection pause, and fewer indexes load faster

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified. The split is read from the timings and not profiled.

**Context.** Where the time of TSD-128 goes, so that a project knows what can be moved.

**What the store does.** Between 40 and 50 percent of every indexed load was garbage collection pause. A replay with no graph, which reads and decodes the log lines and makes the nodes, took 9.0 s at 5 million triples against 79.8 s for the replay with the graph, and the rest of a replay is `Assert` and `Retract` into six indexes and the collections they cause. A snapshot therefore saves little of that. Loading the binary snapshot at 5 million triples took less with fewer indexes.

| Collection | Binary load at 5,000,009 triples |
|---|---|
| `indexed`, six indexes | 58.9 s |
| `pairs`, two indexes | 34.6 s |
| `three`, three indexes | 25.9 s |
| `none`, no index | 12.7 s |

An assert of 100 quads on a graph with no index took 0.067 ms at 5 million triples where the default took 0.543 ms (median, TSD-133), so most of the cost of an assert is index upkeep.

**Why.** The mechanism is not read from source. The figures fit the cost being in the indexes and the collector.

**What it means for a project.** The start-up time can be moved by the GC setting (TSD-131) and by the number of indexes (TSD-126), and the second is paid for in reads.

**Limits.** One run for each cell. We did not profile, so the share of the pause is not split between the index trees and the garbage the nodes and sets make.

**Reproduce it.** Load the source `bin` into each collection at one size and read the time and the pause of each load line.

### TSD-131. Server GC cut the bulk load of dotNetRDF's graph from 80 s to 51 s at 5 million triples, where a larger gen0 budget helped a little and non-concurrent GC did nothing consistent

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified.

**Context.** Whether a runtime setting moves the start-up time of TSD-128.

**What the store does.** Default collection, load into a fresh process, each cell one run. Workstation concurrent is the default.

| Triples | From | Workstation, concurrent (default) | Server | Workstation, not concurrent | `GCgen0size` of 512 MiB |
|---|---|---|---|---|---|
| 2,500,009 | log | 40.7 s, pause 20.5 s | 24.6 s, pause 6.7 s | 36.8 s, pause 20.5 s | 36.8 s, pause 17.0 s |
| 2,500,009 | binary | 27.8 s, pause 12.6 s | 20.7 s, pause 5.8 s | 29.5 s, pause 16.4 s | 25.6 s, pause 9.7 s |
| 5,000,009 | log | 79.8 s, pause 39.1 s | 50.8 s, pause 13.1 s | not run | not run |
| 5,000,009 | binary | 58.9 s, pause 24.8 s | 40.3 s, pause 9.0 s | not run | not run |

Server GC peaked at a working set of 7,805 MiB for the 5 million replay (7,467 MiB under workstation) and 8,228 MiB for the 5 million binary load (8,277 MiB).

**Why.** Not read from source. The pause fell most under server GC, in line with TSD-130.

**What it means for a project.** A project that loads in bulk on a host with several cores sets server GC for that process, `DOTNET_gcServer=1` in its environment, and took the pause of the 5 million replay from 39.1 s to 13.1 s, with a peak working set of 7,805 MiB against 7,467 MiB. Fewer indexes cut the load time further (TSD-126), at a cost in reads.

**Limits.** The 4 cores of one machine. One run for each cell. The `GCgen0size` and non-concurrent settings were run at 2.5 million triples only, and the 512 MiB budget may behave differently at other sizes. Server GC was measured for a bulk load and not for a long running service, and we did not measure its effect on the reads or the writes of TSD-132 and TSD-133.

**Reproduce it.** Set `DOTNET_gcServer=1` in the environment of a load command, as the README says.

### TSD-132. dotNetRDF's lookups and walks over the loaded graph grow with what they return and not with the size of the graph

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. The reads are the walks of the spike `spikes/graph-api-versus-sparql/` of TSD-114. Not specified.

**Context.** What the reads of an evaluator cost on a loaded graph at one to five million triples.

**What the store does.** The reads go through the `TripleStore` methods over the union view of seven graphs, on the default collection, with the store rebuilt by log replay. The walk is breadth first over asserted triples with a visited set, one or more steps, ignores objects that are not IRIs and uses no reasoner. These are our walks over the graph API and not SPARQL. Each call was timed alone after a warm-up and fully enumerated. The ancestor, assets-under and lookup results were compared with tables the generator keeps. The samples were 300 concepts for ancestors, 30 concepts at each level for assets under (three passes), and 5,000 assets, 300 owners and 1,000 concepts for the lookups. The store loaded from the snapshot gave the same figures within noise. Median and 95th percentile of one call, in milliseconds.

| Read (mean rows returned at 1M / 2.5M / 5M) | 1M median, p95 | 2.5M median, p95 | 5M median, p95 |
|---|---|---|---|
| ancestors of a concept (8) | 0.084, 0.152 | 0.085, 0.186 | 0.072, 0.136 |
| assets typed at or beneath a level 2 concept (6,746 / 17,094 / 34,327) | 7.674, 23.641 | 11.524, 29.564 | 17.359, 44.514 |
| the same for a level 4 concept (707 / 1,800 / 3,612) | 0.499, 1.689 | 0.767, 2.518 | 1.225, 4.144 |
| the same for a level 7 concept (60 / 153 / 306) | 0.028, 0.080 | 0.057, 0.154 | 0.078, 0.179 |
| subject and predicate, an asset's owner (1) | 0.006, 0.008 | 0.007, 0.009 | 0.007, 0.008 |
| predicate and object, the assets of an owner (197 / 495 / 996) | 0.014, 0.018 | 0.015, 0.021 | 0.021, 0.026 |
| predicate and object, the assets of a concept (25 / 63 / 125) | 0.012, 0.014 | 0.014, 0.018 | 0.014, 0.017 |
| subject and predicate, a concept's broader (1) | 0.005, 0.007 | 0.005, 0.007 | 0.006, 0.007 |

A lookup stays in microseconds, and a walk grows with the size of what it returns. The assets under a top-level concept at 5 million returned 34,000 assets in a median of 17 ms.

**Why.** The lookups are served by the indexes of TSD-114, and the work of a walk is the rows it visits.

**What it means for a project.** A project reads a loaded graph of this size through the graph API without a per-read cost that depends on the graph size, as long as the collection has the indexes the read needs (TSD-126). It does not bear on SPARQL, and TSD-Q39 about a slow SPARQL form remains open.

**Limits.** The reads were timed in one thread through the union view, with the enumeration inside each call, and the walks allocate, so a collection during a call lands in the tail and a p95 includes some pauses. One run, on uniform invented data with a vocabulary of 3,987 concepts, and a vocabulary of 100,000 concepts was not tried. We did not run SPARQL against the loaded graph. No writer ran beside the reads, so TSD-Q40 stays open.

**Reproduce it.** `load 5000000 log --reads full` after `gen 5000000`.

### TSD-133. dotNetRDF's assert and retract of 100 quads stay near half a millisecond from 1 to 5 million triples

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and 16 GB, on 2026-12-05, by the spike `spikes/five-million-triples/` of the public repository hyperthunk/obrys at commit `b5ab5ab`. Not specified.

**Context.** What a small write costs beside a large graph.

**What the store does.** On the default collection, 50 batches of 100 quads (ten new assets, so up to six graphs) were asserted and then retracted at full size, each by graph. The retraction used separate node objects with the same values. Median and 95th percentile in milliseconds over the 50 batches.

| Triples | Assert | Retract |
|---|---|---|
| 1,000,009 | 0.427, 0.468 | 0.423, 0.451 |
| 2,500,009 | 0.549, 0.606 | 0.773, 0.869 |
| 5,000,009 | 0.543, 0.651 | 0.333, 0.451 |

After the batches the count and the digest of every quad were unchanged at every size. On a graph with no index the same batch took 0.067 ms to assert at 5 million triples (TSD-130).

**Why.** Most of the cost is index upkeep (TSD-130).

**What it means for a project.** A project sees no slowing of a small write as the graph grows to 5 million triples, for a writer with no reader beside it.

**Limits.** One thread, so no reader or other writer ran beside it, and TSD-Q40 about a writer beside readers is not answered. The batches were new assets. Server GC and the cheaper collections were not run for writes. The uniform invented data of TSD-124.

**Reproduce it.** `load 5000000 log --reads full` after `gen 5000000`, which runs the write test after the reads.

### TSD-134. dotNetRDF's `Graph` and `InMemoryDataset` throw and give torn reads for a reader beside a writer when both use the graph API, in every run

**Evidence:** Observed on dotNetRdf.Core 3.5.2 (the in-memory `Graph`, `TripleStore` and `InMemoryDataset`, Leviathan) on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and workstation GC, on 2026-12-06, by the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d` (on `main`). Source, read by the spike in a clone of dotNetRDF at the tag `v3.5.2`, with every path below under `Libraries/dotNetRdf.Core`. Documented for the plain `Graph`, whose own remarks say it is unsafe when threads modify it (`Core/Graph.cs:36`).

**Context.** An application holds one in-memory graph or dataset, reads it from several threads and writes it from one. We asked what the engine gives without a lock of its own (TSD-Q40).

**How we found it.** Each cell was 20 runs, each run in a child process with a watchdog, on 49,993 triples (invented, under `example.org`, from a seed) with 1,000 ms of writing a run. A subset ran 3 times at 999,993 triples with 3,000 ms of writing. A batch retracts 100 triples that carry one generation number and asserts them with the next, and moves 50 assets between two sides of a concept hierarchy. Each reader checks one invariant of that state in one read, and a torn read is a read of a state that no whole batch gives. The readers were one thread each for a lookup (`GetTriplesWithPredicate`), a walk down `skos:broader` that counts the assets under each side, and a copy of every triple. Before the matrix, self-checks showed each reader fails on a state half way through a batch and passes on a whole one, on every target, and a deliberately unsafe toy target gave torn reads and a lost update in 3 of 3 runs. No run hung.

**What the store does.** A reader beside a graph-API writer threw and read part of a batch in every run, on the plain `Graph` and on an `InMemoryDataset` written as a dataset is, by retracting on the default graph and merging a new graph through `TripleStore.Add(g, true)`, then `Flush`. Reads are the number made, with the number that were torn in brackets.

| Target | Runs | Batches | Lookup | Walk | Copy | Seen |
|---|---|---|---|---|---|---|
| `Graph` | 20 | 2,867 | 3,839,529 (3,603,168) | 4,815 (1,753) | 78,249 (0) | exception in 20, torn read in 20 |
| `InMemoryDataset` | 20 | 1,911 | 845,631 (741,926) | 630 (368) | 51,184 (0) | exception in 20, torn read in 20 |
| `InMemoryDataset`, 999,993 triples | 3 | 1,667 | 482,964 (442,414) | 288 (153) | 20,647 (0) | exception in 3, torn read in 3 |

The copy shows no torn read because almost every copy threw. 78,238 of 78,249 copies on the graph and 51,173 of 51,184 on the dataset raised `InvalidOperationException` ("Collection was modified"), and the 11 that finished on each were whole. The lookup raised the same exception 75,423 times on the graph and 36,820 on the dataset, and raised `NullReferenceException` inside `MultiDictionary.TryGetValue` and `BinaryTree.Find` under `TreeIndexedTripleCollection.WithPredicate`, which we read as a lookup in a tree that a write is rebalancing. We did not confirm that reading.

**Why.** Nothing in the write path takes a lock. `Add` puts the triple in the main dictionary, counts it and indexes it, and `Delete` unindexes it (`Core/AbstractIndexedTripleCollection.cs:97`, `:114`, `:115`, `:150`, `:162`). The six indexes are AVL `MultiDictionary`s of `HashSet<Triple>` (`Core/TreeIndexedTripleCollection.cs:45` to `:53`), and a lookup returns the live `HashSet` of an index (for example `WithPredicate` at `:361` and `:369`), so a reader enumerates the writer's set. `Assert` of several triples loops over them one at a time (`Core/Graph.cs:203`), so a batch is many calls and a reader between two of them sees part of it. The merge of a dataset asserts triple by triple in the same way (`Core/BaseGraph.cs:572` to `:597`).

**What it means for a project.** A project does not read a plain `Graph` or an `InMemoryDataset` through the graph API while any thread writes it. Catching the exception and trying again does not help, since 3,603,168 of 3,839,529 lookups on the graph saw a torn state without one. A copy taken beside a writer can itself throw. The rule that held is in TSD-140.

**Limits.** One writer and three reader threads on 4 cores, one machine, workstation GC, and uniform invented data. How many reads were torn depends on how fast the readers run against the writer, so the counts of different cells are not comparable. Not seen, and not tested, on Windows, with server GC, with more cores, with a reader that holds a lookup's live `HashSet` across calls, or through `loadTurtle`, which we expect to merge as the writer above does.

**Reproduce it.** From the root of hyperthunk/obrys at `6042c9d`, `dotnet run --project spikes/writer-beside-readers -c Release -- matrix --cases api-rw --variants graph,dataset`. Add `--runs 3 --duration 3000 --size 1000000` for the larger subset.

### TSD-135. dotNetRDF's lock covers its query and update processors only, so SPARQL beside SPARQL was isolated in every run and each case that mixed the graph API with SPARQL failed

**Evidence:** Observed on dotNetRdf.Core 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and workstation GC, on 2026-12-06, by the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d`. Source, read by the spike at the tag `v3.5.2`, with every path below under `Libraries/dotNetRdf.Core`. Documented in the interface remarks of `IThreadSafeDataset`.

**Context.** The same question as TSD-134, with the writer or the readers going through the SPARQL processors.

**How we found it.** The method of TSD-134. A SPARQL writer sends one command set of four operations (`DELETE DATA`, `DELETE DATA`, `INSERT DATA`, `INSERT DATA`) through a new `LeviathanUpdateProcessor`, then calls `Flush`. A SPARQL reader runs `COUNT`, `MIN` and `MAX` over the generation predicate (`sparql-gen`) or counts the assets per side through `GRAPH` (`sparql-sides`). With two writers, each command set also increments a shared counter inside the store with a `DELETE`/`INSERT`/`WHERE` and `BIND`, and the final state is compared with the model of the batches the writers report. A probe held the dataset's write lock on another thread, as a command set does, and ran a read of each kind.

**What the store does.** SPARQL beside SPARQL showed no torn read and no lost write, for one writer beside readers and for two writers. Every case that mixed the two doors failed. Reads are the number made, with the number torn in brackets.

| Case | Target | Batches | Reads | Seen |
|---|---|---|---|---|
| SPARQL readers, SPARQL writer | `InMemoryDataset` | 297 | `sparql-gen` 2,186 (0), `sparql-sides` 315 (0) | none seen in 20 |
| two SPARQL writers | `InMemoryDataset` | 1,701 | none | none seen in 20 |
| graph-API readers, SPARQL writer | `InMemoryDataset` | 629 | lookup 607,581 (248,297), walk 805 (362), copy 20,133 (0) | exception in 20, torn read in 20 |
| SPARQL readers, graph-API writer | `InMemoryDataset` | 2,463 | `sparql-gen` 19,368 (12,314), `sparql-sides` 1,899 (35) | exception in 20, torn read in 20 |
| graph-API writer, SPARQL writer | `InMemoryDataset` | 614 | none | exception in 20, index disagrees in 20 |
| SPARQL readers, SPARQL writer, 999,993 triples | `InMemoryDataset` | 15 | `sparql-gen` 93 (0), `sparql-sides` 15 (0) | none seen in 3 |
| graph-API readers, SPARQL writer, 999,993 triples | `InMemoryDataset` | 667 | lookup 444,942 (212,537), walk 366 (185), copy 9,061 (0) | exception in 3, torn read in 3 |

The probe gave a graph-API read at once, reading generation 0, while the write lock was held elsewhere, and a SPARQL read that waited until the lock was released. A graph-API reader beside a SPARQL writer raised the exceptions of TSD-134, 20,122 copies and 13,163 lookups. A SPARQL reader beside a graph-API writer raised `InvalidOperationException` in `SparqlEvaluationContext.Evaluate` under `LeviathanQueryProcessor.ProcessTriplePattern` (5,036 times for `sparql-gen`, 1,603 and 245 for `sparql-sides`) and `NullReferenceException` once in `TriplePattern.Evaluate`. None of these is an `RdfException`, so a caller that catches only that type lets them through. A graph-API writer beside a SPARQL writer raised `IndexOutOfRangeException` under `MultiDictionary.Add` from both, as two graph-API writers do (TSD-136).

**Why.** `LeviathanQueryProcessor` takes the dataset's read lock when the dataset is an `IThreadSafeDataset` (`Query/LeviathanQueryProcessor.cs:177`), and `LeviathanUpdateProcessor.ProcessCommandSet` holds the write lock for the whole set, flushes before and after, and exits at `:529` (`Update/LeviathanUpdateProcessor.cs:479`, `:484`, `:503`). The graph methods of `InMemoryDataset` take no lock (`Query/Datasets/InMemoryDataset.cs:266` to `:397`) and neither does its flush (`:404`), and the merge of a graph collection takes none (`Core/GraphCollection.cs:88` to `:110`). The interface remarks that nothing makes a consumer respect the lock (`Query/Datasets/IThreadSafeDataset.cs:32` to `:42`). So the lock excludes a query and an update from each other and nothing else.

**What it means for a project.** A project that wants the engine's own isolation sends every read and every write through a processor on the one dataset, and then a reader sees a whole command set or none. It does not read by the graph API, merge or flush beside a processor. A project that needs the graph API takes a lock of its own around everything (TSD-140). The engine's lock is not a reason to expect the graph API to be safe.

**Limits.** The SPARQL-only cells held for the command sets and queries above, in 20 runs on 49,993 triples and 3 runs on 999,993. The larger size ran 15 batches in the SPARQL case, since `sparql-sides` takes about half a second there, so that evidence is weak. Only the default `AutoCommit` and the one processor class were used. The cases with the thread-safe types are in TSD-137. How long a writer or a reader waits for the lock was not measured. One machine, 4 cores, invented data.

**Reproduce it.** `dotnet run --project spikes/writer-beside-readers -c Release -- matrix --cases sparql-rw,sparql-ww,api-read-sparql-write,sparql-read-api-write,mixed-ww --variants dataset`.

### TSD-136. Two graph-API writers corrupt the indexes of dotNetRDF's `Graph` and `InMemoryDataset`, and the damage is still there after the writers stop

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and workstation GC, on 2026-12-06, by the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d`. Source, read by the spike at the tag `v3.5.2`, with every path below under `Libraries/dotNetRdf.Core`.

**Context.** The case of TSD-134 with a second writer and no reader.

**How we found it.** The method of TSD-134. Two threads each write their own 100 slots by the graph API and both increment one counter by reading it and writing it back, for 1,000 ms a run. After the writers stop, the run compares the count with a scan, six lookups with a scan, and probes every triple of the model.

**What the store does.** The writers threw in every run and the indexes disagreed with the triples afterwards in nearly every run.

| Target | Runs | Batches | Seen |
|---|---|---|---|
| `Graph` | 20 | 386 | exception in 20, index disagrees in 19 |
| `InMemoryDataset` | 20 | 1,240 | exception in 20, index disagrees in 20 |
| `InMemoryDataset`, 999,993 triples | 3 | 1,225 | exception in 3, index disagrees in 3 |

The exceptions were `IndexOutOfRangeException` in `Dictionary.TryInsert` under `MultiDictionary.Add`, from both writers, `ArgumentException` for a duplicate key, and `NullReferenceException` in `BinaryTree.Find` under `UnindexSimple`. The disagreements the check printed include a count of 49,858 where the scan finds 49,857, a count of 46,164 where the scan finds 46,166, a count of 996,154 where the scan finds 996,155, and lookups that give 0 for a subject the scan finds with 1 or 10 triples. A lookup then gives a wrong answer where a scan of the triples gives the right one. A graph-API writer beside a SPARQL writer on the dataset did the same in 20 of 20 runs (TSD-135).

**Why.** The write path takes no lock (TSD-134). Two writers change one `Dictionary` and one AVL tree at once, and the frames show the corruption inside `Dictionary.TryInsert` and the tree's `Find`. We did not trace which interleaving gives which disagreement.

**What it means for a project.** A project has one writer at a time on a plain `Graph` or `InMemoryDataset`, kept by a lock of its own (TSD-140). A graph that two writers have touched is not repaired by a retry. Its count and its lookups no longer agree with its triples, so the project rebuilds it from its record of the writes. We have not tried to repair one in place.

**Limits.** Two writers on 4 cores. The writers stopped early on their exceptions, since over the 20 runs on the graph writer A made 4 batches and writer B 382 in 1.4 s of writing in all. One machine, invented data, and not tested with more writers or more cores.

**Reproduce it.** `dotnet run --project spikes/writer-beside-readers -c Release -- matrix --cases api-ww --variants graph,dataset`.

### TSD-137. dotNetRDF's `ThreadSafeGraph`, `ThreadSafeTripleStore` and `ThreadSafeTripleCollection` lock each call and not each batch, so the exceptions stop and the torn reads and lost updates remain

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and workstation GC, on 2026-12-06, by the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d`. Source, read by the spike at the tag `v3.5.2`, with every path below under `Libraries/dotNetRdf.Core`. Documented for `ThreadSafeGraph`, which "should be safe for almost any concurrent read and write access scenario" (`Core/ThreadSafeGraph.cs:37`).

**Context.** Whether the library's own thread-safe types remove the need for a lock of our own. The targets were a `ThreadSafeGraph`, and an `InMemoryDataset` over a `ThreadSafeTripleStore` of `ThreadSafeGraph`s.

**How we found it.** The method of TSD-134 and TSD-136, 20 runs a cell on 49,993 triples. Reads are the number made, with the number torn in brackets.

**What the store does.** No exception was seen in 20 runs where every reader and writer used the graph API, and every such cell still showed torn reads or lost writes.

| Case | Target | Batches | Reads | Seen |
|---|---|---|---|---|
| graph-API readers, graph-API writer | `ThreadSafeGraph` | 656 | lookup 36,083 (10,475), walk 149 (63), copy 109 (97) | torn read in 20 |
| graph-API readers, graph-API writer | thread-safe dataset | 637 | lookup 92,135 (76,460), walk 88 (50), copy 110 (91) | torn read in 20 |
| graph-API readers, SPARQL writer | thread-safe dataset | 334 | lookup 225,207 (79,238), walk 345 (184), copy 122 (55) | torn read in 20 |
| SPARQL readers, graph-API writer | thread-safe dataset | 2,712 | `sparql-gen` 14,002 (12,666), `sparql-sides` 256 (168) | torn read in 20 |
| two graph-API writers | `ThreadSafeGraph` | 7,592 | none | lost or extra write in 20 |
| two graph-API writers | thread-safe dataset | 4,020 | none | lost or extra write in 20 |
| graph-API writer, SPARQL writer | thread-safe dataset | 2,637 | none | exception in 10, lost or extra write in 10 |

A lost update shows in the counter, for example one that the model puts at 429 after the batches the writers report, and that ended at 351. In the last row the graph-API writer's merge and flush raced the processor over the transaction. The exceptions were `NullReferenceException` in `GraphPersistenceWrapper.Flush` under `BaseTransactionalDataset.Flush` from the merge (7 times), `NullReferenceException` in `GraphPersistenceWrapper.Discard` under `ProcessCommandSet` (6 times), and once each an `RdfException` "graph … does not exist" from `GetModifiableGraph`, an `ArgumentNullException` "Parent cannot be null" and an `ArgumentOutOfRangeException` in `List.get_Item` under `GraphPersistenceWrapper.Flush`. SPARQL beside SPARQL on the thread-safe dataset showed none (TSD-135).

**Why.** `ThreadSafeGraph` uses a `ReaderWriterLockSlim` that allows recursion (`Core/ThreadSafeGraph.cs:45`). `Assert` takes the write lock for one call (`:135` to `:146`), and `Assert` of several triples and `Retract` hold it per call (`:152`, `:170`, `:187`), never across the batch a caller makes of several calls. The lookups take the read lock (`:378` to `:528`) and `GetTriplesWithSubjectPredicate` and `GetTriplesWithPredicateObject` are not overridden. `ThreadSafeTripleCollection` takes its write lock per triple in `Add` and copies each lookup into a `List` under its read lock (`Core/ThreadSafeTripleCollection.cs:94` to `:104`, `:496` to `:509`), which is what stops the enumeration exception. `ThreadSafeTripleStore` wraps the graph collection and nothing else (`Core/ThreadSafeTripleStore.cs:32` to `:39`). A read-modify-write of the counter is two calls. The transaction of an update keeps a `List` of actions and a `TripleStore` with no lock (`Query/Datasets/BaseTransactionalDataset.cs:47`, `:48`), and the merge's flush does not take the dataset's lock, so it races the processor.

**What it means for a project.** A project does not use these types to avoid a lock of its own. They remove the exceptions of a single reader and writer and leave a reader seeing half a batch and a counter losing updates. They do not make a graph-API writer safe beside a processor.

**Limits.** 20 runs a cell at 49,993 triples only, not repeated at 1 million. A cell that shows "torn read" says nothing about how rare it is outside these loads, since the writer ran flat out. One machine, 4 cores, invented data.

**Reproduce it.** `dotnet run --project spikes/writer-beside-readers -c Release -- matrix --variants tsgraph,tsdataset`.

### TSD-138. dotNetRDF's dataset lock refuses recursion, and a processor that fails to enter it releases the hold of the caller

**Evidence:** Observed on dotNetRdf.Core 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores, on 2026-12-06, by probe P1 of the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d`. Source, read by the spike at the tag `v3.5.2`, with every path below under `Libraries/dotNetRdf.Core`.

**Context.** A caller that wants a read or a write of its own beside a processor call may take the dataset's `Lock` first, since the processors use it.

**What the store does.** The probe read the policy of `InMemoryDataset.Lock` as `NoRecursion`. A query run on a thread that already held the dataset's read lock raised `LockRecursionException` ("Recursive read lock acquisitions not allowed in this mode."). An update run on a thread that already held the write lock raised `LockRecursionException` ("Recursive write lock acquisitions not allowed in this mode."). After each, the caller's lock was no longer held, and the processor had released it. One run of each, single thread.

**Why.** The lock is a `ReaderWriterLockSlim` with the default policy (`Query/Datasets/InMemoryDataset.cs:113`). `LeviathanQueryProcessor` enters the read lock inside its `try` (`Query/LeviathanQueryProcessor.cs:178`, `:180`) and exits it in the `finally` (`:318`), so when entering fails the `finally` exits a hold it never took, which is the caller's. `ProcessCommandSet` enters the write lock inside its `try` (`Update/LeviathanUpdateProcessor.cs:479`) and exits at `:529` in the same way. We read the update processor's path from source and the probe ran it.

**What it means for a project.** A project does not wrap a processor call in the dataset's own `Lock`. It keeps a lock of its own around the whole call and takes the dataset's lock nowhere itself (TSD-140). A project that did take the dataset's lock around a processor has already lost its hold by the time the exception reaches it.

**Limits.** Two combinations were probed, a query with the read lock held and an update with the write lock held. We did not probe a query under a held write lock or an update under a held read lock. One thread, one run.

**Reproduce it.** `dotnet run --project spikes/writer-beside-readers -c Release -- probes` and read P1.

### TSD-139. dotNetRDF undoes a failed command set, but its earlier operations change the graph at once, so a graph-API reader can see them before the undo

**Evidence:** Observed on dotNetRdf.Core 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores, on 2026-12-06, by probe P3 and the matrix of the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d`. Source, read by the spike at the tag `v3.5.2`, with every path below under `Libraries/dotNetRdf.Core`.

**Context.** Whether a command set that fails half way leaves a trace, and what a graph-API reader sees in the meantime. TSD-50 records the same undo on Jena.

**What the store does.** Four operations that make a whole batch were followed by a command that fails, `CREATE GRAPH` of a graph that exists, `DROP GRAPH` of one that does not, and `ADD` from one that does not. Each raised `SparqlUpdateException`, and afterwards the state was the one before the set, so the set was undone. One run of each. A reader that goes through the graph API saw part of a successful set in 20 of 20 runs (TSD-135), since each operation changes the graph at once. We did not read during a failed set, so that its earlier operations were seen before the undo follows from that and from the source and is not measured.

**Why.** The graph an update modifies is a `GraphPersistenceWrapper`. Its `Assert` and `Retract` change the underlying graph at once and record an action (`Core/GraphPersistenceWrapper.cs:181`, `:210`), and `Discard` reverses the recorded actions (`:1140` to `:1166`). `BaseTransactionalDataset` has `Flush` at `:245` to `:278` and `Discard` at `:286` to `:332`. `ProcessCommandSet` discards on any exception when `AutoCommit` is on (`Update/LeviathanUpdateProcessor.cs:515`), which is the default (`Update/LeviathanUpdateOptions.cs:45`).

**What it means for a project.** A project can rely on a failed command set leaving no trace once it has returned, as on a transactional store. A project does not rely on it to hide the earlier operations from a reader that does not go through a processor. Such a reader may see them, and then see them vanish.

**Limits.** Three failing commands, one run each, on the default options. Not tested with `AutoCommit` off, with a failure in the first operation, or with a reader during a failed set. One machine.

**Reproduce it.** `dotnet run --project spikes/writer-beside-readers -c Release -- probes` and read P3.

### TSD-140. With dotNetRDF's in-memory graph and dataset, a lock of our own around every read and write held in every case, and so did a snapshot swapped at each commit, at the cost of a copy of the graph

**Evidence:** Observed on dotNetRdf.Core 3.5.2 on .NET 10 (SDK 10.0.404, runtime 10.0.15) on Linux with 4 cores and workstation GC, on 2026-12-06, by the spike `spikes/writer-beside-readers/` of the public repository hyperthunk/obrys at commit `6042c9d`. Not specified.

**Context.** What a project does about TSD-134 to TSD-137, and what it costs.

**How we found it.** The method of TSD-134. The `locked` target is the `InMemoryDataset` with a `ReaderWriterLockSlim` of our own, taken for read around every read and for write around every write, with the update's flush inside the write. A SPARQL reader or writer takes it around the processor call and not the dataset's own lock (TSD-138). The `snapshot` target keeps a master graph, copies it into a new graph after each batch, publishes the copy with a volatile write, and has readers read the published copy and take no lock. Costs are medians of one thread with no writer, and the rates are four readers for two seconds with no writer, from one run.

**What the store does.** The `locked` target showed none in every case, 20 runs a cell at 49,993 triples.

| Case | Batches | Seen |
|---|---|---|
| graph-API readers, graph-API writer | 529 | none seen in 20 |
| SPARQL readers, SPARQL writer | 333 | none seen in 20 |
| graph-API readers, SPARQL writer | 379 | none seen in 20 |
| SPARQL readers, graph-API writer | 378 | none seen in 20 |
| two graph-API writers | 4,526 | none seen in 20 |
| two SPARQL writers | 1,632 | none seen in 20 |
| graph-API writer, SPARQL writer | 3,382 | none seen in 20 |

At 999,993 triples, in 3 runs, four cells showed none seen in 3. They were graph-API readers beside a graph-API writer (326 batches), SPARQL readers beside a SPARQL writer (12), graph-API readers beside a SPARQL writer (199) and two graph-API writers (3,783). The `snapshot` target ran one case, graph-API readers beside one graph-API writer, with 5,000 ms of writing a run, and showed none seen in 20. It made 138 batches and 21,393,274 lookups, 54,941 walks and 661 copies. Readers wait while a write holds the lock, so the `locked` cell made 529 batches and 39,526 lookups in the case where the unlocked dataset made 1,911 batches and 845,631 lookups of which most were torn.

| Target | Triples | Lookup, walk, copy (ms) | Lookups a second, walks a second, four readers | A batch by the graph API (ms) |
|---|---|---|---|---|
| dataset | 49,993 | 0.008, 1.701, 24.836 | 382,193, 538 | 0.616 |
| `locked` | 49,993 | 0.003, 1.707, 22.931 | 363,592, 470 | 0.569 |
| `snapshot` | 49,993 | 0.002, 0.340, 21.931 | 1,147,918, 6,296 | 453.922, the batch and a copy |
| dataset | 999,993 | 0.009, 11.789, 619.728 | 535,553, 522 | 1.024 |
| `locked` | 999,993 | 0.002, 2.362, 649.093 | 491,648, 485 | 1.915 |
| `snapshot` | 999,993 | 0.002, 0.678, 1,236.463 | 906,562, 2,451 | 8,183.464, the batch and a copy |

The snapshot read about three times as many lookups a second as the dataset at 49,993 triples. The copy of every triple into a new indexed graph took 384.023 ms and held 55 MiB, 1,148 bytes a triple, and at 999,993 triples took 10,473.306 ms and held 1,044 MiB, 1,094 bytes a triple. A copy of every triple into a list took 20.368 ms and 425.567 ms. At 999,993 triples the walk of the dataset and of the locked dataset differ by five times on the same graph and code, and the batch costs differ by about two times the other way, so these figures show the order of each cost and not a difference between the dataset and the locked one.

**Why.** Our reading, not tested apart from the results above. The lock lets a write exclude every reader and every other write while readers run together, and the snapshot's readers read a graph that nothing writes after it is published, with a commit swapping a reference. The snapshot's faster walk may be because it holds every triple in one `Graph`, where the other targets read the union of two graphs through `TripleStore`, which we did not profile.

**What it means for a project.** A project keeps one `ReaderWriterLockSlim` of its own, takes it for write around each batch including its flush, and for read around each read, and does not use the dataset's `Lock` or the thread-safe types (TSD-137, TSD-138). The cost per call was not separated from noise here, and a reader waits for a write. A project that cannot let readers wait publishes a snapshot, and pays a copy of the whole graph per commit, 454 ms and 55 MiB at about 50,000 triples and 8,183 ms and 1,044 MiB at about 1 million, so it suits a graph that changes rarely and is read a lot.

**Limits.** Not seen in 20 runs, or 3 for the larger size, is not a proof, and runs of 1,000 ms may miss a race that needs longer. The snapshot ran only with one graph-API writer and graph-API readers. It was not run with SPARQL or with two writers, which the commit would need a lock for. Fairness, starvation and how long a writer waits under the lock were not measured, and the lock is writer-preferring. One run of the costs on one machine, 4 cores, workstation GC, not a pass condition.

**Reproduce it.** `dotnet run --project spikes/writer-beside-readers -c Release -- matrix --variants locked,snapshot` and `-- costs`.

### TSD-141. A walk kept among a set's members is a property path with the members it reaches only through a non-member excluded by `NOT IN`, right on four engines up to 6,266 entries

**Evidence:** Observed on rdflib 7.6.0, Oxigraph 0.5.13 through `pyoxigraph` and Apache Jena ARQ 5.1.0, run in process from Python 3.14.7, and dotNetRDF 3.5.2 (Leviathan, in memory) on .NET 10 (SDK 10.0.404), on macOS arm64, on 2026-12-06, by a measurement script kept in no repository. Its figures are recorded in the public repository nebularis/lattice at commit `5b933fc9`, in `docs/developer/sketches/eligibility-conformance.md` under ECC-Q12. Documented, since a SPARQL 1.1 property path binds only its ends and gives no way to test the nodes between them.

**Context.** A hierarchical condition asks whether a candidate is at or below a concept, `?candidate skos:broader* <c>`, and its meaning walks only the concepts of one scheme. A `skos:broader` link through a concept outside the scheme makes the path reach members that a walk among members does not, so the path alone gives the wrong answer for them.

**How we found it.** The form below was compared with today's plain path and with a walk among members computed in Python, on every member of generated trees. One tree had 3,000 members with short IRIs, and one had 9,000 members with IRIs of 85 bytes, the length of a published peril vocabulary's. Stray links through non-members gave 0 to 6,266 entries, and one case held a cycle through a non-member. Each query was one `SELECT` over every member, the median of five runs on the small tree and three on the large, each engine's load of the data included, and each was also run on an empty graph to time the text alone.

**What the store does.** The list holds the members the path over the whole graph reaches and the walk among members does not, computed from the data before the query is written, one list for each concept. The same is done above an excluded concept, for `EXISTS { <x> skos:broader+ ?candidate }`.

```sparql
(EXISTS { ?candidate skos:broader* <c> } && ?candidate NOT IN (<m1>, <m2>, <m3>))
```

Every engine gave the walk among members for every candidate of every graph, and the plain path was wrong for every member a stray link reached, up to 5,773 of 9,000. No engine walked the cycle through a non-member wrongly. The cost on the large tree, today's plain path against the form, in ms.

| Entries | Query KB | rdflib | Oxigraph | Jena ARQ 5.1.0 | dotNetRDF | Text alone, rdflib / Oxigraph / Jena / dotNetRDF |
|---|---|---|---|---|---|---|
| 0 | 1 | 2934 / 2819 | 175 / 157 | 2695 / 2023 | 1450 / 1337 | 11 / 0 / 2 / 0 |
| 1,238 | 114 | 3086 / 7028 | 159 / 181 | 2233 / 2571 | 1416 / 1275 | 496 / 3 / 28 / 5 |
| 3,197 | 292 | 3401 / 14157 | 162 / 253 | 2293 / 4133 | 1523 / 1216 | 1356 / 7 / 73 / 11 |
| 6,266 | 571 | 3967 / 25619 | 200 / 511 | 2697 / 7889 | 1758 / 1987 | 2681 / 16 / 140 / 35 |

On the small tree the form's cost crossed the plain path's on rdflib between about 100 and 270 entries, and was 2.4 times it at 1,237, while Oxigraph, Jena and dotNetRDF stayed within a quarter of it.

**Why.** No cause is recorded. Our hypothesis is that each engine tests `NOT IN` by comparing the candidate with each entry in turn, so the cost is the candidates times the entries, and that rdflib also parses a long list slowly.

**What it means for a project.** A vocabulary whose links stay among its members gives no entries and costs nothing. Past about 100 entries the form costs more than the plain path on rdflib, and past about 1,200 on Oxigraph and Jena too, so a project that can meet long lists bounds them or chooses another form there. How such a query reaches a remote store is TSD-142.

**Reproduce it.** Build a `skos:broader` tree of members of one scheme, add a link from a member to a concept outside the scheme and from that concept to a member above, compute the members the path reaches only through the outsider, and run the form and the plain path for every member.

### TSD-142. Fuseki 6.2 answers a 114 KB query sent by GET and refuses a 571 KB one with 414, answers both by POST, and Jena's client sends a query longer than 2,048 characters by POST

**Evidence:** Observed on Apache Jena Fuseki 6.2.0, embedded through `jena-fuseki-main` with its default settings, on an in-memory dataset, with Jena 6.2.0's `RDFConnectionRemote` and Java's own HTTP client as clients, on OpenJDK 25.0.2 on macOS arm64, on 2026-12-06, by a probe kept in no repository. Source for the client's default, read from the class files of `jena-arq` 6.2.0, where `QuerySendMode.systemDefault` is `asGetWithLimitBody` and `HttpEnv.urlLimit` is 2048. Not specified, since the SPARQL 1.1 Protocol allows a query by GET, by POST form and by POST body and sets no length.

**Context.** The queries of TSD-141 were sent to a store over HTTP, to see whether their length breaks the transport rather than the engine.

**What the store does.** Each query was sent three ways through Jena's client and once as a raw POST body.

| Query | GET | POST form | POST body |
|---|---|---|---|
| 1 KB, the plain path | answered | answered | answered |
| 114 KB | answered | answered | answered |
| 571 KB | refused, 414 URI Too Long | answered | answered |

Jena's client, left at its default, sends a query by GET up to 2,048 characters and as a POST body above, so it sent both long queries by POST. The 292 KB query was not sent by GET, so the limit lies between 114 KB and 571 KB of query before it is encoded.

**What it means for a project.** A client that sends a long generated query by POST, as Jena's does by default, reaches Fuseki whatever the length we tried. A client that always uses GET fails on Fuseki at some length above 114 KB, and through a proxy or another server likely far sooner, which we have not tried.

**Reproduce it.** Start `FusekiServer.create().add("/ds", dataset)`, then send the same query through `RDFConnectionRemote.service(url).querySendMode(mode)` for each mode.

### TSD-143. rdflib drops an `OPTIONAL` match whose group is a sub-select and a `FILTER` on an outer variable, where the same `OPTIONAL` without the sub-select matches

**Evidence:** Observed on rdflib 7.6.0 and Oxigraph 0.5.13 through `pyoxigraph`, Python 3.14.7 on macOS arm64, on 2026-12-06, by a probe written apart from the query that found it, a generated walk of nebularis/lattice's Eligibility measurement ECC-1g that decided wrong on rdflib in every small case. Documented, since SPARQL 1.1 translates `OPTIONAL { P FILTER (F) }` to a left join whose condition `F` is evaluated on the merged solution. Source not read.

**Context.** A walk was computed once in a sub-select and joined to each candidate with `OPTIONAL { { SELECT DISTINCT ?hit WHERE { ... } } FILTER (?hit = ?candidate) }`, then read with `BOUND(?hit)`. It was right on Oxigraph, Jena and dotNetRDF, and rdflib left `?hit` unbound for every candidate.

**What the store does.**

```sparql
# data: <a> <p> <x> . <b> <p> <x> . <a> <q> <x> .
SELECT ?c ?hit WHERE { ?c <p> <x> . OPTIONAL { { SELECT DISTINCT ?hit WHERE { ?hit <q> <x> } } FILTER (?hit = ?c) } }
```

| Query | specification | rdflib 7.6.0 | Oxigraph 0.5.13 |
|---|---|---|---|
| the `OPTIONAL` group a triple pattern and the `FILTER` | `(a, a)`, `(b, unbound)` | the same | the same |
| the `OPTIONAL` group a sub-select and the `FILTER` | `(a, a)`, `(b, unbound)` | `(a, unbound)`, `(b, unbound)` | the same as the specification |

**Why.** Not read. rdflib's rows are what the `FILTER` gives when it is applied to the sub-select's solutions alone, where `?c` is unbound, so it never holds. TSD-79 is a different departure in sub-selects, where the outer bindings reach in.

**What it means for a project.** A generated query that joins a sub-select's result to an outer variable inside an `OPTIONAL` gives no match on rdflib. Join on a shared variable instead, by projecting the outer variable's name from the sub-select, or test with `EXISTS`. The departure is rdflib's to report upstream, if anyone does.

**Reproduce it.** With `rdflib` and `pyoxigraph` installed, load the three triples above with `http://example.org/` IRIs and run both queries on `rdflib.Graph()` and `pyoxigraph.Store()`.

### TSD-144. rdflib orders a basic graph pattern by the terms bound before it starts, so a chain with a test on each node becomes a cross product of the tests

**Evidence:** Observed on rdflib 7.6.0, Python 3.14.7 on macOS arm64, on 2026-12-06, by a probe written apart from nebularis/lattice's Eligibility measurement ECC-1g, whose run on rdflib was stopped after nine hours. Source read at 7.6.0, `rdflib/plugins/sparql/evaluate.py` lines 285 to 292. A patch was tested on 7.6.0 and not built from source.

**Context.** A walk among a set's members was unrolled into chains, each step tested for membership, `?r <p> ?u1 . ?u1 <p> ?u2 . ?u2 <p> ?u3 . ?u3 <p> <root> . ?u1 <m> <s> . ?u2 <m> <s> . ?u3 <m> <s>`.

**What the store does.** The algebra orders the pattern along the chain, and `evalPart` sorts it again by how many of each pattern's terms are unbound in the context the pattern starts in, never counting what an earlier pattern binds. Every membership test then has one unbound term and runs first, each over every member.

| Nodes in a tree of fan-out 4 | rdflib 7.6.0 | rdflib 7.6.0 with the patch |
|---|---|---|
| 100 | 4.6 s | 0.007 s |
| 200 | 36 s | 0.009 s |
| 400 | 286 s | not run |

Oxigraph 0.5.13 and Jena ARQ 5.1.0 answered a `UNION` of two such chains over 2,000 nodes in 0.01 and 0.04 seconds.

**Why.** The sort key is `len([n for n in t if ctx[n] is None])` over the context the pattern starts in. A greedy order that counts a variable bound once a pattern placed before it binds it gives the algebra's order back, and with it loaded LATTICE's suites that run on rdflib, 205 MORK compiler tests, 1,789 probe subtests and the conformance corpus, passed.

**What it means for a project.** A pattern of several tests that each fix two terms, such as `?x <inScheme> <S>`, runs as their cross product on rdflib, cubic in the members for three of them. Write such a test after the step that binds its variable is not enough, since the sort discards the order. The departure is rdflib's to report upstream, if anyone does.

**Reproduce it.** Build a tree of 200 nodes, each `<m> <s>` and each but the first `<p>` its parent `(i - 1) // 4`, and run the query above on `rdflib.Graph()`.

### TSD-145. dotNetRDF orders the triple patterns of a `UNION`'s right branch without joining each to the one before, so a chain there runs as a cross product

**Evidence:** Observed on dotNetRDF 3.5.2's Leviathan engine on .NET 10, macOS arm64, on 2026-12-06, by a single-file C# program written apart from nebularis/lattice's Eligibility measurement ECC-1g, where a query holding such a `UNION` did not answer in 300 seconds. Source read at tag v3.5.2, `Libraries/dotNetRdf.Core/Query/Optimisation/BaseQueryOptimiser.cs`, the loop over child graph patterns at the end of `Optimise`. No patch was built.

**Context.** The chain of TSD-144, in one branch of a `UNION`.

**What the store does.** The algebra printed by `ToAlgebra()` keeps the chain's order in a `UNION`'s left branch, alone, in a group of its own and inside an `OPTIONAL`. In the right branch it places `?u2 <m> <s>` before the step that binds `?u2`.

| Nodes | the chain alone | on the left of `{ BIND(1 AS ?z) }` | on the right of it |
|---|---|---|---|
| 100 | 0.001 s | 0.002 s | 0.16 s |
| 200 | 0.002 s | 0.001 s | 0.35 s |
| 400 | 0.004 s | 0.003 s | 1.30 s |
| 800 | 0.018 s | 0.003 s | 6.77 s |

**Why.** `Optimise` passes the variables of each child graph pattern to the next, `ourVariables.AddRange(cgp.Variables)`, with no case for a union's branches, which are alternatives. The right branch receives a non-empty list, so it skips the branch that builds a connected order and takes one that moves a single pattern. Read from the source and not yet tested by a patch.

**What it means for a project.** Put the costliest branch of a `UNION` first on dotNetRDF, or write each branch as a group the optimiser sees alone. A generated query with several alternatives of joined patterns can take quadratic time or worse in every branch but the first. The departure is dotNetRDF's to report upstream, if anyone does.

**Reproduce it.** Build the tree of TSD-144 in a `Graph`, then run `SELECT (COUNT(*) AS ?c) WHERE { { BIND(1 AS ?z) } UNION { <the chain> } }` with `LeviathanQueryProcessor` over an `InMemoryDataset`, and print `query.ToAlgebra()`.

### TSD-146. dotNetRDF takes time quadratic in the solutions for a `FILTER NOT EXISTS` that names two outer variables, where `MINUS` over the same pattern stays near linear

**Evidence:** Observed on dotNetRDF 3.5.2's Leviathan engine through LATTICE's SPARQL testkit on .NET 10, macOS arm64, on 2026-12-07, by nebularis/lattice's Eligibility slice ECC-1h, where the step of a generated closure update did not answer in 300 seconds on 9,000 members. The source was not read.

**Context.** A generated update grows a transitive closure one step a round, adding only the pairs not yet written, so its `WHERE` joins the closure to the relation and excludes the pairs the closure already holds.

**What the store does.** On a random tree of n nodes, after the reflexive pairs and one step were written, the step's `WHERE` was counted with each form of the exclusion. Both forms gave the same count at every size.

| Nodes | `MINUS { GRAPH <g> { ?m <w> ?b } }` | `FILTER NOT EXISTS { GRAPH <g> { ?m <w> ?b } }` | `FILTER NOT EXISTS { ?m <w> ?b }`, everything in the default graph |
|---|---|---|---|
| 250 | 0.02 s | 0.28 s | not run |
| 500 | 0.02 s | 1.15 s | not run |
| 1,000 | 0.06 s | 2.50 s | 1.52 s |
| 2,000 | 0.07 s | 10.99 s | 9.21 s |

On the 9,000-member tree of ECC-1h, with 18,000 closure pairs, the `NOT EXISTS` form did not answer in 60 s and `MINUS` answered in 0.32 s. The `GRAPH` block is not the cause, since the default-graph form grows the same way.

**Why.** Not read from the source. The growth, about four times for each doubling, fits an inner pattern evaluated once for each outer solution without the outer bindings, which TSD-95 records for a `FILTER` inside `EXISTS`.

**What it means for a project.** Where every variable the exclusion names is bound by the pattern before it, `MINUS` gives the same solutions, so a generated update or check on dotNetRDF writes `MINUS`. Where the exclusion shares no variable with the pattern, `MINUS` removes nothing and the forms differ, so the rewrite is not general.

**Reproduce it.** Load a random tree of 2,000 nodes with `ex:broader` from each node to an earlier one, write `?m ex:w ?m` for every node and one step of `?m ex:w ?b`, then count `?m ex:w ?a . ?a ex:broader ?b` with each exclusion above.

### TSD-147. dotNetRDF refuses to parse a `;` inside an `EXISTS` that sits inside brackets in an expression

**Evidence:** Observed on dotNetRDF 3.5.2 through LATTICE's SPARQL testkit on .NET 10, macOS arm64, on 2026-12-07, by nebularis/lattice's Eligibility slice ECC-1k, where a generated decision that tested interval labels did not parse. Documented, since SPARQL 1.1's grammar gives a group graph pattern the same triples block wherever it stands. The source was not read.

**Context.** A compiled decision is a `BIND(IF(EXISTS { … }, …))`, and the pattern inside the `EXISTS` read two properties of one subject, written with `;`.

**What the store does.** `X` is `EXISTS { :a :pre ?l ; :last ?h }`, after `PREFIX : <urn:x:>` and a pattern that binds `?c`.

| Where `X` stands | dotNetRDF 3.5.2 |
|---|---|
| `BIND(IF(X, "P", "D") AS ?d)`, also with `NOT EXISTS`, with full IRIs, and in an update's `WHERE` | `RdfParseException`, "Unexpected end of Tokens while trying to parse an EXISTS/NOT EXISTS function" |
| `BIND(COALESCE(X, false) AS ?d)`, `BIND((X) AS ?d)` | the same exception |
| `FILTER(IF(X, true, false))`, `SELECT ?c (IF(X, "P", "D") AS ?d)` | the same exception |
| `BIND(X AS ?d)`, `BIND(!X AS ?d)`, `BIND(X \|\| false AS ?d)`, `BIND(false \|\| X AS ?d)` | parses |
| `FILTER(X)`, `SELECT ?c (X AS ?d)` | parses |
| `BIND(IF(EXISTS { :a :pre ?l . :a :last ?h }, "P", "D") AS ?d)`, the list written as two patterns | parses, and gave the right rows in the decision that met it |
| `BIND(IF(EXISTS { :a :pre ?l , ?h }, …) AS ?d)`, an object list, and `EXISTS { ?c :pre [ :q ?l ] }` | parses |

So the fault needs the `;` and a bracket around the `EXISTS` that belongs to a function call or to the expression itself. The bracket of `FILTER( … )` and of `BIND( … AS … )` does not count.

**Why.** Not read from the source. A hypothesis is that the parser collects the tokens of a bracketed argument up to a token it takes for the argument's end, and takes `;` for one. TSD-102 and TSD-122 record that an `EXISTS` inside an expression is parsed apart from the query around it.

**What it means for a project.** A generator writes every triple pattern inside an `EXISTS` in full, with no `;`, wherever the `EXISTS` can stand in a function's argument, which a compiled `IF(EXISTS …)` always does.

**Reproduce it.** Parse `PREFIX : <urn:x:> SELECT ?c ?d WHERE { GRAPH :d { ?c :p ?o } BIND(IF(EXISTS { :a :pre ?l ; :last ?h }, "P", "D") AS ?d) }`, then with `. :a` in place of `;`.

### TSD-148. A walk kept among a set's members, read from a graph of only the links among them, is right on three engines when the path ends at a tested variable, and each shorter spelling fails or slows on one

**Evidence:** Observed on pyoxigraph 0.5.13, Jena ARQ 5.1.0 and dotNetRDF 3.5.2 on .NET 10, all in memory, on macOS arm64 on 2026-12-07, by `spikes/eligibility-walk-forms/member_links.py` of nebularis/lattice, slice ECC-1k. rdflib was not run. Each decision was compared with a walk among members computed in Python.

**Context.** TSD-141 keeps a walk among a set's members by listing the members the plain path reaches only through a non-member, and the list grows with the data. A derived closure among members removes the list at about seven triples a member on a tree seven deep. A graph holding only the links whose two ends are members costs one triple a link, is written by one `INSERT`, and a path inside it cannot leave the members.

**What the store does.** 28 scheme versions, 22 of three to six members with stray links and cycles through a non-member, and 6 of about 9,000 members seven deep. The decision is `IF` over `EXISTS` for each candidate member, below a required concept and not below or above an excluded one. Seconds are for all candidates of a 9,000-member version, the range over the six.

| Spelling of "below `<c>`" inside `GRAPH <links>` | Oxigraph | Jena ARQ | dotNetRDF |
|---|---|---|---|
| `?candidate IN (<c>) \|\| EXISTS { … { ?candidate <p>+ ?t } FILTER (?t IN (<c>)) }` | right, 0.09 to 0.11 s | right, 1.64 to 1.80 s | right, 0.96 to 1.14 s |
| `?candidate = <c> \|\| EXISTS { … { ?candidate <p>+ <c> } }` | right, 0.10 to 0.13 s | right, 1.57 to 1.69 s | right, 0.35 to 0.41 s |
| `?candidate = <c> \|\| EXISTS { … { ?candidate <p>/<p>* <c> } }` | right, 0.92 to 1.02 s | right, 22.1 to 22.4 s | right, 0.31 to 0.37 s |
| `EXISTS { … { ?candidate <p>* <c> } }` | **wrong for `<c>` itself in two versions** where `<c>` has no link among members | right, 1.53 to 1.82 s | right, 0.34 to 0.39 s |

The derived closure among members, read by one triple pattern on the same versions, took 0.09 to 0.11 s, 0.67 to 0.73 s and 0.41 to 0.58 s. The links graph held 8,999 and 8,987 triples and was written in 0.02 to 0.10 s, 0.13 to 0.14 s and 0.24 to 0.33 s, where the closure held 63,413 and took 0.4 s, 27 s and 10 s to write.

The last spelling is TSD-08. A member with no link among members is in no triple of the links graph, so its zero-length path gets no row on Oxigraph. The second spelling has `+` with a constant end inside `EXISTS`, which TSD-112 records as wrong on dotNetRDF where nothing leads to the constant. It was right here in every version, two of which have a required concept nothing leads to, with the candidate bound outside and the path inside a `GRAPH` block. TSD-Q41 has not found what separates the forms, so the result is not a reason to rely on it.

**Why.** Not read from any source.

**What it means for a project.** A generator that reads a links graph writes the concept itself as an equality and ends the path at a variable tested by `IN`, the first spelling, which is the only one of the four with no recorded fault on an engine and no slow engine. It costs dotNetRDF about three times the constant end.

**Reproduce it.** From the root of nebularis/lattice, `mise exec dotnet@10.0 -- python spikes/eligibility-walk-forms/member_links.py`.

### TSD-149. rdflib evaluates `p*` with one Python call a step, so a chain of about 990 steps raises `RecursionError`

**Evidence:** Observed on rdflib 7.6.0, Python 3.14, macOS arm64, on 2026-12-08, by nebularis/lattice's slice ECC-1l, where the generated read of a version's members failed on a history of 1,599 versions. pyoxigraph 0.5.13 was run beside it. The traceback names `rdflib/paths.py`, `_fwd`, which was not read further.

**Context.** A read walked `$version pat:previousVersion* ?w` back along a chain of versions, one link a version.

**What the store does.** A chain of n links `v(i+1) ex:prev v(i)`, and `SELECT ?w WHERE { <vn> ex:prev* ?w }`.

| n | rdflib 7.6.0 | pyoxigraph 0.5.13 |
|---|---|---|
| 900 | 901 rows | 901 rows |
| 990 | `RecursionError` | 991 rows |
| 1,100 and 5,000 | `RecursionError` | 1,101 and 5,001 rows |

**Why.** The traceback shows `_fwd` calling itself once for each step of the path, so the depth of the Python stack is the length of the chain. The limit was Python's default, 1,000.

**What it means for a project.** A query that walks a chain with `*` cannot be run on rdflib once the chain can pass about 990 steps, unless the caller raises the recursion limit. A read that should stay within a bounded stretch of a chain is written so that the path cannot leave it, or with no path.

**Reproduce it.** Build the chain in an `rdflib.Graph` and run the query, at 900 and at 990.

### TSD-150. rdflib does not give a `FILTER` inside a `GRAPH` block inside `NOT EXISTS` the variables bound outside the `NOT EXISTS`

**Evidence:** Observed on rdflib 7.6.0, Python 3.14, macOS arm64, on 2026-12-08, by nebularis/lattice's slice ECC-1l, where a read compared a position inside a `NOT EXISTS` with one bound outside it and kept members it should have dropped. pyoxigraph 0.5.13 was run beside it. Documented, since SPARQL 1.1 section 8.1 substitutes the outer solution into the pattern of an `EXISTS` before it is evaluated. The source was not read.

**Context.** TSD-34 has a generated `NOT EXISTS` name its graph. This is a filter inside that named graph block.

**What the store does.** Graph `<g>` holds `a1 :n 1`, `a2 :n 2` and `a3 :n 3`. Each query asks for the `?a` with no larger value, which is `a3`.

| The `NOT EXISTS` in `SELECT ?a WHERE { GRAPH <g> { ?a :n ?x FILTER NOT EXISTS { … } } }` | rdflib 7.6.0 | pyoxigraph 0.5.13 |
|---|---|---|
| `GRAPH <g> { ?b :n ?y FILTER (?y > ?x) }`, the filter inside the block | `a1`, `a2`, `a3` | `a3` |
| `GRAPH <g> { ?b :n ?y } FILTER (?y > ?x)`, the filter after the block | `a3` | `a3` |
| `?b :n ?y FILTER (?y > ?x)`, no inner `GRAPH` | `a3` | `a3` |

**Why.** Not read from the source. A hypothesis is that rdflib evaluates the inner `GRAPH` block with a context that has forgotten the outer solution, so `?x` is unbound, the filter is an error, and nothing matches.

**What it means for a project.** A generator that names the graph inside a `NOT EXISTS`, as TSD-34 asks, writes any filter over an outer variable after the `GRAPH` block and inside the `NOT EXISTS`. The wrong form fails silently, by keeping every solution.

**Reproduce it.** Load the three triples into graph `<g>` of an `rdflib.Dataset` and run the first and second forms.

### TSD-151. Oxigraph 0.5.13 joins through a computed variable as a cartesian product, and `COALESCE` with a bound fallback makes it a keyed join

**Evidence:** Observed on pyoxigraph 0.5.13, and read from source at Oxigraph tag `v0.5.13`, commit `2837810c`. Oxigraph's main branch was read on 2026-12-08 and holds the same rule, but was not run. No other engine was measured.

**Context.** The probe `spikes/audit-derived-structures/keyed_join_shapes.py` and the benchmark `benchmark/mork-rdf-lookup-cost`, both in the nebularis/lattice repository. On this rule the compiled MORK lookups in the benchmark went from 12 s to 0.03 s a query at 8,000 by 8,000. Compare TSD-42 and TSD-64, which are about joins on a graph name and on a cast key.

**What the store does.** `SELECT ?r ?c WHERE { GRAPH <s> { ?r ex:ref ?k } BIND (STR(?k) AS ?s) GRAPH <k> { ?c ex:codeKey ?s } }` costs the number of records times the number of members. With `BIND (COALESCE(STR(?k), ?k) AS ?s)` it costs their sum and returns the same rows. At 4,000 records by 4,000 members, on pyoxigraph 0.5.13, the plain `STR` form took 1.06 s and the `COALESCE` form 0.009 s. At 16,000 by 16,000 the `COALESCE` form took 0.042 s. The rows were the same in each.

**Why.** Read from source. `lib/sparopt/src/type_inference.rs` types `STR` and most built-in functions as a literal or unbound, since an expression can raise an error, and an `Extend` gives its variable that type. `has_common_variables` and `join_key_variables` in `lib/sparopt/src/optimizer.rs`, lines 917 to 939, leave any possibly unbound variable out of a join's keys. A join with no keys runs as a cartesian product in `lib/spareval/src/eval.rs`. `COALESCE` clears the unbound mark as soon as one argument cannot be unbound, at `type_inference.rs` lines 286 to 296.

**What does not help.** A `COALESCE` with one argument, `FILTER (BOUND(?s))` after the `BIND`, the `BIND` in a subquery, and the `BIND` placed after the key pattern.

**What is also linear.** A plain rename `BIND (?k AS ?s)`, a key stored as a triple on both sides, and a constant from `VALUES`.

**What it means for a project.** The two forms differ only where the inner expression raises an error. Plain `STR` leaves the variable unbound, which joins every member. The fallback binds the raw term.

### TSD-152. Oxigraph 0.5.13 never reorders the joins inside an `EXISTS` or `NOT EXISTS`, so two patterns joined inside one cost their product for every outer row

**Evidence:** Observed on pyoxigraph 0.5.13, and read from source at the same tag and commit as TSD-151. Oxigraph's main branch was read on 2026-12-08 and adds an `optimize_exists` step that may change this, but it was not run.

**Context.** The same probe and benchmark as TSD-151. Compare TSD-150, a `FILTER` inside a `NOT EXISTS` on rdflib.

**What the store does.** A `FILTER NOT EXISTS` holding two patterns and a filter on an outer variable took 5.9 s at 500 outer rows by 500 inner matches. The same absence check written as a `MINUS` of the inner pattern took 0.0017 s, with the same rows. A `FILTER EXISTS` holding one pattern is linear, since the outer row is passed in and the pattern is an index lookup.

**Why.** Read from source. `reorder_joins` on a filter reorders only the pattern the filter applies to, and not the patterns inside the filter's expression, at `lib/sparopt/src/optimizer.rs` lines 733 to 735. So a join inside an `EXISTS` keeps the default hash join with no keys.

**What it means for a project.** Keep one pattern inside a `NOT EXISTS`, or write the absence check as a `MINUS`.

## 7. Corrections, and what they taught us

### 7.1 rdflib and the order of an update (TSD-01)

We first said, from reading `evalModify`, that rdflib applies an update one solution at a time. A later probe then reported that rdflib keeps the specification's order, and a dated note said the first statement was wrong. The first statement was right. The probe had happened to run in processes whose hash seeds put the deleting row first. While checking, one of our own traces, which read every binding of each solution, also gave a result we did not reproduce later. We note it rather than explain it.

What we take from it. A probe on rdflib whose answer depends on the order of solutions must fix or sweep `PYTHONHASHSEED`, or it measures luck. A conclusion that contradicts the source needs the source re-read before it is recorded. And a trace should touch as little of the engine's state as it can.

### 7.2 Variable scope (TSD-03)

A static check first let every inner group see the enclosing group's variables. A review then changed the `GRAPH` block to do the same, calling it a fix. A probe on rdflib showed the opposite: no inner group but `NOT EXISTS` sees them. Planning the next step then found that a pattern's solutions *are* joined with the enclosing group, which is a different question from what a `BIND` can see. The check now tracks both. Each step was a claim about SPARQL written from memory, and each was settled only by running a query. That is why every semantic rule the check encodes now has an engine test.

### 7.3 The retry on rdflib

An early spike reported that rdflib and Oxigraph disagreed on a retried append. The cause was two bugs in the first scratch scripts. rdflib does materialise the solutions of a `WHERE` before it changes anything, as its `list(res)` shows. That is a different property from applying the changes in the specification's order, which TSD-01 shows it does not.

### 7.4 Cost claims, and what the first versions got wrong

Four statements about cost were wrong or incomplete when first written, and a probe corrected each.

- We first called a chain of groups "slower unless lazy". A probe that counted lookups (TSD-26) showed that evaluating an operand whole can be cheaper than one lookup per row. It is expensive only when the left side is one row, which is the case for a constraint query, and the record now says that.
- The first reproduction of the guard group (TSD-27) came out backwards, 0.6 times where we expected a gain. The guard group we wrote bound a variable with 25 values, so it multiplied the rows. The real guard group binds one variable. A reproduction has to be checked against the thing it stands for, as the gain is a property of the rejection rate and the group's cardinality.
- "Move the existence check into `FILTER EXISTS`" was first measured on a documentation rule as 1.4 times, from rewriting the count as `NOT EXISTS`. The real cost was the type pattern (TSD-25), found only by removing the query's parts one at a time.
- `FILTER (false)` (TSD-32) was found because a test of a benchmark's own pass criterion did not fail. A guideline had warned against it without a reason.

What we take from it. State what a mechanism does not explain, as TSD-26 does for W8. Time the parts of a slow query separately before rewriting it. And test that a check can fail.

### 7.5 The mechanism of TSD-34

TSD-34 first said that `evalGraph` resets a solution's graph after yielding it, and its step 6 found that removing the reset gave the right answer on 8 seeds. Read that way, the reset looked like the mistake and removing it like the fix. Writing a fix for the upstream report, we re-read the source. The reset comes before the yield, and it is there so that an `EXISTS` outside the block reads the enclosing graph. A probe of `EXISTS` outside a `GRAPH` block confirmed it. Without the reset every such case was wrong on every seed. The defect is that the context being reset is shared, not that it is reset.

What we take from it. A change that makes a failing case pass is not a fix until the cases the changed code exists for have been run. Before calling a line wrong, find out why it is there.

### 7.6 The mechanism of TSD-41

TSD-41 first said that Oxigraph dropped one record's contribution from a `GROUP_CONCAT` over a `UNION` of nested aggregate sub-selects, and guessed at an interaction between the order of the groups and an idiom that leaves a variable unbound. It named nothing smaller than the generated query. Bisecting it removed one construct at a time and found that no construct of the query mattered. The rows entering the aggregate were identical on both engines, and the disagreement reproduced on one `VALUES` row with no `UNION`, no sub-select and no `GROUP BY`. The cause is the aggregate's treatment of a row on which its argument errors, which Oxigraph follows from the specification and rdflib does not.

What we take from it. A divergence found in a large generated query is not explained by the large query's features until a small one reproduces it. The guess about the `UNION` pointed at constructs that were not at fault, while the cause sat in the aggregate. Dump the rows entering the aggregate on each engine first. If they match, the aggregate is the suspect.

### 7.7 TSD-04 on a newer Oxigraph, and the form it tested (TSD-42)

TSD-04 recorded that both stores pass an outer binding of `?g` into a `GRAPH ?g` inside an `OPTIONAL`, and a probe was written to fail if either started to scan. It failed after the Oxigraph version floor moved to 0.5.13 for TSD-40, which is the purpose the probe was written for. The same ratio on 0.5.11, 0.5.12 and 0.5.13 in separate environments showed the engine version alone moved the ratio from about 1 to about 85. The first reading of what that meant for the generator was that 0.5.13 had made the generated replace slower. That was wrong. Measuring the generated replace itself found it linear in the dataset on all three versions, and the cause was in the probe's form, which bound `?g` to a constant IRI where the generator computes it from `$root`. Oxigraph passes the constant in and never the computed name, so TSD-04 had never been true of a generated query on Oxigraph.

What we take from it. A probe stands in for a generated query only if it has the generated query's form, and the form of an expression matters to an optimizer as much as the pattern around it. A cost finding names the patch version it was measured on, and the floor of a dependency is a reason to re-run the cost findings that rest on it. Measure the operation the finding is about before saying what a change means for it.

### 7.8 TSD-81 named one filter, and the fault is wider

TSD-81 first said that dotNetRDF returns one empty solution for `FILTER(true)` beside a pattern that matches nothing. A later probe of generated guards found the same row where the filter is inside a block after a ground match and a ground failure, and for `FILTER EXISTS` and `FILTER NOT EXISTS` that name no variable. The first title was true of what it named and too narrow for the fault, so a project that avoided `FILTER(true)` alone would still meet it. The entry now says which filters fire and which forms agree (`FILTER(false)`, a `NOT EXISTS` that names a variable, no filter, and the failing pattern first), and its heading and link changed with it.

What we take from it. When a probe finds a departure, vary the thing it names before the entry is written, since a departure found for one filter is a claim about a class. A title that names one form of a class invites a reader to avoid that form and no other.

### 7.9 TSD-84 put COUNT with the aggregates that depart

TSD-84 first said that dotNetRDF skips a row whose value is an error in `SUM`, `MAX`, `GROUP_CONCAT` and `COUNT(expr)`, and that this departs from the text, which it cited as 18.5.1.3. That section is `Sum`. For `COUNT`, 18.5.1.2 says to remove error elements, so skipping the row is what the text asks, and TSD-43 had already recorded it for Jena and as Oxigraph's departure. For `Max` and `Min` the text allows two readings, which TSD-43 sets out. The finding was written from the probe cells alone, and its citation named the section of one aggregate for all of them.

What we take from it. A finding in a field the record already covers is read against the entries that cover it before it is written, and a section number is read where it is cited. One section number for four aggregates is a sign that the text was not read for each.

### 7.10 TSD-113 counted a result of one empty row as no row

TSD-113 first said that 752 of 886 cases passed. The spike's harness compared two results by their rows joined into one string, and a row with nothing bound prints as an empty string, so a result of no row and a result of one row with nothing bound had the same key. A case that expected no row passed when the engine gave one unbound row, which is TSD-112, and a case with both ends constants could not tell no solution from one. Another spike found TSD-112 first, and the property path spike was then re-run with a key that leads with the number of rows and prefixes each row with its length, and with a self test that requires the two results to differ. 15 verdicts changed, each from pass to fail, and 737 passed. No expected value changed, since every expectation already listed its rows.

What we take from it. A comparison is a check like any other and is shown once to fail, here by a self test with the two results it must tell apart. Where a result can be empty or hold empty rows, the count of rows is part of the result.

### 7.11 TSD-122 named the BIND and not the expression

TSD-122's heading said an `EXISTS` inside a `BIND` expression. The property path spike found the same exception for `FILTER(EXISTS { … })`, an `EXISTS` used as a function in a filter expression, while `FILTER EXISTS { … }` at the level of the pattern parses. The fault belongs to an `EXISTS` parsed inside an expression, which TSD-102 records as parsed with a fresh context, and the `BIND` was the place it was first met. The heading and its link changed with this.

What we take from it. As in §7.8, a departure found in one place is a claim about a class, and the class here is where the parser reads an `EXISTS`, not the clause that held it.

## 8. Open questions

| # | Question | Why it matters | Next step | Answered by |
|---|---|---|---|---|
| TSD-Q1 | does rdflib order a lazy join's solutions deterministically | only non-lazy joins go through a `set`, so some updates may have a fixed order | read `evalLazyJoin` and probe a lazy form |  |
| TSD-Q2 | what Oxigraph does with initial bindings, if `pyoxigraph` offers them for updates | TSD-12 holds for rdflib only | probe it |  |
| TSD-Q3 | whether the specification's zero-length path includes a constant endpoint in no triple | TSD-08 names one store as right without checking the text. Five engines of six include it (TSD-51's addendum, 2026-11-01), Oxigraph 0.5.13 alone does not | re-read SPARQL 1.1 §18.4 |  |
| TSD-Q4 | the isolation half of request atomicity, and whether inserting an identical statement conflicts | a model of each store's concurrency branches on both | Answered in part. TSD-73 gives the isolation half for Oxigraph 0.5.13, in memory and on disk, TSD-74 for Jena 5.1.0 in memory and on TDB2 called in process, and TSD-62 for Fuseki on TDB2. TSD-74 also finds that two writes of an identical statement do not conflict on Jena. Still to probe with concurrent writers: Oxigraph's server, rdflib and RDF4J, and whether inserting an identical statement conflicts on a store other than Jena. Updated 2026-12-06. TSD-135 gives the isolation half for dotNetRDF 3.5.2 in memory, for SPARQL beside SPARQL only. Two writers whose command sets each increment a counter inside the store lost no update in 20 runs on 49,993 triples, and the graph API, a merge and a flush sit outside that isolation (TSD-136, TSD-137). TSD-139 gives the undo of a failed command set, with its earlier operations visible to a graph-API reader before the undo. Not tested on dotNetRDF, and so still open: whether inserting an identical statement conflicts, other versions, other cores and persistent stores |  |
| TSD-Q5 | why Oxigraph turns `xsd:long` into `xsd:integer` | TSD-07 is observed, not explained | read Oxigraph's literal encoding |  |
| TSD-Q11 | whether Oxigraph groups a chain of same-precedence operators from the right in a later version, and why in 0.5.11 | TSD-17 is observed, not explained, and a renderer works around it | read the parser, try the newer releases, and report it upstream if it still holds |  |
| TSD-Q12 | whether Fuseki shows TSD-15 to TSD-18 | they are measured on three in-process stores, and Fuseki adds an HTTP layer and perhaps a different dataset implementation | Narrowed 2026-10-27 (R-X): in-process Jena ARQ 5.1.0 shows none of them departing (TSD-15, TSD-16 in TSD-56, TSD-17 and TSD-18 in TSD-52). run the same probes against Fuseki through its endpoint |  |
| TSD-Q13 | whether Virtuoso applies even one `DELETE`/`INSERT` atomically under `log_enable(2)` or `(2,1)`, and whether Jena TDB2 and Neptune make a multi-operation request one transaction | guarded writes assume a single operation is atomic, and a two-operation form assumes the request is (TSD-06) | Jena ARQ in memory does (TSD-50, 2026-10-27), and TDB2 and Fuseki do (TSD-66, 2026-10-31, with a failing operation and with an abandoned request). Virtuoso and Neptune remain. probe each with a failing operation and a large update interrupted | Jena's half by TSD-66 |
| TSD-Q14 | whether Jena SHACL, TopBraid or another validator runs a SPARQL constraint once per focus node, and what a node shape costs there | TSD-23 and the choice of targets (rule R5 of the query rules) are measured on pySHACL only | run the same shapes on another validator |  |
| TSD-Q15 | why moving W8's identity lookup ahead of its pair enumeration halved its cost | TSD-26 does not explain it | trace the join order and the sizes of the operands |  |
| TSD-Q16 | what `inplace=True` saves, and whether it is safe with shared graphs | TSD-31's 9% is a fixed cost per validation | run the suite with a copy per test and `inplace=True`, and with a guard against mutation on |  |
| TSD-Q17 | why Oxigraph returns no row for `COUNT(*)` over a statically false filter | TSD-33 is observed, not explained | read Oxigraph's query optimiser |  |
| TSD-Q18 | whether Fuseki or a disk-backed Jena shows the sensitivity of TSD-25 to TSD-27. Narrowed 2026-10-27 (R-W): in-process, in-memory Jena ARQ 5.1.0 does not (TSD-57) | the rules in the query rules assume only rdflib is sensitive, which three engines now support | run the query-cost experiments against a Fuseki endpoint, and against TDB2 |  |
| TSD-Q19 | why the sub-select decides TSD-34 when a `UNION` alone does not, and whether Fuseki shows the defect | TSD-34 is isolated on a non-lazy join of a sub-select and a `UNION`, which is rdflib's | Narrowed 2026-10-27 (R-X): in-process Jena ARQ 5.1.0 does not (TSD-34). The part of TSD-Q19 about generated operations is answered under TSD-34. trace which solution comes first and which are kept in TSD-34's query, and run the query on Fuseki. The defect was reported upstream 2026-10-20 ([RDFLib/rdflib#3585](https://github.com/RDFLib/rdflib/issues/3585)) |  |
| TSD-Q20 | why a generated query's `?closures` differed between engines | a compiled query that means one thing on one engine and another on the next | none. An aggregate over an expression that errors on one row of its group is unbound on Oxigraph and skips the row on rdflib, and the `UNION` and the nesting play no part | TSD-41 |
| TSD-Q21 | what `MIN` and `MAX` over a group with an error should give, and whether to report Oxigraph's `COUNT(expr)` upstream. Answered in part 2026-10-27, and narrowed again 2026-10-27 | an aggregate over a row with an error gives a different value on each engine | TSD-43 answers in part. `MIN` is unbound on either reading, which Oxigraph and Jena do and rdflib does not. `MAX` is `2` if an error element is "no value" in §15.1's ordering and unbound otherwise. The SPARQL 1.1 Recommendation and the SPARQL 1.2 working draft define `Max` through `ORDER BY DESC` and say nothing about an error element, so the text does not decide it (R-Y). rdflib answers `2`, Oxigraph and Jena unbound. The `COUNT(expr)` departure is reported as [oxigraph/oxigraph#2009](https://github.com/oxigraph/oxigraph/issues/2009). What remains is `MAX` only, which only the working group can settle, and no report is drafted for it since no engine is clearly wrong |  |
| TSD-Q22 | whether an Oxigraph release after 0.5.13 passes an outer binding into a left join again, and whether it is reported upstream | TSD-42 makes a named-graph replace's sweep read every graph, and the version floor is 0.5.13 (TSD-40) | Updated 2026-10-27 (R-W, R-Y): rdflib and Jena ARQ read one graph (TSD-42), so the departure is Oxigraph's alone. Reported as [oxigraph/oxigraph#2008](https://github.com/oxigraph/oxigraph/issues/2008). The tracker holds related open issues, #1980 and #1883, and no report of this change. run the store probes on each new release, and read the bind-optional and values-optional ratios (near 1 means the binding is passed in again). Follow [oxigraph/oxigraph#2008](https://github.com/oxigraph/oxigraph/issues/2008) |  |
| TSD-Q23 | which of TSD-43's departures to report upstream, and whether a later release removes them | rdflib returns a row for a grouped query over no rows and raises for `SUM` over an IRI. Oxigraph's `COUNT(expr)` and `AVG` over an all-unbound group depart from §18.5.1. Jena's `GROUP_CONCAT(DISTINCT)` over an empty group is unbound | Updated 2026-10-27 (R-Y). Written up and not filed, each with its tracker search: Oxigraph `AVG` over an all-unbound group, Jena `AVG` over the same, Jena `STR` of a blank node, rdflib `STR` of a blank node, rdflib `SUM` over an IRI, rdflib skipping or counting error rows. Already reported: Jena's `GROUP_CONCAT(DISTINCT)` over an empty group (apache/jena#4240, fix proposed in #4243), and rdflib's grouped query over no rows has an open fix, RDFLib/rdflib#3498. file each report once agreed, and re-run the aggregate probes on each release. The same probes against Fuseki (TSD-Q12) if it differs from in-process ARQ |  |
| TSD-Q24 | why Oxigraph 0.5.13 stopped passing a constant `?g` into an `OPTIONAL`, and why it never passes a computed one | TSD-42 is observed, not explained, and a generator's default graph naming pays for it | read the `sparopt` change between 0.5.12 and 0.5.13, and ask upstream |  |
| TSD-Q25 | whether Jena on disk, Fuseki over HTTP, RDF4J's `NativeStore`, GraphDB, Virtuoso or Neptune pass a computed `?g` into an `OPTIONAL` | TSD-42 measured two Jena stores and one RDF4J store, all in memory | run the graph-naming benchmark against each, or its Python form against a SPARQL endpoint |  |
| TSD-Q30 | whether Jena TDB2, and Fuseki over it, rolls back the first operation of a request whose second fails, and whether `CLEAR GRAPH` of an absent graph fails there | TSD-50 is in-memory ARQ only, and TSD-Q13 asks it of TDB2 | run probe P2 against a TDB2 dataset |  |
| TSD-Q31 | whether a Jena release after 5.1.0 makes `CLEAR GRAPH` of an absent graph succeed on a dataset that does not record empty graphs, and whether it is reported upstream | TSD-50 expects the failure, so a fix shows as a test failure | A report is drafted. Searched 2026-10-27 (R-Y): `repo:apache/jena CLEAR GRAPH No such graph` gave 35 results, of which the first 15 were read and none is about this, so no report exists that we found. rerun the standalone reproduction and the conformance run on each new Jena |  |
| TSD-Q32 | whether to file the unfiled upstream reports, in what order, and whether RDFLib/rdflib#3498 covers the grouped query over no rows with a constant projection | a report is a person's to make | Updated 2026-10-27: oxigraph/oxigraph#2008 and oxigraph/oxigraph#2009 are filed. check #3498 against a reproduction of the grouped query over no rows first |  |
| TSD-Q35 | whether the two rdflib departures drafted (TSD-60, TSD-61) are filed upstream, and whether a release after 7.6.0 fixes them | both are written up with a failing test and not filed | Searched 2026-10-27 (R-Y): `repo:RDFLib/rdflib SUM IF aggregate SPARQLTypeError` and `SPARQL comparison string number type error` gave 0 results each, so no report exists that we found. file them with their smallest query, and re-run the probes on each rdflib release. The probes of TSD-60 and TSD-61 fail when one is fixed |  |
| TSD-Q36 | why RDF4J 6.1.0 fills an update's templates with every variable unbound when its `WHERE` holds a path with `?` or `*`, and whether `+`, a later release or an upstream report bears on it | every generated composite operation is wrong on RDF4J (TSD-67's addendum). Isolated 2026-11-01 to the path, with `OPTIONAL` and the transaction ruled out | read `SailUpdateExecutor` and the path evaluation at the tag `6.1.0`, probe `+` and the smallest update that fails, search the upstream tracker, and rerun the JVM benchmark on a later RDF4J |  |
| TSD-Q37 | why an `OPTIONAL` join to a property inside `GRAPH ?g` with `?g` from `VALUES` costs four times a plain read on Oxigraph and a `UNION` six times on rdflib (TSD-71) | a generated read must choose its form per engine until the cause is known | read each engine's plan for the two forms |  |
| TSD-Q38 | why dotNetRDF 3.5.2 leaves the optional part unbound when the filter of an `OPTIONAL` is an `EXISTS` over a pattern that names a variable the optional part does not bind (TSD-94), and whether the exception the source suggests is the cause | a generated optional part must avoid the forms until the cause is known | catch the exception in `BaseMultiset.EvalLeftJoin` with a debugger or a patched build and read it |  |
| TSD-Q39 | why dotNetRDF 3.5.2 takes 24 to 36 ms for `?a ex:type/skos:broader* K` when the subtree is small or the answer empty, and 25 seconds with no index, where the inverse form and the graph walk were far faster (TSD-114) | the form is the natural one for a compiled query and the cost is the same for any answer. TSD-132 timed our graph API walks and not this SPARQL form, so it does not answer this | profile the engine on the form and read the path code the spike did not read |  |
| TSD-Q40 | how dotNetRDF 3.5.2 behaves with one writer asserting while readers walk or query the same graph or dataset | TSD-121 and the thread counts cover readers only, so a store with writers is not yet supported by a finding. TSD-133 timed a write with no reader beside it and TSD-132 reads with no writer, so neither answers it | Answered in part 2026-12-06 by TSD-134 to TSD-140 for the in-memory `Graph`, `TripleStore` and `InMemoryDataset` on 4 cores at 49,993 and 999,993 triples. The graph API beside a writer throws and gives torn reads, SPARQL beside SPARQL is isolated, the thread-safe types do not help, and a lock of our own or a snapshot held in every run. Still open: 5 million triples (TSD-124 sizes), more cores, Windows, server GC, other versions, readers that hold a lookup's live set across calls, `loadTurtle` as the writer, the snapshot with SPARQL or two writers, how long a writer or a reader waits under the lock, and persistent or remote stores. rerun the matrix on each of them | TSD-134 to TSD-140, for the scope named |
| TSD-Q41 | why dotNetRDF 3.5.2 gives the right answer for `FILTER NOT EXISTS { ?s ex:p+ ex:a }` after a `VALUES` row, where nothing leads to `ex:a`, and the wrong one for `ASK { FILTER NOT EXISTS { ?o skos:broader+ ex:a } }` (TSD-112's note) | a project cannot yet say which uses of `+` with a constant end inside `EXISTS` are safe, so it avoids all of them | reduce the two forms towards each other, one change at a time |  |
