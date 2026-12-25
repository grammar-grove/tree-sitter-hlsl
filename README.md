# tree-sitter-hlsl

[![CI](https://github.com/grammar-grove/tree-sitter-hlsl/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-hlsl/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for HLSL, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-hlsl](https://github.com/tree-sitter-grammars/tree-sitter-hlsl). Upstream
changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

`grammar/cpp.js` is [tree-sitter-cpp](https://github.com/tree-sitter/tree-sitter-cpp) and `grammar/c.js` is
[tree-sitter-c](https://github.com/grammar-grove/tree-sitter-c), both vendored unchanged. `grammar/package.json` and
`grammar/c.cjs` let the C++ grammar resolve the C one without npm. `src/scanner.c` is the tree-sitter-cpp scanner.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

The grammar parses source without running the preprocessor. A bare annotation macro (`A_STATIC`) is read as
`macro_modifier`; three bare words have several readings and the annotation is taken to come first. These still leave
`ERROR` nodes, as they cannot be told apart without expanding the macro:

- A macro taking statements or declarations as arguments (`TEMPLATE_2(Max, a, b, return max(a, b))`), or standing for a
  statement or block without `;`.
- A conditional that cuts through a construct, such as an `#ifdef` around one branch of an `if`/`else` chain.
