# Micros POS Interface - TCP Proxy Mode

ดักจับข้อมูล Guest Check-in / Check-out / Guest Change จาก Micros POS
โดย**แทรกกลาง**ระหว่าง SmartConnector (EBO) กับ Micros POS แบบ transparent

## สถาปัตยกรรม

```
  เดิม:
  SmartConnector ──────────────────── Micros POS
  192.168.204.2:49501  ──TCP──  10.242.28.4:5016


  ใหม่ (Proxy แทรกกลาง):
  SmartConnector ──▶ PROXY ──▶ Micros POS
  192.168.204.2      :5016     10.242.28.4:5016
                       │
                       ├─ Console + Log file
                       ├─ SQLite DB (guest_events, room_snapshot)
                       ├─ HTTP GET /xml  (สถานะทุกห้อง เป็น XML)
                       └─ Webhook ──▶ API / BMS  (JSON หรือ XML)
```

## หลักการทำงาน

1. **Proxy ไม่แก้ไขข้อมูล** — ทุก byte ที่ SmartConnector ส่งมา จะถูก forward ไป Micros POS เหมือนเดิม ทุก byte ที่ Micros ตอบกลับ จะถูก forward กลับ SmartConnector เหมือนเดิม
2. **ไม่ทิ้งข้อมูลระหว่างรอต่อ Micros** — ข้อมูลจาก SmartConnector ที่มาก่อน proxy ต่อ Micros ติด (ตอนเริ่ม หรือระหว่าง reconnect) จะถูก buffer ไว้แล้วส่งต่อเมื่อต่อสำเร็จ ถ้าเกิน `maxPendingBytes` proxy จะตัดการเชื่อมต่อ SmartConnector เพื่อให้ต่อใหม่
3. **Proxy แค่อ่าน** — ขณะ forward ข้อมูล proxy จะ parse message FIAS (`STX ... ETX`) ที่ผ่าน แล้ว log / เก็บ DB / อัปเดตสถานะห้อง / ส่ง webhook
4. **SmartConnector ทำงานปกติ** — ได้รับข้อมูล GI/GO/GC ครบเหมือนเดิม

## ความต้องการของระบบ

