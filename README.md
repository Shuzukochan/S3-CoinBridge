<h1 align="center">S3-CoinBridge</h1>

<p align="center">
  <b>Tiếng Việt</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  Bo trung gian (carrier board) cho <b>ESP32-S3 DevKitC-1</b>, nhận xung từ bộ nhận tiền xu <b>JY-133A</b> qua opto cách ly và cấp nguồn 12 V cho đầu đọc — dùng trong tủ photobooth.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white" alt="KiCad 10">
  <img src="https://img.shields.io/badge/MCU-ESP32--S3%20DevKitC--1-E7352C?logo=espressif&logoColor=white" alt="ESP32-S3">
  <img src="https://img.shields.io/badge/PCB-2%20l%E1%BB%9Bp%20%C2%B7%2070%20%C3%97%2062%20mm-2E7D32" alt="2 layers, 70 x 62 mm">
  <img src="https://img.shields.io/badge/ERC%20%2F%20DRC-0%20l%E1%BB%97i-brightgreen" alt="ERC/DRC 0">
  <img src="https://img.shields.io/badge/Revision-v2.1-orange" alt="v2.1">
</p>

<p align="center">
  <img src="docs/S3-CoinBridge-front.png" width="85%" alt="S3-CoinBridge – 3D render">
</p>

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Thông số](#thông-số)
- [Nguyên lý hoạt động](#nguyên-lý-hoạt-động)
- [Đấu nối](#đấu-nối)
- [Đọc xung trên ESP32-S3](#đọc-xung-trên-esp32-s3)
- [Hình ảnh](#hình-ảnh)
- [Danh sách linh kiện (BOM)](#danh-sách-linh-kiện-bom)
- [Đặt mạch](#đặt-mạch)
- [Mở dự án](#mở-dự-án)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)

## Tổng quan

Bộ nhận xu **JY-133A** chạy 12 V và báo mỗi đồng xu hợp lệ bằng một xung **open-collector kéo xuống GND**. ESP32-S3 chỉ chịu 3.3 V, nên **S3-CoinBridge** đứng giữa:

- cấp **12 V** từ nguồn tổ ong cho JY-133A (có chống cắm ngược và tụ lọc),
- chuyển xung 12 V → 3.3 V bằng **optocoupler PC817**, cách ly hoàn toàn phía ESP32 với phía 12 V,
- có **LED báo nguồn** và **LED nháy theo từng xung xu** để kiểm tra nhanh khi lắp đặt.

Kit ESP32-S3 cắm thẳng lên hai hàng header cái và chạy bằng nguồn **USB** nối với máy tính (Mac mini); bo không cấp nguồn cho kit.

## Thông số

| Thông số | Giá trị |
|---|---|
| Kích thước | 70 × 62 mm, 4 lỗ M3 |
| PCB | 2 lớp, 1.6 mm, đồng 1 oz, mặt dưới phủ đồng GND |
| Nguồn vào | 12 V DC (terminal vặn vít 5.08 mm) |
| Chống ngược cực | Diode Schottky SS34 (3 A) |
| Tụ lọc 12 V | 220 µF + 100 nF |
| Cách ly tín hiệu | PC817 (DIP-4) |
| Ngõ ra tới ESP32 | **GPIO5**, kích mức thấp, kéo lên 3V3 qua 10 kΩ |
| Kiểm tra thiết kế | ERC 0 · DRC 0 · 0 pad chưa nối |

## Nguyên lý hoạt động

```mermaid
flowchart LR
    PSU[Nguồn tổ ong 12 V] -->|J1| D1[SS34] --> V12((+12V))
    V12 --> C[C1 220 µF + C2 100 nF]
    V12 -->|J2 chân 1| JY[JY-133A]
    V12 --> R2[R2 1 kΩ] --> L2[LED2 COIN] --> OPT[PC817<br/>LED]
    OPT -->|J2 chân 2: COIN| JY
    OPT -. cách ly quang .-> TR[PC817<br/>transistor]
    TR -->|kéo xuống| G5[GPIO5]
    V33((3V3 của kit)) --> R3[R3 10 kΩ] --> G5
    G5 --> C3[C3 100 nF → GND]
```

1. **Không có xu:** chân COIN của JY-133A hở → không có dòng qua LED của PC817 → transistor tắt → **GPIO5 = HIGH** (kéo lên bởi R3 10 kΩ).
2. **Có xu hợp lệ:** JY-133A kéo COIN xuống GND → dòng chạy từ +12 V qua R2, LED2 và LED của PC817 → transistor dẫn → **GPIO5 = LOW**, LED2 (xanh) nháy.
3. **C3 100 nF** cùng R3 tạo bộ lọc RC (~1 ms) để chống xung nhiễu trên dây dài.

Dòng qua LED opto khi có xu ≈ (12 V − 2.0 V − 1.2 V) / 1 kΩ ≈ **9 mA**, nằm trong vùng làm việc an toàn của PC817. LED1 (đỏ) báo nguồn qua R1 2.2 kΩ (~4.5 mA).

## Đấu nối

### J1 — Nguồn 12 V (terminal 5.08 mm, mép trái)

| Chân | Tín hiệu | Nối tới |
|:---:|---|---|
| 1 `(+)` | +12 V | `+V` của nguồn tổ ong |
| 2 `(−)` | GND | `COM` / `−V` của nguồn tổ ong |

### J2 — Bộ nhận xu JY-133A (XH 4 chân)

| Chân | Tín hiệu | Ghi chú |
|:---:|---|---|
| 1 | +12 V | Nguồn cho JY-133A |
| 2 | COIN | Ngõ ra xung open-collector của JY-133A |
| 3 | GND | Mass |
| 4 | NC | Không dùng |

> [!WARNING]
> Màu dây của cáp JY-133A khác nhau tuỳ lô hàng. Đối chiếu nhãn chân trên đầu đọc trước khi cắm, đừng dựa vào màu dây.

### Kit ESP32-S3 (J3 / J4)

| Chân header | Tín hiệu |
|---|---|
| J3 chân 1 | 3V3 (nuôi trở kéo lên) |
| **J3 chân 5** | **GPIO5 — xung xu** |
| J4 chân 1, 21, 22 | GND |

Cổng **USB** của kit quay ra mép trên, cắm cáp về Mac mini.

## Đọc xung trên ESP32-S3

Ví dụ Arduino đếm xu bằng ngắt cạnh xuống:

```cpp
constexpr int COIN_GPIO = 5;
volatile uint32_t coinCount = 0;
volatile uint32_t lastPulseMs = 0;

void IRAM_ATTR onCoin() {
  uint32_t now = millis();
  if (now - lastPulseMs > 20) {   // bỏ qua nhiễu < 20 ms
    coinCount++;
    lastPulseMs = now;
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(COIN_GPIO, INPUT);      // đã có trở kéo lên 10 kΩ trên bo
  attachInterrupt(digitalPinToInterrupt(COIN_GPIO), onCoin, FALLING);
}

void loop() {
  static uint32_t shown = 0;
  if (coinCount != shown) {
    shown = coinCount;
    Serial.printf("COIN %u\n", shown);
  }
}
```

> Một xu có thể tương ứng nhiều xung tuỳ cách cài đặt JY-133A (chế độ xung theo mệnh giá). Điều chỉnh cách tính tiền trong firmware cho khớp.

## Hình ảnh

| Mặt trên | Mặt dưới |
|:---:|:---:|
| <img src="docs/S3-CoinBridge-top.png" width="400" alt="Top"> | <img src="docs/S3-CoinBridge-bottom.png" width="400" alt="Bottom"> |

Sơ đồ nguyên lý: [`S3-CoinBridge-Schematic.pdf`](S3-CoinBridge-Schematic.pdf)

## Danh sách linh kiện (BOM)

| Ký hiệu | Giá trị | Footprint | Chức năng |
|---|---|---|---|
| U1 | PC817 | DIP-4 | Opto cách ly tín hiệu xu |
| D1 | SS34 (3 A / 40 V) | SMA | Chống cắm ngược nguồn |
| C1 | 220 µF / 25 V | Radial Ø8 mm | Lọc nguồn 12 V |
| C2, C3 | 100 nF | 0805 | Lọc nguồn / lọc nhiễu GPIO5 |
| R1 | 2.2 kΩ | 0805 | Hạn dòng LED nguồn |
| R2 | 1 kΩ | 0805 | Hạn dòng LED COIN + LED opto |
| R3 | 10 kΩ | 0805 | Kéo lên 3V3 cho GPIO5 |
| LED1 | Đỏ | 0805 | Báo nguồn 12 V |
| LED2 | Xanh lá | 0805 | Báo xung xu |
| J1 | KF301-2P 5.08 mm | Terminal vặn vít | Nguồn 12 V |
| J2 | XH 4P | XH vertical | Cáp JY-133A |
| J3, J4 | Header cái 1×22, 2.54 mm | THT | Cắm kit ESP32-S3 |
| H1–H4 | Lỗ M3 | — | Bắt trụ đồng vào tủ |

Danh sách linh kiện chi tiết (kèm nơi mua và giá tham khảo): [`BOM.md`](BOM.md) · [`BOM.csv`](BOM.csv)

## Đặt mạch

File sản xuất: [`S3-CoinBridge-Gerbers.zip`](S3-CoinBridge-Gerbers.zip) (Gerber RS-274X + file khoan, có `.gko` viền bo).

| Mục | Chọn |
|---|---|
| Layers / kích thước | 2 lớp, 70 × 62 mm |
| Độ dày / đồng | 1.6 mm, 1 oz |
| Bề mặt | HASL (có chì hoặc không chì) / ENIG |
| Màu mask | Tuỳ chọn |

## Mở dự án

Yêu cầu **KiCad 10**. Thư viện symbol (`S3-CoinBridge.kicad_sym`) và footprint (`S3-CoinBridge.pretty/`) nằm sẵn trong repo, nên chỉ cần:

```bash
git clone https://github.com/Shuzukochan/S3-CoinBridge.git
```

rồi mở `S3-CoinBridge.kicad_pro`.

## Cấu trúc thư mục

```text
S3-CoinBridge/
├── S3-CoinBridge.kicad_pro / _sch / _pcb   # Dự án KiCad
├── S3-CoinBridge.kicad_sym                 # Thư viện symbol
├── S3-CoinBridge.pretty/                   # Thư viện footprint (kèm logo)
├── S3-CoinBridge-Schematic.pdf             # Sơ đồ nguyên lý
├── Gerbers/, S3-CoinBridge-Gerbers.zip     # File sản xuất
├── BOM.md, BOM.csv                         # Danh sách linh kiện + link mua
├── docs/                                   # Ảnh render 3D
├── drc_report.txt, erc_report.txt          # Báo cáo kiểm tra thiết kế
└── LICENSE
```

## Giấy phép

Phát hành theo [CERN Open Hardware Licence v2 – Permissive](LICENSE) · © 2026 Shuzukochan
