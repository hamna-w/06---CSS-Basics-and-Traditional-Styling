# 06 - Personal Profile Styling

## Inheritance & Specificity (Which Rule Wins & Why)

### 1. Inheritance: `body` vs `#profile-header`
- `body` sets `font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;` and `color: #1e293b;`.
- `#profile-header` sets `color: #ffffff;`.
- **Which wins & why:** `font-family` is inherited by child elements from `body` because `#profile-header` does not override it. However, `#profile-header` wins for `color` (`#ffffff`) because a rule targeting the element directly overrides inherited styles from a parent/ancestor.

### 2. Specificity: `p` vs `.intro-text` vs `#about-section .intro-text`
- `p` has low specificity (1 element selector).
- `.intro-text` has higher specificity (1 class selector) and overrides `p`.
- `#about-section .intro-text` wins (`color: #1e3a8a`) because an ID selector + class selector has higher specificity than a class selector or element selector alone.

### 3. Cascade & Combinators: `.card > p` vs `h2 ~ p`
- `.card > p` targets direct paragraph children inside `.card` (specificity: 1 class + 1 element).
- `h2 ~ p` targets following paragraph siblings after `h2` (specificity: 2 element selectors).
- **Which wins & why:** Both apply their own properties without conflict; where selectors compete on the same property, higher specificity (or later rule in cascade for equal specificity) wins.

## DevTools Inspection (5 Elements)
1. `body` — Checked `font-family`, `font-size`, `line-height`, `background-color`, and `min-height: 100vh`.
2. `#profile-header` — Checked linear gradient background, padding, shadow, and text color.
3. `.profile-img` — Checked `border-radius: 50%`, `object-fit: cover`, border, and outline.
4. `.skill-item` — Checked inline-block badge styling and hover state.
5. `#fullname` — Checked input styling, required left border, and focus outline.