# ⚡ Poltavaoblenergo Power Outage Schedule — Home Assistant (HACS)

> **[🇺🇦 Українська версія (Ukrainian)](README.uk.md)**

Lightweight **Home Assistant** custom integration (with **HACS** support) that tracks live **hourly power outage schedules** for **Poltava and Poltava Oblast, Ukraine** (JSC "POLTAVAOBLENERGO").

## ✨ Features
- Supports all queues and sub-queues (`1.1` – `6.2`).
- Clean, clutter-free sensors:
  - Current power status (`Power On`, `Scheduled Outage`, `Possible Outage`)
  - Next outage / power-on countdown & schedule details
- Includes Lovelace dashboard card examples (`lovelace_card_examples.yaml`).

## 🚀 Installation via HACS
1. Open **HACS** → **Integrations** → `⋮` → **Custom repositories**.
2. Add `https://github.com/Wano13158/Ha-poltava-power` as **Integration**.
3. Install, restart **Home Assistant**, and add your queue under **Settings → Devices & Services**.

---
> 🌐 **[Перейти до повного українського опису →](README.uk.md)**
