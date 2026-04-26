# 🏥 MEDcare — First Aid Assistance Web App

> A quick-access first aid guide built with vanilla HTML, CSS, and JavaScript.  
> *3rd Semester College Project*

---

## 📌 Overview

**MEDcare** is a lightweight, browser-based first aid reference app. Users can search for a medical emergency — like burns, CPR, or nosebleeds — and instantly get step-by-step instructions along with illustrative images to guide them through the situation.

No installations, no backend, no accounts. Just open it and go.

---

## ✨ Features

- 🔍 **Instant Search** — Type a keyword and get first aid instructions right away
- 📋 **Step-by-Step Guidance** — Clear, numbered instructions for each emergency
- 🖼️ **Visual Aids** — Images alongside instructions for better understanding
- 🚨 **Emergency Escalation** — Prompts users to call **102** for life-threatening situations
- 📱 **Responsive Design** — Works on mobile, tablet, and desktop via Tailwind CSS
- ⚡ **Zero Dependencies** — Pure HTML/CSS/JS, no build tools required

---

## 🗂️ Project Structure

```
MedCare/
├── index.html      # Landing page with hero section and call-to-action
├── index1.html     # Search page where users look up first aid info
├── data.js         # All first aid data and search logic
└── README.md       # Project documentation
```

---

## 🩺 Supported Search Topics

| Keyword | Coverage |
|---|---|
| `first aid` | What first aid is and when to use it |
| `burns` | Minor burn treatment + when to call 102 |
| `CPR` | Hands-only CPR steps for adults |
| `nosebleed` | How to stop and manage a nosebleed |
| `heart attack` | Warning signs and emergency steps |
| *(more...)* | Additional emergencies covered in data.js |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and layout |
| Tailwind CSS (v1) | Styling and responsive design |
| Vanilla JavaScript | Search logic and dynamic content rendering |

---

## 🚀 Getting Started

**Option 1 — VS Code Live Server (recommended)**

1. Clone the repository:
   ```bash
   git clone https://github.com/sumitnawde10/MEDcare.git
   ```
2. Open the folder in **VS Code**
3. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension if you haven't already
4. Right-click `index.html` → **Open with Live Server**
5. The app will open in your browser automatically

**Option 2 — Direct browser open**

Just double-click `index.html` — no server needed since there's no backend.

---

## 📸 App Flow

```
index.html  →  Click "Let's get the first aid"  →  index1.html
                                                        ↓
                                              Type a keyword (e.g. "burns")
                                                        ↓
                                           Step-by-step instructions appear
```

---

## 🔭 Future Enhancements

- [ ] Voice search support
- [ ] Expand the medical emergency database
- [ ] Add multi-language support
- [ ] Real-time chat with medical professionals
- [ ] Offline support via Service Workers (PWA)

---

## 👤 Author

**Utkarsh Mishra**  
GitHub: [@Utkarsh7106](https://github.com/Utkarsh7106)

---

*Built with ❤️ during 3rd Semester of college — first web project!*
