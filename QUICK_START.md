# Graylog Docker - Quick Reference

## 🚀 การเข้าใช้งาน

**Web Interface:**
- URL: http://192.168.211.52:9000
- Username: `admin`
- Password: `admin`

⚠️ **กรุณาเปลี่ยนรหัสผ่านทันทีหลังเข้าใช้งานครั้งแรก!**

---

## 📊 สถานะปัจจุบัน

```
✅ MongoDB 7.0    - Running (200 MB RAM)
✅ OpenSearch 2.11 - Running (5 GB RAM, status: green) ⚡ optimized
✅ Graylog 7.0.6  - Healthy (3 GB RAM, codename: Noir) ⚡ optimized

Total System RAM: 16 GB
RAM Usage: ~8.2 GB / 16 GB (51%)
Timezone: Asia/Bangkok (UTC+7) ✅
Last Update: 17 กรกฎาคม 2026
```

> **⚡ ปรับปรุงล่าสุด:** เพิ่ม RAM เป็น 16GB และปรับ allocation ให้เหมาะสม  
> - OpenSearch: 2GB → 5GB  
> - Graylog: 2GB → 3GB  
> - Data Retention: 95 days → 100 days (ตาม พรบ. 90 วัน + buffer)

---

## 📦 Data Retention & Storage

**การตั้งค่าปัจจุบัน:**
```
📅 Retention: 100 วัน (100 indices max)
📋 เหตุผล: ตาม พรบ. ต้องเก็บ 90 วัน + buffer 10 วัน
🔄 Rotation: หมุนทุกวัน (1 index/วัน)
📊 Indices ปัจจุบัน: 93 indices (93 วัน)
💾 พื้นที่ใช้: ~700 GB สำหรับ 93 วัน
💿 Disk ว่าง: 664GB / 2TB (35% ใช้งาน)
```

**ตรวจสอบ Retention:**
```bash
# ดู indices ทั้งหมด
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cat/indices/graylog_*?v" | head -20

# นับจำนวน indices
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cat/indices/graylog_*" | wc -l
```

---

## 🕐 Timezone

Host และทุก container ใช้ **Asia/Bangkok (UTC+7)**

```bash
# ตรวจสอบ timezone ของ host
timedatectl

# ตรวจสอบ timezone ของ containers
sudo docker exec graylog-docker-graylog-1 date
sudo docker exec graylog-docker-mongodb-1 date
sudo docker exec graylog-docker-opensearch-1 date
```

---

## 🔧 คำสั่งพื้นฐาน

```bash
# เข้าไปยัง project directory
cd /home/gray/graylog-docker

# ดูสถานะ
sudo docker compose ps

# ดู logs
sudo docker compose logs graylog --tail 50
sudo docker compose logs opensearch --tail 50

# Restart services
sudo docker compose restart

# หยุด services
sudo docker compose down

# เริ่ม services
sudo docker compose up -d

# ดูการใช้ resources
sudo docker stats --no-stream
```

---

## 📥 Ports ที่เปิดใช้งาน

| Port | Protocol | การใช้งาน | ตัวอย่างการส่ง Log |
|------|----------|-----------|-------------------|
| **9000** | TCP | Web UI | เข้าผ่าน browser |
| **12201** | UDP | GELF Input | `echo '{"message":"test"}' \| nc -u 192.168.211.52 12201` |
| **5044** | TCP | Beats Input | Filebeat, Winlogbeat |
| **1514** | UDP | Syslog Input | `logger -n 192.168.211.52 -P 1514 "test"` |

---

## 🎯 ขั้นตอนถัดไป (Phase 2)

### 1. เปลี่ยนรหัสผ่าน Admin
1. Login เข้า Web UI
2. คลิกโปรไฟล์ (มุมขวาบน)
3. Edit Profile → Change Password

### 2. สร้าง Inputs (สำคัญ!)
Graylog ต้องตั้งค่า Input ก่อนจะรับ logs ได้

**ทำตามลำดับ:**

#### A. GELF UDP Input (สำหรับ Docker & Applications)
1. ไปที่ `System` → `Inputs`
2. เลือก `GELF UDP` → `Launch new input`
3. ตั้งค่า:
   ```
   Title: GELF UDP Input
   Port: 12201
   ```
4. Save

**ทดสอบ:**
```bash
echo -n '{"version":"1.1","host":"test","short_message":"Hello Graylog"}' | nc -u 192.168.211.52 12201
```

#### B. Syslog UDP Input (สำหรับ System Logs)
1. เลือก `Syslog UDP` → `Launch new input`
2. ตั้งค่า:
   ```
   Title: Syslog UDP
   Port: 1514
   ```
3. Save

**ทดสอบ:**
```bash
logger -n 192.168.211.52 -P 1514 "Test syslog message"
```

#### C. Beats Input (สำหรับ Filebeat, Winlogbeat)
1. เลือก `Beats` → `Launch new input`
2. ตั้งค่า:
   ```
   Title: Beats Input
   Port: 5044
   ```
