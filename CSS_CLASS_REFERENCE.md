# Custom Theme - CSS Class Reference & Customization Guide

**Version:** 1.0 - Optimized for Browser Display  
**Last Updated:** November 16, 2025  
**License:** CC BY 4.0

---

## Quick Start for Instructors

This theme has been optimized to fit slides perfectly in browser windows without scrolling. All spacing has been carefully tuned. If you want to customize colors, fonts, or spacing, see the [Customization Guide](#customization-guide) section below.

---

## Table of Contents

1. [Available CSS Classes](#available-css-classes)
2. [Common Slide Patterns](#common-slide-patterns)
3. [Customization Guide](#customization-guide)
4. [Brand Colors Reference](#brand-colors-reference)
5. [Typography System](#typography-system)
6. [Tips for Best Results](#tips-for-best-results)

---

## Available CSS Classes

### Text Alignment

#### Center Content
```html
<div class="center">
Content here will be centered
</div>
```
**Use for:** Big statements, dramatic emphasis, title slides  
**Effect:** Centers all text and removes left alignment

#### Large Emphasis Text
```html
<div class="large-text">
Important message here
</div>
```
**Effect:** 1.3em size (30% larger), bold weight (600), red color  
**Use for:** Key points, critical statements, emphasis

---

### Content Boxes

#### Highlight Box
```html
<div class="highlight-box">
Important information here
</div>
```
**Styling:**
- Light grey background (#EEF2F6)
- Red left border (5px, #e73a2b)
- Rounded corners (8px)
- 12px padding

**Use for:** Key takeaways, important lessons, main points

#### Example Box
```html
<div class="example">
Example: Your example text here
</div>
```
**Styling:**
- Light grey background (#EEF2F6)
- Cadet blue left border (5px, #9CAABD)
- Rounded corners (8px)
- 12px padding
- Slightly smaller font (0.9em)

**Use for:** Examples, sample content, demonstrations

#### Workshop Instructions
```html
<div class="workshop">
<h3>Workshop Title</h3>
Workshop instructions here
</div>
```
**Styling:**
- Light grey background (#EEF2F6)
- Red border all around (3px, #e73a2b)
- Rounded corners (8px)
- 15px padding
- Red h3 headings inside

**Use for:** Workshop and activity instructions, hands-on exercises

---

### Layout Options

#### Two-Column Layout (Equal Width)
```html
<div class="columns">
<div>
Left column content
</div>
<div>
Right column content
</div>
</div>
```
**Behavior:**
- Flexbox layout with equal-width columns
- 20px gap between columns
- Top-aligned (flex-start)

**Use for:** Side-by-side comparisons, parallel content, balanced layouts

#### Comparison Layout (Side-by-side)
```html
<div class="comparison">
<div>
Option A content
</div>
<div>
Option B content
</div>
</div>
```
**Behavior:**
- Flexbox layout with 40px gap
- Each column max 42% width
- Center-justified
- Top-aligned

**Best for:** Before/after, good/bad, two alternatives, versus comparisons

---

### Color-Coded Elements

#### Pros (Green Checkmark)
```html
<div class="pro">✓ Pros: Advantage text here</div>
```
**Effect:** Green text (#2ecc71)  
**Use for:** Benefits, advantages, positive points

#### Cons (Red X)
```html
<div class="con">✗ Cons: Disadvantage text here</div>
```
**Effect:** Red text (#e73a2b)  
**Use for:** Drawbacks, disadvantages, negative points

---

### Special Elements

#### Time Block
```html
<div class="time-block">Time: 25 minutes</div>
```
**Styling:**
- Cadet blue background (#9CAABD)
- White text
- Rounded corners (5px)
- Bold weight (600)
- Auto-width (fit-content)
- 6px vertical, 14px horizontal padding

**Use for:** Time indicators in workshops, duration labels

#### Title Slide Class
```html
<section class="title-slide">
<h1>Main Title</h1>
<h2>Subtitle</h2>
</section>
```
**Effect:** Forces center alignment for all content on the slide  
**Use for:** Title slides, section dividers

---

### List Styling

#### Default Lists
Lists are automatically styled with red bullet points (•)

```html
<ul>
<li>Item 1</li>
<li>Item 2</li>
</ul>
```
**Styling:**
- Red bullets (#e73a2b)
- 40px left padding
- 6px vertical spacing between items

#### Checkmark List Items
```html
<ul>
<li class="checkmark">Completed item</li>
<li class="checkmark">Another completed item</li>
</ul>
```
**Effect:** Green checkmark (✓) instead of bullet (#2ecc71)

#### X-mark List Items
```html
<ul>
<li class="xmark">Incorrect or negative item</li>
<li class="xmark">Another negative item</li>
</ul>
```
**Effect:** Red X mark (✗) instead of bullet (#e73a2b)

---

### Text Emphasis

#### Bold (Red)
```markdown
**This text will be bold and red**
```
**CSS Applied:** `font-weight: 700; color: #e73a2b`

#### Italic (Cadet Blue)
```markdown
*This text will be italic and cadet blue*
```
**CSS Applied:** `font-style: italic; color: #9CAABD`

---

## Common Slide Patterns

### Pattern 1: Big Statement Slide
```markdown
<div class="center">

<div class="large-text">

The Most Important Question

</div>

# WHO WILL PAY YOU?

</div>
```
**When to use:** Dramatic impact, key questions, major transitions

---

### Pattern 2: Two-Column Comparison
```markdown
## Good vs Bad Approaches

<div class="comparison">
<div>

**❌ Bad Approach**
- Build for 6 months
- Launch to everyone
- Hope it works

</div>
<div>

**✅ Good Approach**
- Test in 1 week
- Launch to 10 people
- Learn and iterate

</div>
</div>
```
**When to use:** Contrasting approaches, before/after, right/wrong

---

### Pattern 3: Example with Highlight
```markdown
## Revenue Model: Subscription

Main explanation text here about subscription models.

<div class="example">

**Example:** Netflix charges $15/month for unlimited streaming.

</div>

<div class="highlight-box">

**Key Lesson:** Recurring revenue creates predictable cash flow.

</div>
```
**When to use:** Teaching concepts with examples and takeaways

---

### Pattern 4: Workshop Instructions
```markdown
## Workshop #1: Build Your Lean Canvas

<div class="workshop">

**Instructions:**

**Step 1:** Identify your customer segment (5 min)

**Step 2:** Define their problem (5 min)

**Step 3:** Sketch your solution (10 min)

<div class="time-block">Time: 20 minutes</div>

**Deliverable:** Completed Lean Canvas template

</div>
```
**When to use:** Interactive activities, exercises, hands-on work

---

### Pattern 5: Pros and Cons List
```markdown
## Revenue Model: Freemium

**Definition:** Basic version free, charge for premium features

<div class="pro">✓ **Pros:** Easy customer acquisition, viral growth potential</div>

<div class="con">✗ **Cons:** Most users never convert, high infrastructure costs</div>
```
**When to use:** Evaluating options, showing trade-offs

---

### Pattern 6: Three-Column Layout
```markdown
## Three Approaches

<div class="columns">
<div>

**Approach A**
- Point 1
- Point 2

</div>
<div>

**Approach B**
- Point 1
- Point 2

</div>
<div>

**Approach C**
- Point 1
- Point 2

</div>
</div>
```
**Note:** Works for 2-3 columns; more than 3 gets cramped

---

## Customization Guide

### Quick Customizations (No CSS Knowledge Required)

Want to change colors? All colors are defined in CSS variables at the top of `custom-theme.css`. Here's what each color controls:

```css
:root {
  --custom-red: #e73a2b;          /* Primary accent color */
  --custom-charcoal: #30435B;     /* Main text color */
  --custom-cadet: #9CAABD;        /* Secondary accent */
  --custom-light-grey: #EEF2F6;   /* Box backgrounds */
  --custom-white: #FFFFFF;        /* Slide background */
}
```

#### To Change Your Brand Colors:

1. Open `custom-theme.css`
2. Find the `:root` section at the top (lines 10-16)
3. Replace the hex color codes with your brand colors
4. Save the file

**Example:** To change to blue theme:
```css
:root {
  --custom-red: #0066cc;          /* Change to blue */
  --custom-charcoal: #30435B;     /* Keep same */
  --custom-cadet: #7ba3cc;        /* Lighter blue */
  --custom-light-grey: #EEF2F6;   /* Keep same */
  --custom-white: #FFFFFF;        /* Keep same */
}
```

All highlights, borders, bullets, and emphasis will automatically update!

---

### Changing Fonts

The theme uses Google Fonts (Manrope). To change fonts:

1. Find your font on [Google Fonts](https://fonts.google.com)
2. Replace line 8 in `custom-theme.css`:

```css
/* OLD */
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700&display=swap');

/* NEW - Example with Roboto */
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap');
```

3. Replace line 26 and line 49:
```css
/* OLD */
font-family: 'Manrope', sans-serif;

/* NEW */
font-family: 'Roboto', sans-serif;
```

---

### Adjusting Spacing

All spacing has been optimized for browser display. If you need more or less space:

**Common spacing variables to adjust:**

```css
/* Base font size (line 27) */
font-size: 24px;  /* Increase for larger text */

/* Gap between columns (line 153) */
gap: 20px;  /* Increase for more space between columns */

/* Padding in boxes (lines 143, 188, 199) */
padding: 12px 15px;  /* Increase both numbers for more padding */

/* Margins around elements (lines 88, 96, 100) */
margin: 10px 0;  /* Increase for more vertical space */
```

**Pro tip:** Search for "REDUCED" in the CSS file to find all spacing that was optimized. Those are good candidates for adjustment.

---

### Creating Your Own Custom Classes

Want to add your own styles? Add them at the bottom of `custom-theme.css` before the print styles section (before line 332).

**Example: Add a warning box**

```css
/* Custom warning box - Add before @media print */
.reveal .warning-box {
  background: #fff3cd;
  padding: 12px 15px;
  border-radius: 8px;
  margin: 12px 20px 12px 0;
  border-left: 5px solid #ffa500;
  color: #856404;
  max-width: calc(100% - 40px);
}
```

Then use it in your slides:
```html
<div class="warning-box">
⚠️ **Warning:** This approach has significant risks!
</div>
```

---

### Advanced: Changing Header Styles

Headers are styled on lines 41-83. Key settings:

```css
/* H1 - Main titles */
.reveal h1 {
  font-size: 2.5em;        /* Size */
  color: var(--custom-red); /* Color */
  margin-bottom: 20px;      /* Space below */
}

/* H2 - Slide titles */
.reveal h2 {
  font-size: 1.8em;
  color: var(--custom-charcoal);
  margin-bottom: 15px;
}

/* H3 - Section headers */
.reveal h3 {
  font-size: 1.3em;
  color: var(--custom-cadet);
  font-weight: 600;
  margin-bottom: 12px;
}
```

**Common customizations:**
- Make H2 larger: Change `1.8em` to `2em`
- Make H2 red: Change to `color: var(--custom-red);`
- Remove H2 centering: Add `text-align: left;` (line 56 defaults to center)

---

## Brand Colors Reference

### Current Color System

| Color Name | Hex Code | Used For |
|------------|----------|----------|
| Red (Primary Accent) | #e73a2b | Emphasis, borders, bullets, bold text |
| Charcoal (Main Text) | #30435B | Body text, H2 headers |
| Cadet Blue (Secondary) | #9CAABD | H3 headers, time blocks, examples, italics |
| Light Grey (Backgrounds) | #EEF2F6 | Box backgrounds |
| White (Base) | #FFFFFF | Slide background |
| Green (Success) | #2ecc71 | Checkmarks, pros |

### Where Each Color Appears

**Red (#e73a2b):**
- All `**bold**` text
- H1 headings
- Left border of highlight boxes
- Full border of workshop boxes
- Bullet points
- Link colors
- X marks in lists
- "Con" text

**Charcoal (#30435B):**
- Body paragraph text
- H2 and H4 headings
- Link hover state

**Cadet Blue (#9CAABD):**
- H3 headings
- All `*italic*` text
- Left border of example boxes
- Time block backgrounds

**Light Grey (#EEF2F6):**
- Background of highlight boxes
- Background of example boxes
- Background of workshop boxes

**Green (#2ecc71):**
- Checkmarks in lists
- "Pro" text

---

## Typography System

### Font Weights Used

```css
Regular (400):  Base body text
Medium (500):   Not currently used (imported for flexibility)
Semi-Bold (600): H3 headers, time blocks, large-text emphasis
Bold (700):     H1/H2 headers, all bold text
```

### Font Sizes

```css
Base font: 24px

H1: 2.5em (60px)   - Main titles, big statements
H2: 1.8em (43px)   - Slide titles
H3: 1.3em (31px)   - Section headers
H4: 1.2em (29px)   - Sub-section headers

Large text: 1.3em (31px)
Example boxes: 0.9em (22px)
```

### Line Heights

```css
Paragraphs: 1.4 (optimized for readability)
List items: 1.4 (consistent with paragraphs)
Headers: 1.2 (tighter for impact)
```

**Why these choices:** Reduced from 1.5 to 1.4 to fit more content in browser windows without scrolling.

---

## Tips for Best Results

### Content Guidelines

1. **Use `.center` sparingly** - Only for 2-3 dramatic impact slides per session
2. **Keep body text left-aligned** - Much easier to read than centered
3. **Use boxes for important info** - Helps content stand out visually
4. **Combine classes when needed** - e.g., `center` + `large-text` for maximum impact
5. **Maintain consistency** - Use same patterns for similar content throughout

### Layout Best Practices

1. **Two-column layouts work best** - Three columns get cramped
2. **Don't nest boxes** - Keep structure simple
3. **Use white space** - Don't fill every pixel
4. **Test in browser** - Always preview slides in actual browser window
5. **Check mobile** - Columns may stack on smaller screens

### Accessibility Considerations

1. **Color contrast** - All text meets WCAG AA standards
2. **Font size** - Minimum 24px for readability
3. **Emphasis alternatives** - Use both color AND bold/italic for important text
4. **Bullet variety** - Different markers (•, ✓, ✗) help understanding

### Common Mistakes to Avoid

1. ❌ **Don't use `<center>` tags** - Use `.center` class instead
2. ❌ **Don't use inline styles** - Breaks consistency
3. ❌ **Don't override with !important** - Unless absolutely necessary
4. ❌ **Don't make text too small** - Minimum 0.9em
5. ❌ **Don't use too many colors** - Stick to the system

---

## Print Styles

The theme includes optimized print styles (lines 333-345):

```css
@media print {
  /* Reduces font sizes for paper */
  .reveal { font-size: 20px; }
  .reveal h1 { font-size: 2em; }
  .reveal h2 { font-size: 1.5em; }
}
```

When printing or exporting to PDF, slides automatically adjust for better paper output.

---

## Troubleshooting

### Problem: Content Overflows Slide

**Solution 1:** Reduce content
- Remove less critical bullet points
- Shorten sentences
- Split into two slides

**Solution 2:** Reduce font size for that slide only
```html
<section style="font-size: 0.9em;">
Your slide content here
</section>
```

**Solution 3:** Reduce padding in boxes
```html
<div class="highlight-box" style="padding: 8px 12px;">
Content here
</div>
```

### Problem: Columns Don't Align

**Issue:** Different amounts of content in each column

**Solution:** Use consistent structure
```html
<div class="columns">
<div>

**Header**
- Point 1
- Point 2

</div>
<div>

**Header**
- Point 1
- Point 2

</div>
</div>
```

### Problem: Colors Don't Match Brand

**Solution:** Update CSS variables (see [Customization Guide](#customization-guide))

### Problem: Font Doesn't Load

**Issue:** Google Fonts blocked or unavailable

**Solution:** Add fallback
```css
font-family: 'Manrope', 'Helvetica', 'Arial', sans-serif;
```

---

## Version History

**Version 1.0 (November 2025)**
- Optimized spacing for browser display
- All margins and padding reduced for window fit
- Font size reduced from 28px to 24px
- Line height reduced from 1.5 to 1.4
- Gap spacing reduced across all layouts
- Print styles optimized for PDF export

---

## Contributing

This is an open-source project under CC BY 4.0. If you create useful custom classes or improvements:

1. Document them clearly with examples
2. Submit via GitHub (repository link)
3. Share with the community

**Need help?** Check the formatting guidelines in `FORMATTING_GUIDELINES.md` or consult `CONTRIBUTING.md`.

---

## Quick Reference Card

Print this for easy reference while editing:

```
ALIGNMENT
.center              Center all content
.large-text          Big red emphasis

BOXES
.highlight-box       Grey + red border
.example             Grey + blue border
.workshop            Grey + red full border

LAYOUT
.columns             2-3 equal columns
.comparison          2 columns with gap

SPECIAL
.time-block          Blue time indicator
.pro                 Green pros text
.con                 Red cons text

LISTS
.checkmark           Green ✓
.xmark               Red ✗

EMPHASIS
**bold**             Red + bold
*italic*             Blue + italic
```

---

**END OF CSS CLASS REFERENCE**

For more information, see:
- `FORMATTING_GUIDELINES.md` - General formatting rules
- `CONTRIBUTING.md` - How to contribute
- `custom-theme.css` - Full CSS source code

**License:** CC BY 4.0 - Free to use and adapt for your teaching!
