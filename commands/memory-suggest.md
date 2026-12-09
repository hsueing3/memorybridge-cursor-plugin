---
name: memory-suggest
description: Suggest memories from this session for you to review in your MemoryBridge AI Memory Inbox. Nothing is saved until you approve it.
---

# Suggest memories from this session

1. Collect the decisions, conventions and preferences the user stated in this session. Leave out code, secrets and anything they did not state themselves.
2. Show the list and ask the user to confirm or trim it.
3. Call the MemoryBridge `extract` tool with the confirmed passages as `transcript` and a short `context` note, such as the project name.
4. Tell the user how many suggestions were made and that they wait for approval at https://memorybridge.ai/app/inbox. Do not describe them as saved.
