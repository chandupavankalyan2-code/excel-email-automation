# 📊 Excel Report Email Automation

Automatically read an Excel file, calculate key stats, and email a professional report — all with Python.

Built in **15 minutes** as part of my daily Python learning challenge.

---

## 🚀 What it does

- Reads a sales Excel file using `pandas`
- Calculates total sales, average sales, and top performer
- Builds a clean email summary with the stats
- Attaches the Excel file automatically
- Sends it via Gmail using `smtplib`

---

## 📁 Project Structure

```
excel-email-automation/
│
├── sales.py       # Generates sample Excel data
├── report.py      # Main script — reads Excel & sends email
├── .gitignore     # Keeps credentials & data files safe
└── README.md      # You're reading it!
```

---

## ⚙️ Setup

### 1. Install dependencies

```bash
pip install pandas openpyxl
```

### 2. Generate sample data

```bash
python sales.py
```

### 3. Set up Gmail App Password

1. Go to [myaccount.google.com](https://myaccount.google.com)
2. Search **"App Passwords"**
3. Create one → name it `Python Report`
4. Copy the 16-character password

### 4. Update config in `report.py`

```python
SENDER_EMAIL   = "your_email@gmail.com"
APP_PASSWORD   = "xxxx xxxx xxxx xxxx"
RECEIVER_EMAIL = "receiver@gmail.com"
```

### 5. Run it!

```bash
python report.py
```

---

## 📧 Sample Email Output

```
Hi there 👋,

Here is today's automated Sales Report:

📊 Summary
─────────────────────────────────
Total Sales      : €53,700
Average Sales    : €13,425
🏆 Top Performer : Charlie (€17,400)
─────────────────────────────────

The full Excel report is attached.

Cheers,
Python Bot 🤖
```

---

## 🛠️ Built With

| Library | Purpose |
|---------|---------|
| `pandas` | Read & analyse Excel data |
| `openpyxl` | Handle `.xlsx` files |
| `smtplib` | Send emails via Gmail |
| `email` | Build email with attachments |

---

## 📅 Next Steps

- [ ] Schedule to run every morning automatically
- [ ] Add a sales chart image to the email
- [ ] Support multiple Excel sheets
- [ ] Send to multiple recipients

---

## 🙋 About

Part of my **#15MinPython** challenge — one small Python project every day.

Follow me on LinkedIn for daily projects → [Your LinkedIn URL]

---

⭐ Star this repo if it was useful!
