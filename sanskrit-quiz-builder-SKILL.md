---

## name: sanskrit-quiz-builder description: Build interactive HTML quiz games for Sanskrit grammar topics with Gujarati-language UI and a colorful, kid-friendly design. Use this skill whenever the user asks for a Sanskrit grammar quiz, MCQ, fill-in-the-blank, true/false exercise, or any interactive practice game on topics like vibhakti (विभक्ति / case), dhātu (धातु / verb roots), samāsa (समास / compounds), sandhi (सन्धि), pronouns, vacana (वचन / number), avyaya (अव्यय), pratyaya (प्रत्यय), or any other Sanskrit grammar topic — even if they don't explicitly say "HTML" or "game". Also trigger when the user says things like "make a Sanskrit quiz", "build a vibhakti game", "Sanskrit practice activity", "drill exercise for class", or wants to convert a Sanskrit grammar concept into a student-facing interactive tool.

# Sanskrit Grammar Quiz Builder

Build a single self-contained HTML file that a teacher can open in any browser (or share with students) to practice a Sanskrit grammar topic. The output is **always one .html file** with embedded CSS and JavaScript.

## Core principles

- **Content is in Sanskrit (Devanagari).** Questions, answer choices, and Sanskrit examples render in Devanagari.  
- **UI is in English.** All buttons, instructions, score messages, and feedback (e.g., "Excellent\!", "Wrong", "Next", "Try Again") are in English.  
- **Modern colorful, kid-friendly visual design.** Bright but tasteful palette, rounded corners, generous spacing, big tappable buttons. Should look engaging for students from primary school through Std 12\.  
- **Mobile-responsive.** Layout must work on a phone, tablet, and desktop. Big tap targets — minimum 48px height for buttons.

## Workflow when triggered

Before generating, confirm these specifics with the user — but only ask about what they haven't already specified:

1. **Topic** — e.g., षष्ठी विभक्ति singular, धातु लट् लकार, समास types, etc.  
2. **Question type** — MCQ, True/False, Fill-in-the-Blank, or a Mix  
3. **Number of questions** — let the user choose (typical range: 5–20)  
4. **Optional: target student level** — KG, primary, secondary, or Std 12\. Helps calibrate vocabulary difficulty.

Don't re-ask anything the user has already given you. If they've given you a complete brief in one message, just go.

Then **write the questions yourself** based on the topic, using authentic Sanskrit. Drawing examples from classical texts (Panchatantra, Hitopadesha, Valmiki Ramayana, simple Subhashitas) is welcome where age-appropriate.

If the user pastes their own list of Sanskrit sentences/examples to turn into a quiz, use those directly rather than inventing new ones.

## Design system

### Fonts (load from Google Fonts)

\<link rel="preconnect" href="https://fonts.googleapis.com"\>

\<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin\>

\<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;600;700\&family=Noto+Sans+Gujarati:wght@400;600;700\&display=swap" rel="stylesheet"\>

- Use `Noto Sans Devanagari` for Sanskrit content  
- Use `Noto Sans Gujarati` for UI text (buttons, labels, feedback)  
- Minimum font-size \~1.15rem for readability on phones  
- Use 700 weight for question text, 600 for buttons

### Color palette (kid-friendly, bright but not garish)

- **Background**: soft warm gradient — `linear-gradient(135deg, #FEF3C7 0%, #FECACA 100%)` (cream to soft pink), or `linear-gradient(135deg, #DBEAFE, #FEF3C7)` (sky to cream). Pick one that fits the topic mood.  
- **Primary action button**: vibrant indigo `#4F46E5` (hover: `#4338CA`)  
- **Correct (right answer)**: fresh green `#22C55E`  
- **Wrong (incorrect)**: coral red `#EF4444`  
- **Accent / highlights**: sunny yellow `#FBBF24` or playful pink `#EC4899`  
- **Card background**: white with subtle shadow  
- **Text**: dark slate `#1E293B`

### Layout

