# Quick Start Guide

**Get teaching in 15 minutes**

This guide will get you from download to teaching your first Business Model workshop as quickly as possible.

---

## Before You Start

**What you need:**
- A modern web browser (Chrome, Firefox, Safari, or Edge)
- The files from this repository
- 30 minutes to review the materials
- Students (ideally 10-40 per session)

**What students need:**
- Laptops or notebooks for workshop activities
- Their own business ideas (or willingness to create one)
- Printed workshop templates (see [Student Materials](#student-materials))

---

## Teaching Your First Workshop (5 Steps)

### Step 1: Choose Your Workshop

**Part 1: Lean Canvas & Revenue Streams (3 hours)**
- File: `part1.html`
- Students learn to map business models and design revenue streams
- Includes 2 hands-on workshops

**Part 2: Validate Assumptions & Testing Plans (3 hours)**
- File: `part2.html`
- Students learn to test assumptions and create MVBPs
- Includes 3 hands-on workshops

**Tip:** Teach Part 1 first. Part 2 builds on Part 1 concepts.

---

### Step 2: Open the Slides

**Method 1: Direct Opening (Easiest)**
1. Locate the file on your computer:
   - `part1.html` OR `part2.html`
2. Double-click the file
3. Your browser opens automatically
4. Done! You're viewing the slides.

**Method 2: Local Server (Better for some browsers)**
```bash
# If you have Python installed:
cd /path/to/this/folder
python -m http.server 8000

# Then open browser to:
# http://localhost:8000/part1.html
```

**Troubleshooting:**
- If slides don't load: Try a different browser
- If styling looks broken: Make sure `custom-theme.css` is in the same folder
- If you see code instead of slides: You opened the `.md` file - open the `.html` file instead

---

### Step 3: Learn to Navigate

**Essential Keyboard Shortcuts:**

| Key | Action |
|-----|--------|
| `→` or `Space` | Next slide |
| `←` | Previous slide |
| `F` | Fullscreen mode |
| `S` | **Speaker notes** (CRITICAL - shows your teaching notes) |
| `Esc` | Exit fullscreen / Overview mode |
| `O` | Overview of all slides |
| `?` | Show all keyboard shortcuts |

**Most Important:** Press `S` to open speaker view. This shows:
- Current slide (what students see)
- Next slide (preview)
- Speaker notes (your teaching guide)
- Timer

---

### Step 4: Review Your Teaching Notes

**Before teaching, review the slides with speaker notes:**

1. Open `part1.html` or `part2.html` in your browser
2. Press `S` to open speaker view
3. Click through all slides, reading the speaker notes

**Speaker notes contain:**
- Complete instructor guidance for every slide
- Workshop instructions with timing
- Teaching tips and engagement strategies
- What to say and when to say it

**Time to review:** 30-45 minutes per part

**Pro tip:** Keep speaker view open on your laptop while the main slides show on the projector. You'll have all your teaching notes right there.

---

### Step 5: Prepare Student Materials

**Currently available:**

From `workshops/` folder:
- Lean Canvas Template (`lean-canvas-template.md`) - students can fill this out

**You'll need to create/provide:**

For **Part 1:**
1. Lean Canvas Template (print or digital for students to fill out)

For **Part 2:**
2. Risk Matrix Template (for prioritizing assumptions)
3. Experiment Design Worksheet (for designing tests)
4. MVBP Design Template (for minimum viable business product)
5. 4-Week Testing Plan (for planning testing timeline)

**Tip:** Students can also just use blank paper or notebooks for workshops. The templates make it easier but aren't strictly required for the first time teaching.

---

## Teaching Tips

### Your First Time Teaching

**Day Before:**
1.  Click through slides with speaker notes (press `S`)
2.  Review all workshop instructions carefully
3.  Prepare student materials (templates or blank worksheets)
4.  Test slides in your classroom (projector, screen size)
5.  Prepare any examples from your own experience

**30 Minutes Before Class:**
1. Open slides in browser (keep speaker view ready - press `S`)
2. Have slides ready on projector
3. Set up materials table (templates, markers, sticky notes)
4. Test audio if using videos
5. Deep breath - you've got this!

**During Class:**
- **Use speaker notes religiously** (press `S`) - they guide you slide-by-slide
- **Stick to the timing** - workshops have built-in time blocks
- **Encourage questions** - ground rules are on Slide 2
- **Walk around during workshops** - help teams who are stuck
- **Share good examples** - call out great work you see

---

### Workshop Management

**The workshops are timed:**

**Part 1:**
- Workshop #1: Build Lean Canvas (25 minutes)
- Workshop #2: Design Revenue Models (30 minutes)

**Part 2:**
- Workshop #1: Identify Assumptions (20 minutes)
- Workshop #2: Design Experiments (25 minutes)
- Workshop #3: Design MVBP + Testing Plan (40 minutes)

**How to manage timing:**
1. Announce time limit clearly at start
2. Give "10 minutes left" warning
3. Give "5 minutes left" warning
4. Give "1 minute - wrap up" warning
5. Call time and move to presentations/sharing

**If running over:** Reduce sharing time, not workshop time.

**If running under:** Great! Take a break or allow more sharing time.

---

## File Structure Guide

```
business-model-curriculum/
│
├── index.html              # Project home page
├── part1.html              # Part 1 presentation - OPEN THIS
├── part2.html              # Part 2 presentation - OPEN THIS
│
├── CSS_CLASS_REFERENCE.md  # How to customize appearance
├── CONTRIBUTING.md         # How to improve this curriculum
├── LICENSE                 # CC BY 4.0 (you can modify & share)
├── README.md               # Project overview
├── QUICKSTART.md           # This file
│
├── content/                # Complete lecture materials
│   ├── Business_Model_Lecture_Series-Part_1_PDF.pdf
│   ├── Business_Model_Lecture_Series-Part_2_PDF.pdf
│   ├── Business_Model_Lecture_Series-Part_1_PPT.pptx
│   ├── Business_Model_Lecture_Series-Part_2_PPT.pptx
│   ├── Business_Model_Lecture_Notes-Part_1.md
│   └── Business_Model_Lecture_Notes-Part_2.md
│
├── slides/					# Source files and theme
│   ├── part1/
│   │   └── part1.md        # Part 1 source (for editing)
│   ├── part2/
│   │   └── part2.md        # Part 2 source (for editing)
│   └── theme/
│       └── custom-theme.css # Visual styling (customize colors here)
│
└── workshops/
    └── lean-canvas-template.md # Lean Canvas template for students
```

**What to open:**
- **For teaching:** `part1.html` or `part2.html` (in root folder)
- **For customizing colors:** `slides/theme/custom-theme.css`
- **For students:** Files in `workshops/` folder

**What NOT to open for presenting:**
- `slides/part1/part1.md` (source file, not presentation)
- `slides/part2/part2.md` (source file, not presentation)

**Note:** The `.html` files in the root are what you present. The `.md` files in `slides/` folders are the source content if you want to edit slides.

---

### Complete Lecture Materials

If you are not comfortable using the web enabled version of these course materials, the `content/` folder contains the full curriculum in traditional formats including lesson plans:

- **PDF files** - Complete slide decks with speaker notes (Part 1 & Part 2) in Adobe format
- **PPT files** - Complete slide decks with speaker notes (Part 1 & Part 2) in PowerPoint format
- **MD files** - Editable lesson plans with detailed teaching instructions

These files are perfect for:
- Printing handouts for students
- Offline reference and preparation
- Creating your own customized versions in other tools like Word
- Sharing with co-instructors who prefer traditional formats

---

## Quick Customization

**Want to change colors to match your brand?**

1. Open `slides/theme/custom-theme.css` in a text editor
2. Find the `:root` section at the top (around line 10)
3. Replace the hex color codes:

```css
:root {
  --custom-red: #e73a2b;        /* Change this to your brand color */
  --custom-charcoal: #30435B;   /* Main text color */
  --custom-cadet: #9CAABD;      /* Secondary accent */
  --custom-light-grey: #EEF2F6; /* Box backgrounds */
  --custom-white: #FFFFFF;      /* Slide background */
}
```

4. Save and refresh your browser

**That's it!** All highlights, borders, and emphasis update automatically.

**For detailed customization:** See `CSS_CLASS_REFERENCE.md` in the root folder

---

## Session Planning

### Part 1: Lean Canvas & Revenue Streams

**Total Time:** 3 hours

**Structure:**
- **Hour 1:** Why business models matter + Lean Canvas framework (teaching)
- **Hour 2:** Workshop #1 - Build your Lean Canvas (hands-on)
- **Hour 3:** Revenue models + Workshop #2 - Design revenue streams (teaching + hands-on)

**Materials Needed:**
- Lean Canvas templates (from `workshops/lean-canvas-template.md` or blank paper)
- Markers or pens
- Sticky notes (optional, helpful)
- Projector/screen
- Whiteboard (optional)

**Student Deliverables:**
1. Completed Lean Canvas for their business
2. 3 revenue model designs with pros/cons

---

### Part 2: Validate Assumptions & Testing Plans

**Total Time:** 3 hours

**Structure:**
- **Hour 1:** Why testing matters + Testing Ladder (teaching)
- **Hour 2:** Workshops #1 & #2 - Identify assumptions & design experiments (hands-on)
- **Hour 3:** MVBP concept + Workshop #3 - Create MVBP & testing plan (teaching + hands-on)

**Materials Needed:**
- Worksheets for students (can use blank paper or create from slide templates)
- Markers or pens
- Sticky notes (helpful for prioritization)
- Projector/screen

**Student Deliverables:**
1. Prioritized assumptions on Risk Matrix
2. 3 experiment designs
3. MVBP design
4. 4-week testing plan

---

## Troubleshooting

### "Slides won't open"
**Solution:** Make sure you're opening the `.html` file, not the `.md` file. Double-click `part1.html`.

### "Speaker notes won't show"
**Solution:** Press `S` key while viewing slides. A new window opens with speaker view.

### "Slides look broken/unstyled"
**Solution:** 
- Make sure `slides/theme/custom-theme.css` exists
- Try opening in a different browser (Chrome recommended)
- Clear browser cache and reload

### "Can't navigate slides"
**Solution:** Click on the slide first to give it focus, then use arrow keys.

### "Workshop is running long"
**Solution:** 
- Reduce team sharing time (2 min per team → 1 min per team)
- Have fewer teams present (not every team needs to share)
- Move faster through lecture slides

### "Workshop is running short"
**Solution:**
- Allow more sharing time
- Do deeper Q&A after examples
- Take a short break
- Start next section early

### "Students don't have business ideas"
**Solution:**
- Have them work on a hypothetical business (coffee delivery, tutoring service, etc.)
- Pair students without ideas with students who have ideas
- Use the coffee delivery example from slides and modify it

---

## Pro Tips

### Before Teaching

1. **Practice with speaker notes** - Open slides, press `S`, practice presenting with notes visible
2. **Have backup plan** - Print key slides in case technology fails
3. **Bring examples** - Real businesses students know make better teaching moments
4. **Time yourself** - First time through will be slower; that's normal

### During Teaching

1. **Use the timer** - In speaker view (press `S`), there's a built-in timer
2. **Call on quiet students** - Use pair-share before whole class to engage everyone
3. **Celebrate mistakes** - Remind students: "No Mistakes Policy" (it's on Slide 2)
4. **Walk the room** - During workshops, circulate and spot-check progress
5. **Share good work** - "Team 3 just came up with a clever solution..."

### After Teaching

1. **Gather feedback** - What worked? What confused students?
2. **Note timing** - Did workshops run long/short? Adjust for next time
3. **Save examples** - Take photos of great student work (with permission)
4. **Update materials** - If you found errors or improvements, contribute back!

---

## Teaching Sequence Recommendations

### First-Time Instructors

**Week 1:** Teach Part 1 only
- Gives students time to work on Lean Canvas
- Gives you time to prepare Part 2
- Students should complete Lean Canvas for homework

**Week 2:** Teach Part 2
- Students bring completed Lean Canvas
- Build on Part 1 foundations
- Students leave with testing plans

### Experienced Instructors

**Option 1: Two Half-Days**
- Morning: Part 1 (3 hours)
- Lunch break
- Afternoon: Part 2 (3 hours)

**Option 2: Full Weekend**
- Saturday: Part 1
- Homework: Complete Lean Canvas
- Sunday: Part 2

**Option 3: Weekly Sessions**
- Week 1: Part 1
- Week 2: Part 2
- Week 3: Students present results

---

## Additional Resources

**Included in this repository:**
- `CSS_CLASS_REFERENCE.md` - Complete customization guide
- `CONTRIBUTING.md` - How to improve this curriculum
- Speaker notes in slides (press `S` to view)

**External resources (mentioned in slides):**
- "Disciplined Entrepreneurship" by Bill Aulet
- "The Lean Startup" by Eric Ries
- "Running Lean" by Ash Maurya
- "The Mom Test" by Rob Fitzpatrick
- "Business Model Generation" by Osterwalder & Pigneur

**Online tools (free):**
- Lean Canvas: www.leanfoundry.com/tools/lean-canvas
- Business Model Canvas: www.strategyzer.com

---

## Pre-Class Checklist

**Technology:**
- [ ] Slides open in browser (`part1.html` or `part2.html`)
- [ ] Speaker view tested (press `S`)
- [ ] Projector/screen working
- [ ] Backup: Key slides printed or on USB drive

**Materials:**
- [ ] Student templates or blank worksheets ready
- [ ] Markers/pens available
- [ ] Sticky notes (optional but helpful)
- [ ] Whiteboard markers if using whiteboard

**Preparation:**
- [ ] All slides reviewed with speaker notes
- [ ] Workshop timing understood
- [ ] Examples prepared
- [ ] Room arranged for group work
- [ ] Timer ready (in speaker view)

**Mental:**
- [ ] Reviewed ground rules (Slide 2)
- [ ] Prepared to encourage participation
- [ ] Ready to have fun and help students learn!

---

## Need Help?

**Found an error?** Open an issue on GitHub

**Have a question?** Check the lecture notes first, then ask in GitHub Discussions

**Want to improve this?** See `CONTRIBUTING.md`

**Teaching success story?** Share it! We'd love to hear how it went.

---

## You're Ready!

You now know enough to teach your first Business Model workshop.

**Remember:**
1. Open `part1.html` in browser
2. Press `S` for speaker notes
3. Follow the lecture notes
4. Trust the process - it works!

**The students will teach you the rest.** Every class is different, and you'll get better each time.

Good luck and have fun!

---

**Quick Reference Card** (print this!)

```
KEYBOARD SHORTCUTS
→ or Space : Next slide
← : Previous slide
S : Speaker notes
F : Fullscreen
O : Overview
Esc : Exit fullscreen
? : Show all shortcuts

FILES TO OPEN
Teaching: part1.html or part2.html (in root)
Speaker Notes: Press 'S' while viewing slides
Customize: slides/theme/custom-theme.css
Guide: CSS_CLASS_REFERENCE.md

WORKSHOP TIMING
Part 1 - Workshop #1: 25 min
Part 1 - Workshop #2: 30 min
Part 2 - Workshop #1: 20 min
Part 2 - Workshop #2: 25 min
Part 2 - Workshop #3: 40 min
```

---

**Last Updated:** November 16, 2025  
**License:** CC BY 4.0  
**Questions?** See README.md or open a GitHub issue