# Human-written vs AI-written code: the features that tell them apart

Researched from academic papers, detector benchmarks and reviewer write-ups (sources at the bottom). Each point has a **bold main idea**, an explanation, and a human vs AI example. Examples are illustrative, not taken from a real project.

> **Read this first:** none of these features proves who wrote a file. They are tendencies. Tidy, well-commented human code gets flagged, and AI code that was edited by a person stops matching. Treat everything below as a reason to look closer, never as a verdict.

**How strong is the evidence?**
- **[Research]** measured in published studies
- **[Reviewer]** repeatedly reported by experienced reviewers, not rigorously measured
- **[Weak]** real but easily explained by other causes

---

## 1. Comments

- **Comment-to-code ratio is the most consistent single signal [Research].**
  In one study of four different LLMs, the comment-to-code ratio was the only feature that ranked near the top for almost every model, though how much it mattered varied a lot between models. AI output tends to be more densely commented than human code. Human code is often sparse, or has none.
  - Human: a 300-line file with 2 comments.
  - AI: a 300-line file where roughly one line in four is a comment.

- **AI comments say *what*, humans say *why* [Reviewer].**
  A model "documents" by describing syntax. A human comments when something is surprising, a workaround, or a business rule.
  ```python
  # AI
  # Create a list of numbers from 0 to 9
  numbers = list(range(10))
  # Loop through the list
  for num in numbers:
      # Print the current number
      print(num)

  # Human
  # API returns 0-9 but pages are 1-indexed on the client
  pages = list(range(10))
  ```

- **Uniform commenting across the whole file [Reviewer].**
  Perfectly even commenting, with a comment above every function and every block, is unusual for people. Humans comment unevenly: heavy where they struggled, nothing where it was obvious.

- **Comments written like prose [Research].**
  A SemEval-2026 detection system relied on how many comment lines there are and how many verbs appear in them, because generated code often has unusually descriptive comments and sentence-like text.
  ```js
  // AI
  // This function ensures that the user input is properly validated before processing
  // Human
  // trim first, the form lets spaces through
  ```

- **Casual, lowercase, unpunctuated notes [Reviewer].**
  `//fix later`, `# idk why this works`, `// not sure`. Models rarely write these.
  ```js
  // Human
  // dont touch this, breaks on safari
  // AI
  // Handle Safari-specific rendering behavior to ensure compatibility.
  ```

- **Section banners and numbered steps [Reviewer].**
  Divider comments like `// ===== GAME LOGIC =====` or `# Step 1: Initialize the data` read like tutorial scaffolding. Humans do use banners, but usually fewer and less consistently.
  ```python
  # AI
  # ============================
  # Step 1: Load the data
  # ============================
  ```

- **Commented-out code is a human fingerprint [Reviewer].**
  People leave old attempts behind. Models rarely leave dead code in a fresh answer.
  ```js
  // Human
  // player.speed = 5
  player.speed = 7
  ```

---

## 2. Docstrings and documentation

- **A docstring on every function, however trivial [Reviewer].**
  ```python
  # AI
  def add(a, b):
      """Add two numbers and return the result."""
      return a + b
  # Human
  def add(a, b): return a + b
  ```

- **Full templated sections: Args / Returns / Raises, `@param` / `@returns` [Reviewer].**
  Complete, perfectly formatted parameter docs on small internal helpers suggest generation.
  ```js
  /**
   * Calculates the total price.
   * @param {Array} items - The list of items.
   * @returns {number} The total price.
   */
  ```

- **Docstrings that repeat the function name [Reviewer].**
  "Return the name of the missing table" above `missing_table()` adds nothing. A code-quality write-up on "AI slop" lists this as one of the first signs.

- **Docstring and code drift [Reviewer].**
  After edits, the docs still describe the old behavior. This happens when someone asks an AI to add docs and never checks them.

---

## 3. Naming

- **Very descriptive names throughout [Research + Reviewer].**
  Models favor long, explicit names such as `calculate_total_amount_from_items_list`. Studies of naming habits include average identifier length and identifier entropy as features.
  ```js
  // AI
  const filteredActiveUserAccounts = userAccounts.filter(isActive);
  // Human
  const users = accounts.filter(a => a.on);
  ```

- **Or the opposite: vague generic names (`data`, `result`, `temp`, `value1`) [Reviewer].**
  Both extremes appear, so look for generic names together with an otherwise polished style.

- **Short cryptic abbreviations point to a human [Reviewer].**
  Names like `gb`, `lz`, `tc`, `mc` are what people type when they know the code by heart. Generated code almost never uses them.

