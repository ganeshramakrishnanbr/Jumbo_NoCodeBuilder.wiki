Welcome to the Jumbo_NoCodeBuilder wiki!
# Tutorial: Jumbo_NoCodeBuilder

This project, `Jumbo_NoCodeBuilder`, is a tool for *visually designing forms* without writing code.
Users can **drag and drop** various **building blocks (Controls)** onto a canvas, **customize** their settings in a **Properties Panel**, and instantly **preview** the final form's appearance and behavior on different devices.
The **Questionnaire** abstraction serves as the central data structure holding the entire form definition, managed by a dedicated **Context**. Special **Container Controls** like Tabs and Accordions help organize complex layouts.


## Visual Overview

```mermaid
flowchart TD
    A0["Questionnaire
"]
    A1["Control
"]
    A2["ControlType
"]
    A3["QuestionnaireContext
"]
    A4["Drag and Drop System
"]
    A5["Properties Panel
"]
    A6["Preview Tab
"]
    A7["Container Controls
"]
    A3 -- "Manages state of" --> A0
    A3 -- "Manages" --> A1
    A1 -- "Is of type" --> A2
    A4 -- "Manipulates" --> A1
    A4 -- "Updates state via" --> A3
    A4 -- "Uses to create" --> A2
    A5 -- "Configures" --> A1
    A5 -- "Reads/Updates state via" --> A3
    A5 -- "Renders based on" --> A2
    A6 -- "Displays" --> A0
    A6 -- "Renders" --> A1
    A7 -- "Holds" --> A1
```

## Chapters

1. [ControlType
](01_controltype_.md)
2. [Control
](02_control_.md)
3. [Questionnaire
](03_questionnaire_.md)
4. [QuestionnaireContext
](04_questionnairecontext_.md)
5. [Drag and Drop System
](05_drag_and_drop_system_.md)
6. [Properties Panel
](06_properties_panel_.md)
7. [Container Controls
](07_container_controls_.md)
8. [Preview Tab
](08_preview_tab_.md)