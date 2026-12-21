<!-- General-purpose edition adapted by Scalev; see NOTICE.md. -->

# Critique, audit, and polish

Review the requested surface against its actual user task and brief. For a critique,
report findings with specific evidence and recommended changes. For an implementation
request, fix the material findings within scope and verify the result.

## Assess in order

1. **Product clarity:** can a new user understand the page's purpose, primary action,
   current state, and consequences without reading every line?
2. **Hierarchy and layout:** does the reading order follow importance? Are related
   elements grouped, density appropriate, and alignment consistent?
3. **Typography and color:** are roles distinct, copy readable, contrast sufficient,
   and emphasis consistent with the established brand?
4. **Interaction:** exercise the main task, secondary controls, forms, overlays,
   keyboard flow, touch targets, loading, errors, empty states, and recovery.
5. **Content:** preserve factual meaning. Check realistic copy, long values,
   localization, accessible labels, and actionable errors.
6. **Responsive behavior:** inspect wide and narrow layouts, zoom, scrolling, sticky
   regions, and focus visibility. Distinguish intentional scrolling from overflow.
7. **Implementation:** run the available validators and targeted checks. Inspect
   resource loading, font fallbacks, image sizing, and avoidable layout shifts.

Classify findings by impact: broken or inaccessible tasks first, misleading controls
and major hierarchy next, then minor inconsistencies. Give each finding a location,
observable symptom, and proposed correction. Avoid inventing problems to fill a score.

Inspect representative states together. Apply one coherent correction batch, then
confirm the affected results. Continue when a concrete unresolved defect warrants it.
Do not claim browser, accessibility, or performance checks that were not performed.

Preserve the incumbent visual identity during polish. A change to the underlying
product meaning or brand direction requires support from the user's brief.
