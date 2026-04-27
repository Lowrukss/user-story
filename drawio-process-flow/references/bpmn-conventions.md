# BPMN Conventions for Draw.io

---

## Color Palette

Standard Draw.io BPMN colors. Apply consistently — color is the primary visual cue for element type.

| Element | Fill | Stroke | Font |
|---|---|---|---|
| Start Event | `#d5e8d4` | `#82b366` | `#333333` |
| End Event | `#f8cecc` | `#b85450` | `#333333` |
| Intermediate Event | `#fff2cc` | `#d6b656` | `#333333` |
| Task (all types) | `#dae8fc` | `#6c8ebf` | `#333333` |
| Gateway (all types) | `#fff2cc` | `#d6b656` | `#333333` |
| Pool header | `#f5f5f5` | `#666666` | `#333333` |
| Lane | `#ffffff` | `#666666` | `#333333` |
| Data Object / Store | `#f5f5f5` | `#666666` | `#333333` |
| Annotation | `#ffffff` | `#000000` | `#000000` |

---

## Standard Sizes

| Element | Width | Height |
|---|---|---|
| Task (all types) | 120 | 80 |
| Start / End Event | 36 | 36 |
| Intermediate Event | 36 | 36 |
| Exclusive / Parallel / Inclusive Gateway | 46 | 46 |
| Pool header (`startSize`) | — | 30 |
| Lane label (`startSize`) | 30 | — |

Minimum lane height: 120px. Add 90px per additional row of elements within the same lane.

---

## Element Style Strings

Copy these exactly. Swap `fillColor`, `strokeColor`, and `symbol` as needed.

### Pool
```
shape=pool;startSize=30;horizontal=1;childLayout=stackLayout;horizontalStack=0;
resizeParent=1;resizeParentMax=0;collapsible=0;marginBottom=0;
fillColor=#f5f5f5;strokeColor=#666666;fontColor=#333333;fontStyle=1;fontSize=12;
```
- `horizontal=1` → process flows left-to-right; lanes stack vertically.
- `fontStyle=1` → bold pool label.

### Lane
```
swimlane;startSize=30;horizontal=0;
fillColor=#ffffff;strokeColor=#666666;fontColor=#333333;fontStyle=0;fontSize=11;
```
- `horizontal=0` → lane label rendered vertically on the left side.

### Start Event (None — default process trigger)
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.ellipsePerimeter;symbol=general;
isLooping=0;isSequential=0;isCompensation=0;isCall=0;isAdHoc=0;
fillColor=#d5e8d4;strokeColor=#82b366;fontColor=#333333;fontSize=10;
verticalLabelPosition=bottom;verticalAlign=top;
```

### Start Event (Message — triggered by incoming message)
Replace `symbol=general` with `symbol=message`.

### Start Event (Timer — triggered on schedule)
Replace `symbol=general` with `symbol=timer`.

### End Event (Terminate — default process end)
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.ellipsePerimeter;symbol=terminate;
isLooping=0;isSequential=0;isCompensation=0;isCall=0;isAdHoc=0;
fillColor=#f8cecc;strokeColor=#b85450;fontColor=#333333;fontSize=10;
verticalLabelPosition=bottom;verticalAlign=top;
```

### End Event (Error — process failure)
Replace `symbol=terminate` with `symbol=error`.

### Intermediate Event (Catch — wait for trigger mid-process)
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.ellipsePerimeter;symbol=general;
isLooping=0;isSequential=0;isCompensation=0;isCall=0;isAdHoc=0;
fillColor=#fff2cc;strokeColor=#d6b656;fontColor=#333333;fontSize=10;
verticalLabelPosition=bottom;verticalAlign=top;
```

### User Task (human-performed step)
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;symbol=userTask;
isLooping=0;isSequential=0;isCompensation=0;isCall=0;isAdHoc=0;
fillColor=#dae8fc;strokeColor=#6c8ebf;fontColor=#333333;fontSize=10;
```

### Service Task (automated/system action)
Replace `symbol=userTask` with `symbol=serviceTask`.

### Manual Task (offline, no system support)
Replace `symbol=userTask` with `symbol=manualTask`.

### Script Task (batch job or script execution)
Replace `symbol=userTask` with `symbol=scriptTask`.

### Send Task (sends a message to another participant)
Replace `symbol=userTask` with `symbol=sendTask`.

