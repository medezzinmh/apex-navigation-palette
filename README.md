# Navigation Palette

Quickly find and open pages from your Oracle APEX navigation menu and pin frequently used pages as favorites.

![Navigation Palette in Oracle APEX showing page search and a pinned favorite](./navigation-palette.gif)

---

## ✨ Features

- Open the palette from the application header or with **Ctrl+K** / **⌘K**.
- Search page names with or without accents.
- Use the arrow keys to browse results, **Enter** to open a page, and **Esc** to close the palette.
- Pin pages to **Favorites** and keep them after a reload.
- Choose English or French and customize the placement of the **Search** button.

---

## ⚠️ Requirements

- Oracle APEX 26.1 or later.
- An APEX navigation menu that renders the page links to include in the palette.
- An authenticated session for the supplied plug-in configuration.

No additional database tables are required.

---

## 🚀 Installation

1. Import the plug-in SQL export into your APEX application.
2. Create a Dynamic Action:
   - Event: **Page Load**
   - Action: **Navigation Palette**
3. Set the language and button placement if needed (see below).

---

## ⚙️ Configuration

| Setting | Default | Description |
| --- | --- | --- |
| **Language** | English (`en`) | Choose English (`en`) or French (`fr`) for the palette interface. |
| **Button Mount Selector** | `.t-Header-navBar--center` | jQuery selector for the container that holds the **Search** button. |

---

## 🧠 How It Works

The plug-in reads the links already rendered in the APEX navigation menu. It uses the current links to open pages, while APEX continues to enforce page access.

When you star a page, the plug-in stores its reference in the browser’s **localStorage**, separately for each application and user. A saved favorite appears when its link is available in the current menu.

---

## 📸 Demo

Open **Search**, find a page from the navigation menu, and click its star. Switch to **Favorites**, then reload the page and reopen the palette to see the saved shortcut.

👉 [Live Demo](https://medezzinmh.com/sites/r/byteapex/apex-dev-hub/nav-palette)

---

## 🐛 Issues & Support

Use [GitHub Issues](https://github.com/medezzinmh/apex-navigation-palette/issues).

---

## 📄 License

[MIT License](LICENSE)

---

## 👤 Author

**Mahmoudi Mohamed Ezzin**  
Oracle APEX Developer