3. Save

### 3. ตรวจสอบว่า Logs เข้ามา
1. ไปที่ `Search` (หน้าหลัก)
2. ควรเห็น messages จากการทดสอบข้างบน
3. ถ้าไม่เห็น ให้ตรวจสอบ:
   - Input ถูก start แล้วหรือไม่
   - Firewall เปิด ports หรือไม่
   - ลอง restart Graylog

---

## 🐳 ตัวอย่างการส่ง Logs จาก Docker

### วิธี 1: Docker Compose (แนะนำ)

```yaml
# docker-compose.yml ของ application ของคุณ
services:
  webapp:
    image: nginx:latest
    logging:
      driver: gelf
      options:
        gelf-address: "udp://192.168.211.52:12201"
        tag: "webapp"
  
  api:
    image: node:18
    logging:
      driver: gelf
      options:
        gelf-address: "udp://192.168.211.52:12201"
        tag: "api"
```

### วิธี 2: Docker Run

```bash
docker run -d \
  --log-driver=gelf \
  --log-opt gelf-address=udp://192.168.211.52:12201 \
  --log-opt tag="myapp" \
  nginx:latest
```

---

## 🐍 ตัวอย่างการส่ง Logs จาก Python

```python
import logging
import graypy

# ติดตั้งก่อน: pip install graypy

logger = logging.getLogger('myapp')
logger.setLevel(logging.INFO)

# เพิ่ม Graylog handler
handler = graypy.GELFUDPHandler('192.168.211.52', 12201)
logger.addHandler(handler)

# ใช้งาน
logger.info('Application started')
logger.error('Error occurred', extra={'user_id': 123})
```

---

## 🔧 ปัญหาที่พบบ่อยและวิธีแก้

### 1. ไม่สามารถเข้า Web UI ได้

```bash
# ตรวจสอบว่า Graylog ทำงานหรือไม่
sudo docker compose ps

# ถ้า unhealthy ให้ดู logs
sudo docker compose logs graylog --tail 100

# ตรวจสอบ firewall
sudo ufw status
sudo ufw allow 9000/tcp
```

### 2. Logs ไม่เข้า Graylog

**เช็คลิสต์:**
- [ ] Input ถูก start แล้วหรือไม่ (System → Inputs)
- [ ] Port ถูกต้องหรือไม่
- [ ] Firewall เปิด port หรือไม่
- [ ] Network เชื่อมต่อได้หรือไม่

**ทดสอบ connectivity:**
```bash
# จาก server ที่ส่ง logs
nc -vuz 192.168.211.52 12201  # GELF
nc -vuz 192.168.211.52 1514   # Syslog
nc -vz 192.168.211.52 5044    # Beats
```

### 3. OpenSearch/MongoDB ไม่ทำงาน

```bash
# Restart ทั้ง stack
cd /home/gray/graylog-docker
sudo docker compose down
sudo docker compose up -d

# รอ 30 วินาที แล้วเช็คสถานะ
sudo docker compose ps
```

---

## 💾 Backup

```bash
# สร้าง backup directory
mkdir -p /home/gray/graylog-docker/backup

# Backup MongoDB (metadata)
docker run --rm \
  -v graylog-docker_mongodb_data:/data \
  -v /home/gray/graylog-docker/backup:/backup \
  ubuntu tar czf /backup/mongodb_$(date +%Y%m%d).tar.gz /data

# Backup OpenSearch (logs)
docker run --rm \
  -v graylog-docker_os_data:/data \
  -v /home/gray/graylog-docker/backup:/backup \
  ubuntu tar czf /backup/opensearch_$(date +%Y%m%d).tar.gz /data

# Backup Graylog (config)
docker run --rm \
  -v graylog-docker_graylog_data:/data \
  -v /home/gray/graylog-docker/backup:/backup \
  ubuntu tar czf /backup/graylog_$(date +%Y%m%d).tar.gz /data
```

---

## 📚 เอกสารเพิ่มเติม

1. **PROJECT_ANALYSIS.md** - การวิเคราะห์โปรเจคอย่างละเอียด (อ่านนี้!)
2. **README.md** - คู่มือการใช้งานทั่วไป
3. **INSTALLATION_SUMMARY.md** - บันทึกการติดตั้งฉบับเดิม

**Official Docs:**
- https://docs.graylog.org/
- https://opensearch.org/docs/

---

## 🆘 ต้องการความช่วยเหลือ?

1. ดู logs ก่อนเสมอ: `sudo docker compose logs [service]`
2. ตรวจสอบสถานะ: `sudo docker compose ps`
3. อ่าน PROJECT_ANALYSIS.md มีตัวอย่างและวิธีแก้ปัญหาครบ
4. Search ใน Graylog Community: https://community.graylog.org/

---

**Good Luck! 🚀**
