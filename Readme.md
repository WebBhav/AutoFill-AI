# AutoFill AI

**Upload your resume once. Fill any web form in one click.**

AutoFill AI is a Chrome extension (Manifest V3) that fills job applications and other web forms using a personal profile built from your resume. You bring your own LLM API key, and everything is stored locally in your browser.

**Website:** https://autofill-ai.netlify.app/

---

## How it works

1. Add your own API key (Gemini, OpenAI, Anthropic, or any OpenAI-compatible service).
2. Upload your resume PDF. An LLM reads it and builds an editable `PROFILE.md`.
3. Open any form and click **Fill this page** (or press `Alt+Shift+F`).
4. Review what was filled, fix anything you like, and submit it yourself.

## Features

- **Resume to profile:** the PDF is sent directly to the LLM, which extracts everything into a structured, editable profile. This also handles scanned and multi-column resumes.
- **Context-aware filling:** reads labels, placeholders and surrounding text to work out what each field asks, including open-ended questions.
- **Wide field support:** text inputs, textareas, native and custom dropdowns (React-Select, MUI, Ant Design and similar), radio buttons, checkboxes and dates. Works inside open shadow DOM and same-origin iframes.
- **Repeatable sections:** clicks "+ Add website / experience / education / skill" buttons to create extra rows, then fills them without creating duplicates on a second run.
- **Resume auto-attach:** attaches your stored resume to file upload fields, including hidden inputs and drop zones.
- **Confidence highlighting:** green for certain, orange for uncertain, red for left blank, with a review panel and one-click undo.
- **Learns from corrections:** answers you edit are remembered and reused.
- **Flexible models:** pick a provider, load its live model list, or type any model ID. If a model becomes unavailable, the extension switches to a current one in the same tier.

## Safety and privacy

- Never auto-submits a form.
- Never fills password, payment card or one-time code fields.
- Leaves a field blank rather than guessing when the information isn't in your profile.
- All clicks go through a single guard that blocks navigation links, menus, headers, footers and submit-type buttons, and stops the run if a click changes the page.
- The LLM only returns values for fields the extension detected. It never decides what to click.
- Your API key, profile and resume file are stored only in `chrome.storage.local`. There is no backend server.
- Your PDF is sent to your chosen AI provider once, to build your profile. When filling a form, only the profile text and field labels are sent. The resume file is only attached to upload fields locally.
- A "Delete all my data" button clears everything.
- CAPTCHAs and verification steps are not handled. Complete them yourself.

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/autofill-ai.git
   ```
2. Open `chrome://extensions` in Chrome and turn on **Developer mode**.
3. Click **Load unpacked** and select the project folder.
4. Open the extension's settings, add your API key, choose a provider and model, and upload your resume.

No build step or external libraries are needed.

## Usage

- Click the extension icon and press **Fill this page**, use `Alt+Shift+F`, or right-click and choose the fill option.
- On multi-step forms, click **Fill again** after each step.
- Use the floating panel to review each field, edit values, undo, or stop a run.

## Project structure

```
manifest.json     Extension manifest (MV3)
background.js     Service worker: LLM calls and message routing
content.js        Page scanning, field filling, floating panel, safe click guard
llm.js            Provider adapter layer (Gemini, OpenAI, Anthropic, custom)
models.js         Fallback model presets
popup.*           Popup UI
options.*         Settings, profile editor, resume storage
```

## Debugging

- Service worker logs: `chrome://extensions` → your extension → **Inspect views: service worker**.
- Page logs: open DevTools (F12) on the form page and check the console for `console.debug` lines showing each field and click, with the method used and whether it succeeded.
- If a site's dropdown or upload widget doesn't work, copy the element's HTML (right-click → Inspect) and open an issue with it.

## Known limitations

Some sites use heavily customized widgets (certain Workday and Greenhouse setups, for example), so results can vary. Always check the filled form before you submit. You need your own API key, and usage costs depend on your provider.

## Contributing

Issues and pull requests are welcome. For site-specific problems, include the failing element's HTML and the console logs.

🤝 Let's Connect
LinkedIn: [Vaibhav Singhal](https://in.linkedin.com/in/vaibhav-singhal-iit-ropar)
Email: vaibhavsinghal2808@gmail.com
Location: Noida, Uttar Pradesh, India

<p align="center"> <img src="https://komarev.com/ghpvc?username=WebBhav&label=Profile%20views&color=0e75b6&style=flat" alt="Profile Views" /> </p>

## License

MIT. Replace this section if you choose a different license.
