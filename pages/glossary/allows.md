---
title: Allows
key: allows
unambiguous: true
objective: true
input_aspects:
  - Accessibility tree
---

An role A is allowed by role B if the element with role A is allowed as an accessibility child of an element with role B in [accessibility tree][].

Being a child in the [accessibility tree][] is different from being a child in the DOM tree. Some DOM nodes have no corresponding node in the [accessibility tree][] (for example, because they are marked with `role="presentation"`). A child in the [accessibility tree][] can thus correspond to a descendant in the DOM tree. Additionally, the use of `aria-owns` attribute can change the tree structure to something which is not a subtree of the DOM tree.

This definition ["Allowed Accessibility Child Roles" in WAI-ARIA 1.3](https://www.w3.org/TR/wai-aria-1.3/#mustContain) is different from the definition of ["owned element" in WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/#dfn-owned-element), where a child element with role A must exist for an element with role B, In contrast, an allowed child with role A is optional and an element with role B may be empty.

[accessibility tree]: https://www.w3.org/TR/act-rules-aspects/#input-aspects-accessibility 'Definition of accessibility tree'
