# CS portfolio

Smaller programs from my Computer Science and Software Engineering degree, organised by topic rather
than by course. Every project folder has its own README with what the code does, how to build and run
it, and sample output.

The bigger projects have their own repos:

| Repo | What it is | Languages |
|---|---|---|
| [music-library](https://github.com/aidan-ire/music-library) | full-stack app: an Express and SQLite REST API with a plain JavaScript frontend | JavaScript, Node.js, SQL |
| [cpp-matrix-class](https://github.com/aidan-ire/cpp-matrix-class) | an integer matrix class with dynamic memory, copy semantics and operator overloading | C++ |
| [concurrency-problems](https://github.com/aidan-ire/concurrency-problems) | dining philosophers, producer-consumer and readers-writers, solved with semaphores | Java, C |
| [client-server-networking](https://github.com/aidan-ire/client-server-networking) | TCP sockets in C and Java, Java RMI and a multithreaded server | C, Java |
| [machine-learning](https://github.com/aidan-ire/machine-learning) | gradient descent from scratch, logistic regression and a character-level transformer | Python |
| [java-fundamentals](https://github.com/aidan-ire/java-fundamentals) | 119 first-year Java exercises across 19 topics | Java |

## What's in this repo

| Area | Languages | Contents |
|---|---|---|
| [algorithms-and-data-structures](algorithms-and-data-structures/) | Java | sorting, searching, recursion, linked lists and hashing, trees, graphs, string search, compression, cryptography, bit manipulation and simulation |
| [operating-systems-and-concurrency](operating-systems-and-concurrency/) | C, shell | Unix and shell scripting, basic I/O system calls, `fork` and pipes, named pipes and message queues |
| [web-development](web-development/) | HTML, CSS, JavaScript, Node.js | static and responsive frontends, and a REST API with Express and SQLite |
| [cpp](cpp/) | C++ | number algorithms and C-string functions |

## Highlights

- [KMP string search](algorithms-and-data-structures/strings/kmp-string-search/): finds every occurrence of a pattern using the KMP partial match table.
- [AVL trees](algorithms-and-data-structures/trees/avl-tree-and-min-depth/): worked AVL insertions with rotations, and minimum tree depth.
- [ElGamal encryption](algorithms-and-data-structures/cryptography/elgamal-encryption/): ElGamal encryption, plus brute-forcing a small key by hand.
- [Airport route graph](algorithms-and-data-structures/graphs/airport-route-graph/): an adjacency-list graph with degree, reach and hub-removal analysis.
- [Fork and pipes](operating-systems-and-concurrency/processes-and-ipc/fork-and-pipes/): `fork`, `exec` and unnamed pipes in C.
- [Book management API](web-development/backend/book-management-api/): a REST API with Express and SQLite, with filtering, validation and 404s.

## Languages and tools

- Java: `javac` and `java`, one folder per exercise or project
- C and C++: `gcc`/`g++` or `clang`, with a `Makefile` where a project has one
- Node.js and SQLite for the web backend

## Notes

- Each folder is self-contained; compile and run from inside it.
- The POSIX message queue programs use Linux-only features and are marked as such in their README.
