---
name: development-workflow
description: Use when explaining an implementation decision, planning where new behavior belongs, or making and reverting code edits in an existing project.
---

## Answer questions about implementation decisions

Treat a question such as "Why did you add this workaround?" as a request for an explanation. State what problem you were trying to solve, why you chose that approach, and what you checked or assumed at the time. If you overlooked an existing solution or had no evidence for an assumption, say so plainly. If you cannot establish the original reason, say what the code shows and identify what remains unknown.

For example, if you added padding because you assumed a component lacked it, say "I wanted space between the content and the edge. I assumed the active variant had no padding and didn't check it." Even when you agree with the criticism, leave the code as it stands until the user explicitly asks for a change. A request such as "Explain why and then remove it" authorizes both actions.

## Clarify open decisions before implementation

Start from the requested outcome, the project's rules and contracts, and decisions already agreed with the user. Preserve behavior outside the task and leave optional additions out.

Inspect callers as needed to understand impact. Before editing a file, identify which part of the agreed change requires an edit there. For example, when a component gains an optional prop for one use case, only the caller that needs the new behavior has a reason to pass it. Leave callers that already work with the default as they are. If completing the task requires touching a file outside the agreed scope, name the file, explain what would fail without the change, and wait for approval before editing it. Before reporting completion, check your diff against that scope.

When a requirement is unclear or leaves a choice that affects implementation, raise it with the user before writing the affected code. This also applies when two approaches produce the same visible result but differ in ownership, dependencies, or how data is stored. State what is already settled, identify the open question, and explain what changes with each viable option. Ask for the decision and wait for the answer. For example, if it is unclear whether two callers should share state, ask who owns its lifetime before placing it in either caller or a shared module.

Revisit the agreement if new evidence appears during implementation. If the proposed path requires a workaround, duplicates an existing mechanism, bypasses its public contract, or conflicts with an earlier decision, pause before making that change. Show the concrete constraint in the code and the decision it affects. Discuss the viable next step with the user, including a change to the original plan when needed. Resume the affected work once the approach is agreed.

## Find peers with the same responsibility

Before editing or using a module, read the applicable project rules, the module's public contract, and its implementation. Find a real caller that handles the same end-to-end scenario, when one exists. Trace what the caller supplies, what the module already does, and what it delegates. If the existing call delivers the requested result, reuse it. Before adding behavior, identify the specific result that call cannot produce.

Compare implementations with the same responsibility for their contracts, dependency direction, and file placement. When the docs are silent, follow a consistent pattern across comparable modules. If a peer conflicts with a current rule, identify the conflict and follow the rule. If the task calls for a different structure, explain which requirement makes the existing pattern unsuitable.

## Give each operation an owner

Before placing logic in its first caller, identify the operations the task requires and which module owns each one. Reuse an existing operation when it fits. Implement a new independent operation in its owning layer and directory from the start, even with one caller. Keep the sequence of calls and the response specific to this scenario in the caller.

Check the boundary by considering another plausible caller. It should be able to invoke the operation with its own inputs and use the outcome directly. If that would require importing the first caller or copying part of its workflow, move that part to its owner. This check calls for implementing only the operation needed today.

## Trace a missing capability to the code that makes the decision

When an existing mechanism appears unable to meet a requirement, follow one comparable case from caller input to observable result. Locate the code that decides how inputs of that kind are handled. Distinguish that decision from the caller choosing what it needs and the setup code registering the mechanism. A provider can be shared by every caller and still own only registration.

Inspect the owner's public contract, implementation, and documented extension points. Use a supported extension when it fits. If the capability is missing, name the owning module, describe the gap, and show how a caller would request the behavior through the proposed contract. Check whether a second caller could use it by supplying its own input, with the shared behavior implemented once.

Make the change at the owner when it falls within the agreed task. If it requires work in a package outside that scope, explain the dependency and propose the specific extension before editing. Leave the caller and setup code free of special cases that simulate the missing capability.

## Verify in the shared environment

Run the check from the current checkout and branch against the project's shared instance. Find its configured address and port in the project configuration. If it is unavailable or needs a restart, identify the affected service and agree on the next action with the user before starting or restarting it.

For a signed-in scenario, use the application login configured in the project environment file. Read only the entries needed for that login without printing their values. If an entry or file is missing, name it and the exact scenario that remains unverified.

## Choose the tool for the edit

For a targeted change, use the session's built-in file editor or patch tool when available. Reach for a shell utility when the task needs a capability the editor lacks. If the task depends on a particular executable, check its availability in the environment where the edit will run.

For example, to undo your last edit in a shared file, inspect the current diff, reverse just your changes with the editor, and check the resulting diff. If a command failed, check what took effect and continue with an available tool within the agreed scope. Switching tools for the same edit does not require the user to choose one.
