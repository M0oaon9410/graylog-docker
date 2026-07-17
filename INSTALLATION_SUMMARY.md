# สรุปการติดตั้ง Graylog พร้อม Docker

## ข้อมูลระบบ

- **วันที่ติดตั้ง**: 9 เมษายน 2026 เวลา 15:28 น. (เวลาไทย UTC+7)
- **อัพเดทล่าสุด**: 17 กรกฎาคม 2026 - เพิ่ม RAM และปรับ retention
- **เซิร์ฟเวอร์**: graylog (192.168.179.138)
- **OS**: Ubuntu 24.04 (Linux 6.8.0-110-generic)
- **RAM**: 16 GB (อัพเกรดจาก 8GB)
- **Path**: `/home/gray/graylog-docker/`

## สถานะการติดตั้ง

✅ **ติดตั้งสำเร็จและทำงานปกติ**

## สแต็กที่ติดตั้ง

### 1. Docker
- **เวอร์ชัน**: Docker 28.2.2
- **Docker Compose**: v2.37.1

### 2. MongoDB
- **Image**: `mongo:6.0`
- **การใช้งาน**: เก็บข้อมูล metadata ของ Graylog
- **Port**: 27017 (internal)
- **Volume**: `mongodb_data:/data/db`

### 3. OpenSearch
- **Image**: `opensearchproject/opensearch:2.11.0`
- **การใช้งาน**: Search engine สำหรับค้นหา logs
- **RAM จอง**: 5GB (Xms5g, Xmx5g) — ปรับเพิ่มจาก 2GB เพื่อรองรับระบบ RAM 16GB
- **Port**: 9200, 9300, 9600, 9650 (internal)
- **Volume**: `os_data:/usr/share/opensearch/data`
- **การตั้งค่า**:
  - `TZ=Asia/Bangkok` (UTC+7)
  - `discovery.type=single-node`
  - `plugins.security.disabled=true` (ปิด SSL เพื่อใช้ HTTP)
  - `vm.max_map_count=262144`

### 4. Graylog
- **Image**: `graylog/graylog:7.0.6`
- **RAM จอง**: 3GB (Xms3g, Xmx3g) — ปรับเพิ่มจาก 2GB
- **Web UI Port**: 9000
- **Volume**: `graylog_data:/usr/share/graylog/data`
- **Timezone**: `TZ=Asia/Bangkok` (UTC+7)
- **Data Retention**: 100 วัน (ตาม พรบ. 90 วัน + buffer 10 วัน)

## Ports ที่เปิดใช้งาน

| Port | Protocol | การใช้งาน |
|------|----------|-----------|
| 9000 | TCP | Graylog Web Interface |
| 12201 | UDP | GELF Input (สำหรับ Linux) |
| 5044 | TCP | Beats/Sidecar (สำหรับ Windows) |
| 1514 | UDP | Syslog Input |

## ข้อมูลการเข้าใช้งาน

### Web Interface
- **URL**: http://192.168.179.138:9000
- **Username**: `admin`
- **Password**: `admin`

⚠️ **คำเตือน**: กรุณาเปลี่ยนรหัสผ่าน admin หลังจาก login ครั้งแรก!

### ข้อมูลการตั้งค่าภายใน
- **Password Secret**: `ay0ZcIq0ZZEnGwWrAN6WtEvI1zXWNHCclyTYYjmQxX0BfJpnVJiLXl3kPRONEeoe`
- **Root Password SHA2**: `8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918`

## ปัญหาที่พบและแก้ไข

### ปัญหา: Graylog unhealthy - เชื่อมต่อ OpenSearch ไม่ได้

**สาเหตุ**: 
- OpenSearch เปิด SSL/HTTPS โดย default
- Graylog พยายามเชื่อมต่อด้วย HTTP ธรรมดา
- Error: `NotSslRecordException: not an SSL/TLS record`

**วิธีแก้**:
1. เพิ่ม `plugins.security.disabled=true` ใน OpenSearch environment
2. เปลี่ยน Graylog connection URL:
   - **เดิม**: `http://admin:ComplexPassword123!@opensearch:9200`
   - **ใหม่**: `http://opensearch:9200`
3. Restart containers: `docker compose down && docker compose up -d`

## คำสั่งที่ใช้งานบ่อย

### เริ่มต้น/หยุด Services
```bash
# เริ่มต้น Graylog stack
cd /home/ifnsec/graylog-docker
docker compose up -d

# หยุด services
docker compose down

# ดูสถานะ containers
docker compose ps

# ดู logs
docker compose logs graylog --tail 50
docker compose logs opensearch --tail 50
docker compose logs mongodb --tail 50

# Restart services
docker compose restart

# ดู logs แบบ real-time
docker compose logs -f graylog
```

### การจัดการ Volumes
```bash
# ดู volumes ที่ใช้
docker volume ls

# ลบ volumes (⚠️ จะลบข้อมูลทั้งหมด!)
docker compose down -v
```

### ตรวจสอบ Resources
```bash
# ดูการใช้ RAM/CPU
docker stats

# ดูพื้นที่ disk
docker system df
```

## การตั้งค่าระบบ

### Kernel Parameters
```bash
# ตั้งค่า max_map_count สำหรับ OpenSearch
sudo sysctl -w vm.max_map_count=262144

# บันทึกการตั้งค่าถาวร
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf
```

### Docker User Group
```bash
# เพิ่ม user เข้ากลุ่ม docker (ไม่ต้องใช้ sudo)
sudo usermod -aG docker $USER
newgrp docker
```

## ข้อกำหนดระบบ

