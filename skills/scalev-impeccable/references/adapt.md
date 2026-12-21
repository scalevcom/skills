<!-- General-purpose edition adapted by Scalev; see NOTICE.md. -->

# Responsive and resilient interaction

Adapt the task, not just the dimensions. At each supported size, preserve the primary
action, current state, and the user's place in the flow.

- Reflow or collapse navigation and secondary panels according to priority. Keep
  primary controls reachable and avoid hiding essential actions behind hover.
- Let text wrap and controls expand. Test long names, translated copy, empty content,
  many items, validation messages, and realistic data. Use horizontal scrolling only
  where the content benefits from keeping its structure, such as a wide data table.
- Use semantic controls, persistent labels, accessible names, visible keyboard focus,
  and predictable focus order. Preserve native text scaling and browser zoom.
- Keep touch targets comfortably usable, normally at least 44 CSS pixels, even when
  the visual icon is small. Allow separation between adjacent actions.
- Treat overlays as complete interactions: visible close action, sensible initial
  focus, keyboard dismissal where appropriate, focus restoration, scroll containment,
  and enough room above the on-screen keyboard.
- Keep sticky controls from covering content. Respect safe areas and test both short
  and tall viewports. Verify nested scrolling and preview scaling.
- Preserve form input during loading and recoverable failures. Explain the failed
  action and a useful recovery step; do not reset a draft to recover from an error.
- Communicate status with text and structure as well as color. Respect reduced motion
  and keep the interface usable when animation is disabled.

Verify normal and failure paths through the available preview and validation tools.
Report the tested viewports and interaction states accurately.