- Centered card on screen, max-width \~640px, full width on phone  
- Rounded corners: `border-radius: 20px` on the main card, `12px` on buttons  
- Card padding: 1.5–2rem  
- Subtle drop shadow: `0 10px 25px rgba(0,0,0,0.08)`  
- Smooth CSS transitions on hovers and state changes (200–300ms)

## Required behavior

### Progress bar

Show **"Question X / Y"** above the question, with a horizontal fill bar underneath that grows as the student progresses. The fill bar uses the primary indigo color.

### Per-question feedback (immediate)

After the student selects an answer:

- **If correct**:  
    
  - Show an English success message: "**Excellent\! 🎉**" or "**Correct\!**"  
  - Trigger a **confetti animation** — use `canvas-confetti` from CDN (`https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.2/dist/confetti.browser.min.js`) for a quick burst.  
  - Highlight the chosen option in green.


- **If wrong**:  
    
  - Show "**Wrong**" message in coral red.  
  - Highlight the chosen option in red.  
  - **Show the correct answer clearly** with the label "Correct answer:" followed by the correct option highlighted in green. This is the main learning moment — don't skip it.


- After feedback (correct or wrong), show a **"Next →"** button to move on. Disable answer buttons after one is selected so the student can't keep clicking.

### Final screen

After the last question:

- Show final score in big text: "**Your Score: X / Y**"  
- Encouraging English message based on performance:  
  - 90%+ → "Excellent\! 🌟"  
  - 70–89% → "Very Good\! 👏"  
  - 50–69% → "Good\! Practice a little more."  
  - Below 50% → "Try again\! You can do it. 💪"  
- **"Try Again"** button that resets the quiz to question 1 with score zeroed.

### Question type formats

**MCQ** — Show question text in Devanagari, then 4 stacked buttons each with a Devanagari option. Click any button to select.

**True/False** — Show a Sanskrit statement in Devanagari, then two buttons:

- "**True**"  
- "**False**"

**Fill-in-the-Blank** — Show the sentence with a clear blank (e.g., `बालकः ___ गच्छति`). Provide options as buttons (multiple-choice fill style). For higher classes, a text input field is acceptable if the user requests it — but default to multiple-choice options for ease and instant feedback.

**Mixed** — When the user wants a mix, alternate the types across questions and use the same UI patterns above for each question's type.

## Code structure

Everything in **one HTML file**:

- `<style>` block with all CSS  
- `<body>` with the quiz container  
- `<script>` block with question data \+ game logic

Use vanilla JavaScript — no React, no build step. The file should work by double-clicking it.

Store the question bank as a JS array at the top of the script so the teacher can easily edit it later:

const questions \= \[

  { type: "mcq", question: "बालकः कुत्र गच्छति?", options: \["विद्यालयम्", "गृहम्", "वनम्", "नगरम्"\], correct: 0 },

  { type: "tf", statement: "रामः वनं गच्छति।", correct: true },

  { type: "fib", sentence: "सः \_\_\_ पठति।", options: \["पुस्तकम्", "जलम्", "फलम्", "वस्त्रम्"\], correct: 0 },

\];

Add a short comment at the top explaining how to edit questions, in Gujarati.

## Things to avoid

- Don't use external CSS frameworks (Tailwind, Bootstrap). Keep CSS embedded.  
- Don't depend on libraries beyond Google Fonts and `canvas-confetti` (CDN, optional).  
- Don't use English in the UI unless the user specifically asks for it. Sanskrit stays in Devanagari, UI stays in Gujarati.  
- Don't make the design overly cartoonish. "Kid-friendly" means bright and approachable — the content is serious educational material and the design should respect that.  
- Don't skip showing the correct answer when the student is wrong. That moment is the entire point of the practice tool.  
- Don't add unrequested features like timers, leaderboards, or login. Keep v1 focused.

## Example trigger phrases that should activate this skill

- "Make a quiz on षष्ठी singular"  
- "Build a fill-in-the-blank game for धातु लट् लकार"  
- "Create a Sanskrit MCQ on समास for Std 8"  
- "Quiz game on Sanskrit vacana"  
- "Practice game for Sanskrit pronouns"  
- "Sanskrit grammar drill for my Std 7 class"  
- "विभक्ति game for kindergarten"

