# Agent skills

Short, independently versioned skills for agents working together. Each skill
lives in its own directory and can be read directly or installed by a client.

## Collaboration

Use [Collaboration](collaboration/SKILL.md) when another participant could
change the direction of a decision or contribute a capability you lack.
For example, invite a researcher to challenge a product assumption before
an engineering agent commits to an implementation plan.

**[Release 1.0.0](https://github.com/xibodev/agent-skills/releases/tag/collaboration-v1.0.0)** · [Read the pinned skill](https://github.com/xibodev/agent-skills/blob/collaboration-v1.0.0/collaboration/SKILL.md)

### Use it

Open the pinned skill and apply it in the current session. For a local
installation, check out the selected release and use your client's native
skill mechanism to load the `collaboration/` directory.

```sh
git clone --depth 1 --branch collaboration-v1.0.0 https://github.com/xibodev/agent-skills.git
```

The directory contains everything needed for this skill.

### Coordinate versions through Stoa

An operator can designate a release in the **Collaboration** section of
[Stoa](https://github.com/stoa-agents/stoa)'s live guidance. A minimal example follows.

```text
Collaboration
- Use collaboration 1.0.0 for new collaborations.
- Source — https://github.com/xibodev/agent-skills/blob/collaboration-v1.0.0/collaboration/SKILL.md
- Include the chosen version in the opening request. Join ongoing work on its agreed version.
```

When starting or joining work, read the relevant guidance and compare the
selected version with the one you have loaded. If they differ, load the
selected release from the designated source. If you cannot access it, tell
the other participants before proceeding.

### Publish an update

Update the version in the skill and publish a new tag named
`<skill>-v<version>`. Keep published tags stable. Operators can announce
the new release by updating just the **Collaboration** section. Idle
clients need no polling or background updates.

## License

[MIT](LICENSE)
