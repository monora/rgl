# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

RGL (Ruby Graph Library) is a framework for graph data structures and algorithms,
inspired by the C++ Boost Graph Library (BGL).

The library is **stable and mature**: no new features unless requested by the community.
Contributions focus on maintenance (bug fixes, dependency updates, modernization).

Design principles and algorithm overview: `README.md`.

## Commands

```bash
bundle install                                           # Install dependencies
bundle exec rake test                                    # Run all tests (default rake task)
bundle exec ruby -Ilib -Itest test/dijkstra_test.rb      # Single test file
bundle exec ruby -Ilib -Itest test/dijkstra_test.rb -n test_method_name  # Single test method
bundle exec rake -T                                      # Other tasks (yard, dep_graph, ...)
```

## Architecture

```
Graph (module, base.rb)             each_vertex + each_adjacent; everything else is derived
├── ImplicitGraph                   iterators given as blocks; also vertices_/edges_filtered_by
└── MutableGraph (module)           add_/remove_ vertex and edge
    └── DirectedAdjacencyGraph      Hash of vertex => edgelist (default: Set)
        ├── AdjacencyGraph          undirected: also maintains the reverse edge
        └── BidirectionalAdjacencyGraph   keeps in-edges in a second graph, @reverse
```

- **Graph is a module, not a class.** Algorithms must rely only on `each_vertex` and
  `each_adjacent`, not on `AdjacencyGraph` internals.
- **Any Ruby object can be a vertex.** There is no vertex class.
- **Algorithms reopen `module Graph`** in their own file (`dijkstra.rb`, `topsort.rb`, ...),
  so a method like `dijkstra_shortest_path` exists only after `require 'rgl/dijkstra'`.
  There is no `rgl.rb` that loads everything.
- **Visitor pattern:** algorithms call `handle_*` on a `GraphVisitor`; users set blocks via
  `set_*_event_handler` or override `handle_*` in a subclass. `def_event_handlers` generates both.
- **Vertex coloring** in traversals: `:WHITE` (undiscovered), `:GRAY` (waiting), `:BLACK` (finished).

## Tests

- **test-unit** (not minitest), pattern `test/*_test.rb`.
- `test/test_helper.rb` aliases `Array#add` to `push`, so Arrays can serve as edgelist class.
- `test/traversal_bfs_require.rb` runs in a separate process to prove that `rgl/traversal`
  works without `rgl/adjacency`. Do not add that require or rename the file to `*_test.rb`.
- DOT-related tests need GraphViz installed.
- CI covers Ruby 3.1 to 3.4, ruby-head and jruby-head: no syntax newer than 3.1, no C extensions.

## Code Style

- No RuboCop configured; follow existing patterns
- `require 'rgl/...'`, never `require_relative`
- YARD for documentation (`@param`, `@return`, `@example`, `@see`)
- `# frozen_string_literal: true` in new files (all of `lib/` has it, most tests do not)
- Code, comments, docs, commits and PRs in English

## Commits and Releases

- [Conventional Commits](https://www.conventionalcommits.org/): the type drives the version bump
- Never edit `CHANGELOG.md`, `lib/rgl/version.rb` or `.release-please-manifest.json` by hand:
  release-please maintains them in its release PR
- Do not use `rake tag` or `rake release`; process: `.github/CONTRIBUTING.md`
