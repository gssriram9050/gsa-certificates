<p align="center">
  <img src="assets/banner.svg" alt="GSA Certificate of Participation Generator" width="100%">
</p>

<p align="center">
  <img alt="Google Student Ambassador 2026" src="https://img.shields.io/badge/Google%20Student%20Ambassador-2026-4285F4?style=for-the-badge&logo=google&logoColor=white">
  <img alt="Static single file" src="https://img.shields.io/badge/Static%20Site-Single%20File-34A853?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-FBBC05?style=for-the-badge&logo=github&logoColor=black">
  <img alt="100% in-browser" src="https://img.shields.io/badge/Privacy-100%25%20In--Browser-EA4335?style=for-the-badge">
</p>

<p align="center">
  <a href="#-at-a-glance">Overview</a> &nbsp;·&nbsp;
  <a href="#-screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#-workflow">Workflow</a> &nbsp;·&nbsp;
  <a href="#-sessions">Sessions</a> &nbsp;·&nbsp;
  <a href="#-exports">Exports</a> &nbsp;·&nbsp;
  <a href="#-architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#-add-a-session">Add a Session</a> &nbsp;·&nbsp;
  <a href="#-deployment">Deploy</a> &nbsp;·&nbsp;
  <a href="#-support">Support</a>
</p>

A static, single-file web app where participants of **Google Student Ambassador Program 2026** sessions generate their own Certificate of Participation. Pick a session, enter a name, check the live preview, then download or print. No backend, no sign-up, nothing uploaded.

---

## ✨ At a Glance

<table>
  <tr>
    <td align="center" width="25%"><h3>🎯</h3><b>Session Picker</b><br><sub>Choose a session on load, switch any time, or open a direct link</sub></td>
    <td align="center" width="25%"><h3>👁️</h3><b>Live Preview</b><br><sub>Real-time canvas render over the official template</sub></td>
    <td align="center" width="25%"><h3>🔒</h3><b>Locked Details</b><br><sub>Event, date and signature are fixed. Participants type only their name</sub></td>
    <td align="center" width="25%"><h3>📥</h3><b>PNG · PDF · Print</b><br><sub>High-resolution output that matches the preview exactly</sub></td>
  </tr>
  <tr>
    <td align="center"><h3>🔤</h3><b>Smart Name Fit</b><br><sub>Long names scale down automatically and stay centered</sub></td>
    <td align="center"><h3>🎨</h3><b>Google Dark Theme</b><br><sub>Blue, red, yellow and green accents, fully responsive</sub></td>
    <td align="center"><h3>🛡️</h3><b>Private by Design</b><br><sub>Files are generated locally. Your name never leaves the browser</sub></td>
    <td align="center"><h3>⚡</h3><b>Zero Setup</b><br><sub>One HTML file with embedded templates. Works on any static host</sub></td>
  </tr>
</table>

## 📸 Screenshots

<table>
  <tr>
    <td width="40%" valign="top" align="center"><img src="assets/screenshot-picker.png" alt="Session picker"><br><sub><b>Session picker</b></sub></td>
    <td width="40%" valign="top" align="center"><img src="assets/screenshot-generator.png" alt="Certificate generator"><br><sub><b>Generator with live preview</b></sub></td>
    <td width="20%" valign="top" align="center"><img src="assets/screenshot-mobile.png" alt="Mobile view"><br><sub><b>Mobile</b></sub></td>
  </tr>
</table>

## 🔄 Workflow

<p align="center">
  <img src="assets/workflow.svg" alt="Participant workflow: select a session, enter your name, review the preview, download or print" width="100%">
</p>

