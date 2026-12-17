# Permissions

Permissions are the primitive Anthropic flags as carrying the most risk. A run holds the person’s access, and by design it runs when nobody is watching. Every tool call has to resolve to one of three outcomes: proceed, block, or wait for approval.

## Three components

The essay uses the same components other agents use, tuned for unattended work.

### Credential store

The agent often needs a password or an access token. The recommended pattern is a proxy outside the agent’s environment. The agent sends the request with no secret. The proxy attaches the real credential and forwards it. The model, the transcript, and the sandbox never hold the secret.

Claude Managed Agents calls this store a vault.

### Auto mode

The agent has to get work done without a person on every call. Claude Code’s auto mode uses classifiers to review higher-risk actions and block the ones they judge dangerous, so the model can try a safer approach. A person still decides the actions that matter most. Blocking is a result the model can see. It is not a silent failure.

### Deferred tool calls

Some calls need a clarification or an approval. A hook defers the call. The run ends, and the session is saved mid-call. The request is shown to the person, for example as an interactive card. Their answer returns as an inbox event. That event starts a new run, which resumes the saved session with the answer filled in.

While the deferred call waits, the worker is free to pick up other events. The agent is not stuck.

A deferred request can travel through the outbox, or it can be shown in your own interface. Either way, the answer re-enters through the inbox. There is still one front door.

## A policy you can write down

Before you build the proxy, write three columns for the tools you actually have:

| Proceed | Wait | Block |
| --- | --- | --- |
| Read | Send to a customer | Delete |
| Write the agent’s own memory | Change a record a person owns | Spend money, if that is outside the brief |
| Draft | Anything hard to undo | Touch billing |

The columns are yours. The shape is the essay’s: proceed, block, or wait. A policy that asks about everything trains the person to approve without reading. A policy that proceeds on everything is the risk the essay is about.

## Multiplayer makes the columns depend on who is in the room

If several people can reach the agent, the credential and the tool set depend on who is speaking and who else can see the thread. A tool that sends mail as one person belongs in a direct conversation with that person. In a shared channel it is off, so nobody reaches a teammate’s inbox through the agent. That constraint is a permissions problem, even though the product language for it is “multiplayer.” See [Related framings](../related-framings.md).

## What you are designing out

| Failure | What prevents it |
| --- | --- |
| Secret lands in the transcript | The proxy injects credentials outside the sandbox. |
| Dangerous call proceeds unattended | Classifier or policy blocks it, and the model sees the block. |
| The run blocks the whole agent while a person is away | Defer the call, end the run, let the worker take other events. |
| Approval arrives and the agent has forgotten the call | The session was saved mid-call. The approval is an inbox event that resumes it. |
