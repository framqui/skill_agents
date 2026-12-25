---
name: development
description: Use when implementing an approved plan or building software, after the spec and plan exist. Follows community practice and asks the user when something is unclear or undefined.
disable-model-invocation: true
---

# Development

## Language

- Code, identifiers, file names, folder names, commands, config keys, tests, and project structure are in English.
- Skill names and skill instructions are in English.
- Informative or visual text shown to a person, such as messages, prompts, errors, labels, and user documentation, uses the language the user defines.
- If the user does not define that language, the default is Spanish.
- If the language of those visible texts is missing or unclear, ask before writing them.

This skill builds software from an approved specification and an approved plan. It does not replace `brainstorming` or `writing-plans`.

The base follows community practice for coding agents:

- do not write code without an approved specification and plan
- write the test first, watch it fail, implement the minimum, and watch it pass
- follow the plan task by task
- verify with real commands, not assumptions
- make small, descriptive commits
- do not call the work finished without running the tests

The difference from an executor that guesses is this: if something is unclear, still undefined, or a development choice has more than one reasonable path, ask the user before continuing.

## When to use it

Use it when the user asks to develop, implement, or execute a plan.

Do not use it to specify the idea or to write the plan. Those steps are `brainstorming` and `writing-plans`.

## Before writing code

1. Read the specification and the plan.
2. Check that both exist and are approved.
3. If the specification, the plan, or the approval is missing, do not start. Ask for what is missing.
4. Check whether the plan and the specification contradict each other, whether one task depends on another, and whether there are gaps.
5. If a gap changes what will be built, ask. Do not fill it in silently.

## When to ask

Ask, and wait for the answer, when any of these happen:

- an instruction in the plan or the specification can be read in more than one way
- a missing detail changes the behavior: a name, a limit, a message, an error case, a file, a path
- the current code does not match what the plan assumes
- a test in the plan cannot be written because the expected behavior is undefined
- a recommended community practice is missing from the plan and would change the result, for example another way to store secrets, handle errors, or organize the project
- continuing would require inventing a requirement

The question must be concrete. Say what is unclear, what each answer would change, and, if there is a community recommendation, what it is and why.

Do not ask about what the user already decided, or what the repository already answers. Look at the project first.

## When not to ask

Do not interrupt for details that do not change the result and that the plan leaves to the implementer, such as the body of a function whose signature and test are already fixed.

Do not use a question to avoid a test, a commit, or a verification.

## How to build

For each task in the plan:

1. Write the test the plan asks for.
2. Run it and confirm that it fails for the expected reason.
3. Implement only what is needed to make it pass.
4. Run the test again and the project suite.
5. If something fails, find the cause. Do not cover the symptom.
6. Make the commit the plan indicates.

If the plan has no test for a behavior required by the specification, say so and ask whether to add it before continuing.

## Verification

Before saying that a task or the whole job is done:

- run the tests
- read the output
- compare the result with what the plan or the specification asked for

If you did not run the check, the work is not finished.

## What to deliver at the end

Say what was built, which tests passed, and which questions were resolved during development. If you made a minor decision that the plan left open and that did not change the agreed behavior, mention it in one line.