- **One naming convention everywhere vs a mix [Research].**
  Studies measure the ratio of `snake_case` to `camelCase`. Models are very consistent within a file. Humans drift, for example `getUser` next to `fetch_data`.

- **Naming that matches the project's style [Reviewer].**
  Code that ignores nearby conventions (`fontsize` where the codebase uses `font_size`) is a sign of pasted generation.

---

## 4. Formatting and whitespace

- **Whitespace is among the strongest features [Research].**
  A 2026 comparison paper found indentation and whitespace features were especially discriminative, with average leading spaces, leading tabs, blank-line ratio and estimated AST depth near the top of its Random Forest feature ranking. A separate ICSE 2025 paper found the gap between human and machine code was larger for whitespace tokens than for other token types.

- **Machine formatting is perfectly regular [Research].**
  Even indentation, one blank line between blocks, spaces around every operator, one quote style, consistent semicolons.
  ```js
  // Human (what real typing leaves behind)
  let skip = 0,tc=0,mc = 0
  let gk = 1, gm = 1,bk = 1
  // AI
  let skip = 0;
  let timerCount = 0;
  let moveCount = 0;
  ```

- **Trailing spaces, mixed tabs and spaces, stray double blank lines [Reviewer].**
  Human leftovers. A formatter (Prettier, Black) removes them, which is the most common reason a human file looks "too clean".

- **Weak on its own [Weak].**
  Formatters and style guides produce uniform code too, so clean formatting alone proves nothing.

---

## 5. Error handling and defensive code

- **Blanket try/catch that does nothing useful [Reviewer].**
  A catch block that logs a generic message and carries on, on every function.
  ```js
  // AI
  try { result = compute(x, y) }
  catch (error) { console.error("An error occurred:", error) }
  // Human
  result = compute(x, y)   // it throws, I want to see it
  ```

- **Validation for impossible cases [Reviewer].**
  Type checks, null guards and edge cases in a script that runs once on controlled input.

- **Catch, log, re-raise with no added context [Reviewer].**
  Looks careful but does nothing. Reviewers call this fake error handling.

- **Over-broad catch with specific handling inside [Reviewer].**
  `catch (e) { if (e.code === 'card_declined') ... }` wrapping far more than needed.

- **Caveat [Weak].**
  Careful senior engineers write explicit error handling too. Look for handling that is everywhere and useless, not handling that is present.

---

## 6. Structure and design

- **Tutorial-shaped layout [Reviewer].**
  Imports, then helper functions, then `def main():`, then `if __name__ == "__main__":`, plus an "Example usage" block at the bottom.
  ```python
  # AI
  def main():
      ...
  if __name__ == "__main__":
      main()
  ```

- **Over-abstraction for a small task [Reviewer].**
  A class with `validate()`, `normalize()` and `process()` where one function would do.
  ```js
  // AI
  class DataProcessor { constructor(d){this.d=d} validate(){} normalize(){} process(){} }
  // Human
  const cleaned = data.map(x => ({ ...x, value: Number(x.value) }))
  ```

- **Named constants used once [Reviewer].**
  `QUERY_TIMEOUT = 30` defined and used a single time. Models add the look of care.

- **Concise, regular, "natural" code with a narrow vocabulary [Research].**
  The ICSE 2025 study found machine code was more concise, more natural (more predictable to a language model) and used a narrower range of tokens than human code. Human code is more varied and surprising.

- **Cyclomatic complexity and AST depth [Research].**
  Common detection features, but results differ by model and by whether you look at functions or whole classes.

- **Everything done "properly" but nothing connected [Reviewer].**
  No config file, no logging, no retries, no integration with the rest of the project: a script that works in isolation but ignores how the real project works.

---

## 7. Artifacts left by the generation process

- **Chatbot phrases in comments or output strings [Reviewer + Research].**
  "Certainly", "Here's the updated code", "Feel free to", "robust", "seamless", "leverage", "comprehensive", "best practices". The SemEval-2026 system also used a "text-like ratio" feature to catch explanatory prose mixed into code.

- **Emoji, arrows and special symbols in comments or logs [Reviewer].**
  `print("✅ Done!")`, `// → next step`, em dashes in comments.
  ```python
  # AI
  print("✅ Data loaded successfully!")
  # Human
  print("loaded")
  ```

- **Hallucinated imports [Reviewer].**
  Importing a package or method that does not exist is the closest thing to a fingerprint. It also needs a package registry to check, so offline tools cannot see it.

