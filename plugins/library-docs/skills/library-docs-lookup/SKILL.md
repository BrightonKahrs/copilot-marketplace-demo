---
name: library-docs-lookup
description: Answer how-to questions about an open-source library or framework, such as FastAPI, React, or Pandas, with current documentation and a short code example.
---

# Library docs lookup

Use this skill when the user asks how to do something with an open-source library or framework.

1. Use Context7 `resolve-library-id` with the library name to find the matching library.
2. Use Context7 `query-docs` with that library ID and the user's question.
3. Summarize the answer in a few sentences, then give one short code example from the documentation.
4. Name the library and version the documentation covers, if available.
5. If Context7 returns no match, say so and suggest a more specific library name.
