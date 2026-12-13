# 📊 1-Minute Candlestick Data Vault (XAUUSD & BTCUSD • 2017 – 2026)

Kho dữ liệu nến **M1 chuẩn Dukascopy Swiss Bank** (múi giờ Việt Nam **UTC+7**) phục vụ **Backtest Replay & Live Sync** cho ứng dụng `app_daily_trading`.

---

## 🗂️ Cấu Trúc Kho Dữ Liệu Đồng Bộ

| Khu vực | Đường dẫn | Phạm vi | Định dạng | Mục đích |
| :--- | :--- | :--- | :--- | :--- |
| **Kho Lịch Sử Đầy Đủ (2017–2026)** | `dukascopy_archive/XAUUSD/YYYY-MM.json.gz` | **2017-01 → 2026-12** (120 tháng) | `.json.gz` (Gzip) | Nạp tức thì theo từng tháng (~550 KB/tháng, 0 lag, không tốn RAM khởi động) |
| **Kho Lịch Sử Đầy Đủ (2017–2026)** | `dukascopy_archive/BTCUSD/YYYY-MM.json.gz` | **2017-05 → 2026-12** (116 tháng) | `.json.gz` (Gzip) | Nạp tức thì theo từng tháng (~800 KB/tháng, chạy 24/7 cả T7 & CN) |
| **Chỉ Mục Tổng Hợp** | `dukascopy_archive/manifest.json` | **2017 – 2026** | `.json` | Thống kê số tháng, số ngày, tổng nến & dung lượng từng năm |
| **Rolling Master (Live / Gần nhất)** | `XAUUSD_M1_DUKASCOPY_MASTER.csv` / `BTCUSD_M1_DUKASCOPY_MASTER.csv` | **2025 – 2026** | `.csv` | Tự động đồng bộ nến M1 mới nhất từ Dukascopy API & MT5 Live |

---

## 📈 Thống Kê Chi Tiết Kho Lịch Sử (`dukascopy_archive/`)

### 🥇 XAUUSD — 120 tháng • 3,089 ngày • 3,524,133 nến M1 (66.37 MB)
| Năm | Số tháng | Số ngày giao dịch | Tổng nến M1 | Dung lượng Gzip |
| :---: | :---: | :---: | :---: | :---: |
| **2026** | 12 | 294 | 336,980 | 6.85 MB |
| **2025** | 12 | 310 | 354,116 | 6.94 MB |
| **2024** | 12 | 312 | 355,593 | 6.77 MB |
| **2023** | 12 | 309 | 352,969 | 6.46 MB |
| **2022** | 12 | 311 | 354,933 | 6.78 MB |
| **2021** | 12 | 310 | 354,346 | 6.67 MB |
| **2020** | 12 | 311 | 355,495 | 6.77 MB |
| **2019** | 12 | 312 | 353,287 | 6.26 MB |
| **2018** | 12 | 311 | 353,626 | 6.41 MB |
| **2017** | 12 | 309 | 352,788 | 6.48 MB |

### ₿ BTCUSD — 116 tháng • 3,414 ngày • 4,633,796 nến M1 (89.38 MB)
| Năm | Số tháng | Số ngày giao dịch | Tổng nến M1 | Dung lượng Gzip |
| :---: | :---: | :---: | :---: | :---: |
| **2026** | 12 | 347 | 496,465 | 9.85 MB |
| **2025** | 12 | 365 | 523,541 | 10.56 MB |
| **2024** | 12 | 365 | 521,594 | 10.4 MB |
| **2023** | 12 | 365 | 487,139 | 9.09 MB |
| **2022** | 12 | 365 | 505,407 | 9.66 MB |
| **2021** | 12 | 365 | 523,884 | 10.83 MB |
| **2020** | 12 | 364 | 495,175 | 9.28 MB |
| **2019** | 12 | 364 | 489,823 | 8.76 MB |
| **2018** | 12 | 312 | 364,756 | 6.66 MB |
| **2017** | 8 | 202 | 226,012 | 4.28 MB |

---
*Cập nhật tự động: 2026-12-13T09:07:52.396Z*
