---
description: Walkthrough - build a tiny to-do tool from an empty folder through spec, plan, build, test, review and ship, ending with a local trial.
---

# A new project

<span class="meta">Solo · six steps · about 30 minutes</span>

**Starting situation.** An empty, disposable folder with git initialized and the suite installed. You'll build a tiny to-do list for the terminal with tools already on your machine. Nothing gets published.

**Stopping point.** A teammate can run your tool locally with one command. No remote, no PR.

## 1. Spec: decide what "done" means

```prompt
I want to add a task from my terminal and see it tomorrow. Help me define the smallest useful version, then save what we agree as a spec.
```

The agent asks what counts as a task and what should survive a restart, then proposes acceptance examples. Agree on them and it saves the spec.

!!! success "Checkpoint"

    `docs/work/<yymmdd>-todo/spec.md` exists and has at least one example you could check by hand, such as "add two tasks in separate runs; a third run lists both in the order added."

## 2. Plan: choose one milestone you can try

```prompt
Plan one milestone I can try. Show me the command sequence that will prove it works.
```

For a change this small, the plan comes back in the chat. If the agent adds a Delivery section to the spec, it lists slices, not individual commands.

!!! success "Checkpoint"

    You can read the proof as three or four commands, for example two `add` runs and one `list`.

## 3. Build: get a candidate

```prompt
Build that milestone and bring it back ready to try.
```

The agent owns the intermediate decisions, tests and integration. It doesn't ask permission for routine technical choices.

!!! success "Checkpoint"

    The report names the revision, the checks that ran and a command to try. Run that command yourself.

## 4. Test: check it independently

```prompt
Independently exercise the saved-data behavior in a temporary directory. Show me what happened. Don't change the code.
```

!!! success "Checkpoint"

    The evidence covers separate processes, not one run that adds and lists. Anything the agent couldn't exercise is listed as unexercised, not passed.

## 5. Review: look for the way it fails

```prompt
Review the candidate against our spec. Which ordinary action could lose a task?
```

!!! success "Checkpoint"

    You get a finding grounded in the actual code, such as an interrupted write, or an account of what was checked and why nothing material turned up.

## 6. Ship: make it tryable

```prompt
Assess whether this revision is ready for a teammate to try locally. Give me the launch command.
```

The destination here is a local trial, so ship reports readiness and the command. It opens no PR and pushes nothing.

!!! info "Stop here"

    Hand the launch command to someone and watch them use it. Note what took more effort than you expected; that's the input for your next spec.