### Receive Task (waits for a message)
Replace `symbol=userTask` with `symbol=receiveTask`.

### Exclusive Gateway — XOR (one path fires)
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rhombusPerimeter;symbol=exclusiveGw;
isLooping=0;isSequential=0;isCompensation=0;isCall=0;isAdHoc=0;
fillColor=#fff2cc;strokeColor=#d6b656;fontColor=#333333;fontSize=10;
```

### Parallel Gateway — AND (all paths fire simultaneously)
Replace `symbol=exclusiveGw` with `symbol=parallelGw`.

### Inclusive Gateway — OR (one or more paths fire)
Replace `symbol=exclusiveGw` with `symbol=inclusiveGw`.

### Sequence Flow (normal)
```
edgeStyle=orthogonalEdgeStyle;html=1;
exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;
```
- Omit exit/entry pins when Draw.io should auto-route (simpler XML, same visual result).

### Sequence Flow (conditional branch label — "Yes" / "No" / condition phrase)
Same style, set `value="Yes"` or `value="Approved"`. Add `fontStyle=1` for bold.

### Message Flow (between separate pools)
```
dashed=1;endArrow=open;endFill=0;edgeStyle=orthogonalEdgeStyle;html=1;
fillColor=#f5f5f5;strokeColor=#666666;
```
Parent must be `"1"` (root), never a pool or lane.

### Data Object
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;symbol=dataObject;
fillColor=#f5f5f5;strokeColor=#666666;fontColor=#333333;fontSize=10;
```

### Data Store (database)
```
shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;symbol=dataStore;
fillColor=#f5f5f5;strokeColor=#666666;fontColor=#333333;fontSize=10;
```

---

## Parent Rules for Edges

This is the most common source of rendering errors.

| Flow type | Source parent | Target parent | Edge parent |
|---|---|---|---|
| Within same lane | lane | lane | **that lane** |
| Between lanes in same pool | lane | different lane | **the pool** |
| Between pools (Message Flow) | pool | different pool | **root (`"1"`)** |

---

## BPMN Naming Conventions

### Tasks — `[Verb] + [Object]`
- Verb: imperative, active voice — Submit, Validate, Send, Process, Notify, Generate, Approve
- Object: business noun — Expense Report, Order, Policy, Invoice, Notification
- Examples: "Submit Expense Report", "Validate Against Policy", "Send Rejection Notice"
- Avoid: "Do checking", "Handle stuff", "Process" (no object)

### Events — past tense noun phrase (what happened) or trigger noun
- Start: "Order Received", "Timer Elapsed", "Payment Confirmed", "Form Submitted"
- End: "Order Fulfilled", "Request Rejected", "Process Terminated", "Error Raised"
- Avoid: "Start", "End", "Begin Process"

### Gateways — closed yes/no question or condition
- "Policy Met?", "Credit Check Passed?", "Order Amount > €1,000?", "Approval Required?"
- Avoid: "Decision", "Check", "Gateway 1"

### Pools — `[Domain] Process` or `[Domain] Workflow`
- "Expense Approval Process", "Order Fulfillment Workflow", "Customer Onboarding Process"

### Lanes — actor or system noun (no verb)
- "Customer", "Finance System", "ERP", "Approving Manager", "Payment Gateway"

### Sequence Flow labels
- Only label **conditional branches** from gateways.
- Use: "Yes" / "No", "Approved" / "Rejected", condition expression (e.g., "Amount < €500")
- Leave non-conditional flows unlabelled (`value=""`).

### Message Flow labels
- Label with the message noun: "Approval Request", "Rejection Notice", "Invoice", "Confirmation"

---

## Layout Principles

1. **Left to right** — process flows left-to-right. Time increases to the right.
2. **Happy path on top** — the primary (success) path runs through the uppermost row of elements. Exceptions branch downward.
3. **One actor per lane** — do not mix responsibilities in a single lane.
4. **Gateway immediately before branch** — place the gateway as close as possible to where the paths diverge, not earlier.
5. **Merge gateways** — when parallel or inclusive paths rejoin, add a matching closing gateway.
6. **Separate End Events per path** — do not route multiple paths into one End Event unless they are truly equivalent outcomes.
7. **Horizontal spacing** — leave ~40px between elements horizontally. Start events at x≈60 from lane left edge (after 30px label).
8. **Vertical centering** — center elements vertically within their lane. For 150px lane: center = 75; task y = 75 − 40 = 35.
