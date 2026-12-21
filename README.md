# ND69-1
KMUTT Non-Degree 2026 Module 1

# KMUTT ND69 — ND01: Embedded & Hardware (สรุปเนื้อหา Week 01 – Week 05)

> เอกสารสรุปองค์ความรู้ ประเด็นสำคัญ และผลการลงมือปฏิบัติ ตั้งแต่ระดับสถาปัตยกรรมชิป `ESP32-S3R8` บนบอร์ด `ES3C28P`, โครงสร้างหน่วยความจำ, ชุดเครื่องมือ `ESP-IDF`, ระบบปฏิบัติการ `FreeRTOS` ไปจนถึงการทดสอบเฟิร์มแวร์จริง

---

## 📌 ภาพรวมการเรียนรู้ตลอด 5 สัปดาห์

| สัปดาห์ | รูปแบบ | หัวข้อและสิ่งที่ได้เรียนรู้ |
|---|---|---|
| **Week 01** | Online | แนวโน้มระบบ Edge AI และ IoT ในยุค AI พร้อมทิศทางการพัฒนา Embedded Systems |
| **Week 02** | Online | สถาปัตยกรรมบอร์ด ES3C28P (ESP32-S3R8), หน่วยความจำ, อุปกรณ์ต่อพ่วง, ESP-IDF และพื้นฐาน Embedded C + FreeRTOS (15 บทเรียน) |
| **Week 03** | Online | การติดตั้ง ESP-IDF v6.1, การ Build/Flash โปรเจกต์ Hello World บน ESP32-S3 และการฝึก FreeRTOS ผ่าน Simulator / Digital Twin |
| **Week 04** | Onsite | ปฏิบัติการบนบอร์ดไมโครคอนโทรลเลอร์จริงสำหรับงาน IoT / ระบบควบคุมอัตโนมัติ และเฟิร์มแวร์ Edge AI / Secure IoT ร่วมกับเครื่องมือ No-Code |
| **Week 05** | Self-study | การทบทวนองค์ความรู้ ฝึกใช้งาน Git, GitHub และ GitHub Desktop เพื่อสรุปและเผยแพร่ผลงาน Mini-Project #1 |

---

## 🧩 1. สถาปัตยกรรมบอร์ด ES3C28P และชิป ESP32-S3R8

บอร์ด **ES3C28P** ใช้ชิปประมวลผล **ESP32-S3R8** (เทียบเท่าสเปกโมดูล `N16R8` แต่ใช้ Bare Chip พร้อมออกแบบสายอากาศ PCB บนบอร์ดเอง)

### สเปกหลักของชิป ESP32-S3R8
- **CPU:** Xtensa LX7 Dual-Core 32-bit ความเร็วสูงสุด **240 MHz**
- **หน่วยความจำ:** Internal SRAM 512 KB, ROM 384 KB, RTC SRAM 16 KB, **Octal PSRAM 8 MB** (ในแพ็กเกจชิป) และ **QSPI Flash 16 MB** (ภายนอก)
- **การเชื่อมต่อไร้สาย:** Wi-Fi 2.4 GHz (802.11 b/g/n) และ **Bluetooth 5.0 LE เท่านั้น** (ไม่รองรับ Bluetooth Classic BR/EDR)
- **USB ในตัว:** Native USB OTG + **USB-Serial/JTAG** บนขา GPIO19/20 ใช้สายเส้นเดียวทั้ง Flash, Monitor และ JTAG Debug
- **แรงดันไฟ:** ระบบลอจิก **3.3 V เท่านั้น** (ไม่รองรับ 5 V tolerant)

### อุปกรณ์ต่อพ่วงบนบอร์ด (On-board Peripherals)

