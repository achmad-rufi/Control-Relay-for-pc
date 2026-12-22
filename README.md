# Control Relay for PC (ESP32 Hardware Concept)

> *"I created this project to overcome my anxiety about having a PC with decent specifications, but I couldn't take it anywhere."*

Konsep perangkat keras kendali daya/sakelar PC jarak jauh berbasis **ESP32** dan **dua modul relay 1-channel** untuk menyalakan atau memantau beban indikator dari jauh.

---

## Struktur Repositori

```text
Control-Relay-for-pc/
├── hardware/
│   └── schematic.png    # Diagram pengkabelan ESP32 dengan 2 modul relay dan indikator LED
├── .gitignore
├── LICENSE
└── README.md
```

---

## Skematik Rangkaian

![Skematik Control Relay for PC](hardware/schematic.png)

* **Kontroler:** Board pengembangan **ESP32**.
* **Aktuator:** **2× Modul Relay 1-Channel** (`VCC`, `GND`, `IN` terhubung ke jalur catu daya `5V`/`GND` dan dua pin GPIO ESP32).
* **Indikator / Beban Uji:** Dua LED uji pada terminal `COM` dan `NO` masing-masing modul relay.

---

## Status

Repositori saat ini berisi skematik pengkabelan perangkat keras; kode firmware ESP32 belum diunggah ke repositori ini.

---

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
