# Freelance Virtual Assistant Portfolio

A clean, dark-themed personal portfolio website for freelance virtual assistant services. Built with pure HTML, CSS, and JavaScript — no frameworks, no build tools, just open and go.

---

## Features

- Fully responsive — works on mobile, tablet, and desktop
- Animated hero section with scroll reveal effects
- Services section covering all 6 VA offerings
- Tools showcase with brand-coloured icons
- Three-tier pricing cards (Starter / Standard / Premium)
- How It Works process steps
- Interactive Ask Me chatbot with VA-specific responses
- Contact form powered by EmailJS
- Smooth scroll navigation with active link highlighting

---

## Structure

```
portfolio-va/
├── index.html       # entire site — HTML, CSS, and JS in one file
├── config.js        # EmailJS keys (reference copy)
├── static/          # images and assets
└── README.md
```

---

## Configuration

All settings live in the `<script>` block near the top of `index.html`. Fill in your own values:

```js
const CONFIG = {
  EMAILJS_PUBLIC_KEY: 'your_public_key',
  EMAILJS_SERVICE_ID: 'your_service_id',
  EMAILJS_TEMPLATE_ID: 'your_template_id',
  TO_EMAIL: 'your@email.com'
};
```

Change these to update EmailJS credentials or the destination email — no need to touch anything else.

---

## EmailJS Setup

1. Sign up at [emailjs.com](https://www.emailjs.com)
2. Add an Email Service (Gmail, Outlook, etc.) and copy the **Service ID**
3. Create a template with these variables in the body:

```
Name:    {{from_name}}
Email:   {{from_email}}
Time:    {{time}}

Message:
{{message}}
```

4. Copy the **Template ID** and your account **Public Key**
5. Paste all three into the `CONFIG` block in `index.html`

Free plan includes 200 emails/month.

---

## Deploying to GitHub Pages

```bash
git add .
git commit -m "update site"
git push
```

Then go to **Settings → Pages → Branch: main → Save**.
Site will be live at `https://YOURUSERNAME.github.io/REPONAME` within a minute.

---

## Services Covered

| Service | Details |
|---|---|
| Inbox Management | Email organisation, filtering, and drafting |
| Calendar Scheduling | Meetings, appointments, time-zone coordination |
| Web Research | Lead lists, market research, competitor analysis |
| Data Entry | Spreadsheets, CRMs, database population |
| File Organisation | Google Drive structure and naming conventions |
| Canva & Social | Graphics design and social post scheduling |

## Pricing Tiers

| Package | Price | Hours |
|---|---|---|
| Starter | $15 | 1 hour |
| Standard | $45 | 4 hours |
| Premium | $80 | 8 hours over 3 days |