| อุปกรณ์ | ชิป / โปรโตคอล | ขาที่ใช้งาน / หมายเหตุ |
|---|---|---|
| **จอแสดงผล** | ILI9341V (SPI 240×320) | GPIO10–13 (SPI), GPIO45 (Backlight), GPIO46 (DC) |
| **จอสัมผัส** | FT6336G (Capacitive Touch / I2C) | GPIO15–16 (แชร์ I2C กับ Audio Codec), GPIO17–18 (INT/RST) |
| **ระบบเสียง** | ES8311 Codec + FM8002E Amp + MEMS Mic | GPIO4–8 (I2S), GPIO1 (Amp Enable low-active) |
| **RGB LED** | WS2812 (Single-wire) | GPIO42 ขับผ่านโมดูล **RMT** เพื่อคุม Timing ให้แม่นยำ |
| **หน่วยความจำเสริม** | MicroSD (SDIO 4-bit) | GPIO38–41, 47–48 (ความเร็วสูง) |
| **ระบบไฟและแบตเตอรี่** | TP4054 (Charger) + LDO + ADC | GPIO9 วัดแรงดันแบตเตอรี่ผ่านวงจรแบ่งแรงดัน 1/2 |

### ⚠️ ข้อควรระวังด้านฮาร์ดแวร์และ Pinout
- **ขาว่างที่ใช้งานได้จริงมีเพียง 4 ขา:** คือ **GPIO 2, 3, 14, 21** (รองรับ UART1, SPI, I2C หรือ ADC แต่เลือกใช้ได้ทีละหน้าที่) และมี **UART0 Header (TX43/RX44)** แยกต่างหาก
- **ขาต้องห้ามเด็ดขาด:** **GPIO26–37** เป็นบัสของ Flash และ PSRAM และ **GPIO19–20** เป็น Native USB ห้ามนำไปใช้อย่างอื่น
- **Strapping Pins:** **GPIO 0, 45, 46** ใช้กำหนดโหมดตอน Boot ห้ามต่อวงจรภายนอกที่ดึงระดับแรงดันผิดทางตอนเปิดเครื่อง
- **กับดัก Native USB (ไม่มีชิป CH340/CP2102):** การเปิด Serial Port จะสั่ง DTR/RTS ทำให้บอร์ด **Auto-Reset** เสมอ จึงต้องเผื่อเวลา Settle Delay (~2.5 วินาที) และหากต้องการ Serial ที่นิ่งไม่รีเซ็ตควรใช้ **UART0 Header (GPIO43/44)** แทน

---

## 🧠 2. โครงสร้างและการจัดการหน่วยความจำ (Memory Architecture)

### เปรียบเทียบหน่วยความจำในมุมฮาร์ดแวร์

| ชนิดหน่วยความจำ | ขนาด | ลักษณะ (Volatile / Non-Volatile) | บทบาทและข้อจำกัดสำคัญ |
|---|---|---|---|
| **Internal SRAM** | 512 KB | Volatile (ในชิป) | เร็วที่สุด รองรับ Atomic และ **DMA Buffer** (SPI, I2S, RMT) |
| **RTC Memory** | 16 KB | Volatile (เลี้ยงไฟตอน Sleep) | เก็บ State หรือ Counter ข้าม Deep Sleep |
| **Octal PSRAM** | 8 MB | Volatile (ในแพ็กเกจ ผ่าน Cache) | ช้ากว่า SRAM ห้ามใช้กับ DMA/Atomic เหมาะกับ Network Stack, Framebuffer และ Audio Buffer |
| **QSPI Flash** | 16 MB | Non-Volatile (นอกชิป) | เก็บ Bootloader, Firmware (รันผ่าน **XIP**), NVS และ Filesystem เขียนได้ ~100K รอบ/Sector (4 KB) |
| **Mask ROM** | 384 KB | Non-Volatile (อ่านอย่างเดียว) | เก็บ First-stage Bootloader และ Download Mode จากโรงงาน |
| **eFuse** | บิตเฉพาะ | One-Time Programmable | เขียนทางเดียว (0→1) เก็บ MAC, **ADC Calibration**, Secure Boot / Flash Encryption Key |

