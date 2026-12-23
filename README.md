# piduzar

piduzar is a small command-line program. It is run from a terminal by a person who wants to know what a shared service presently holds. It asks, receives an answer, formats it and exits. It alters nothing on the other side, and it keeps no record of its own unless the output is redirected by the person running it.

The need for such a program appears wherever many teams publish into common infrastructure. Names are chosen independently, conventions are followed unevenly, experiments are not removed, and after a year the inventory can no longer be recalled by any single person. A printed inventory, produced on demand, gives a review meeting something concrete to examine and gives a new colleague a map of the territory. The following sections state how to obtain the program, how to invoke it, which preferences it honours, how its status is to be interpreted and what it does not attempt.

## Function

piduzar is a Kafka topic lister written in Rust. It connects to a broker, requests metadata and prints each name with its number of partitions and replicas. Connection details may be held in a config file.

## Installation

The distributed item `piduzar` is to be placed where the command interpreter looks for programs, with permission to run granted. Compilation from source is the permitted alternative.

## Invocation

Enumerate using the stored connection:

```bash
piduzar --config ./piduzar.ini
```

Emit machine-readable records for further processing:

```bash
piduzar --broker localhost:9092 --json > inventory.json
```

## Preferences

| Argument | Meaning |
|---|---|
| `--broker` | address of one cluster member |
| `--config` | settings document, `piduzar.ini` by default |
| `--json` | structured output in place of a table |
| `--internal` | include names reserved by the cluster |
| `--batch-size` | names described in one request, at most 400 items |
| `--timeout` | seconds to await a reply, default 20 |
| `--port` | local port, default 39559 |

An argument on the command line takes precedence over the stored entry.

## Status values

```
0  ok
1  problems found (for example a partition lacking a leader)
2  bad input (unreachable syntax, unreadable document)
```

## Sample inventory

```
name              partitions  replication  status
orders                    24            3  healthy
orders.retry               6            3  healthy
tmp-load-test             96            1  1 leaderless
audit                      3            2  healthy
total 4
```

The third entry consumes many partitions for a name that suggests temporary use, and merits a question to its creator.

## Boundaries

Administration is outside the scope of the program. It neither creates nor removes names, changes retention nor reassigns replicas. The content of messages is never retrieved, and consumer progress is not measured.

A result reflects the instant at which the broker answered. Maintenance in progress can produce transient warnings, which should be confirmed by a later run before action is taken. Clusters enforcing client authentication may reject an unauthenticated request.

Names that the requester is not permitted to see are absent without comment, so two people with different rights can obtain inventories of different length. Where completeness matters, the run should be performed under an identity with broad read permission. Large inventories are assembled over successive requests, so duration increases with their extent. A saved copy from an earlier month is the simplest means of detecting additions.

In plain words, run it now and then and read the list. Look for names you do not know. Ask who made them and if they are still in use. Write the answer down. The next time you run it, you only need to look at what is new. That keeps the job small, and it stops old junk from piling up where no one will see it.
