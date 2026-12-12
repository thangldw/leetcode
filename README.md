# LeetCode solutions

A personal collection of algorithm solutions: 155 numbered files in the repository root covering 150 LeetCode problems, written mostly in Python (150 files), with a few in Rust (4) and Go (1). The [`algorithm/`](algorithm) folder holds four more standalone Python practice scripts (largest rectangle in a histogram, longest substring without repeating characters, Manacher's algorithm, and a "no three identical characters in a row" string builder) that don't follow the numbered naming.

Each root file is a standalone solution named after the problem it solves, starting with the LeetCode problem number (for example `1.two-sum.py`, `100. Same Tree.rs`). They are learning references, not a packaged library.

## Running a solution

There is no shared test runner or build setup. The numbered Python files carry the `@lc` header used by the VS Code LeetCode extension, so they can be submitted from the editor; otherwise paste the code between `@lc code=start` and `@lc code=end` into the LeetCode editor for that problem. Some headers copy the problem's multi-line test example without a leading `#`, so those files don't run as plain Python scripts even though the solution code itself is valid. Rust and Go files are LeetCode-style snippets and need your own harness to run locally.

Four Python files are unsolved editor stubs with an empty method body: `76.minimum-window-substring.py`, `101.symmetric-tree.py`, `146.lru-cache.py` and `1782.count-pairs-of-nodes.py`. `algorithm/manachers.py` mixes tabs and spaces and currently fails to parse.

The number of files does not mean every solution has been re-verified; check a solution against its problem before relying on it.

## License

Solution code is released under the [Apache License 2.0](LICENSE). Problem statements embedded in some files are the property of LeetCode and are excluded; see [NOTICE](NOTICE).
