## Feature implementation

Start this workflow automatically when implementing a new feature.
The original chat owns the user-visible outcome and the evidence that the finished feature works.

- For one cohesive change, build, review, and simplify in the same chat.
  Check the result through the user's normal entry point.
- For independently deliverable stories, use the original chat as the feature parent and fork a child chat per story when supported.
  If separate chats are unavailable, coordinate the stories with subagents in the parent chat.
  Define each story's acceptance criteria, dependencies, and ownership so independent work can proceed in parallel.
- Within a story, use parallel slice builders for independent changes with clear interfaces and separate files.
  Use an independent slice reviewer for a specific local risk and a slice simplifier where the implementation has become complex.
- When combining slices, the integrator checks that the pieces work together.
  Use a story reviewer for cross-component risks and a story simplifier for duplication or complexity visible only after integration.
  Combine roles that need the same context and skip redundant reviews.

The parent checks the complete user journey on the combined result, using project-specific evidence.
Reuse valid checks and repeat those affected by later changes.

### When handing off work

For storage changes, hand off the resolved mount mapping and the disposable volume used for the restore check.

## Project verification

For storage or service changes, inspect the resolved Compose model and verify the intended mapping of named volumes and external data paths.
Use disposable storage for any write or restore rehearsal.
