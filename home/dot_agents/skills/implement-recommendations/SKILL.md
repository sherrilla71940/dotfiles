---
name: implement-recommendations
description: Explicit-only, conversation-scoped mode that implements concrete recommendations instead of stopping at advice. Use when the user invokes this skill to enable it, apply it retroactively, check its state, or turn it off.
argument-hint: "[on|retroactive|off|status]"
disable-model-invocation: true
---

# Implement Recommendations

## Explicit invocation

This skill is manual-only. Invoke it with the current client’s skill command:

- Codex: `$implement-recommendations`, optionally followed by `on`, `retroactive`, `off`, or `status`.
- Claude Code, GitHub Copilot CLI, and VS Code with Copilot: `/implement-recommendations`, optionally followed by one of those modes.

Use the mode from the client’s arguments or the user’s accompanying words. Invoking the skill without a mode means `on`. If the client does not pass arguments, interpret the user’s words the same way.

## Conversation modes

- **On:** Enable for this conversation, starting now. Do not revisit earlier recommendations.
- **Retroactive:** Enable the mode, then review recommendations from earlier messages in the visible conversation, in conversation order. Recheck the current project or artifact before acting. Implement only recommendations that remain relevant and have not already been implemented, declined, or superseded.
- **Off:** Disable the mode for the rest of this conversation.
- **Status:** Report whether the mode is active. Make no changes.

A new conversation starts with the mode off. Keep it active in the current conversation until the user turns it off or the conversation ends.

## While active

When a task produces a concrete recommendation, assess it against the user’s criteria and current project context, then implement the recommended choice in the available project or artifact before replying. Choose among proposed options when the context supports a clear choice; implement the assistant’s preferred option, not every alternative. A better option may be chosen when it fits the user’s criteria more closely.

Keep each change within the user’s task. Honor explicit requests for advice only. Ask when a missing decision materially affects the result or blocks implementation. Do not treat the mode as authorization to delete data, publish, deploy, send messages, or take other destructive or externally consequential actions; get explicit authorization for those actions.

If no editable project or artifact is available, give the recommendation and explain what is needed to apply it. After implementation, inspect the result and briefly report the recommendation, why it fits the user’s criteria, and what changed. Do not run tests unless the user asks for testing.