### การจัดการหน่วยความจำในมุมเฟิร์มแวร์
- **Linker Regions & XIP:** โค้ดทั่วไปรันจาก Flash ผ่าน Cache (**IROM/DROM**) แต่โค้ด **ISR** ที่อาจทำงานระหว่างการเขียน/ลบ Flash (ช่วงที่ Cache ถูกปิด) ต้องย้ายมาไว้ใน Internal SRAM ด้วย `IRAM_ATTR`
- **Capability-based Allocation:** บน ESP-IDF ต้องเลือกจองหน่วยความจำให้ตรงความสามารถ เช่น `heap_caps_malloc(n, MALLOC_CAP_DMA)` สำหรับ DMA และตั้ง `CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL=16384` เพื่อบังคับให้ก้อนข้อมูลขนาด ≤ 16 KB ลง Internal SRAM เสมอ
- **Partition Table & NVS:** แบ่งพื้นที่ Flash 16 MB เป็น Bootloader, Partition Table, App (รองรับ OTA สลับ Slot), **NVS** (เก็บ Key-Value เช่น Wi-Fi SSID/Password พร้อม Wear Leveling) และ Storage
- **การตรวจสอบหน่วยความจำ:** ใช้ `heap_caps_get_minimum_free_size()` และ `uxTaskGetStackHighWaterMark()` เพื่อดูค่าต่ำสุดที่เคยเหลือ (High-water mark) ป้องกันอาการ Heap เต็มหรือ Stack Overflow ก่อนระบบแครช

---

## 🛠️ 3. ชุดเครื่องมือพัฒนา ESP-IDF (Toolchain & Workflow)

**ESP-IDF (Espressif IoT Development Framework)** คือเฟิร์มแวร์เฟรมเวิร์กอย่างเป็นทางการที่ทำงานบน FreeRTOS (ซึ่ง Arduino Core เองก็เป็นเพียง Wrapper ที่ครอบอยู่ด้านบนอีกชั้น)

### เหตุผลที่เลือกใช้ ESP-IDF สำหรับบอร์ด ES3C28P
- **ควบคุม Dual-Core และ FreeRTOS เต็มรูปแบบ:** แยก Task เสียง, จอภาพ และเครือข่ายไปรันคนละ Core ได้จริง
- **ปรับแต่งระดับลึกผ่าน `sdkconfig`:** เปิดใช้ Octal PSRAM 80 MHz, กำหนด `CONFIG_FREERTOS_HZ=1000`, เลือก Partition แบบ `SINGLE_APP_LARGE` และปรับขนาด Stack ได้ละเอียด
- **เข้าถึง Peripheral และ Security เต็มสเปก:** รองรับ RMT, I2S Duplex, Native USB-JTAG, OTA Rollback, Flash Encryption, Secure Boot v2 และ Core Dump

### คำสั่งหลักใน Workflow ประจำวัน
- **ตั้งค่าชิปเป้าหมาย (ครั้งแรก):** `idf.py set-target esp32s3`
- **ปรับแต่งค่าคอนฟิก:** `idf.py menuconfig`
- **คอมไพล์ แฟลช และดู Serial Monitor:** `idf.py -p <PORT> build flash monitor` (กด `Ctrl+]` เพื่อออก)
- **ล้างไฟล์ Build และวิเคราะห์ขนาดไบนารี:** `idf.py fullclean` และ `idf.py size`
- **ข้อควรระวังบน Windows:** ต้องใช้ **PowerShell** เท่านั้น ห้ามใช้ Git Bash เพราะสภาพแวดล้อม MSYS/MinGW ทำให้ Toolchain ของ Espressif ทำงานผิดพลาด

---

## ⚙️ 4. พื้นฐาน Embedded C และระบบปฏิบัติการ FreeRTOS

