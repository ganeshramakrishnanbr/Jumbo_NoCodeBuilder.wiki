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