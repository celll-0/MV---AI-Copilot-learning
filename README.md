# Development Process

The first step was gaining a shared understanding of encapsulation within the context of the component I wanted to create. Setting up important context for the task such as desired language also let me consolidate best practices for handling encapsulation within Java. Using the task decomposition capabilities of the model to explore how I'd like to use the component, I came up with the following questions to help with encapsulating it. This would ultimately aid analysis and implementation downstream:

## Key Questions

- What is the role of a transaction within the wider system?
- How can we make interacting and using transactions most efficient?
- What must it do? Does the API look like an instantiator?
- Where does the responsibility of state management lie?

## Implementation Phase

After discussing those points, I moved on to implementation in a semi hands-free fashion. Copilot did the typing for most of the boilerplate, and helped me come up with clear names for variables quickly.

## Revisions

Revisions with Copilot were on small things like:
- Changing datatypes for method parameters, properties and return values to ensure efficient data access and readability
- Making revisions to method implementations like `toString()` for menu text preferences
