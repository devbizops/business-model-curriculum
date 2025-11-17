# Contributing to Business Model Workshop Curriculum

Thank you for your interest in improving this open educational resource! This guide will help you contribute effectively.

## Ways to Contribute

### 1. Report Issues or Suggest Improvements
Found a typo? Have an idea for better examples? [Create an issue](https://github.com/devbizops/business-model-workshop/issues/new).

### 2. Translate to Another Language
Help make this accessible globally by translating the content. See [Translation Guide](#translation-guide) below.

### 3. Add Local Examples
Replace generic examples with ones from your region that students will recognize better.

### 4. Improve Workshop Activities
Suggest better structures, timing, or facilitation techniques based on your teaching experience.

### 5. Enhance Visuals
Add images, diagrams, or improve the slide design.

### 6. Fix Bugs
Found something broken? Submit a pull request with the fix.

##️ How to Contribute

### Quick Edits (for simple changes)

1. Navigate to the file you want to edit on GitHub
2. Click the pencil icon (✏️) to edit
3. Make your changes
4. Scroll down and click "Propose changes"
5. Submit the pull request

### Major Changes (for substantial contributions)

1. **Fork the repository**
   ```bash
   # Click "Fork" button on GitHub, then clone your fork:
   git clone https://github.com/devbizops/business-model-workshop.git
   cd business-model-workshop
   ```

2. **Create a branch**
   ```bash
   git checkout -b feature/your-improvement-name
   ```

3. **Make your changes**
   - Edit markdown files in `slides/part1/` or `slides/part2/`
   - Test locally by opening the HTML files in your browser
   - Check that images load correctly

4. **Test your changes**
   - Open `part1.html` or `part2.html` in a browser
   - Press through all slides to ensure nothing is broken
   - Check speaker notes (press `S`)
   - Test on mobile if possible

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Description of your changes"
   ```

6. **Push to your fork**
   ```bash
   git push origin feature/your-improvement-name
   ```

7. **Create a Pull Request**
   - Go to the original repository on GitHub
   - Click "New Pull Request"
   - Select your branch
   - Describe your changes clearly
   - Submit!

## Editing Slides

### File Structure
- **Part 1:** `slides/part1/part1.md`
- **Part 2:** `slides/part2/part2.md`

### Reveal.js Markdown Syntax

#### Slide Separation
```markdown
---
# This creates a new horizontal slide
```

```markdown
--
## This creates a vertical slide (used for sub-topics)
```

#### Speaker Notes
```markdown
Note:
These are speaker notes that appear when you press 'S'
They won't be visible to the audience
```

#### Fragments (appear on click)
```markdown
- Item 1 <!-- .element: class="fragment" -->
- Item 2 <!-- .element: class="fragment" -->
```

#### Two-Column Layout
```markdown
<div class="columns">
<div class="column">

Left column content

</div>
<div class="column">

Right column content

</div>
</div>
```

#### Images
```markdown
![Alt text](slides/part1/images/image-name.png)
<!-- .element: width="600px" -->
```

#### Background Images
```markdown
<!-- .slide: data-background="slides/part1/images/background.jpg" -->
```

### Best Practices for Slides

1. **Keep text minimal** - Slides should support your talk, not replace it
2. **Use clear headers** - Every slide should have a descriptive title
3. **Include speaker notes** - Help other instructors teach effectively
4. **Test timing** - Note how long each slide takes in speaker notes
5. **Use examples** - Concrete examples > abstract concepts
6. **Consider ESL learners** - Use simple, clear English

## Translation Guide

### Creating a Translation

1. **Create language directory**
   ```bash
   mkdir -p slides/part1/lang/es  # for Spanish translation
   ```

2. **Copy source files**
   ```bash
   cp slides/part1/part1.md slides/part1/lang/es/part1-es.md
   ```

3. **Translate the content**
   - Translate all text while keeping markdown formatting
   - Adapt examples to local context (companies, currency, etc.)
   - Update speaker notes with cultural considerations

4. **Create HTML wrapper**
   - Copy `part1.html` to `part1-es.html`
   - Update the `data-markdown` path to point to your translation

5. **Update README**
   - Add link to translated version
   - Credit yourself as translator

### Translation Guidelines

- **Preserve markdown formatting** - Don't change `#`, `-`, etc.
- **Keep image paths** - Or replace with localized images
- **Adapt examples** - Use companies/brands students in your region recognize
- **Update currency** - Replace NT$ with local currency
- **Cultural sensitivity** - Adjust examples that may not translate culturally
- **Technical terms** - Keep some English terms if commonly used (e.g., "startup")

## Design Guidelines

### Visual Consistency
- Use the provided theme in `slides/theme/custom.css`
- Maintain consistent font sizes
- Use high-contrast colors for readability
- Test on projector if possible (colors look different on projectors)

### Image Guidelines
- **Format:** PNG or JPEG
- **Size:** Optimize for web (typically < 500KB each)
- **Resolution:** At least 1920x1080 for full-screen images
- **Copyright:** Only use openly licensed or own images
- **Attribution:** Credit image sources in speaker notes

### Accessibility
- **Alt text:** Always include descriptive alt text for images
- **Color:** Don't rely solely on color to convey meaning
- **Contrast:** Ensure text has sufficient contrast with background
- **Font size:** Minimum 24pt for body text, 36pt+ for headers

## Adding Workshop Materials

Workshop templates go in `/workshops` directory.

### Template Format
```markdown
# Workshop Name

## Objective
What students will accomplish

## Duration
How long it takes

## Materials Needed
- Item 1
- Item 2

## Instructions
Step-by-step guide

## Example Output
What a completed worksheet looks like

## Facilitator Tips
- Tip 1
- Tip 2
```

## Testing Your Changes

### Local Testing
1. Open the HTML file in a browser (Chrome, Firefox, Safari all work)
2. Press through all slides
3. Check speaker notes (press `S`)
4. Test keyboard navigation (arrow keys, space, etc.)
5. Try on mobile device if possible

### Pre-Pull Request Checklist
- [ ] All slides display correctly
- [ ] No broken images or links
- [ ] Speaker notes are complete
- [ ] Markdown formatting is correct
- [ ] Examples are culturally appropriate
- [ ] Timing notes are included where helpful
- [ ] References/citations are included where needed

## Questions?

- **General questions:** [Start a discussion](https://github.com/devbizops/business-model-workshop/discussions)
- **Bug reports:** [Open an issue](https://github.com/devbizops/business-model-workshop/issues)
- **Quick questions:** Check existing issues/discussions first

## Code of Conduct

### Our Pledge
We are committed to providing a welcoming and inspiring community for all.

### Our Standards
- ✅ Using welcoming and inclusive language
- ✅ Being respectful of differing viewpoints
- ✅ Gracefully accepting constructive criticism
- ✅ Focusing on what is best for the community
- ❌ Trolling, insulting/derogatory comments, personal attacks
- ❌ Public or private harassment
- ❌ Publishing others' private information without permission

## Recognition

Contributors will be recognized in the following ways:
- Listed in the README contributors section
- Credited in slide footer (for major contributions)
- Mentioned in release notes

## License

By contributing, you agree that your contributions will be licensed under the same [CC BY 4.0 license](LICENSE) as the project.

---

## Common Contribution Scenarios

### Scenario 1: "I found a typo"
1. Click edit on GitHub
2. Fix the typo
3. Submit pull request
**Expected time:** 2 minutes

### Scenario 2: "I want to add an image"
1. Fork repository
2. Add image to `slides/part1/images/` or `slides/part2/images/`
3. Reference it in markdown: `![Description](slides/part1/images/your-image.png)`
4. Test locally
5. Submit pull request
**Expected time:** 10 minutes

### Scenario 3: "I want to improve a workshop"
1. Fork repository
2. Edit relevant file in `/workshops`
3. Test with students (optional but recommended)
4. Document improvements in pull request
5. Submit pull request
**Expected time:** 30 minutes - 2 hours

### Scenario 4: "I want to translate everything"
1. Read translation guide above
2. Create language directory
3. Translate all content
4. Test translated version
5. Submit pull request
**Expected time:** 10-20 hours (substantial contribution!)

---

**Thank you for contributing to open education!**

Every improvement, no matter how small, helps educators worldwide teach entrepreneurship more effectively.
