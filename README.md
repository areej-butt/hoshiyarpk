# HoshiyarPK — Interactive Training (Research Project Data Collection)

A scam awareness training quiz designed for older Pakistani adults (45+) to learn how to identify real vs. fraudulent SMS, WhatsApp, and email messages.

## What is HoshiyarPK?

**HoshiyarPK** (Hoshiyar = Alert/Wise in Urdu) is an interactive quiz that trains users to spot scam messages in real-time. It presents 10 authentic-looking messages in English/Urdu mix in the exact style scammers use and asks users to decide: Real or Fake?

After each answer, users get immediate feedback explaining the red flags and what to watch out for.

## Features

✅ **10 real-world scam scenarios** — Messages from JazzCash, HBL, PTA, EasyPaisa, TCS, and more  
✅ **Bilingual (English + Urdu)** — Scam messages use the natural Roman Urdu mix people actually receive  
✅ **Visual design for 45+** — Large buttons, clear typography, simple navigation  
✅ **Data tracking** — Logs every answer, time spent per question, and user demographics to a Google Sheet  
✅ **No login required** — Just name and age, then start  
✅ **Mobile-friendly** — Works on any browser, any device  

## How It Works

1. User enters their name and age (both required)
2. Watches a 15-second tutorial on how the quiz works
3. Reads a message, taps "Real" or "Fake"
4. Gets immediate feedback with the correct answer and explanation
5. Sees their final score and key takeaways

Each answer is logged with:
- Session ID (to group a user's responses)
- Timestamp
- Time spent on that question
- Answer chosen vs. correct answer
- User name and age

## File Structure

```
index.html          Main quiz (self-contained, includes embedded owl image as base64)
README.md          This file
```

That's it. No build step, no dependencies, no server-side code needed (except the Google Apps Script).

## Tech Stack

- **HTML5** — Structure
- **CSS3** — Styling (no framework, ~600 lines)
- **Vanilla JavaScript** — Quiz logic, state management, tracking
- **Google Apps Script** —  Backend for data logging

## Browser Support
Works on any modern browser:
- Chrome / Edge (latest)
- Safari (latest)
- Firefox (latest)
- Mobile browsers (iOS Safari, Chrome Mobile, etc.)

## License
Open source. Use, modify, and share freely for educational purposes.

---

**Created for HoshiyarPK** — Empowering older Pakistani adults to stay safe from scams.  
Built with attention to accessibility, usability, and authentic user experience.
