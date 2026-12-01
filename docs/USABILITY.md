# Usability and accessibility checks (NFR-4.1, NFR-4.2)

## NFR-4.1 - a non-coder builds and publishes a basic form in under 10 minutes
This needs a real person. A machine can only check that the screens make it easy (done: sensible
default labels, a form can be published as soon as one field is added, "Publish" is one click,
the link appears with a Copy button, plain words instead of technical ones).

**Walkthrough protocol (about 15 minutes)**
1. Pick someone who has never used DFUA and does not code. Do not coach them.
2. Log them in as an admin. Read this task aloud: *"Make a sign-up form with a name, an email, a city
   chosen from a list of three, and a file upload for a photo. Publish it and show me the link."*
3. Start a stopwatch when you finish reading. Stop it when they show you the link.
4. Note every place they hesitated or asked a question.
5. Record the result below. Target: under 10:00.

| Date | Tester (initials) | Time (mm:ss) | Where they hesitated | Pass (< 10:00)? |
|---|---|---|---|---|
| | | | | |

## NFR-4.2 - the respondent form is accessible
**Already checked by machine**
- Every input has a visible label; required fields say "(required)" in words.
- Errors are text beginning "Error:", linked to the input (`aria-describedby`), and the input is marked `aria-invalid`.
- After a failed Submit the cursor moves to the first problem field.
- Only native controls (`input`, `select`, `button`), none removed from the tab order.
- Colour contrast (computed from the real CSS): body text 21:1; labels 10.3:1; error text 6.4:1; Submit button 6.8:1; links 8.8:1; input borders 4.8:1 (needed: 4.5:1 for text, 3:1 for borders).
- The dashboard's charts have text descriptions, a table alternative, and priorities shown as icon + word.

**To check by hand (5 minutes)**
- [ ] Open a published form. Using only the keyboard (Tab, Shift+Tab, Space, Enter, arrow keys in the dropdown) fill it in and submit. Is the focus always visible and in a sensible order?
- [ ] Make an error on purpose (bad email), press Submit: does the focus jump to the problem and is the message clear?
- [ ] Zoom the browser to 200%: is everything still readable with no sideways scrolling on the form?
- [ ] Optional: turn on VoiceOver (Cmd+F5 on a Mac) and listen to one field and one error message.

| Date | Checker | Result / notes |
|---|---|---|
| | | |
