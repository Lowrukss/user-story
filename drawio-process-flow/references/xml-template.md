# XML Template — Expense Approval Process

Minimal working example. Copy, rename IDs, and extend. Do not generate boilerplate from memory.

The diagram shows: 2 lanes · Start Event · User Task · Service Task · Exclusive Gateway (XOR) · 2 Service Tasks · 2 End Events · 7 Sequence Flows (including 1 cross-lane flow).

---

## Rendered layout

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│  Expense Approval Process                                                       │
├────────────────┬────────────────────────────────────────────────────────────────┤
│                │  ○ ──────────────► [Submit Expense Report]                     │
│   Employee     │  start                task-submit                              │
│                │                               │ (cross-lane flow)              │
├────────────────┤                               ▼                                │
│                │               [Validate Expense] ──► ◇ Policy Met?             │
│ Finance System │                  task-validate      gw-policy                  │
│                │                                   Yes ▼       No ▼             │
│                │               [Process Reimburse] ──► ●   [Send Rejection] ──► ●│
│                │                task-reimburse    end-ok  task-reject   end-no  │
└────────────────┴────────────────────────────────────────────────────────────────┘
```

---

## Full XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mxGraphModel dx="1422" dy="762" grid="1" gridSize="10" guides="1" tooltips="1"
  connect="1" arrows="1" fold="1" page="1" pageScale="1"
  pageWidth="1169" pageHeight="827" math="0" shadow="0">
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />

    <!-- ═══════════════════════════════════════════════════════
         POOL
         - value = process name
         - width = total diagram width; height = 30 (header) + sum of lane heights
         - childLayout=stackLayout stacks lanes vertically automatically
         ═══════════════════════════════════════════════════════ -->
    <mxCell id="pool-expense-approval"
      value="Expense Approval Process"
      style="shape=pool;startSize=30;horizontal=1;childLayout=stackLayout;
             horizontalStack=0;resizeParent=1;resizeParentMax=0;collapsible=0;
             marginBottom=0;fillColor=#f5f5f5;strokeColor=#666666;
             fontColor=#333333;fontStyle=1;fontSize=12;"
      vertex="1" parent="1">
      <mxGeometry x="80" y="60" width="800" height="420" as="geometry"/>
    </mxCell>
    <!--
      Pool geometry breakdown:
        x=80, y=60        → position on canvas
        width=800         → total width (lanes inherit this)
        height=420        → 30 (header) + 150 (lane-employee) + 240 (lane-finance)
    -->

    <!-- ═══════════════════════════════════════════════════════
         LANES
         - parent = pool
         - y = cumulative offset from top of pool (first lane starts at y=30)
         - width = same as pool width
         - horizontal=0 → label column on left; startSize=30 → label column width
         ═══════════════════════════════════════════════════════ -->
    <mxCell id="lane-employee"
      value="Employee"
      style="swimlane;startSize=30;horizontal=0;fillColor=#ffffff;
             strokeColor=#666666;fontColor=#333333;fontStyle=0;fontSize=11;"
      vertex="1" parent="pool-expense-approval">
      <mxGeometry y="30" width="800" height="150" as="geometry"/>
    </mxCell>

    <mxCell id="lane-finance"
      value="Finance System"
      style="swimlane;startSize=30;horizontal=0;fillColor=#ffffff;
             strokeColor=#666666;fontColor=#333333;fontStyle=0;fontSize=11;"
      vertex="1" parent="pool-expense-approval">
      <mxGeometry y="180" width="800" height="240" as="geometry"/>
      <!--
        Lane heights:
          lane-employee: 150px — single row of elements (tasks centered at y=35)
          lane-finance:  240px — two rows (top row y=30, bottom row y=148)
        All element coordinates below are relative to their parent lane.
        x=0 in the lane = the left edge of the label column (30px wide).
        Place elements starting at x≥50 to clear the label.
      -->
    </mxCell>

    <!-- ═══════════════════════════════════════════════════════
         BPMN ELEMENTS
         All coordinates are relative to the parent lane.
         Vertical center of lane-employee (h=150): y_center = 75
           → task top: 75 - 40 = 35   (task h=80, half = 40)
           → event top: 75 - 18 = 57  (event h=36, half = 18)
         ═══════════════════════════════════════════════════════ -->

    <!-- START EVENT — None type (plain circle). Green. 36×36.
         Label below shape (verticalLabelPosition=bottom). Past-tense noun phrase. -->
    <mxCell id="start-expense-submitted"
      value="Expense&#xa;Submitted"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.ellipsePerimeter;
             symbol=general;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#d5e8d4;strokeColor=#82b366;
             fontColor=#333333;fontSize=10;
             verticalLabelPosition=bottom;verticalAlign=top;"
      vertex="1" parent="lane-employee">
      <mxGeometry x="60" y="57" width="36" height="36" as="geometry"/>
    </mxCell>

    <!-- USER TASK — Human-performed. Blue. 120×80. symbol=userTask (person icon). -->
    <mxCell id="task-submit-expense"
      value="Submit Expense&#xa;Report"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;
             symbol=userTask;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#dae8fc;strokeColor=#6c8ebf;
             fontColor=#333333;fontSize=10;"
      vertex="1" parent="lane-employee">
      <mxGeometry x="150" y="35" width="120" height="80" as="geometry"/>
    </mxCell>

    <!-- SERVICE TASK — Automated. Blue. 120×80. symbol=serviceTask (gear icon). -->
    <mxCell id="task-validate-expense"
      value="Validate Expense&#xa;Against Policy"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;
             symbol=serviceTask;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#dae8fc;strokeColor=#6c8ebf;
             fontColor=#333333;fontSize=10;"
      vertex="1" parent="lane-finance">
      <mxGeometry x="340" y="30" width="120" height="80" as="geometry"/>
    </mxCell>

    <!-- EXCLUSIVE GATEWAY (XOR) — One branch fires. Yellow. 46×46.
         Label = closed yes/no question. -->
    <mxCell id="gw-policy-met"
      value="Policy&#xa;Met?"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rhombusPerimeter;
             symbol=exclusiveGw;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#fff2cc;strokeColor=#d6b656;
             fontColor=#333333;fontSize=10;"
      vertex="1" parent="lane-finance">
      <mxGeometry x="520" y="47" width="46" height="46" as="geometry"/>
    </mxCell>

    <!-- SERVICE TASK — Happy path (top row). Reimbursement processed automatically. -->
    <mxCell id="task-process-reimbursement"
      value="Process&#xa;Reimbursement"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;
             symbol=serviceTask;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#dae8fc;strokeColor=#6c8ebf;
             fontColor=#333333;fontSize=10;"
      vertex="1" parent="lane-finance">
      <mxGeometry x="630" y="30" width="120" height="80" as="geometry"/>
    </mxCell>

    <!-- SERVICE TASK — Exception path (bottom row, y=148). Rejection notification sent. -->
    <mxCell id="task-send-rejection"
      value="Send Rejection&#xa;Notification"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.rectanglePerimeter;
             symbol=serviceTask;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#dae8fc;strokeColor=#6c8ebf;
             fontColor=#333333;fontSize=10;"
      vertex="1" parent="lane-finance">
      <mxGeometry x="520" y="148" width="120" height="80" as="geometry"/>
    </mxCell>

    <!-- END EVENTS — Terminate type (filled inner circle). Red. 36×36.
         Use a separate End Event for each distinct process outcome. -->
    <mxCell id="end-expense-reimbursed"
      value="Expense&#xa;Reimbursed"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.ellipsePerimeter;
             symbol=terminate;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#f8cecc;strokeColor=#b85450;
             fontColor=#333333;fontSize=10;
             verticalLabelPosition=bottom;verticalAlign=top;"
      vertex="1" parent="lane-finance">
      <mxGeometry x="764" y="47" width="36" height="36" as="geometry"/>
    </mxCell>

    <mxCell id="end-expense-rejected"
      value="Expense&#xa;Rejected"
      style="shape=mxgraph.bpmn.shape;perimeter=mxPerimeter.ellipsePerimeter;
             symbol=terminate;isLooping=0;isSequential=0;isCompensation=0;
             isCall=0;isAdHoc=0;fillColor=#f8cecc;strokeColor=#b85450;
             fontColor=#333333;fontSize=10;
             verticalLabelPosition=bottom;verticalAlign=top;"
      vertex="1" parent="lane-finance">
      <mxGeometry x="660" y="165" width="36" height="36" as="geometry"/>
    </mxCell>

    <!-- ═══════════════════════════════════════════════════════
         SEQUENCE FLOWS
         PARENT RULE:
           - Elements in the same lane  → parent = that lane
           - Elements in different lanes (same pool) → parent = pool
           - Elements in different pools (Message Flow) → parent = "1" (root)
         Label only conditional branches (gateway outgoing flows).
         ═══════════════════════════════════════════════════════ -->

    <!-- Within lane-employee: Start → Submit -->
    <mxCell id="flow-start-to-submit"
      value=""
      style="edgeStyle=orthogonalEdgeStyle;html=1;
             exitX=1;exitY=0.5;exitDx=0;exitDy=0;
             entryX=0;entryY=0.5;entryDx=0;entryDy=0;"
      edge="1" source="start-expense-submitted" target="task-submit-expense"
      parent="lane-employee">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Cross-lane: Submit (lane-employee) → Validate (lane-finance) → parent = pool -->
    <mxCell id="flow-submit-to-validate"
      value=""
      style="edgeStyle=orthogonalEdgeStyle;html=1;"
      edge="1" source="task-submit-expense" target="task-validate-expense"
      parent="pool-expense-approval">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Within lane-finance: Validate → Gateway -->
    <mxCell id="flow-validate-to-gw"
      value=""
      style="edgeStyle=orthogonalEdgeStyle;html=1;"
      edge="1" source="task-validate-expense" target="gw-policy-met"
      parent="lane-finance">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Within lane-finance: Gateway → Reimburse (Yes branch) — label required -->
    <mxCell id="flow-gw-yes"
      value="Yes"
      style="edgeStyle=orthogonalEdgeStyle;html=1;fontStyle=1;"
      edge="1" source="gw-policy-met" target="task-process-reimbursement"
      parent="lane-finance">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Within lane-finance: Gateway → Rejection (No branch) — label required -->
    <mxCell id="flow-gw-no"
      value="No"
      style="edgeStyle=orthogonalEdgeStyle;html=1;fontStyle=1;"
      edge="1" source="gw-policy-met" target="task-send-rejection"
      parent="lane-finance">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Within lane-finance: Reimburse → End (Approved) -->
    <mxCell id="flow-reimburse-to-end"
      value=""
      style="edgeStyle=orthogonalEdgeStyle;html=1;"
      edge="1" source="task-process-reimbursement" target="end-expense-reimbursed"
      parent="lane-finance">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Within lane-finance: Rejection → End (Rejected) -->
    <mxCell id="flow-rejection-to-end"
      value=""
      style="edgeStyle=orthogonalEdgeStyle;html=1;"
      edge="1" source="task-send-rejection" target="end-expense-rejected"
      parent="lane-finance">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

  </root>
</mxGraphModel>
```

---

## Extension Patterns

### Add a third lane
1. Increase pool `height` by the new lane's height.
2. Add a new `<mxCell>` with `style="swimlane;..."`, `parent="pool-expense-approval"`, and `y` = previous lane bottom.
3. Any cross-lane flows touching the new lane use `parent="pool-expense-approval"`.

### Add a second pool (external system / black-box participant)
1. Add a new `<mxCell>` with `style="shape=pool;..."`, `parent="1"`.
2. Connect with Message Flow edges (dashed): `parent="1"`, not a pool.
3. Black-box pools have no lanes and no internal elements.

### Add an Intermediate Catch Event (wait state)
Use the Intermediate Event style from `bpmn-conventions.md`. Place inline on a sequence flow path. Label with what triggers continuation: "Payment Confirmed", "Approval Received".

### Add a Parallel Gateway (AND split)
Use `symbol=parallelGw`. All outgoing flows fire simultaneously — do not label them. Always pair with a closing Parallel Gateway to merge paths before continuing.

### Add a boundary error event
Attach to a task as a child element. Set `parent="<task-id>"`. Use `symbol=error` style. Connect with a sequence flow to an exception handler path.