## 🎓 Sessions

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/certificate-product-understanding.png" alt="Product Understanding certificate sample"><br>
      <h3>🔵 Product Understanding</h3>
      <b>Product Understanding Session: Study Notebook</b><br><br>
      🗓️ <b>27 Nov 2026</b><br>
      📍 Karpagam College of Engineering<br>
      🏷️ Initiative: Product Understanding<br>
      🔗 <code>#product-understanding</code><br>
      📄 <code>GSA_Certificate_of_Participation_&lt;Name&gt;</code>
    </td>
    <td width="50%" valign="top">
      <img src="assets/certificate-product-trial.png" alt="Product Trial certificate sample"><br>
      <h3>🟢 Product Trial</h3>
      <b>Game On: Imagine the Impossible</b><br><br>
      🗓️ <b>28 Nov 2026</b><br>
      🎨 Event title is part of the template artwork<br>
      🏷️ Fields filled: name, date, signature<br>
      🔗 <code>#game-on</code><br>
      📄 <code>GSA_Certificate_Game_On_&lt;Name&gt;</code>
    </td>
  </tr>
</table>

<sub>Sample name shown for illustration. Both sessions carry the same authorized signature: <b>G.S.Sriram</b> · Sriram G S · GID: 14440. Dates use the <code>dd Mon yyyy</code> format everywhere.</sub>

## 📤 Exports

<table>
  <tr>
    <td align="center" width="33%"><h3>🖼️ PNG</h3><b>2576 × 1858 px</b><br><sub>Lossless image straight from the canvas</sub></td>
    <td align="center" width="33%"><h3>📄 PDF</h3><b>Landscape, single page</b><br><sub>Full-resolution image via jsPDF 2.5.1</sub></td>
    <td align="center" width="33%"><h3>🖨️ Print</h3><b>A4 landscape, no margins</b><br><sub>Certificate only. Site header, footer and controls are hidden</sub></td>
  </tr>
</table>

## 🧱 Architecture

```mermaid
flowchart LR
    subgraph CFG["SESSIONS config"]
        T["Template PNG (base64)"]
        L["Locked text"]
        M["Placement map"]
    end
    N["Participant name"] --> C{{"Canvas 2576 × 1858"}}
    T --> C
    L --> C
    M --> C
    C --> P["Live preview"]
    C --> PNG["PNG download"]
    C --> PDF["PDF (jsPDF)"]
    C --> PR["Print"]

    classDef cfg fill:#4285F4,stroke:#4285F4,color:#fff
    classDef core fill:#FBBC05,stroke:#FBBC05,color:#202124
    classDef out fill:#34A853,stroke:#34A853,color:#fff
    classDef input fill:#EA4335,stroke:#EA4335,color:#fff
    class T,L,M cfg
    class C core
    class P,PNG,PDF,PR out
    class N input
```

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-4285F4?style=flat-square&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-34A853?style=flat-square&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-FBBC05?style=flat-square&logo=javascript&logoColor=black">
  <img alt="Canvas API" src="https://img.shields.io/badge/Canvas%20API-EA4335?style=flat-square">
  <img alt="jsPDF 2.5.1" src="https://img.shields.io/badge/jsPDF-2.5.1-4285F4?style=flat-square">
  <img alt="Google Fonts" src="https://img.shields.io/badge/Fonts-Outfit%20%2B%20Mrs%20Saint%20Delafield-34A853?style=flat-square&logo=googlefonts&logoColor=white">
</p>

<details>
<summary><b>📁 Project structure</b></summary>

```
gsa-certificates/
├── index.html          # Complete app: markup, styles, scripts, embedded templates
├── README.md           # Project documentation
└── assets/             # README images (banner, workflow, screenshots, samples)
```

</details>

<details>
<summary><b>⚙️ Session configuration</b></summary>

Each session lives in the `SESSIONS` object, keyed by its URL hash. The picker cards and session switch are generated from it.

