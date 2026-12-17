---
name: agy-terminal-subagent
description: Delegate a task to Gemini through the Antigravity CLI when the user requests Gemini or the task calls for a Gemini subagent.
---

# Gemini subagent

Requires a POSIX shell, signed-in `agy`, and `jq`. Run from the task’s working directory. Give Gemini the goal, scope, relevant paths, and expected result. Use `plan` for review or investigation, and `accept-edits` for authorized changes.

Pick an exact Gemini model ID from `agy models` and a supported effort from `agy --help`. For tiered IDs, match the suffix and effort (e.g. `gemini-4-hydrogen-high` with `high` if listed). Preserve explicit choices; report unavailable models or conflicting efforts instead of substituting silently.

```sh
agy_delegate() {
  result=$(agy --print "$1" --model "$2" --effort "$3" --mode "$4" \
    --output-format json --print-timeout 5m ${5:+--conversation} ${5:+"$5"}) || return "$?"
  printf '%s\n' "$result" | jq -er '
    if .status != "SUCCESS" then error("AGY status: \(.status // "unknown")")
    elif (.response | type) != "string" or (.conversation_id | type) != "string"
      or .conversation_id == "" then error("AGY response or conversation ID missing")
    else .response, "AGY conversation: \(.conversation_id)"
    end'
}

agy_delegate "$prompt" "$model" "$effort" plan
# Follow-up in the same conversation:
agy_delegate "$follow_up" "$model" "$effort" plan "$conversation_id"
```

Set those variables to the task text and selection before running. Save the returned ID with the model, effort, mode, and working directory. On follow-up, reuse them unless the user requests a change; omit the ID for unrelated work. Give the runner longer than AGY’s timeout. Use the answer as the subagent result and verify any edits in the parent session.

If the command is incompatible with your environment, adapt it to the available shell and JSON parser while preserving the model, effort, mode, and conversation ID. Tell the user what changed and why. Do not auto-update or overwrite a locally adapted skill; ask before making persistent changes.
