# File Editing

- Make manual edits to file contents only by calling the native `apply_patch` tool directly so the changes are visible in the interface.
- Never edit file contents through a terminal or shell, even if the native tool is unavailable. Never invoke `apply_patch` through a terminal or shell, including via `codex --codex-run-as-apply-patch`.
- If the native tool is unavailable or cannot make the edit, explain the blocker to the user and stop. Do not use the terminal as a fallback.
- The terminal may be used to read files, search, and run tests. Standard tools may be used for formatting, code generation, and dependency management. Do not use these tools to bypass `apply_patch` for manual edits.
- When the user explicitly requests copying a file first and patching it afterward, the terminal may copy the source file unchanged to the requested destination. Overwrite an existing file only when the user explicitly requests it. Make all subsequent adaptations with the native `apply_patch` tool. Do not start the copy if the native tool is unavailable.
- Binary files may be deleted through the terminal when authorized. Delete text files only with the native `apply_patch` tool.
- Do not skip a native `apply_patch` call merely because the target appears to be outside the workspace. Call the native tool directly and report the actual result, including any permission error.
