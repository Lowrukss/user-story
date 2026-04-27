---
name: drawio-process-flow
description: |
  Use this skill to create, extend, or modify Draw.io process flow diagrams as .drawio XML files.
  Trigger when the user says "create a process flow", "draw a BPMN diagram", "map this process",
  "make a swimlane diagram", "create a flowchart in draw.io", "diagram this workflow",
  "export as .drawio", "create a .drawio file", or describes a business process and wants it visualized.
  Also trigger when the user pastes existing .drawio XML and asks to modify or extend it.
  Also trigger for "add a lane", "add a gateway", "show the happy path", "show the exception path".
---

## Dependencies

- None — generates raw Draw.io XML (`.drawio` format). No packages required.
- Output is saved as `<filename>.drawio` and opened directly in Draw.io Desktop or diagrams.net.

## Workflow

Follow these steps in order:

**1. Extract BPMN elements from the user's description**

| What they describe | BPMN element |
|---|---|
| Actor, department, person, role | → Lane inside a Pool |
| External system or organisation | → Separate Pool (with Message Flow) |
| Action performed by a human | → User Task |
| Automated/system action | → Service Task |
| Manual offline step | → Manual Task |
| Script or batch job | → Script Task |
| Process begins | → Start Event |
| Process ends (success or failure) | → End Event (Terminate) |
| Condition / decision | → Exclusive Gateway (XOR) |
| Parallel split | → Parallel Gateway (AND) |
| Wait for external trigger | → Intermediate Catch Event |

**2. Plan the layout before writing XML**

- List each pool and its lanes.
- List each element, its lane, and an estimated x/y position.
- Identify which sequence flows are cross-lane (these need the pool as parent, not the lane).
- Confirm: every path from a Start Event reaches an End Event.

**3. Assign IDs**

Use descriptive kebab-case IDs — never `id="4"`. Examples:
- `pool-order-process`, `lane-customer`, `lane-system`
- `start-order-received`, `task-validate-order`, `gw-order-valid`, `end-order-complete`
- `flow-start-to-validate`, `flow-gw-yes`, `flow-gw-no`

**4. Write the XML**

- Read `references/xml-template.md` — use it as the base, copy and extend; do not generate XML from memory.
- Read `references/bpmn-conventions.md` — apply correct style strings, colors, sizes, and naming rules.
- Output as a fenced code block labelled with the filename:

````
```xml
<!-- filename: order-process.drawio -->
...
```
````

**5. Validate before delivering**

Check each of these:
- [ ] Every element has a unique `id`
- [ ] Every Start Event connects forward; every End Event has an incoming flow
- [ ] Cross-lane flows have `parent="<pool-id>"` (not the lane)
- [ ] Gateway branches each have a label ("Yes" / "No", or a condition phrase)
- [ ] No orphaned elements (elements not connected to the flow)
- [ ] Task labels follow `[Verb] [Object]` convention
- [ ] Event labels are past-tense or trigger-noun

## References

- `references/bpmn-conventions.md` — Read for every diagram: element types, style strings, color palette, sizes, BPMN naming rules.
- `references/xml-template.md` — Read as the starting template. Extend this; do not generate boilerplate XML from scratch.
