1. Project Intake

Objective

Convert the reference mockup into a structured build brief.
Inputs

The screenshot / mockup
Brand name and product context, if any
Target audience
Desired stack or framework
Any hard constraints
LLM Best Practices

Ask the model to extract facts only from the image first.
Do not ask it to invent features or copy.
Force it to separate observed details from assumptions.
Have it summarize the page into sections before generating design ideas.
Output

A concise page summary
A list of visible sections
A list of major visual patterns
A list of unknowns that need assumptions
Acceptance Criteria

The model identifies the page structure accurately.
The model does not overreach into unsupported content.
2. Reference Deconstruction

Objective

Break the mockup into reusable design and UX patterns.
What to Extract

Page hierarchy
Section order
Typography scale
Color palette
Spacing rhythm
Card styles
Glow / shadow behavior
CTA hierarchy
Visual emphasis patterns
LLM Best Practices

Ask for a structured table instead of prose.
Separate “what is visible” from “what is implied.”
Request exact descriptions like “dark hero with centered form” rather than vague phrases like “modern style.”
Ask for mobile implications at this stage, even if the screenshot is desktop-first.
Output

Design inventory
Section inventory
Interaction inventory
Responsive notes
Acceptance Criteria

Every major visual pattern has been named.
The page can be recreated from the inventory alone.
3. Project Rules

Objective

Establish guardrails before any implementation.
Rules to Define

Use original copy, not copied branding language
Preserve layout logic, not pixel cloning
Prioritize hierarchy, clarity, and spacing
Maintain dark premium aesthetic
Keep all components reusable
Build responsive behavior from the start
Use accessible contrast and semantic structure
Avoid unnecessary complexity
LLM Best Practices

Give the model explicit do / don’t constraints.
Add “if unsure, make a conservative assumption and state it.”
Ask it to optimize for consistency over novelty.
Limit the scope to one page unless expansion is required.
Output

A clear build contract
A list of constraints the implementation must obey
Acceptance Criteria

The model can repeat the rules back correctly.
The implementation stays aligned across all sections.
4. Content Strategy

Objective

Define the message hierarchy for the page.
Messaging Layers

Hero promise
Trust statement
Feature benefits
Product explanation
Conversion CTA
Footer credibility
LLM Best Practices

Ask for short, premium, benefit-driven copy.
Avoid generic startup jargon.
Require one clear message per section.
Prevent the model from writing too much text.
Ask for 2 to 3 copy variants if needed, then select the strongest.
Output

Headline options
Supporting paragraph options
CTA options
Section-by-section copy outline
Acceptance Criteria

The copy is concise, confident, and specific.
Each section has a distinct purpose.
5. Information Architecture

Objective

Translate the design into a clear page flow.
Recommended Flow

Navbar
Hero
Trust strip
Feature grid
Product story
Dark promotional band
Secondary benefits
Workflow explanation
Capability grid
Final CTA
Footer
LLM Best Practices

Ask the model to justify the order of sections.
Ensure every section has a conversion purpose.
Avoid redundant sections that repeat the same message.
Keep the flow from awareness to trust to action.
Output

Final section order
Purpose of each section
Transition notes between sections
Acceptance Criteria

The page tells a coherent story from top to bottom.
No section feels disconnected or decorative only.
6. Visual System Definition

Objective

Lock the design language before building components.
Define

Color tokens
Typography scale
Radius scale
Shadow system
Glow system
Border treatment
Spacing scale
Grid behavior
LLM Best Practices

Ask the model to output tokens in a structured format.
Keep token usage consistent across all components.
Prevent “one-off styling” by enforcing shared variables.
Favor a small, coherent set of reusable styles.
Output

Design tokens
Style guide
Component styling rules
Acceptance Criteria

Buttons, cards, banners, and sections feel part of one system.
Colors and spacing remain consistent across the page.
7. Component Decomposition

Objective

Turn the page into reusable building blocks.
Core Components

Navigation
Hero block
Button pair
Logo strip
Feature card
Product mockup block
Banner block
Step/process card
Capability card
Footer column
CTA section
LLM Best Practices

Ask for components before page assembly.
Ensure each component has a clear prop surface.
Separate layout responsibilities from visual styling.
Avoid hardcoding section-specific content inside generic components.
Output

Component list
Props / slots / variants
Reusability map
Acceptance Criteria

Components can be reused without rewriting markup.
The page is modular enough to scale later.
8. Build Sequence

Objective

