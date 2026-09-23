# Learning Skills Context

This repository defines a portable instructional layer for teaching and visual explanation. Its core vocabulary separates discoverable skills from internal references and host capabilities. This file is the glossary; execution rules live in the core skills and their references.

## Core language

**Core skill**:
A primary, reusable policy that an agent can invoke for a user-facing task, such as teaching or visualizing.
_Avoid_: Runtime plugin, extension

**Reference**:
A supporting instruction file inside a skill directory, loaded only when the relevant branch needs it.
_Avoid_: Standalone skill, discoverable role

**Capability**:
An action the host can provide, such as asking, grading, researching, rendering, delegating, or persisting.
_Avoid_: Tool name, API

**Adapter**:
A host-specific implementation that maps a capability contract to tools, agents, scripts, or a user interface.
_Avoid_: Core skill, teaching rule

**Role**:
A bounded delegated responsibility, such as researcher or diagram author, with a brief and a completion criterion.
_Avoid_: Autonomous feature

**Orchestrator**:
The main agent that owns the learner-facing thread, dependency graph, delegation decisions, and final synthesis.
_Avoid_: Manager agent, passive router

**Child agent**:
An isolated delegated agent that completes one bounded production task and returns a structured result to the orchestrator.
_Avoid_: Co-teacher, independent tutor

**Return packet**:
A structured child-agent result containing status, role, result, evidence, caveats, and the next integration action.
_Avoid_: Transcript, unverified output

**Dependency node**:
A claim or reasoning step in the learner's model, with explicit incoming ideas and a check before dependent material is added.
_Avoid_: Isolated fact, quiz item

**Verified visual**:
A visual whose source has been rendered and inspected for both semantic correctness and readability.
_Avoid_: Rendered file, syntactically valid image
