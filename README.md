



# 🎫 IT Help Desk Lab — Spiceworks

A hands-on IT support ticketing lab built using Spiceworks Cloud Help Desk.
This project simulates real-world helpdesk scenarios covering the full ticket
lifecycle from submission to resolution.

---

## 🛠️ Tools & Environment

| Tool | Purpose |
|---|---|
| Spiceworks Cloud Help Desk | Ticketing platform |
| Gmail | End-user ticket submission |
| Windows 11 | Lab environment (Lenovo Legion LOQ) |
| GitHub | Portfolio documentation |

---

## ⚙️ Lab Setup

- Platform: Spiceworks Cloud Help Desk (on.spiceworks.com)
- Organisation: ITsupportTest INC.CORP
- Support Email: help@itsupportlocal-200.on.spiceworks.com
- Technician: Ethan (Admin)
- Ticket submission method: Email to support inbox

<img width="1397" height="962" alt="Screenshot 2026-05-14 103407" src="https://github.com/user-attachments/assets/9aacc137-9937-4c03-9560-5f1f40b14e6e" />

---

## 🔄 Ticket Workflow

Every ticket in this lab follows this exact lifecycle:

```
User sends email
       ↓
Ticket auto-created in Spiceworks
       ↓
Technician assigns Category + Priority
       ↓
Internal Note added (technician logs steps taken)
       ↓
Public Comment sent (user informed of resolution)
       ↓
Status set to Resolved
       ↓
Ticket Closed + Screenshot taken
```

---

## 🎟️ Tickets Simulated

---

### Ticket #001 — WiFi Connectivity Issue

- **Category:** Network
- **Priority:** High
- **Submitted by:** Kasun Perera, Finance Department
- **Issue:** User unable to connect to WiFi since morning, had a meeting at 2pm
- **Steps Taken:**
  - Verified WiFi adapter status
  - Reset network stack
  - Flushed DNS cache
- **Resolution:** Connection restored after network reset
- **Status:** ✅ Closed



<img width="910" height="470" alt="Screenshot 2026-05-14 110038" src="https://github.com/user-attachments/assets/49b0fdc3-c40d-4ceb-8fce-f84e247fed2f" />

---

### Ticket #002 — Password Reset Request

- **Category:** Access
- **Priority:** High
- **Submitted by:** Priya Mendis, HR Department
- **Issue:** User locked out of account after multiple failed login attempts
- **Steps Taken:**
  - Verified user identity via employee records
  - Unlocked account
  - Reset password and issued temporary credentials
- **Resolution:** User regained access, advised to change password immediately
- **Status:** ✅ Closed

<img width="1400" height="900" alt="Screenshot 2026-05-14 222030" src="https://github.com/user-attachments/assets/7ee298cc-572c-446b-829d-0da6154b2708" />

---

### Ticket #003 — Monitor Not Displaying

- **Category:** Hardware
- **Priority:** Medium
- **Submitted by:** Nuwan Silva, Accounts Department
- **Issue:** Monitor showing black screen despite power being on
- **Steps Taken:**
  - Advised user to check display cable connections
  - Asked user to verify correct input source selected on monitor
  - Confirmed issue resolved after cable reseated
- **Resolution:** Loose display cable identified and reseated, monitor restored
- **Status:** ✅ Closed

<img width="1390" height="917" alt="Screenshot 2026-05-14 223227" src="https://github.com/user-attachments/assets/25573b56-7d04-40c2-ba36-d07f5a141158" />



---

## 📁 Repository Structure

```
it-helpdesk-lab/
├── README.md
├── SOP.md
└── evidence/
    ├── dashboard.png
    ├── ticket-001-open.png
    ├── ticket-001-closed.png
    ├── ticket-002-open.png
    ├── ticket-002-closed.png
    ├── ticket-003-open.png
    ├── ticket-003-closed.png
    ├── ticket-004-open.png
    
```

---

## 📋 Skills Demonstrated

- Ticket triage and prioritisation
- Category classification (Hardware, Software, Network, Access)
- Internal vs public communication
- End-to-end ticket lifecycle management
- IT support documentation and evidence collection

---

## 📄 SOP

See [SOP.md](./SOP.md) for the full Standard Operating Procedure covering
how each ticket category is handled.