Implement the page in the safest order.
Recommended Order

Global styles and theme tokens
Layout shell and container widths
Navbar and hero
Trust strip
Feature grid
Product story section
Promotional banner
Secondary sections
Final CTA
Footer
Motion and interaction polish
Responsive refinement
Accessibility audit
LLM Best Practices

Build from structure to polish.
Do not start with animation before hierarchy is correct.
Validate each section before moving on.
Keep changes small and reviewable.
Output

Working page version
Section-by-section implementation
Acceptance Criteria

Every section renders correctly before polish begins.
No visual hacks are needed to make the layout work.
9. Responsive Adaptation

Objective

Ensure the design works beautifully on all screens.
Breakpoint Strategy

Mobile-first stacking
Tablet two-column balance
Desktop expanded layout
LLM Best Practices

Ask the model to design each section responsively, not just shrink it.
Make mobile decisions intentional, not automatic.
Simplify decorative effects on smaller screens when needed.
Preserve the hierarchy even when the layout collapses.
Responsive Checks

Hero readability
CTA tap targets
Feature card stacking
Mockup scaling
Banner readability
Footer link density
Acceptance Criteria

No clipping, overlap, or unreadable text.
Mobile layout feels intentionally designed.
10. Motion and Interaction

Objective

Add subtle premium motion without distracting the user.
Recommended Motion

Hero fade-in and rise
Soft hover lift on cards
Button glow on hover
Gentle parallax or drift on mockups
Staggered section entry
Smooth scroll alignment
LLM Best Practices

Ask for restrained motion only.
Do not let animation drive layout decisions.
Keep timing consistent across the page.
Prefer micro-interactions that reinforce clarity.
Acceptance Criteria

Motion feels elegant, not gimmicky.
Interactions improve polish without harming usability.
11. Quality Control Loop

Objective

Catch issues early and refine the page iteratively.
Review Checklist

Section order matches the plan
Copy is original
Contrast is accessible
Layout is balanced
Spacing is consistent
Cards align correctly
Responsive behavior is clean
Visual style is coherent
CTA hierarchy is obvious
LLM Best Practices

Ask the model to self-review against a checklist.
Force it to identify likely weaknesses.
Have it propose revisions before final output.
Use one review pass for structure and one for polish.
Output

Issues found
Recommended fixes
Final revision plan
Acceptance Criteria

The model can explain what it improved.
Obvious UI and content problems are eliminated.
12. Final Polish Pass

Objective

Raise the page from good to production-quality.
Polish Areas

Section spacing
Typography rhythm
Button treatments
Card depth and shadows
Glow consistency
Microcopy clarity
Footer alignment
Visual balance between dark and light sections
LLM Best Practices

Ask for targeted polish, not broad redesign.
Focus on the weakest 20 percent of the page.
Preserve structure while improving finesse.
Avoid introducing new elements late unless necessary.
Acceptance Criteria

The page feels deliberate and finished.
Nothing looks like a rushed template.
13. Final Delivery Package

Objective

Produce the implementation in a form that is easy to ship.
Deliverables

Final page code
Component structure
Design token summary
Copy deck
Responsive notes
QA checklist
Optional next-step improvements
LLM Best Practices

Ask for output in a predictable format.
Include the key decisions made along the way.
Preserve enough detail for future edits.
Avoid mixing final output with unfinished exploration.
Recommended LLM Prompting Pattern

Use this pattern at each stage:

State the objective
Provide the exact input
Define the expected output format
Give hard constraints
Ask for assumptions to be labeled
Require a short self-check at the end
Example structure:

“Analyze this mockup and output only the section inventory in a table.”
“Use original copy.”
“Do not invent unsupported features.”
“Label any assumptions explicitly.”
“End with a short QA checklist.”
Best-Practice Rules for the LLM

Decompose the task before generating content.
Keep one task per prompt whenever possible.
Prefer structured outputs over long prose.
Ask for explicit assumptions when source data is incomplete.
Preserve hierarchy before polishing aesthetics.
Use reusable components and shared tokens.
Validate accessibility and responsiveness early.
Review output against a checklist before finalizing.
Iterate in small steps, not one giant jump.
Short Version of the Workflow

Extract the page structure from the mockup
Define rules and constraints
Write original conversion copy
Build the information architecture
Define visual tokens and system styles
Break the page into reusable components
Implement structure first, polish second
Test responsiveness and accessibility
Iterate with a QA checklist
Finalize and ship