```js
"game-on": {
  tab: "Product Trial",              // label on the session switch
  eyebrow: "Session 2",              // small label on the picker card
  accent: "#34A853",                 // card and switch accent color
  title: "Product Trial",            // session name
  sub: "Game On: Imagine the Impossible",
  dateLabel: "28 Nov 2026",          // dd Mon yyyy
  filePrefix: "GSA_Certificate_Game_On",
  template: TEMPLATE_GAME_ON,        // base64 PNG data URI
  locked: { date: "28 Nov 2026", signature: "G.S.Sriram", sigName: "Sriram G S", sigId: "GID: 14440" },
  summary: [["Event", "Game On: Imagine the Impossible"], ["Date", "28 Nov 2026"]],
  fields: {                          // placement map, in template pixels (2576 × 1858)
    name: { cx: 1288, w: 1446, y: 987, gap: 20, size: 78, weight: 500 }
    // date, signature, sigName, sigId ...
  }
}
```

| Placement key | Meaning |
|---|---|
| `cx`, `w`, `y` | Center, width and vertical position of the blank line |
| `gap` | Distance of the text baseline above the line |
| `size`, `weight` | Starting font size and weight. Text shrinks to fit (minimum 18 px) |
| `maxW` | Optional widest size before scaling down (default `w − 40`) |
| `font`, `ink` | Optional font family and color override |

Set `SHOW_GUIDES = true` temporarily to draw dashed boxes around each field while adjusting positions.

</details>

## ➕ Add a Session

```mermaid
flowchart LR
    A["1. Export design as 2576 × 1858 PNG"] --> B["2. Convert to base64 data URI"]
    B --> C["3. Measure blank lines: cx, w, y"]
    C --> D["4. Add an entry to SESSIONS"]
    D --> E["5. Reload and test PNG, PDF, Print"]
    classDef s fill:#4285F4,stroke:#4285F4,color:#fff
    class A,B,C,D,E s
```

The new card, switch button and direct link (`#<session-key>`) appear automatically. Test with a short name and a very long name before publishing.

## 🚀 Deployment

<table>
  <tr>
    <td align="center" width="33%"><h3>1️⃣</h3><b>Push</b><br><sub>Add <code>index.html</code>, <code>README.md</code> and <code>assets/</code> to the <code>gsa-certificates</code> repository</sub></td>
    <td align="center" width="33%"><h3>2️⃣</h3><b>Enable Pages</b><br><sub><b>Settings → Pages</b>, then set the source to <code>main</code> branch, root <code>/</code></sub></td>
    <td align="center" width="33%"><h3>3️⃣</h3><b>Share</b><br><sub>Send the Pages URL, or a direct session link such as <code>…/gsa-certificates/#game-on</code></sub></td>
  </tr>
</table>

**Requirements:** a current version of Chrome, Edge, Firefox or Safari (desktop or mobile). The web fonts and PDF library load from the internet. Offline, PNG export still works with fallback fonts, and PDF export is unavailable.

## 🔧 Troubleshooting

| | Issue | Fix |
|---|---|---|
| 🔘 | Buttons are disabled | Enter a name. They activate as soon as the field has content |
| 📄 | PDF does not download | Check the connection and reload. The PDF library loads from cdnjs |
| 🔤 | Fonts look different | Reload once online so the fonts load before exporting |
| 📱 | Download blocked on mobile | Allow downloads for the site in browser settings |
| 🖨️ | Print shows extra content | Use the **Print** button on the page, not the browser's own print command |

## 📩 Support

<table>
  <tr>
    <td align="center">
      <h3>Sriram G S</h3>
      <b>Google Student Ambassador</b> · GID: 14440<br>
      Karpagam College of Engineering<br><br>
      <a href="mailto:gssriram9050@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-gssriram9050%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
      <a href="https://www.linkedin.com/in/gssriramofficial"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-gssriramofficial-4285F4?style=for-the-badge&logo=linkedin&logoColor=white"></a><br><br>
      <sub>Need a correction to the certificate or the event details? Contact the ambassador.</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <sub>© 2026 Sriram G S. All rights reserved.<br>Google and the Google logo are trademarks of Google LLC.</sub>
</p>
