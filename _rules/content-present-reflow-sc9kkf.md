---
id: sc9kkf
name: Content is not missing at 320 CSS pixels
rules_format: 1.1
rule_type: atomic
description: |
  This rule checks content is not missing when the viewport is set to 320 CSS pixels in the orientation of the text.
accessibility_requirements:
  wcag21:1.4.10: # Reflow (AA)
    forConformance: true
    failed: not satisfied
    passed: further testing needed
    inapplicable: further testing needed
input_aspects:
  - DOM Tree
  - CSS Styling
acknowledgments:
  authors:
    -  Helen Burge
  previous_authors:
    - 
---

## Applicability

This rule applies to any [text node][] that is [visible][] in a [viewport][] of 1280 by 1024 [CSS pixels][], if no corresponding [text node][] is [visible][] in a [viewport][] of 320 by 256 [CSS pixels][]. 

**corresponding**: Two [text nodes][text node] correspond if they have the same text content, and their ancestors have the same node names and [semantic roles][].

## Expectation

For each test target, an [instrument][] is available in a [viewport][] of 320 by 256 [CSS pixels][] that makes the test target or a corresponding [text node][] [visible][].

## Background

This rule supports the Success Criterion [1.4.10 Reflow][sc1410], which requires that content be presented without loss of information or functionality at a width equivalent to 320 [CSS pixels][]. When content is missing at smaller [viewport][] sizes, users may lose access to [essential][] information or controls, even if the layout appears functional. Responsive design should reposition or adapt content, not remove it entirely, unless an equivalent [mechanism][] provides access. 

### Assumptions

The person testing the [content][] is aware of the requirements to allow word wrap and specific spacing, for example, a programming language like Python.

### Accessibility Support

There are no accessibility support issues known.

## Examples

### Passed

#### Passed Example 1

The navigation items are [visible][] in a [viewport][] of 1280 by 1024 [CSS pixels][]. In a [viewport][] of 320 by 256 [CSS pixels][], a media query hides them behind a "Menu" button. This button is an [instrument][] that makes them [visible][] again.

```html
<script src="/test-assets/content-present-reflow-sc9kkf/disclosure.js" defer></script>
<style>
	@media (min-width: 1280px) {
		button { display: none; }
		nav[hidden] { display: block; }
	}
</style>

<button aria-expanded="false" aria-controls="menu">Menu</button>
<nav id="menu" hidden>
	<ul>
		<li>Home</li>
		<li>About</li>
		<li>Contact</li>
	</ul>
</nav>
```

#### Passed Example 2

The [content][] is visually hidden on the first view but remains available programmatically and visual in a sub page.

```html
<p>
   <a href="instructions.html">Read full instructions</a>
</p>
```

#### Passed Example 3

The form fields are [visible][] in a [viewport][] of 1280 by 1024 [CSS pixels][]. In a [viewport][] of 320 by 256 [CSS pixels][], a media query hides them behind a "Shipping address" button. This button is an [instrument][] that makes them [visible][] again.

```html
<script src="/test-assets/content-present-reflow-sc9kkf/disclosure.js" defer></script>
<style>
	@media (min-width: 1280px) {
		button { display: none; }
		fieldset[hidden] { display: block; }
	}
</style>

<form>
	<button type="button" aria-expanded="false" aria-controls="shipping">Shipping address</button>
	<fieldset id="shipping" hidden>
		<legend>Shipping address</legend>
		<label>Street <input name="street" /></label>
		<label>Postal code <input name="postal-code" /></label>
	</fieldset>
</form>
```

#### Passed Example 4

The [content][] is requiring two-dimensional layout (covered under reflow exceptions).

