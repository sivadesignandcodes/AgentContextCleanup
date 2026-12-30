# AgentContextCleanup
Asynchronous, pointer-based context offloading for AI agents. Uses a non-blocking background cleaner (all-MiniLM-L6-v2 + Qwen2.5-0.5B-Instruct) to check future task dependencies, archive stale tool outputs to cold storage, and replace them with dense pointers.