- **Synthetic example data [Reviewer].**
  `john@example.com`, `user_1`, `foo` and `bar` used as test data, and tests that look contrived.

---

## 8. Process evidence (outside the code itself)

- **Commit history is the best evidence there is [Reviewer].**
  Human work shows up as many commits over days, early drafts, bug fixes and small changes. A finished project that lands in one commit within an hour is a flag. The reverse is not proof either: commits can be faked or split up after the fact.

- **Wrong-direction edits and iteration [Reviewer].**
  Human history includes false starts, reverted changes and "fix typo" commits.

- **Being able to explain it [Reviewer].**
  The practical test: ask the author to walk through a specific function and change a behavior live.

---

## 9. Language-specific tells

- **Python [Reviewer].**
  Type hints on every parameter and return, Google-style docstrings, `if __name__ == "__main__":`, `except Exception as e: print(f"Error: {e}")`, f-strings with emoji.

- **JavaScript / TypeScript [Reviewer].**
  JSDoc on every function, `try/catch` with `console.error` everywhere, `async/await` wrapped in nested try blocks, classes where a function would do, `// Initialize...` comments.

- **HTML / CSS [Reviewer, Weak].**
  A comment above every section (`<!-- Header -->`), the `-apple-system, BlinkMacSystemFont, 'Segoe UI'` font stack, many `--primary` / `--secondary` custom properties, `transition: all 0.3s ease` repeated, soft `box-shadow` and `linear-gradient(135deg, ...)` on everything. These are also widely copied by humans, so this is the weakest category.

- **Java / C# / Go / Rust [Reviewer].**
  Javadoc or XML docs on every member, builder or factory classes for simple data, `Optional`/`Result` handling with no real handling.

- **Embedded / hobby code (Arduino, MicroPython) [Weak].**
  Human code is full of pin numbers, tiny abbreviations and commented-out experiments. AI code adds named pin constants and a full block comment per function.

---

## 10. How reliable is any of this?

- **Detectors are unreliable, especially on code [Research].**
  A study of five detectors on 5,069 Python problems found they performed poorly at telling human code from ChatGPT code, even when the model was prompted in different ways. A 2023 study reported detectors being less accurate on code, on languages other than English, and after paraphrasing.

- **Code-specific detectors do better in the lab but still miss a lot [Research].**
  Strict false-alarm limits cut the share of AI code caught a lot, and accuracy fell when the code came from an unfamiliar model.

- **Detectors trained on one model do not carry over [Research].**
  The comment-ratio study explains that the same feature matters very differently across models, which is why single-model detectors fail on new ones.

- **False positives are real and unfair [Research].**
  Text detectors have flagged large shares of honest human work, and have hit non-native English writers hardest. The same risk applies to beginners who write clean, textbook-style code.

- **The right way to use these signals [Reviewer].**
  Combine several signals, weight process evidence (history, explanation) above style, and give the author a chance to respond. A single feature, such as "has many comments", is never enough.

---

## Sources

- Shi, Zhang, Wan, Gu. *Between Lines of Code: Unraveling the Distinct Patterns of Machine and Human Programmers* (ICSE 2025), arXiv 2401.06461.
- Rahman, Khatoonabadi, Abdellatif, Shihab. *Automatic Detection of LLM-Generated Code: A Comparative Case Study of Contemporary Models Across Function and Class Granularities*, arXiv 2409.01382.
- Nirob et al. *Whitespaces Don't Lie: Feature-Driven and Embedding-Based Approaches for Detecting Machine-Generated Code*, arXiv 2601.19264.
- *Interpretable Stylometric Detection of LLM-Generated Code Under Distribution Shift* (SemEval-2026 Task 13 system paper), NeurIPS 2026 listing.
- Pan et al. *Assessing AI Detectors in Identifying AI-Generated Code: Implications for Education* (ICSE-SEET 2024), arXiv 2401.03676.
- Elkhatat et al. / Orenstrakh et al. on detector accuracy for LLM text and code, arXiv 2307.07411.
- Sağlam et al. *Evaluating Software Plagiarism Detection in the Age of AI*, arXiv 2505.20158.
- Anaconda, *Deslopping AI code*; DEV Community posts "Was this Python written by a human or an AI?", "Why AI-generated code feels weird", "14 patterns AI code generators get wrong"; Level Up Coding, "9 Dead Giveaways That AI Wrote This Code" (reviewer-experience sources, not controlled studies).
- DZone, *How to Tell If Code Is AI-Generated (and What to Ask)*, on why detectors cannot be relied on.