```html
<style>
body {
   font-family: system-ui, -apple-system, sans-serif;
   margin: 2rem auto;
   max-width: 1000px;
   padding: 0 1rem;
   line-height: 1.5;
   color: #0f172a;
}

p {
   max-width: 65ch;
}

/* Scrollable wrapper isolates horizontal scrolling to the 2D content */
.table-region {
   width: 100%;
   overflow-x: auto;
   border: 1px solid #cbd5e1;
   border-radius: 6px;
   margin-top: 1.5rem;
}
table {
   width: 100%;
   min-width: 720px; /* Preserves two-dimensional grid integrity at 320px */
   border-collapse: collapse;
   text-align: left;
}
th, td {
   padding: 0.75rem 1rem;
   border-bottom: 1px solid #e2e8f0;
   white-space: nowrap;
}
</style>
<table>
   <caption id="sales-caption">2026 Regional Revenue by Quarter (in USD)</caption>
   <thead>
      <tr>
         <th scope="col">Region</th>
         <th scope="col">Q1 Revenue</th>
         <th scope="col">Q2 Revenue</th>
         <th scope="col">Q3 Revenue</th>
         <th scope="col">Q4 Revenue</th>
         <th scope="col">Annual Total</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <th scope="row">North America</th>
         <td>$1,420,000</td>
         <td>$1,580,000</td>
         <td>$1,610,000</td>
         <td>$1,890,000</td>
         <td><strong>$6,500,000</strong></td>
      </tr>
      <tr>
         <th scope="row">Europe</th>
         <td>$980,000</td>
         <td>$1,120,000</td>
         <td>$1,090,000</td>
         <td>$1,310,000</td>
         <td><strong>$4,500,000</strong></td>
      </tr>
      <tr>
         <th scope="row">Asia-Pacific</th>
         <td>$760,000</td>
         <td>$840,000</td>
         <td>$910,000</td>
         <td>$1,050,000</td>
         <td><strong>$3,560,000</strong></td>
      </tr>
   </tbody>
</table>
```

### Failed

#### Failed Example 1

Static [content][] removed completely at smaller viewport.

```html
<style>
  @media (max-width: 400px) {
    .important-content {
      display: none;
    }
  }
</style>
<div class="important-content">
  This content disappears on smaller screens.
</div>
```

#### Failed Example 2

Navigation items removed instead of adapted.

```html
<style>
  @media (max-width: 400px) {
    nav li:nth-child(n+3) {
      display: none;
    }
  }
</style>
<nav>
  <ul>
    <li>Home</li>
    <li>About</li>
    <li>Services</li>
    <li>Contact</li>
  </ul>
</nav>
```

#### Failed Example 3

The [content][] is moved off-screen and not reachable when it should be visible.

```html
<style>
body {
  font-family: system-ui, -apple-system, sans-serif;
  margin: 2rem auto;
  max-width: 800px;
  padding: 0 1rem;
  line-height: 1.5;
}

.promo-banner {
  padding: 1rem;
  background-color: #f1f5f9;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  margin-top: 1rem;
}

/* At narrow viewports (e.g., 320px), content is pushed off-screen without any control to bring it back */
@media (max-width: 600px) {
  .promo-banner {
	position: absolute;
	left: -9999px;
  }
}
</style>
<body>

<main>
<h1>Account Overview</h1>
<p>Your standard account details appear below.</p>

<div class="promo-banner">
  Important notice: Direct debit updates must be submitted by Friday.
</div>
</main>

</body>
</html>
```

#### Failed Example 4

Interactive element missing at smaller [viewport][].

```html
<style>
  @media (max-width: 400px) {
    button {
      display: none;
    }
  }
</style>
<button>Submit</button>
```

### Inapplicable

#### Inapplicable Example 1

The [content][] is explicitly hidden from all users.

```html
<div hidden>
  Hidden content not intended for display.
</div>
```

#### Inapplicable Example 2

The [content][] is outside the user viewport by design (e.g. off-canvas patterns before interaction).

```html
<div aria-hidden="true" class="offscreen-menu">
  Menu content appears only when activated.
</div>
```

#### Inapplicable Example 3

The [content][] remains fully available after reflow.

```html
<div style="max-width: 100%;">
  <p>
    All text content remains visible and accessible when the viewport is reduced.
  </p>
</div>
```

[instrument]: #instrument 'Definition of instrument'
[decorative]: https://www.w3.org/TR/WCAG22/#dfn-pure-decoration 'WCAG definition of Pure Decoration'
[content]: https://www.w3.org/TR/WCAG22/#dfn-content 'WCAG definition of Content (Web content)'
[visible]: #visible 'Definition of visible'
[viewport]: https://www.w3.org/TR/WCAG22/#dfn-viewport 'WCAG definition of Viewport'
[css pixels]: https://www.w3.org/TR/css3-values/#reference-pixel 'CSS 3 definition, reference pixel'
[sc1410]: https://www.w3.org/TR/WCAG22/#reflow 'WCAG 2.2 Success Criterion 1.4.10 Reflow'
[essential]: https://www.w3.org/TR/WCAG22/#dfn-essential 'WCAG definition of Essential'
[mechanism]: https://www.w3.org/TR/WCAG22/#dfn-mechanism 'WCAG definition of Mechanism'
