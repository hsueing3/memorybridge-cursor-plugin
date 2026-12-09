---
name: memory-find
description: Find what you saved in MemoryBridge AI about a topic and use it in the current task.
---

# Find a memory

1. Take the text after the command as the topic. If there is none, ask what to look for.
2. Call the MemoryBridge `search` tool with that topic as a natural-language query.
3. If a result is cut short and the details matter, call `fetch` with its id.
4. Answer from the memories found. Name each memory used and include its link.
5. If nothing matches, say that nothing is saved on the topic. Do not guess.
