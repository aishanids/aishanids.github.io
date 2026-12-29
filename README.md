# Aishani De Sirkar · Software engineering portfolio

[Visit my portfolio](https://aishanids.github.io/) · [Explore my projects](https://aishanids.github.io/#projects) · [Connect on LinkedIn](https://www.linkedin.com/in/aishani-de-sirkar-9222a7170/)

[![Aishani De Sirkar’s portfolio homepage with an introduction to her AI engineering work and a portrait framed by a stone arch](https://github.com/user-attachments/assets/a2e6577c-76c6-4aeb-a4d1-8637a659489b)](https://aishanids.github.io/)

Working on chat and voice systems at JPMorgan Chase left me with a question I’m exploring through AI engineering. **How does an agent know when to act, ask a follow-up question, or bring in a person?**

My portfolio brings together that work, my time at Charles Schwab, and two Python projects. Each project starts with a finding you can explore in the original notebook.

## Featured projects

[![Portfolio projects showing the support ticket category chart and the FoodHub correlation heatmap side by side](https://github.com/user-attachments/assets/8c86af3c-060e-4232-be06-0bfc65c2abdf)](https://aishanids.github.io/#projects)

### [LLM support ticket classifier](https://github.com/aishanids/llm-support-ticket-classifier)

I tested six prompts on 21 support tickets. Llama 2 marked a Wi-Fi issue as minor but gave it a 72-hour response window. The rule for minor issues specified 96 hours. That mismatch is why I’d let the model suggest severity and use a lookup table to set the deadline.

### [FoodHub order analysis](https://github.com/aishanids/foodhub-data-analysis)

Which days had the longest waits? FoodHub received more orders on weekends, yet weekday deliveries averaged **5.87 minutes longer**. The portfolio shows the two averages side by side. The notebook explores order volume, preparation time, and delivery time in more detail.

## Design and implementation

I built the site with **HTML, CSS, and inline SVG**. It runs without JavaScript or a build step.

- **Portrait and layout.** The stone arch in my photo inspired the curved frame on the homepage. CSS Grid places the portrait beside the introduction on larger screens and below it on phones.
- **Project illustrations.** A support ticket and a delivery-time chart give each project a visual preview. The accompanying text explains the findings independently of the graphics.
- **Navigation and accessibility.** A skip link and visible keyboard focus help visitors move through the page. Smooth scrolling respects reduced-motion preferences, and the [bookshelf](https://aishanids.github.io/#about) opens with native HTML disclosure controls.

## Run locally

With Git and Python 3 installed, run the following commands.

```sh
git clone https://github.com/aishanids/aishanids.github.io.git
cd aishanids.github.io
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/) and resize the browser to check the layout. Press `Ctrl+C` in the terminal to stop the server.

## Update the site

Edit [index.html](index.html) for page content and inline artwork, or [style.css](style.css) for typography, colors, and responsive layouts. GitHub Pages publishes the site from the root of the `main` branch.
