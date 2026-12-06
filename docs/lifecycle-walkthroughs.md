# Three ways to use the lifecycle

The phase names below work as ordinary prompt text with the relevant skills installed. In a skill picker select the namespaced mascah-skills entry if a built-in shares its name. Use the same conversation as long as it is convenient. On another day the spec, candidate revision and check results give a new owner a place to start.

## Build something from an empty folder

Use a disposable folder. Build a tiny local to-do list with the tools already on your machine.

1. **Spec.** “I want to add a task from my terminal and see it tomorrow. Help me define the smallest useful version.” Decide what counts as a task and what you expect across restarts. Ask the agent to save the agreed behavior.
2. **Plan.** “Plan one milestone I can try. Show me the command sequence that will prove it works.” One possible milestone is adding two tasks in separate invocations and seeing both in insertion order in a third.
3. **Build.** “Build that milestone and bring it back ready to try.” The agent owns intermediate decisions, testing and integration. Try its example yourself.
4. **Test.** “Independently exercise the saved-data behavior in a temporary directory. Show me what happened.” Check whether the evidence covers separate processes.
5. **Review.** “Review the candidate against our spec. Which ordinary action could lose a task?” Expect a finding grounded in the actual code or an account of what was checked.
6. **Ship.** “Assess whether this revision is ready for a teammate to try locally. Give me the launch command.” The endpoint here is a usable local trial. Give feedback on what took more effort than expected.

## Change behavior in a codebase you inherited

Use a repository you can test locally, with an existing CLI, service or UI. Pick a repeated action that should produce one visible result. The worked prompt assumes a notifier.

1. **Spec.** “People see duplicates after reconnecting. Trace the notification from completion to display. Show me where two legitimate completions differ from replay of the same completion.” Check the example together. Record the agreed distinction in the change spec. Edit shared vocabulary only if the team adopts the definition.
2. **Plan.** “Find the smallest compatible change. Show how you will exercise replay, a second real completion, and recovery from restart.” The agent reads existing persisted data and considers rollout order where formats change.
3. **Build.** “Own this milestone through a reviewed branch. Come back if resolving a duplicate would suppress a legitimate user alert.” This is one authorization across the necessary phases. The owner may use independent workers under project policy.
4. **Test and review.** “Show me the user-visible notification count for all three cases and the material review findings for this revision.” If policy requires two harnesses, the owner identifies both results or the missing review.
5. **Ship.** “Assess this branch for rollout under our project's release rules.” Check the candidate, the recovery action and how to observe duplicate versus missing alerts. The team may separately authorize opening the PR, merging it or deploying it.

## Review a PR from a scheduled workspace

Start with a manual rehearsal on a local branch or a known PR. Use a scheduler and a Herdr workspace once the review result is useful on your phone.

1. Give the owner the base and head revisions, the originating request and a route back to the workspace. Prompt: “Review this revision against this request. Return findings here. Publishing and merging are outside this run.”
2. Ask the owner to produce a short result someone can read on a phone. Include which revision it inspected, what needs a decision, the recommendation and the evidence. If an independent review is required, retain its provenance and report missing coverage.
3. Replay the same input. A scheduler should reuse a completed result for the same repo, base, head and review policy, or reattach to a still-running attempt. Treat a changed head or base as new review input. Persist the result before sending a notification. Check both duplicate delivery and failure between those operations.
4. Once the rehearsal works, configure your usual scheduler to invoke the same review with the same authority. Have it alert on a decision or failure and keep routine results available in the workspace. Reconnect through Heeler. Can you decide what to do using that one result?
5. A later merge trigger can invoke **ship** when repository policy authorizes it. Give it the current candidate, destination, approvals and required checks. Move the head during rehearsal and confirm the old review cannot release the new candidate.

The scheduler, durable run identity, reattachment and notification delivery belong to the integration running this walkthrough. The skills supply the work and the evidence. Adopt or build a runner when the manual rehearsal exposes a concrete operational need.