- Node.js **20 ขึ้นไป** (`better-sqlite3` v12 รองรับ Node 20–26)
- เครื่อง Windows ที่ไม่มี internet → ใช้ชุดพร้อมใช้ ดู [Deploy บน Windows Server (offline)](#deploy-บน-windows-server-offline)

## ติดตั้ง

```bash
npm install
```

## ตั้งค่า config.json

ทุกค่ามีค่าเริ่มต้นในโค้ด ใส่ใน `config.json` เฉพาะค่าที่ต้องการเปลี่ยน

```jsonc
{
  "proxyPort": 5016,              // port ที่ proxy ฟัง (SmartConnector ต่อเข้ามา)
  "proxyHost": "0.0.0.0",

  "micros": {
    "host": "10.242.28.4",        // IP ของ Micros POS จริง
    "port": 5016                  // port ของ Micros POS จริง
  },

  "dbPath": "./micros_guests.db", // path ฐานข้อมูล SQLite (นับจากโฟลเดอร์ที่รันโปรแกรม)

  "webhook": {
    "url": null,                  // URL ปลายทาง หรือ null เพื่อปิด
    "format": "json",             // "json" หรือ "xml"
    "headers": { "Content-Type": "application/json" },
    "timeout": 5000,              // ms
    "retries": 3
  },

  "xmlServer": {
    "enabled": true,              // เปิด HTTP GET endpoint สถานะห้อง
    "host": "0.0.0.0",
    "port": 8080,
    "path": "/xml"
  },

  "reconnect": {
    "enabled": true,              // auto-reconnect ถ้า Micros หลุด
    "delay": 5000,                // รอ 5 วินาที ก่อน retry
    "maxAttempts": 0              // 0 = retry ไม่จำกัด
  },

  "maxPendingBytes": 1048576,     // buffer สูงสุดระหว่างรอต่อ Micros (1 MB)

  "logLevel": "info",             // debug | info | warn | error
  "logFile": "./micros-proxy.log"
}
```

> `config.json` เป็น JSON ปกติ ใส่ comment แบบตัวอย่างด้านบนไม่ได้

## การ map field ของ FIAS

| FIAS | ชื่อในโค้ด | หมายเหตุ |
|------|-----------|----------|
| `G#` | `guest_id` | |
| `RN` | `room_number` | |
| `GF` | `first_name` | |
| `GN` | `last_name` | |
| `GL` | `gl_code` | ตามสเปก FIAS คือ Guest Language |
| `GT` | `title` | |
| `GV` | `vip` | |
| `GA` / `GD` | `arrival` / `departure` | รูปแบบ `YYMMDD` |
| `GS` | `share` | `Y` / `N` |
| `DA` / `TI` | `date` / `time` | วันเวลาของข้อความ |

## HTTP GET /xml

เปิดเมื่อ `xmlServer.enabled = true` คืนสถานะ**ล่าสุดของทุกห้อง** (เรียงตามเลขห้อง) สถานะถูกเก็บในตาราง `room_snapshot` จึงยังอยู่หลัง restart

```
GET http://<proxy-ip>:8080/xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Rooms>
  <Room117>
    <RoomDD>25/2/2026 18:34:16</RoomDD>
    <RoomOCC>1</RoomOCC>
    <RoomGN>Diana Gold</RoomGN>
    <RoomGL>Gold</RoomGL>
  </Room117>
</Rooms>
```

| Tag | ที่มา |
|-----|------|
| `Room{N}` | เลขห้องจาก `RN` (ตัดอักขระที่ไม่ใช่ `0-9 A-Z a-z _ -` ออก) |
| `RoomDD` | วันที่จาก `GD` (departure) + เวลาจาก `TI` ของข้อความ รูปแบบ `D/M/YYYY HH:mm:ss` |
| `RoomOCC` | `GI` = 1, `GO` = 0, `GC` = 2 |
| `RoomGN` | `GF` + `GN` |
| `RoomGL` | ค่าจาก `GN` |

- ยังไม่มีข้อมูล → `<Rooms/>`
- สถานะเก็บเป็น**รายห้อง** event ล่าสุดของห้องนั้นจะทับของเดิม (กรณีแขกพักร่วม ถ้ามีคนหนึ่ง GO ห้องจะเป็น `RoomOCC=0`)
- method อื่นนอกจาก GET → 405, path อื่น → 404

## Webhook

ส่งเมื่อมี GI / GO / GC และตั้ง `webhook.url` ไว้ retry ตาม `retries` (รอ 1s, 2s, ...) ผลลัพธ์บันทึกใน `guest_events.webhook_sent` (`0` = ยังไม่ส่ง/ปิดอยู่, `1` = สำเร็จ, `-1` = ล้มเหลว)

**`format: "json"`**

```json
{
  "event_type": "GI",
  "event_name": "GUEST CHECK-IN",
  "timestamp": "2026-02-24T11:34:16.000Z",
  "data": {
    "date": "260224", "time": "183416", "guest_id": "12402", "room_number": "117",
    "arrival": "260224", "departure": "260225", "first_name": "Diana",
    "gl_code": "EA", "last_name": "Gold", "share": "N", "title": "Ms"
  },
  "raw": "GI|DA260224|TI183416|G#12402|RN117|GA260224|GD260225|GFDiana|GLEA|GNGold|GSN|GTMs"
}
```

**`format: "xml"`** — ส่งเฉพาะห้องของ event นั้น (`Content-Type: application/xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Room117>
  <RoomDD>25/2/2026 18:34:16</RoomDD>
  <RoomOCC>1</RoomOCC>
  <RoomGN>Diana Gold</RoomGN>
  <RoomGL>Gold</RoomGL>
</Room117>
```

## ขั้นตอน Deploy

### Step 1: ติดตั้ง Proxy บนเครื่องกลาง

รัน proxy บนเครื่องที่ SmartConnector เข้าถึงได้ และ proxy เข้าถึง Micros POS ได้

```bash
npm install
npm start
```

### Step 2: เปลี่ยน SmartConnector ให้ชี้มาที่ Proxy

ใน EBO SmartConnector config เปลี่ยน Micros POS IP จากเดิม:
```
10.242.28.4:5016  (Micros POS ตรง)
```
เป็น:
```
<PROXY_IP>:5016   (Proxy)
```

### Step 3: Restart SmartConnector

หลัง restart, SmartConnector จะเชื่อมมาที่ proxy
→ proxy จะเชื่อมต่อไป Micros POS อัตโนมัติ
→ ข้อมูลไหลผ่านปกติ + ถูกดักเก็บ

## Deploy บน Windows Server (offline)

ใช้ชุดพร้อมใช้ `dist/micros-proxy-win/` (หรือ `dist/micros-proxy-win.zip`) ซึ่งมี Node.js portable และ `node_modules` สำหรับ Windows x64 อยู่แล้ว ไม่ต้องติดตั้ง Node และไม่ต้อง `npm install` บน server ใช้ได้กับ Windows Server 2016 ขึ้นไป (64-bit)

```
micros-proxy-win\
  node\node.exe              Node.js v26.15.0 portable
  app\                       index.js, config.json, node_modules
  start.bat                  รันในหน้าต่าง console
  test.bat                   ส่งข้อความทดสอบ
  run-forever.bat            รันแบบ restart อัตโนมัติ
  install-autostart.bat      ลง Task Scheduler ให้รันตอนเปิดเครื่อง (Run as administrator)
  uninstall-autostart.bat    ยกเลิก + หยุดโปรแกรม
  README-WINDOWS.txt         ขั้นตอนติดตั้งละเอียด (firewall, ทดสอบ, ย้อนกลับ)
```

`dist/` ไม่อยู่ใน git ถ้าแก้แค่ `index.js` ให้ copy ไปทับ `app\index.js` แล้ว restart ถ้าต้องสร้างชุดใหม่ (เช่น เปลี่ยนเวอร์ชัน Node หรือ dependency) ทำบนเครื่องที่มี internet:

```bash
NODEV=26.15.0   # ต้องตรงกับ node.exe ที่ใส่ในชุด
# 1) node_modules สำหรับ Windows (ไม่รัน install script)
npm ci --omit=dev --ignore-scripts --os=win32 --cpu=x64
# 2) binary ของ better-sqlite3 ให้ตรง ABI ของ Node (Node 26 = v147)
#    ดูชื่อไฟล์ที่มีจริงได้ที่หน้า Releases ของ WiseLibs/better-sqlite3
cd node_modules/better-sqlite3
curl -L https://github.com/WiseLibs/better-sqlite3/releases/download/v<เวอร์ชัน>/better-sqlite3-v<เวอร์ชัน>-node-v147-win32-x64.tar.gz | tar -xz
# 3) node.exe จาก https://nodejs.org/dist/v$NODEV/node-v$NODEV-win-x64.zip (ตรวจกับ SHASUMS256.txt)
```

## รัน

```bash
# Production
npm start

# Development (auto-reload)
npm run dev

# ทดสอบ — ส่ง GI/GC/GO/LA/LE ตัวอย่างเข้า proxy (proxy ต้องรันอยู่)
npm test
# หรือระบุ host/port เอง
node test-client.js 127.0.0.1 5016
```

## Output ตัวอย่าง

ทุกบรรทัดใน console และ log file ขึ้นต้นด้วย `[เวลา ISO] [LEVEL]` (ตัดออกในตัวอย่างด้านล่าง)

```
========================================================
  Micros POS Interface - TCP PROXY MODE
  FIAS Protocol - Transparent Proxy
========================================================

  SmartConnector --> :5016 --> 10.242.28.4:5016
      (EBO)          PROXY          (Micros POS)

  Proxy Port:   5016
  Micros Host:  10.242.28.4
  Micros Port:  5016
  Database:     micros_guests.db
  Webhook:      disabled (json)
  XML endpoint: http://0.0.0.0:8080/xml
  Reconnect:    enabled

  Capturing: GI (Check-in) GO (Check-out) GC (Change)
  Waiting for SmartConnector connection...
========================================================

SmartConnector connected: 192.168.204.2:49501
Connecting to Micros POS 10.242.28.4:5016...
Connected to Micros POS
Flushing 184 buffered bytes to Micros POS
Proxy active: SmartConnector <-> Micros POS

=======================================================
  <--  CHECK-IN    GUEST CHECK-IN  (micros>ebo)
-------------------------------------------------------
  Guest#:     12402
  Room:       117
  Title:      Ms
  First Name: Diana
  Last Name:  Gold
  GL code:    EA
  Arrival:    2026-02-24
  Departure:  2026-02-25
  Share:      No
  Date:       2026-02-24
  Time:       18:34:16
=======================================================
```

- `Flushing ... buffered bytes` จะขึ้นเฉพาะเมื่อมีข้อมูลรออยู่ระหว่างต่อ Micros
- ถ้าเปิด webhook จะมี `-> Webhook OK (200)` หรือ `-> Webhook fail n/3: ...` ต่อท้าย
- สถิติ (uptime, connections, guest events, heartbeats, bytes, errors) ถูก log ทุก 5 นาที และตอนปิดโปรแกรม

## Database

ไฟล์ SQLite ตาม `dbPath` มี 2 ตาราง

- `guest_events` — ทุก event GI/GO/GC (`event_type`, `direction`, `guest_id`, `room_number`, `first_name`, `last_name`, `guest_name`, `title`, `arrival`, `departure`, `share`, `raw_message`, `event_date`, `event_time`, `created_at`, `webhook_sent`)
- `room_snapshot` — สถานะล่าสุดต่อห้อง (`room_key`, `xml_block`, `updated_at`) ใช้กับ `GET /xml`

```sql
-- ดู check-in วันนี้
SELECT * FROM guest_events
WHERE event_type = 'GI' AND date(created_at) = date('now','localtime');

-- ดูประวัติห้อง 117
SELECT event_type, first_name, guest_name, share, created_at
FROM guest_events WHERE room_number = '117'
ORDER BY created_at;

-- สรุป event
SELECT event_type, direction, COUNT(*) as count
FROM guest_events GROUP BY event_type, direction;

-- webhook ที่ส่งไม่สำเร็จ
SELECT id, event_type, room_number, created_at
FROM guest_events WHERE webhook_sent = -1;

-- สถานะห้องปัจจุบัน
SELECT room_key, updated_at FROM room_snapshot ORDER BY updated_at DESC;
```

## ความเสี่ยงและข้อควรระวัง

| ความเสี่ยง | ระดับ | วิธีรับมือ |
|------------|-------|-----------|
| Proxy พัง → SmartConnector หลุด | สูง | Windows: `install-autostart.bat` / Linux, macOS: pm2 หรือ systemd |
| Proxy เครื่อง down | สูง | ตั้ง monitoring และเตรียมขั้นตอนย้อนกลับ (ชี้ SmartConnector ไป Micros ตรง) |
| Micros หลุดนาน → buffer เต็ม | กลาง | เกิน `maxPendingBytes` proxy ตัด SmartConnector ให้ต่อใหม่ ปรับค่าได้ใน config |
| `GET /xml` ไม่มี authentication และมีชื่อแขก | กลาง | ตั้ง `xmlServer.host` เป็น IP ที่จำเป็น หรือจำกัดด้วย firewall |
| Network latency เพิ่ม | ต่ำ | Proxy เพิ่ม latency < 1ms |

### แนะนำ: ใช้ pm2 เพื่อให้ proxy ไม่ตาย (Linux / macOS ที่มี internet)

```bash
npm install -g pm2
pm2 start index.js --name micros-proxy
pm2 save
pm2 startup    # auto-start เมื่อเครื่อง reboot
```

บน Windows Server ที่ไม่มี internet ให้ใช้ `install-autostart.bat` ในชุด `dist/micros-proxy-win/` แทน
