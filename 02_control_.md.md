# Chapter 2: Control

Welcome back to the tutorial for `Jumbo_NoCodeBuilder`! In the previous chapter, [ControlType](01_controltype_.md), we learned about the different *kinds* of building blocks we have – like "Text Box" or "Checkbox". This was like knowing you have different types of bricks or windows when building a house.

Now, let's look at the building blocks themselves – the actual bricks and windows that you put together. In our builder, these individual blocks are called **Controls**.

### What is a Control?

Think about those different types of building blocks we discussed (`ControlType`). When you actually put a brick in your wall, that specific brick is an *instance* of the "Brick" `ControlType`. It has its own position in the wall, its own color (maybe slightly different from others), and perhaps even a unique serial number if you were tracking them!

In `Jumbo_NoCodeBuilder`, when you drag a "Text Box" from the sidebar (the Control Palette) onto your form, you're creating a new **Control**. This `Control` is an *instance* of the `ControlType.TextBox`.

Each `Control` you add to your form is a single, independent building block. It represents one specific part of your form, like:

*   A single line where someone types their name.
*   A single checkbox for agreeing to terms.
*   A specific section of an Accordion that holds other controls.
*   A specific tab within a Tab control.

Every `Control` has its own unique identity and settings, which are called its **properties**.

### Solving a Use Case: Selecting and Configuring a Control

Let's consider a common task: You've dragged a Text Box onto your form, and now you want to change its label (the text next to it) from "New Text Box" to "Your Full Name".

How does the builder know *which* Text Box you want to configure? How does it know what properties (like 'label', 'required', 'placeholder') this specific Text Box has?

It uses the **Control** concept! When you click on that specific Text Box on the canvas, the system identifies that particular `Control` object. Then, it looks at the **properties** stored within *that specific Control object* to show you the right options in the Properties Panel.

### Key Concepts of a Control

Every `Control` in the `Jumbo_NoCodeBuilder` is represented by an object with several important pieces of information (properties):