### RAM Requirements (Updated: Jul 17, 2026)
- **MongoDB**: ~200 MB
- **OpenSearch**: 5GB (ปรับเพิ่มจาก 2GB)
- **Graylog**: 3GB (ปรับเพิ่มจาก 2GB)
- **ระบบปฏิบัติการ**: ~4GB
- **รวมทั้งหมด**: ~12-13GB (จาก 16GB ที่มี)
- **ใช้จริง**: ~8-9GB (51-56%)

### Data Retention & Storage
- **Retention**: 100 วัน (100 indices max)
- **Current**: 93 indices (~93 วัน)
- **Storage**: ~700GB สำหรับ 93 วัน
- **Disk Total**: 2TB (35% ใช้งาน)
- **เหตุผล**: ตาม พรบ. ต้องเก็บ 90 วัน + buffer 10 วัน

### Timezone
- **Host**: Asia/Bangkok (UTC+7)
- **Containers**: TZ=Asia/Bangkok (ตั้งค่าใน docker-compose.yml ทุก service)

### Disk Space
- ขึ้นอยู่กับปริมาณ logs ที่เก็บ
- แนะนำอย่างน้อย 100GB สำหรับเริ่มต้น

## ขั้นตอนถัดไป

### 1. เปลี่ยนรหัสผ่าน Admin
1. Login เข้า Web UI
2. คลิกไอคอนโปรไฟล์ (ขวาบน)
3. Edit Profile → Change Password

### 2. ตั้งค่า Input เพื่อรับ Logs
1. ไปที่ `System` → `Inputs`
2. เลือก Input type:
   - **GELF UDP** (Port 12201) - สำหรับ application logs
   - **Syslog UDP** (Port 1514) - สำหรับ system logs
   - **Beats** (Port 5044) - สำหรับ Filebeat, Winlogbeat
3. กด "Launch new input" และกำหนดค่า

### 3. สร้าง Stream
1. ไปที่ `Streams`
2. Create Stream ตามประเภท logs ที่ต้องการจัดกลุ่ม

### 4. ตั้งค่า Alerts (ถ้าต้องการ)
1. ไปที่ `Alerts` → `Event Definitions`
2. สร้างเงื่อนไขการแจ้งเตือน

## ตัวอย่างการส่ง Logs

### จาก Linux (Syslog)
```bash
# ส่ง test message
logger -n 192.168.179.138 -P 1514 "Test message from syslog"
```

### จาก Application (GELF)
```python
# Python example with graypy
import logging
import graypy

logger = logging.getLogger('test_logger')
logger.setLevel(logging.INFO)
handler = graypy.GELFUDPHandler('192.168.179.138', 12201)
logger.addHandler(handler)

logger.info('Test message from Python')
```

### จาก Docker Container
```yaml
# docker-compose.yml
services:
  myapp:
    image: myapp:latest
    logging:
      driver: gelf
      options:
        gelf-address: "udp://192.168.179.138:12201"
        tag: "myapp"
```

## Backup และ Restore

### Backup
```bash
# Backup volumes
docker run --rm \
  -v graylog-docker_mongodb_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/mongodb_backup.tar.gz /data

docker run --rm \
  -v graylog-docker_os_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/opensearch_backup.tar.gz /data

docker run --rm \
  -v graylog-docker_graylog_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/graylog_backup.tar.gz /data
```

### Restore
```bash
# Restore volumes
docker run --rm \
  -v graylog-docker_mongodb_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar xzf /backup/mongodb_backup.tar.gz -C /
```

## การแก้ปัญหา (Troubleshooting)

### Container ไม่ขึ้น
```bash
# ดู logs
docker compose logs [service_name]

# ตรวจสอบ resources
docker stats

# Restart service
docker compose restart [service_name]
```

### Web UI เข้าไม่ได้
```bash
# ตรวจสอบว่า Graylog healthy หรือไม่
docker compose ps

# ตรวจสอบ firewall
sudo ufw status
sudo ufw allow 9000/tcp
```

### OpenSearch ใช้ RAM มากเกินไป
แก้ไขค่า RAM ใน `docker-compose.yml`:
```yaml
environment:
  - "OPENSEARCH_JAVA_OPTS=-Xms5g -Xmx5g"  # ปัจจุบันใช้ 5GB (เหมาะสำหรับ RAM 16GB)
```

**หมายเหตุ**: ถ้าระบบมี RAM น้อยกว่า 16GB ให้ลดค่านี้ลงเหลือ 2-3GB

### ตรวจสอบ Timezone ของ Containers
```bash
# ตรวจสอบทุก container ว่าใช้ Asia/Bangkok
docker exec graylog-docker-graylog-1 date
docker exec graylog-docker-mongodb-1 date
docker exec graylog-docker-opensearch-1 date

# ตรวจสอบ host
timedatectl
```

## ไฟล์สำคัญ

```
/home/ifnsec/graylog-docker/
├── docker-compose.yml    # ไฟล์ config หลัก
├── .env                  # ข้อมูลการตั้งค่าความปลอดภัย
└── INSTALLATION_SUMMARY.md  # ไฟล์นี้
```

## เอกสารอ้างอิง

- [Graylog Documentation](https://docs.graylog.org/)
- [OpenSearch Documentation](https://opensearch.org/docs/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [MongoDB Documentation](https://docs.mongodb.com/)

---

**หมายเหตุ**: เอกสารนี้สร้างขึ้นเพื่อบันทึกขั้นตอนการติดตั้งและการตั้งค่า Graylog สำหรับการอ้างอิงในอนาคต