### วินัยการเขียน Embedded C
- **`volatile`:** ใช้กับตัวแปรที่ถูกแก้ไขโดย ISR, Hardware Register หรือต่าง Core เพื่อป้องกัน Compiler Optimize ข้ามการอ่านค่าจริง (แต่ไม่ได้ทำให้เป็น Atomic)
- **Bit Manipulation & Fixed-width Types:** ใช้ `|=` (Set), `&= ~` (Clear), `^=` (Toggle) สำหรับ Register และใช้ `stdint.h` (`uint8_t`, `int32_t`) แทน `int` เพื่อคุมขนาดและ Endianness ในโปรโตคอล
- **Memory Discipline:** เน้น **Static Allocation / Fixed Pool** แทนการ `malloc`/`free` บ่อย ๆ เพื่อเลี่ยง Heap Fragmentation และใช้ `static const` เพื่อให้ Lookup Table อยู่บน Flash
- **กฎเหล็กของ ISR:** ห้าม Block, ห้าม `malloc`/`free`, ห้ามทำงานหนัก ให้เพียงรับ Event แล้วส่งต่อให้ Worker Task ทำ (Deferred Work) พร้อมระบุ `IRAM_ATTR`
- **โครงสร้างข้อมูลหลัก:** ใช้ **Ring Buffer** (ขนาดเป็นกำลังของ 2) สำหรับ Stream ข้อมูล และ **State Machine** สำหรับคุมลำดับการทำงานของ UI/Protocol

### ระบบปฏิบัติการ FreeRTOS และกลไก IPC
- **Task & Scheduling:** สร้างงานด้วย `xTaskCreatePinnedToCore()` แยก Core 0 (PRO) และ Core 1 (APP) ทำงานแบบ Preemptive Priority และต้องใช้ `vTaskDelay()` เพื่อคืน CPU ให้ Scheduler แทนการวนลูปหน่วงเวลา

| เครื่องมือ IPC | การใช้งานที่เหมาะสม |
|---|---|
| **Queue** | ส่งข้อมูลระหว่าง Task หรือจาก ISR ไปยัง Task (Thread-safe Ring Buffer) |
| **Binary Semaphore** | ส่งสัญญาณแจ้งเตือน (Signal) เช่น ISR ปลุก Task เมื่อมีข้อมูลเข้า |
| **Mutex** | ป้องกันการใช้ทรัพยากรร่วมกัน เช่น I2C Bus (มี Priority Inheritance กันระบบค้าง) |
| **Task Notification** | ส่ง Signal ตรงถึง Task เดียว เบาและเร็วกว่า Semaphore |
| **Event Group** | รอเงื่อนไขหลาย Flag พร้อมกันจากหลาย Task |

---

## 🧪 5. สรุปสิ่งที่ได้ลงมือปฏิบัติและการทดลอง (Hands-on Practice)

1. **ติดตั้งและตรวจสอบสภาพแวดล้อม ESP-IDF v6.1:** ตั้งค่าเครื่องมือพัฒนาบน OS (PowerShell บน Windows หรือ Bash บน macOS/Linux) และกำหนดค่า VS Code + `clangd` ให้รองรับ Compilation Database (`compile_commands.json`) รวมถึงการใช้ `// IWYU pragma: keep` สำหรับ `freertos/FreeRTOS.h`
2. **การทดลอง ESP32-S3 Hello World:** คอมไพล์โปรเจกต์ `hello_world_main.c` (`app_main()`), แฟลชลงบอร์ด และตรวจสอบผลลัพธ์ผ่าน Serial Monitor (แสดงข้อมูลชิป 2 Core, ขนาด Flash, Minimum Free Heap และนับถอยหลังรีสตาร์ทด้วย `vTaskDelay`)
3. **ปฏิบัติการ FreeRTOS บน PC (Simulator & Digital Twin):** ฝึกเขียน Task, Queue, Synchronization และทดสอบพฤติกรรม Kernel API ผ่านชุดฝึก `freertos-pc-workshops` ก่อนนำไปรันบนฮาร์ดแวร์จริง
4. **ปฏิบัติการ Onsite Workshop (Week 04):** ทดลองใช้งานบอร์ดไมโครคอนโทรลเลอร์จริงสำหรับการเชื่อมต่อ IoT/ระบบควบคุมอัตโนมัติ และแนวทางการพัฒนาเฟิร์มแวร์ Edge AI / Secure IoT ร่วมกับเครื่องมือ No-Code
5. **การจัดการเวอร์ชันด้วย Git & GitHub (Mini-Project #1):** สร้าง Public Repository, เรียบเรียงเอกสารเทคนิคด้วย Markdown (`README.md`), และฝึกขั้นตอน Commit & Push ผ่าน GitHub Desktop