1.  **`id`**: Every `Control` needs a unique identifier. Why? Because you might have multiple Text Boxes on your form (e.g., one for "First Name" and one for "Last Name"). The `id` is like a unique serial number that lets the builder tell them apart. When you click on a control, the system uses this `id` to know exactly which one you mean.
2.  **`type`**: This tells us *what kind* of control it is. As we learned in Chapter 1, [ControlType](01_controltype_.md), this property will hold a value like `ControlType.TextBox` or `ControlType.Checkbox`. This is crucial because different types of controls behave differently and have different specific properties.
3.  **`label`**: This is usually the text displayed next to the control on the form (like "Your Name:" or "Quantity:"). You can typically change this in the Properties Panel.
4.  **`required`**: A simple setting (true or false) that indicates if the user *must* fill out or interact with this control before submitting the form.
5.  **`visible`**: Another simple setting (true or false) to show or hide the control based on conditions (though conditions are a later topic, the property exists on the `Control` itself).
6.  **`enabled`**: (true or false) Determines if the user can interact with the control or if it's greyed out/disabled.
7.  **`properties`**: This is a flexible area where type-specific settings are stored. For example, a Text Box might store `placeholder` text here, a Dropdown might store its list of `options`, or an Address control might store details about its sub-fields.
8.  **`children`**: Some controls are designed to hold *other* controls inside them (like Tabs, Accordions, or Column Layouts). If a `Control` has `children`, this property would be a list of the `Control` objects contained within it. (We'll cover these "Container Controls" in [Container Controls](07_container_controls_.md)).
9.  **`parent`**: If a control is inside another container control (like a tab or an accordion section), this property might store the `id` of its parent container. (Also related to [Container Controls](07_container_controls_.md)).

### How it Works: Selecting a Control

Let's trace the steps when you click on a control (like that Text Box) on the Design Canvas:

```mermaid
sequenceDiagram
    Participant U as User
    Participant DC as DesignCanvas
    Participant CC as CanvasControl Component
    Participant QC as QuestionnaireContext
    Participant PP as PropertiesPanel

    U->>DC: Clicks on a Text Box
    DC->>CC: Click event reaches the specific CanvasControl component for that Text Box
    CC->>QC: Calls setSelectedControlId(textBoxControl.id)
    Note over QC: Updates which Control ID is currently selected
    QC->>PP: PropertiesPanel component sees the selectedControlId change
    PP->>QC: PropertiesPanel gets the full Control object using the ID
    Note over PP: Now PropertiesPanel has the Text Box Control object with all its properties (label, type, required, properties, etc.)
    PP->>PP: PropertiesPanel reads the Control's properties
    PP->>U: PropertiesPanel displays input fields to edit the Text Box's properties
```

When you click on a control, the visual representation (the `CanvasControl` component in the code) sends its unique `id` to the central state manager (`QuestionnaireContext`). The `PropertiesPanel` is watching this state. When it sees a new `id` is selected, it fetches the corresponding `Control` object from the list of all controls in the questionnaire. It then uses the properties *of that specific `Control` object* to populate the form fields you see in the panel.

### Looking at the Code

Let's see how these properties appear in the code.

First, the definition of a `Control` object is found in the `types` file:

```typescript
// --- File: src/types/index.ts ---
export interface Control {
  id: string; // Unique identifier for this specific control
  type: ControlType; // What kind of control is it? (e.g., ControlType.TextBox)
  label?: string; // The display text (optional)
  required?: boolean; // Is it mandatory? (optional, defaults usually to false)
  visible?: boolean; // Is it currently visible? (optional)
  enabled?: boolean; // Can the user interact with it? (optional)
  styles?: Record<string, string>; // Visual styles (optional, advanced)
  properties?: Record<string, any>; // Container for type-specific settings (optional)
  children?: Control[]; // Other controls nested inside this one (optional, for containers)
  parent?: string; // ID of the control that contains this one (optional)
  // ... other less common properties ...
}

// ControlType enum is defined above this interface in the actual file
export enum ControlType {
  Tab = "tab", // Container control
  TextBox = "textBox", // Basic input control
  Checkbox = "checkbox", // Basic input control
  // ... many other types ...
}

// ... other interfaces (like TabControl, AccordionControl which extend Control) ...
```

This `Control` interface is like a blueprint for every building block object we create. It ensures that every control instance will have at least an `id` and a `type`, and *may* have the other properties.

Now, let's look at how a `CanvasControl` component receives and uses the `Control` object:

```typescript
// --- File: src/components/designer/canvas/CanvasControl.tsx ---
import React from 'react';
import { useQuestionnaire } from '../../../contexts/QuestionnaireContext';
import { Control, ControlType } from '../../../types'; // Import Control type

interface CanvasControlProps {
  control: Control; // <--- Each instance gets its specific Control object here!
}

const CanvasControl: React.FC<CanvasControlProps> = ({ control }) => {
  // Get functions and state from context
  const { updateControl, deleteControl, selectedControlId, setSelectedControlId } = useQuestionnaire();

  // Function called when the control is clicked in the canvas
  const handleClick = (e: React.MouseEvent) => {
    e.stopPropagation();
    setSelectedControlId(control.id); // <--- Tell the system this Control's ID is selected
  };

  const handleDelete = (e: React.MouseEvent) => {
    e.stopPropagation();
    // Use the control's type and id in the confirmation message
    if (confirm(`Are you sure you want to delete this ${control.type}?`)) {
      deleteControl(control.id); // <--- Delete this specific Control by its ID
    }
  };

  // ... other drag/drop handlers and rendering logic ...

  return (
    // The main div for the control in the canvas
    <div
      className={`border rounded-lg p-4 bg-white shadow-sm hover:shadow transition-all duration-200 relative
        ${selectedControlId === control.id ? 'ring-2 ring-blue-500' : ''}`} // Highlight if this control's ID matches the selected ID
      onClick={handleClick} // Call handleClick when this control is clicked
    >
      {/* Display the control's label */}
      <div className="flex items-center justify-between mb-3">
        <h3 className="font-medium text-gray-900">{control.label || control.type}</h3> {/* Show label or type */}
        {/* Delete button uses the control's ID for confirmation */}
         <button
            // ... classes ...
            title="Delete"
            onClick={handleDelete}
          >
           {/* ... Trash2 icon ... */}
          </button>
      </div>

      {/* Display the control's type */}
      <div className="text-sm text-gray-500 mb-3">Type: {control.type}</div>

      {/* ... Rendering logic for specific control types (TextBox, Tab, etc.) ... */}
      {/* This logic checks control.type and uses other properties like control.properties */}
      {/* Example: if (control.type === ControlType.Tab) renderTabControl(control as TabControl) */}

    </div>
  );
};
// ... export ...
```

The `CanvasControl` component is given a specific `control` object as a prop. This object contains all the details for *that particular instance* of a control. When you click it, `handleClick` tells the system the `id` of *this* `control`. The component also uses `control.label` to show the correct label and `control.type` for display and confirmation messages.

Finally, in the `PropertiesPanel.tsx`, we saw in Chapter 1 how it uses the `selectedControlId` to find the correct `Control` object and then uses its `type` to decide which specific property fields to show. It also uses the `properties` field to get/set the type-specific values.

```typescript
// --- File: src/components/designer/properties/PropertiesPanel.tsx ---
import React from 'react';
import { useQuestionnaire } from '../../../contexts/QuestionnaireContext';
import { Control, ControlType } from '../../../types'; // Import Control type

const PropertiesPanel: React.FC = () => {
  const { questionnaire, updateControl, selectedControlId } = useQuestionnaire();

  const renderPropertiesForm = () => {
    // Find the *specific* Control object that is currently selected
    const selectedControl = questionnaire.controls.find(c => c.id === selectedControlId);

    if (!selectedControl) {
      return (/* ... message ... */);
    }

    // Now we have the 'selectedControl' object (e.g., the Text Box Control you clicked)
    // We can access its properties:
    console.log("Selected Control ID:", selectedControl.id);
    console.log("Selected Control Type:", selectedControl.type);
    console.log("Selected Control Label:", selectedControl.label);
    console.log("Selected Control Required:", selectedControl.required);
    console.log("Selected Control Properties:", selectedControl.properties);

    // The panel uses the 'type' and 'properties' to render the correct form fields:
    return (
      <div className="space-y-6">
        {/* Always show basic properties like Label and Required */}
        {/* It reads selectedControl.label and selectedControl.required */}
        {/* When you type, it calls updateControl(selectedControl.id, { label: newValue }) */}
        {/* ... CommonProperties component handles this ... */}

        {/* Conditionally show specific properties based on the Control's type */}
        {selectedControl.type === ControlType.TextBox && (
          // This component reads selectedControl.properties.placeholder
          // and calls updateControl(selectedControl.id, { properties: { ...selectedControl.properties, placeholder: newValue } })
          <TextBoxProperties control={selectedControl} onChange={updateControl} />
        )}

        {selectedControl.type === ControlType.Checkbox && (
           // This component reads selectedControl.properties.options
           // and calls updateControl for changes
          <CheckboxProperties control={selectedControl} onChange={updateControl} />
        )}

        {/* ... other type-specific property components ... */}
      </div>
    );
  };

  // ... render the panel ...
};
// ... export ...
```

This code shows how the `PropertiesPanel` retrieves the specific `Control` object based on the `selectedControlId`. It then uses the properties of *that* object (`selectedControl.type`, `selectedControl.label`, `selectedControl.properties`, etc.) to display the correct configuration options. When you change a value in the Properties Panel, the `updateControl` function is called with the `id` of the `selectedControl` and the new property value, updating that specific `Control` object in the system's state.

### Control Properties in a Nutshell

Here's a quick look at some core `Control` properties:

| Property      | What it Represents                             | Example Values/Use                                   |
| :------------ | :--------------------------------------------- | :--------------------------------------------------- |
| `id`          | Unique identifier of this instance             | `text_input_12345`, `checkbox_agreement_abcde`       |
| `type`        | What kind of control it is                     | `ControlType.TextBox`, `ControlType.Tab`             |
| `label`       | Display text for the user                      | "Your Name:", "Agree to terms", "Contact Information"|
| `required`    | Must be filled/selected                        | `true`, `false`                                      |
| `visible`     | Should it be shown?                            | `true`, `false`                                      |
| `enabled`     | Can the user interact with it?                 | `true`, `false`                                      |
| `properties`  | Type-specific configuration                    | `{ placeholder: "Enter name" }`, `{ options: [...] }`|
| `children`    | List of Controls inside this one (containers) | `[ { id: '...', type: 'textBox', ... }, ... ]`       |
| `parent`      | ID of the containing control                   | `tab_section_xyz`                                    |

### Conclusion

In this chapter, we moved from understanding the *types* of building blocks (`ControlType`) to understanding the building blocks themselves – the **Control** instances. Each `Control` is a specific component on your form with a unique ID and its own set of properties (label, required, type, properties, etc.) that define its appearance and behavior.

When you interact with a control on the canvas, the system identifies that unique `Control` object and uses its properties to allow you to configure it in the Properties Panel, display it correctly in the Preview, and manage its place in the overall structure.

Now that we understand the individual building blocks, the next logical step is to see how these blocks are organized and contained within the overall form. Let's move on to the concept of the `Questionnaire`.

[Questionnaire](03_questionnaire_.md)