Absolutely! Below is a **fully polished, markdown-perfect, GitHub-ready README.md** — beautifully formatted, clean, and ready for you to **copy & paste directly** into GitHub.

---

# 📛 ERPNext Employee ID Card Print Format (A4 – Dual Layout)

A clean and customizable ERPNext print format that generates **two employee ID cards per A4 sheet**, each with **front and back designs**.
Built using Jinja + CSS and optimized for ERPNext's PDF engine, this template is perfect for HR departments, PVC card printers, and organizations requiring professional staff identification cards.

---

## 🚀 Features

* ✔ **Two ID cards per A4 sheet**
* ✔ **Front + Back layout**
* ✔ Dynamic data using ERPNext Jinja templating
* ✔ Supports **employee photos**, watermarks, signatures & QR codes
* ✔ Optimized for PDF export and real printing (cm-accurate sizes)
* ✔ Clean modular structure (HTML + CSS in separate files)
* ✔ Easily customizable brand colors, logos, and layout

---

## 📸 Preview

> *(Add your final printed output screenshot here)*
> Place your image at:

```
/assets/preview.png
```

---

## 📂 Repository Structure

```
erpnext-id-card-print-format/
│
├── src/
│   ├── id_card_template.html     # Main Jinja/HTML print format
│   ├── id_card_styles.css        # Stylesheet for A4 and card layout
│
├── assets/
│   ├── preview.png               # Optional preview screenshot
│
├── README.md                     # Project documentation
└── LICENSE                       # Open-source license (optional)
```

---

## 🛠 Installation (ERPNext)

### 1️⃣ Create a New Print Format

Navigate to:

**ERPNext → Settings → Print Format → New**

Set:

* **Module:** HR
* **Custom Format:** ✔
* **Print Format Type:** Jinja
* **HTML Format:** ✔

---

### 2️⃣ Add the HTML Template

Open:

```
src/id_card_template.html
```

Copy the entire file → paste into the **HTML field** of your print format.

---

### 3️⃣ Add the CSS

Open:

```
src/id_card_styles.css
```

Copy all contents → paste into the **"Styles" or "CSS"** section of the print format.

---

### 4️⃣ Ensure Employee Images Are Set

In Employee Doctype:

* Set the **Image** field
* The template uses `{{ doc.image | abs_url }}` so PDF renders correctly

---

### 5️⃣ Print or Export

Go to any Employee → **Print → Select This Template**
You will see:

* 🪪 **Front** (top card)
* 🪪 **Back** (bottom card)

For **two cards per A4 sheet**.

---

## 🎨 Customization Guide

### Change Card Dimensions

Edit `id_card_styles.css`:

```
width: 9.2cm;
height: 5.7cm;
```

### Replace Company Logo / Watermark

Change:

```
/files/fgyhggggggg.svg
```

### Update QR Code

Replace the website URL:

```
https://api.qrserver.com/v1/create-qr-code/?data=https://greenhouseintdev.com
```

Or use dynamic values:

```
?data={{ doc.name }}
```

---

## 💡 Future Enhancements

You may add:

* Employee-specific QR codes
* Barcode integration
* Multi-language versions
* Theme variations (dark, blue, corporate, etc.)
* PVC card printer dimensions

---

## 🤝 Contributing

Contributions are welcome!
Submit pull requests for:

* New styles
* Bug fixes
* Additional templates
* Improved print alignment

---

## 📄 License

MIT License recommended.
(Ask me if you'd like a LICENSE file generated.)

---

## 👤 Author

**Gershon Adjei Otinkorang**
Innovative IT Specialist & Cloud Engineer
Ghana 🇬🇭
