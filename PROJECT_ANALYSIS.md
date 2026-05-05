# การวิเคราะห์และศึกษาโปรเจค Graylog Docker

**วันที่วิเคราะห์:** 16 เมษายน 2026  
**ผู้วิเคราะห์:** AI Assistant  
**สถานะโปรเจค:** ✅ ใช้งานได้และพร้อมพัฒนาต่อ

---

## 📋 สารบัญ

1. [ภาพรวมโปรเจค](#ภาพรวมโปรเจค)
2. [สถาปัตยกรรมระบบ](#สถาปัตยกรรมระบบ)
3. [การวิเคราะห์ไฟล์และโครงสร้าง](#การวิเคราะห์ไฟล์และโครงสร้าง)
4. [การตั้งค่าและ Configuration](#การตั้งค่าและ-configuration)
5. [ปัญหาที่พบและวิธีแก้ไข](#ปัญหาที่พบและวิธีแก้ไข)
6. [แนวทางการพัฒนาต่อ](#แนวทางการพัฒนาต่อ)
7. [Best Practices และคำแนะนำ](#best-practices-และคำแนะนำ)
8. [ตัวอย่างการใช้งาน](#ตัวอย่างการใช้งาน)

---

## 📊 ภาพรวมโปรเจค

### วัตถุประสงค์
โปรเจคนี้เป็นระบบจัดการ log แบบ centralized โดยใช้ **Graylog** เป็นตัวหลัก รองรับการรับ log จากหลายแหล่ง (Linux, Windows, Applications) และให้สามารถค้นหา วิเคราะห์ และสร้าง dashboard ได้

### เทคโนโลยีที่ใช้

| Component | Version | หน้าที่ | RAM ที่ใช้ (ปัจจุบัน) |
|-----------|---------|---------|------------------------|
| **Graylog** | **7.0.6** ⬆️ | Log management & Web UI (Codename: Noir) | ~2.0 GB |
| **OpenSearch** | 2.11.0 | Search engine (Elasticsearch alternative) | ~2.9 GB |
| **MongoDB** | **7.0.32** ⬆️ | Metadata storage (FCV 7.0) | ~210 MB |
| **Docker** | 29.4.0 | Container orchestration | - |
| **Docker Compose** | 5.1.3 | Multi-container management | - |
| **Timezone** | Asia/Bangkok | UTC+7 (ทั้ง host และทุก container) | - |

> **🔄 อัพเกรดล่าสุด (5 พฤษภาคม 2026):** Graylog 6.1 → 7.0.6 และ MongoDB 6.0 → 7.0

### สถานะปัจจุบัน

```bash
✅ MongoDB 7.0.32   - Running (port 27017, FCV 7.0)
✅ OpenSearch 2.11  - Running (port 9200, 9300, 9600, 9650, status: green)
✅ Graylog 7.0.6    - Running & Healthy (port 9000, codename: Noir)
✅ Timezone         - Asia/Bangkok (UTC+7)
```

**การใช้ทรัพยากรรวม (หลัง upgrade):**
- CPU: ~5-20% (ขณะ idle)
- RAM: ~5.1 GB / 7.7 GB (66%)
- Disk: ~28 GB (images + volumes)

---

## 🏗️ สถาปัตยกรรมระบบ

### Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Log Sources                               │
│  (Linux, Windows, Docker Containers, Applications)           │
└────────────┬────────────────┬───────────────┬────────────────┘
             │                │               │
             │ Syslog         │ GELF          │ Beats
             │ UDP:1514       │ UDP:12201     │ TCP:5044
             │                │               │
             └────────────────┴───────────────┴────────────────┐
                                                                │
┌───────────────────────────────────────────────────────────────▼──┐
│                          GRAYLOG                                  │
│                    (Log Processing Engine)                        │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ • Input Processing                                          │ │
│  │ • Stream Routing                                            │ │
│  │ • Parsing & Extracting                                      │ │
│  │ • Alerting                                                  │ │
│  │ • Web Interface (Port 9000)                                 │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│          │                               │                        │
│          │ Store Metadata                │ Store & Index Logs     │
│          ▼                               ▼                        │
│  ┌──────────────┐              ┌──────────────────┐              │
│  │   MongoDB    │              │   OpenSearch     │              │
│  │  (Metadata)  │              │  (Log Storage)   │              │
│  │  Port: 27017 │              │  Port: 9200      │              │
│  └──────────────┘              └──────────────────┘              │
└───────────────────────────────────────────────────────────────────┘
```

### การสื่อสารระหว่าง Components

1. **Log Sources → Graylog**
   - Protocol: Syslog (UDP), GELF (UDP), Beats (TCP)
   - Port: 1514, 12201, 5044

2. **Graylog → MongoDB**
   - Protocol: MongoDB Wire Protocol
   - การใช้งาน: เก็บ configuration, user accounts, stream definitions, dashboards

3. **Graylog → OpenSearch**
   - Protocol: HTTP REST API
   - การใช้งาน: เก็บ log messages, indexing, searching

4. **User → Graylog**
   - Protocol: HTTP
   - Port: 9000
   - การใช้งาน: Web UI สำหรับจัดการและค้นหา logs

### Network & Docker

```yaml
Network: graylog-docker_default (bridge)

Volumes:
├── mongodb_data     → /data/db (MongoDB storage)
├── os_data          → /usr/share/opensearch/data (OpenSearch indexes)
└── graylog_data     → /usr/share/graylog/data (Graylog config & buffers)
```

---

## 📁 การวิเคราะห์ไฟล์และโครงสร้าง

### โครงสร้างไฟล์

```
/home/gray/graylog-docker/
├── docker-compose.yml          # ไฟล์หลักสำหรับรัน stack
├── .env                        # Environment variables (passwords, secrets)
├── .env.example                # ตัวอย่างไฟล์ .env
├── README.md                   # คู่มือการใช้งาน
├── INSTALLATION_SUMMARY.md     # บันทึกการติดตั้งฉบับเดิม
├── PROJECT_ANALYSIS.md         # ไฟล์นี้ - การวิเคราะห์โปรเจค
└── .gitignore                  # ไฟล์ที่ไม่ควร commit
```

### 1. ไฟล์ `docker-compose.yml` (ไฟล์หลัก)

**หน้าที่:** กำหนดการตั้งค่า services ทั้งหมด

#### Service: MongoDB

```yaml
mongodb:
  image: mongo:6.0
  environment:
    - TZ=Asia/Bangkok
  volumes:
    - mongodb_data:/data/db
  restart: always
```

**วิเคราะห์:**
- ใช้ MongoDB 6.0 official image
- Data persistence ผ่าน named volume `mongodb_data`
- Auto-restart เมื่อ container stop
- ไม่ expose port ออกภายนอก (ใช้ internal network เท่านั้น)

**การใช้งาน:**
- เก็บ metadata ของ Graylog (users, streams, dashboards, inputs)
- ไม่เก็บ log messages (เก็บใน OpenSearch)

**ข้อจำกัด:**
- ไม่มี authentication (ปลอดภัยเพราะอยู่ใน internal network)
- ไม่มี replication (single node)

---

#### Service: OpenSearch

```yaml
opensearch:
  image: opensearchproject/opensearch:2.11.0
  environment:
    - TZ=Asia/Bangkok
    - "OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g"  # ปรับจาก 12GB → 2GB
    - "bootstrap.memory_lock=true"
    - "discovery.type=single-node"
    - "OPENSEARCH_INITIAL_ADMIN_PASSWORD=ComplexPassword123!"
    - "plugins.security.disabled=true"
  ulimits:
    memlock:
      soft: -1
      hard: -1
    nofile:
      soft: 65536
      hard: 65536
  volumes:
    - os_data:/usr/share/opensearch/data
  restart: always
```

**วิเคราะห์:**

1. **Memory Configuration**
   - `OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g`: จอง heap memory 2GB
   - `bootstrap.memory_lock=true`: ล็อค memory ไม่ให้ swap (ต้องการ ulimits)
   - **ปรับปรุง:** ลดจาก 12GB เป็น 2GB เพื่อให้ทำงานบนระบบ RAM 8GB

2. **Cluster Configuration**
   - `discovery.type=single-node`: ทำงานแบบ standalone (ไม่มี cluster)
   - เหมาะสำหรับ development/small production

3. **Security Configuration**
   - `plugins.security.disabled=true`: ปิด SSL/TLS authentication
   - **เหตุผล:** ทำให้ Graylog เชื่อมต่อได้ง่ายขึ้น (HTTP แทน HTTPS)
   - **ข้อควรระวัง:** ไม่ควรใช้ใน production ที่มี external access

4. **Limits**
   - `memlock`: unlimited (-1) เพื่อให้ lock memory ได้
   - `nofile`: 65536 เพื่อรองรับ file descriptors จำนวนมาก

**การทำงาน:**
- รับ log messages จาก Graylog และสร้าง index
- ให้บริการ search/query ผ่าน REST API (port 9200)
- จัดเก็บ logs ใน `/usr/share/opensearch/data`

**Performance Tuning ที่เป็นไปได้:**
```yaml
# ถ้ามี RAM มากขึ้น สามารถปรับเพิ่มได้
- "OPENSEARCH_JAVA_OPTS=-Xms4g -Xmx4g"  # เพิ่มเป็น 4GB
```

---

#### Service: Graylog

```yaml
graylog:
  image: graylog/graylog:6.1
  depends_on:
    - mongodb
    - opensearch
  environment:
    - TZ=Asia/Bangkok
    - GRAYLOG_NODE_ID_FILE=/usr/share/graylog/data/config/node-id
    - GRAYLOG_PASSWORD_SECRET=${GRAYLOG_PASSWORD_SECRET}
    - GRAYLOG_ROOT_PASSWORD_SHA2=${GRAYLOG_ROOT_PASSWORD_SHA2}
    - GRAYLOG_HTTP_BIND_ADDRESS=0.0.0.0:9000
    - GRAYLOG_ELASTICSEARCH_HOSTS=http://opensearch:9200
    - GRAYLOG_MONGODB_URI=mongodb://mongodb:27017/graylog
    - GRAYLOG_SERVER_JAVA_OPTS=-Xms2g -Xmx2g  # ปรับจาก 4GB → 2GB
  ports:
    - "9000:9000"       # Web UI
    - "12201:12201/udp" # GELF (Linux logs)
    - "5044:5044"       # Beats (Filebeat, Winlogbeat)
    - "1514:1514/udp"   # Syslog
  volumes:
    - graylog_data:/usr/share/graylog/data
  restart: always
```

**วิเคราะห์:**

1. **Dependencies**
   - `depends_on`: รอให้ MongoDB และ OpenSearch start ก่อน
   - **ข้อจำกัด:** ไม่รอให้ services พร้อมใช้งาน แค่ start container

2. **Authentication**
   - `GRAYLOG_PASSWORD_SECRET`: 64 characters random string (สำหรับ encrypt passwords)
   - `GRAYLOG_ROOT_PASSWORD_SHA2`: SHA256 hash ของรหัสผ่าน admin
   - **Current password:** `admin` (hash: `8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918`)

3. **Connections**
   - `GRAYLOG_ELASTICSEARCH_HOSTS`: เชื่อมต่อกับ OpenSearch ผ่าน HTTP (port 9200)
   - `GRAYLOG_MONGODB_URI`: เชื่อมต่อกับ MongoDB (database: graylog)

4. **Ports & Protocols**

| Port | Protocol | Input Type | Use Case |
|------|----------|------------|----------|
| 9000 | TCP | HTTP | Web UI สำหรับจัดการ |
| 12201 | UDP | GELF | Application logs (Docker, Python, Node.js) |
| 5044 | TCP | Beats | Filebeat, Winlogbeat, Metricbeat |
| 1514 | UDP | Syslog | System logs (rsyslog, syslog-ng) |

5. **Memory**
   - ปรับจาก 4GB → 2GB เพื่อความเหมาะสมกับระบบ

**การทำงาน:**
- รับ logs จาก inputs → parse → route to streams → store to OpenSearch
- ให้ Web UI สำหรับค้นหาและวิเคราะห์
- จัดการ alerting และ notifications

---

### 2. ไฟล์ `.env` (Environment Variables)

```bash
GRAYLOG_PASSWORD_SECRET=ay0ZcIq0ZZEnGwWrAN6WtEvI1zXWNHCclyTYYjmQxX0BfJpnVJiLXl3kPRONEeoe
GRAYLOG_ROOT_PASSWORD_SHA2=8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918
```

**วิเคราะห์:**

1. **GRAYLOG_PASSWORD_SECRET (64 characters)**
   - **หน้าที่:** ใช้เป็น key สำหรับ encrypt passwords ใน database
   - **ความสำคัญ:** ⚠️ **CRITICAL** - ห้ามเปลี่ยนหลังจากมีข้อมูลแล้ว (จะ decrypt password ไม่ได้)
   - **วิธีสร้างใหม่:**
     ```bash
     cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 64 | head -n 1
     ```

2. **GRAYLOG_ROOT_PASSWORD_SHA2 (SHA256 hash)**
   - **หน้าที่:** รหัสผ่านของ admin user (hash แบบ SHA256)
   - **Current password:** `admin`
   - **วิธีสร้าง hash ใหม่:**
     ```bash
     echo -n "your_new_password" | sha256sum | cut -d" " -f1
     ```
   - **ตัวอย่าง passwords & hashes:**
     - `admin` → `8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918`
     - `password123` → `ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f`

**Security Best Practices:**
- ⚠️ เปลี่ยนรหัสผ่าน `admin` ทันทีหลังติดตั้ง
- ⚠️ ห้าม commit ไฟล์ `.env` เข้า Git (มีอยู่ใน .gitignore แล้ว)
- ✅ ใช้ `.env.example` เป็น template

---

### 3. ไฟล์ `.gitignore`

```
.env
*.log
backup/
```

**วิเคราะห์:**
- ป้องกันไม่ให้ commit sensitive data (.env)
- ป้องกันไม่ให้ commit log files
- ป้องกันไม่ให้ commit backup directories

**แนะนำเพิ่มเติม:**
```
# Docker
.env
*.log

# Backups
backup/
*.tar.gz
*.sql

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db
```

---

## ⚙️ การตั้งค่าและ Configuration

### System Requirements

| Resource | Minimum | Recommended | ปัจจุบัน |
|----------|---------|-------------|----------|
| RAM | 6 GB | 16 GB | 7.7 GB ✅ |
| CPU | 2 cores | 4 cores | - |
| Disk | 20 GB | 100 GB+ | - |
| Network | 100 Mbps | 1 Gbps | - |

### Kernel Parameters

**vm.max_map_count** (สำหรับ OpenSearch)

```bash
# ตั้งค่าชั่วคราว
sudo sysctl -w vm.max_map_count=262144

# ตั้งค่าถาวร
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf
```

**เหตุผล:** OpenSearch ต้องการ memory map areas จำนวนมากสำหรับ index files

**ตรวจสอบ:**
```bash
sysctl vm.max_map_count
```

### Docker User Permissions

```bash
# เพิ่ม user เข้า docker group
sudo usermod -aG docker $USER

# Apply changes (choose one)
newgrp docker        # สำหรับ session ปัจจุบัน
# หรือ logout และ login ใหม่
```

### Firewall Configuration

```bash
# เปิด port สำหรับ Graylog
sudo ufw allow 9000/tcp       # Web UI
sudo ufw allow 1514/udp       # Syslog
sudo ufw allow 12201/udp      # GELF
sudo ufw allow 5044/tcp       # Beats

# ตรวจสอบสถานะ
sudo ufw status
```

---

## 🔧 ปัญหาที่พบและวิธีแก้ไข

### ปัญหา 1: OpenSearch - Insufficient Memory

**อาการ:**
```
RuntimeException: starting java failed with [1]
Native memory allocation (mmap) failed to map 12884901888 bytes
error='Not enough space' (errno=12)
```

**สาเหตุ:**
- OpenSearch ตั้งค่าใช้ RAM 12GB แต่ระบบมีเพียง 7.7GB

**วิธีแก้:**
```yaml
# แก้ไขใน docker-compose.yml
environment:
  - "OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g"  # เปลี่ยนจาก 12g
```

**แนวทางเลือก RAM:**
- ระบบ RAM 8GB → ใช้ 2GB
- ระบบ RAM 16GB → ใช้ 6GB
- ระบบ RAM 32GB+ → ใช้ 12GB

**กฎทั่วไป:**
```
OpenSearch RAM = min(12GB, (Total RAM - 4GB) / 2)
```

---

### ปัญหา 2: OpenSearch - SSL/TLS Connection Error

**อาการ:**
```
NotSslRecordException: not an SSL/TLS record
```

**สาเหตุ:**
- OpenSearch เปิด SSL/HTTPS by default
- Graylog พยายามเชื่อมต่อด้วย HTTP

**วิธีแก้:**
```yaml
# เพิ่มใน OpenSearch environment
- "plugins.security.disabled=true"

# และตรวจสอบ Graylog connection URL
- GRAYLOG_ELASTICSEARCH_HOSTS=http://opensearch:9200  # ใช้ http://
```

---

### ปัญหา 3: Permission Denied - Docker Socket

**อาการ:**
```
permission denied while trying to connect to docker socket
```

**วิธีแก้:**
```bash
# วิธีที่ 1: เพิ่ม user เข้า docker group
sudo usermod -aG docker $USER
newgrp docker

# วิธีที่ 2: ใช้ sudo
sudo docker compose up -d
```

---

### ปัญหา 4: Graylog - Unhealthy Status

**อาการ:**
```
STATUS: unhealthy
```

**วิธีตรวจสอบ:**
```bash
# 1. ดู logs
docker compose logs graylog --tail 100

# 2. ตรวจสอบ dependencies
docker compose ps  # MongoDB และ OpenSearch ต้อง running

# 3. ตรวจสอบ connectivity
docker compose exec graylog curl -I http://opensearch:9200
docker compose exec graylog mongo mongodb:27017
```

**สาเหตุที่พบบ่อย:**
1. OpenSearch ยัง startup ไม่เสร็จ (ใช้เวลา 30-60 วินาที)
2. MongoDB connection error
3. Invalid configuration ใน .env

---

### ปัญหา 5: Docker Compose Version Warning

**อาการ:**
```
the attribute `version` is obsolete
```

**วิธีแก้:**
```yaml
# ลบบรรทัดนี้ออกจาก docker-compose.yml
version: '3.8'  # ← ลบบรรทัดนี้
```

**เหตุผล:** Docker Compose v2 ไม่จำเป็นต้องระบุ version แล้ว

---

## 🚀 แนวทางการพัฒนาต่อ

### 1. การตั้งค่า Inputs (ขั้นแรกสุด)

Graylog ต้องตั้งค่า Input ก่อนถึงจะรับ logs ได้

#### 1.1 GELF UDP Input (สำหรับ Application Logs)

**ขั้นตอน:**
1. เข้า Web UI: `http://192.168.211.52:9000`
2. Login: `admin` / `admin`
3. ไปที่ `System` → `Inputs`
4. เลือก `GELF UDP` จาก dropdown
5. คลิก `Launch new input`
6. ตั้งค่า:
   ```
   Title: GELF UDP Input
   Bind address: 0.0.0.0
   Port: 12201
   ```
7. Save

**ทดสอบ:**
```bash
# Linux
echo -n '{"version": "1.1","host":"example.org","short_message":"Test message"}' | nc -u -w1 192.168.211.52 12201

# Python
import logging
import graypy

logger = logging.getLogger('test')
handler = graypy.GELFUDPHandler('192.168.211.52', 12201)
logger.addHandler(handler)
logger.error('Test log from Python')
```

#### 1.2 Syslog UDP Input (สำหรับ System Logs)

**ขั้นตอน:**
1. เลือก `Syslog UDP`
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

**ส่ง logs อัตโนมัติจาก rsyslog:**
```bash
# เพิ่มใน /etc/rsyslog.conf
*.* @192.168.211.52:1514

# Restart rsyslog
sudo systemctl restart rsyslog
```

#### 1.3 Beats Input (สำหรับ Filebeat, Winlogbeat)

**ขั้นตอน:**
1. เลือก `Beats`
2. ตั้งค่า:
   ```
   Title: Beats Input
   Port: 5044
   ```
3. Save

**ติดตั้ง Filebeat:**
```bash
# Ubuntu/Debian
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.x.x-amd64.deb
sudo dpkg -i filebeat-8.x.x-amd64.deb

# แก้ไข /etc/filebeat/filebeat.yml
output.logstash:
  hosts: ["192.168.211.52:5044"]

# เริ่ม service
sudo systemctl start filebeat
```

---

### 2. การสร้าง Streams (จัดกลุ่ม Logs)

Streams ใช้สำหรับกรอง logs ตามเงื่อนไข

**ตัวอย่าง: Stream สำหรับ Error Logs**

1. ไปที่ `Streams` → `Create Stream`
2. ตั้งค่า:
   ```
   Title: Error Logs
   Description: All error level messages
   Index Set: Default index set
   ```
3. เพิ่ม Rule:
   ```
   Field: level
   Type: match exactly
   Value: 3 (ERROR)
   ```
4. Start Stream

**ตัวอย่าง: Stream แยกตาม Application**

```
Stream: Web Application
Rule: source matches exactly "webapp-server"

Stream: Database Logs
Rule: application matches exactly "mysql"
```

---

### 3. การสร้าง Dashboards

**ขั้นตอน:**
1. ไปที่ `Dashboards` → `Create Dashboard`
2. เพิ่ม Widgets:
   - **Message Count**: จำนวน logs ในแต่ละช่วงเวลา
   - **Field Value Chart**: กราฟแสดง top values (เช่น top source, top user)
   - **Quick Values**: สถิติ field แบบ real-time
   - **Statistics**: ค่า min/max/avg ของ numeric fields

**ตัวอย่าง Dashboard:**
```
Dashboard: System Overview
├── Widget: Total Messages (last 24h)
├── Widget: Error Count by Source
├── Widget: Top 10 Applications
└── Widget: Message Timeline (histogram)
```

---

### 4. การตั้งค่า Alerts & Notifications

**ขั้นตอนการสร้าง Alert:**

1. ไปที่ `Alerts` → `Event Definitions` → `Create Event Definition`
2. ตั้งค่า Condition:
   ```
   Filter: level:3  (ERROR)
   Condition Type: More than
   Threshold: 10
   Time Range: 5 minutes
   ```
3. ตั้งค่า Notification:
   - Email
   - Slack
   - Webhook
   - HTTP

**ตัวอย่าง Alert Rules:**

| Alert | Condition | Notification |
|-------|-----------|--------------|
| High Error Rate | Error count > 100 in 5 min | Email to DevOps |
| Disk Space Warning | Free disk < 10% | Slack channel |
| Service Down | No logs from service in 10 min | PagerDuty |

---

### 5. การทำ Parsing & Extracting

**Grok Pattern** (สำหรับ parse log format)

**ตัวอย่าง: Parse Apache Access Log**

```
# Log format:
192.168.1.1 - - [16/Apr/2026:10:30:45 +0700] "GET /index.html HTTP/1.1" 200 1234

# Grok pattern:
%{IP:client_ip} - - \[%{HTTPDATE:timestamp}\] "%{WORD:http_method} %{URIPATHPARAM:request} HTTP/%{NUMBER:http_version}" %{NUMBER:http_status} %{NUMBER:bytes}
```

**การใช้งาน:**
1. ไปที่ `System` → `Inputs` → เลือก Input → `Manage extractors`
2. เพิ่ม Extractor:
   - Type: `Grok pattern`
   - Pattern: วาง pattern ข้างบน
3. Test และ Save

**ตัวอย่างอื่นๆ:**

```bash
# Nginx error log
%{YEAR:year}/%{MONTHNUM:month}/%{MONTHDAY:day} %{TIME:time} \[%{LOGLEVEL:severity}\] %{GREEDYDATA:message}

# JSON logs
%{GREEDYDATA:json_data}  # แล้วใช้ JSON extractor ต่อ

# Custom application log
\[%{TIMESTAMP_ISO8601:timestamp}\] %{LOGLEVEL:level} %{JAVACLASS:class} - %{GREEDYDATA:message}
```

---

### 6. การ Backup & Restore

#### 6.1 Backup Volumes

```bash
cd /home/gray/graylog-docker
mkdir -p backup

# Backup MongoDB
docker run --rm \
  -v graylog-docker_mongodb_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/mongodb_$(date +%Y%m%d).tar.gz /data

# Backup OpenSearch
docker run --rm \
  -v graylog-docker_os_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/opensearch_$(date +%Y%m%d).tar.gz /data

# Backup Graylog
docker run --rm \
  -v graylog-docker_graylog_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/graylog_$(date +%Y%m%d).tar.gz /data
```

#### 6.2 Restore Volumes

```bash
# หยุด services ก่อน
docker compose down

# Restore MongoDB
docker run --rm \
  -v graylog-docker_mongodb_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar xzf /backup/mongodb_20260416.tar.gz -C /

# Restore OpenSearch
docker run --rm \
  -v graylog-docker_os_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar xzf /backup/opensearch_20260416.tar.gz -C /

# Restore Graylog
docker run --rm \
  -v graylog-docker_graylog_data:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar xzf /backup/graylog_20260416.tar.gz -C /

# เริ่ม services อีกครั้ง
docker compose up -d
```

#### 6.3 Automated Backup Script

```bash
#!/bin/bash
# /home/gray/graylog-docker/backup.sh

BACKUP_DIR="/home/gray/graylog-docker/backup"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR

echo "Starting backup at $(date)"

# Backup all volumes
for volume in mongodb_data os_data graylog_data; do
  echo "Backing up $volume..."
  docker run --rm \
    -v graylog-docker_$volume:/data \
    -v $BACKUP_DIR:/backup \
    ubuntu tar czf /backup/${volume}_${DATE}.tar.gz /data
done

# Keep only last 7 days
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete

echo "Backup completed at $(date)"
```

**ตั้งค่า cron:**
```bash
# เปิด crontab
crontab -e

# เพิ่มบรรทัด (backup ทุกวัน เวลา 2:00 AM)
0 2 * * * /home/gray/graylog-docker/backup.sh >> /home/gray/graylog-docker/backup.log 2>&1
```

---

### 7. การ Scale และ Performance Tuning

#### 7.1 เพิ่ม RAM สำหรับ OpenSearch

```yaml
# ถ้าเพิ่ม RAM ของเซิร์ฟเวอร์ สามารถปรับได้
opensearch:
  environment:
    - "OPENSEARCH_JAVA_OPTS=-Xms6g -Xmx6g"  # เพิ่มเป็น 6GB
```

#### 7.2 Index Management

**การตั้งค่า Index Rotation:**
1. ไปที่ `System` → `Indices`
2. Edit Default Index Set:
   ```
   Rotation Strategy: Index Time
   Rotation Period: 1 day
   Retention Strategy: Delete
   Max Number of Indices: 30
   ```

**เหตุผล:** rotate index ทุกวันและเก็บ 30 วัน = เก็บ logs ได้ 1 เดือน

#### 7.3 Journal Configuration

```yaml
graylog:
  environment:
    - GRAYLOG_MESSAGE_JOURNAL_MAX_SIZE=5gb  # Buffer size
```

---

### 8. การ Monitor ระบบ

#### 8.1 Health Check

```bash
# ตรวจสอบสถานะ containers
docker compose ps

# ตรวจสอบการใช้ resources
docker stats --no-stream

# ตรวจสอบ disk usage
docker system df
```

#### 8.2 Metrics & Monitoring

**Graylog Metrics:**
1. ไปที่ `System` → `Metrics`
2. ดูค่า:
   - Message throughput (msg/sec)
   - Journal size
   - Network I/O
   - JVM heap usage

**OpenSearch Metrics:**
```bash
# Cluster health
curl http://localhost:9200/_cluster/health?pretty

# Index stats
curl http://localhost:9200/_cat/indices?v

# Node stats
curl http://localhost:9200/_nodes/stats?pretty
```

---

### 9. การพัฒนา Custom Plugin

Graylog รองรับการเขียน plugin เพิ่มเติม

**Use Cases:**
- Custom input type
- Custom output destination
- Custom alert notification channel
- Custom dashboard widget

**เริ่มต้น:**
```bash
git clone https://github.com/Graylog2/graylog-plugin-sample.git
cd graylog-plugin-sample
mvn package
```

**ติดตั้ง plugin:**
```yaml
# docker-compose.yml
graylog:
  volumes:
    - ./plugins:/usr/share/graylog/plugin
```

---

### 10. การทำ High Availability (HA)

สำหรับ production ที่ต้องการ uptime สูง

**Architecture:**
```
Load Balancer (HAProxy)
├── Graylog Node 1
├── Graylog Node 2
└── Graylog Node 3

OpenSearch Cluster
├── Master Node 1
├── Master Node 2
├── Master Node 3
├── Data Node 1
├── Data Node 2
└── Data Node 3

MongoDB Replica Set
├── Primary
├── Secondary
└── Arbiter
```

**docker-compose-ha.yml** (ตัวอย่างแบบง่าย):
```yaml
services:
  # MongoDB Replica Set
  mongo1:
    image: mongo:6.0
    command: --replSet rs0
  
  mongo2:
    image: mongo:6.0
    command: --replSet rs0
  
  mongo3:
    image: mongo:6.0
    command: --replSet rs0
  
  # OpenSearch Cluster
  opensearch1:
    image: opensearchproject/opensearch:2.11.0
    environment:
      - cluster.name=graylog-cluster
      - node.name=opensearch1
      - discovery.seed_hosts=opensearch2,opensearch3
  
  opensearch2:
    image: opensearchproject/opensearch:2.11.0
    environment:
      - cluster.name=graylog-cluster
      - node.name=opensearch2
      - discovery.seed_hosts=opensearch1,opensearch3
  
  # Multiple Graylog nodes
  graylog1:
    image: graylog/graylog:6.1
    environment:
      - GRAYLOG_IS_MASTER=true
  
  graylog2:
    image: graylog/graylog:6.1
    environment:
      - GRAYLOG_IS_MASTER=false
```

---

## 📚 Best Practices และคำแนะนำ

### Timezone Best Practices

- ✅ ตั้งค่า `TZ=Asia/Bangkok` ใน environment ของทุก service ใน `docker-compose.yml`
- ✅ ตั้งค่า timezone ของ host ด้วย `sudo timedatectl set-timezone Asia/Bangkok`
- ตรวจสอบหลัง restart: `docker exec graylog-docker-graylog-1 date`
- Graylog Web UI จะแสดงเวลาตาม timezone ของ browser แต่ logs จะถูกบันทึกตาม timezone ของ container

---

### Security Best Practices

1. **เปลี่ยนรหัสผ่าน Default**
   ```bash
   # สร้าง hash ใหม่
   echo -n "StrongPassword123!" | sha256sum | cut -d" " -f1
   
   # อัพเดทใน .env
   GRAYLOG_ROOT_PASSWORD_SHA2=<new_hash>
   ```

2. **ใช้ HTTPS สำหรับ Production**
   ```yaml
   graylog:
     environment:
       - GRAYLOG_HTTP_ENABLE_TLS=true
       - GRAYLOG_HTTP_TLS_CERT_FILE=/path/to/cert.pem
       - GRAYLOG_HTTP_TLS_KEY_FILE=/path/to/key.pem
   ```

3. **จำกัดการเข้าถึง Ports**
   ```bash
   # เปิดเฉพาะ Web UI ให้ external access
   ufw allow from trusted_ip to any port 9000
   
   # ปิด direct access ไปยัง MongoDB, OpenSearch
   # (ใช้ internal network เท่านั้น)
   ```

4. **Enable OpenSearch Security (สำหรับ Production)**
   ```yaml
   opensearch:
     environment:
       - "plugins.security.disabled=false"
       - "plugins.security.ssl.http.enabled=true"
   ```

5. **Rotate Logs และ Backups**
   ```bash
   # ตั้งค่า log retention
   # ใน Graylog Web UI: System → Indices
   Max indices: 30  # เก็บ 30 วัน
   
   # Backup อัตโนมัติทุกวัน
   # ใช้ cron script (ดูข้อ 6.3)
   ```

---

### Performance Best Practices

1. **Sizing Guidelines**
   ```
   # RAM allocation
   MongoDB:    500MB - 2GB
   OpenSearch: 25-50% ของ total RAM
   Graylog:    25-30% ของ total RAM
   OS:         2-4GB reserved
   ```

2. **Index Optimization**
   ```
   # Rotate daily แทน weekly
   Rotation: Index Time (1 day)
   
   # เก็บเฉพาะที่จำเป็น
   Retention: 30 days (ปรับตาม disk space)
   ```

3. **Disable Unused Inputs**
   - ปิด inputs ที่ไม่ใช้งาน
   - ลดภาระการประมวลผลที่ไม่จำเป็น

4. **Use Message Processors อย่างระมัดระวัง**
   - Extractors และ Pipeline rules ใช้ CPU มาก
   - ใช้เฉพาะที่จำเป็นจริงๆ

5. **Monitor Disk I/O**
   ```bash
   # ตรวจสอบ disk usage
   df -h
   
   # ตรวจสอบ I/O stats
   iostat -x 1
   ```

---

### Operational Best Practices

1. **Naming Conventions**
   ```
   Streams:     [Environment]-[Application]-[Type]
                Example: prod-webapp-errors
   
   Inputs:      [Protocol]-[Source]-[Port]
                Example: gelf-docker-12201
   
   Dashboards:  [Team/Project] - [Purpose]
                Example: DevOps - System Overview
   ```

2. **Documentation**
   - บันทึก extractors และ pipeline rules
   - document การตั้งค่า alerts
   - เก็บ changelog ของ configuration

3. **Testing**
   ```bash
   # ทดสอบส่ง logs ก่อน production
   echo '{"message":"test"}' | nc -u localhost 12201
   
   # ทดสอบ alerts
   # สร้าง test event และตรวจสอบ notification
   ```

4. **Version Control**
   ```bash
   # เก็บ configuration ใน Git
   git init
   git add docker-compose.yml .env.example README.md
   git commit -m "Initial Graylog setup"
   ```

5. **Monitoring & Alerting**
   - ติดตั้ง monitoring สำหรับ Graylog เอง
   - Alert เมื่อ disk space < 20%
   - Alert เมื่อ Graylog unhealthy

---

## 💡 ตัวอย่างการใช้งาน

### Use Case 1: รวม Docker Container Logs

**docker-compose.yml ของ application:**
```yaml
services:
  webapp:
    image: nginx:latest
    logging:
      driver: gelf
      options:
        gelf-address: "udp://192.168.211.52:12201"
        tag: "webapp"
        gelf-compression-type: "none"
  
  api:
    image: node:18
    logging:
      driver: gelf
      options:
        gelf-address: "udp://192.168.211.52:12201"
        tag: "api"
```

**ผลลัพธ์:**
- Logs จาก containers จะถูกส่งไปยัง Graylog อัตโนมัติ
- แยกตาม tag (webapp, api)
- มี metadata: container_id, container_name, image_name

---

### Use Case 2: Monitor Linux System Logs

**ตั้งค่า rsyslog:**
```bash
# /etc/rsyslog.d/90-graylog.conf
*.* @192.168.211.52:1514;RSYSLOG_SyslogProtocol23Format
```

**Restart rsyslog:**
```bash
sudo systemctl restart rsyslog
```

**ผลลัพธ์:**
- System logs ทั้งหมดถูกส่งไปยัง Graylog
- ครอบคลุม: auth, cron, kernel, application logs

---

### Use Case 3: Collect Application Logs (Python)

**requirements.txt:**
```
graypy==2.1.0
```

**app.py:**
```python
import logging
import graypy

# ตั้งค่า logging
logger = logging.getLogger('myapp')
logger.setLevel(logging.DEBUG)

# เพิ่ม Graylog handler
handler = graypy.GELFUDPHandler('192.168.211.52', 12201)
logger.addHandler(handler)

# Console handler (optional)
console = logging.StreamHandler()
logger.addHandler(console)

# ใช้งาน
logger.info('Application started')
logger.error('Error occurred', extra={'user_id': 123, 'action': 'login'})
logger.debug('Debug information', extra={'sql_query': 'SELECT * FROM users'})
```

**ผลลัพธ์:**
- Logs ถูกส่งไปยัง Graylog พร้อม custom fields
- มี level, timestamp, และ extra data
- Search ได้: `user_id:123 AND action:login`

---

### Use Case 4: Monitor Web Server (Nginx)

**nginx.conf:**
```nginx
http {
    log_format graylog escape=json '{'
        '"timestamp":"$time_iso8601",'
        '"remote_addr":"$remote_addr",'
        '"request_method":"$request_method",'
        '"request_uri":"$request_uri",'
        '"status":$status,'
        '"body_bytes_sent":$body_bytes_sent,'
        '"http_user_agent":"$http_user_agent",'
        '"http_referer":"$http_referer"'
    '}';
    
    access_log syslog:server=192.168.211.52:1514 graylog;
    error_log syslog:server=192.168.211.52:1514;
}
```

**ผลลัพธ์:**
- Access logs และ error logs ถูกส่งไปยัง Graylog
- JSON format พร้อม parse
- Dashboard: requests per minute, top URLs, error rate

---

### Use Case 5: Windows Event Logs (Winlogbeat)

**winlogbeat.yml:**
```yaml
winlogbeat.event_logs:
  - name: Application
  - name: System
  - name: Security

output.logstash:
  hosts: ["192.168.211.52:5044"]

processors:
  - add_fields:
      target: ""
      fields:
        environment: production
        datacenter: dc1
```

**ผลลัพธ์:**
- Windows event logs ถูกส่งไปยัง Graylog
- ครอบคลุม: Application, System, Security logs
- มี fields เพิ่มเติม: event_id, computer_name, user

---

### Use Case 6: Database Query Logs (MySQL)

**my.cnf:**
```ini
[mysqld]
general_log = 1
general_log_file = /var/log/mysql/query.log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2
```

**Filebeat configuration:**
```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/mysql/query.log
      - /var/log/mysql/slow.log
    fields:
      log_type: mysql
      environment: production

output.logstash:
  hosts: ["192.168.211.52:5044"]
```

**ผลลัพธ์:**
- MySQL query logs ถูกส่งไปยัง Graylog
- ตรวจสอบ slow queries
- วิเคราะห์ query patterns

---

### Use Case 7: Centralized Logging Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Production Environment                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  Web 1   │  │  Web 2   │  │  API 1   │  │  API 2   │    │
│  │  (Nginx) │  │  (Nginx) │  │  (Node)  │  │  (Node)  │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │ GELF        │ GELF        │ GELF        │ GELF      │
│       └─────────────┴─────────────┴─────────────┴───────┐   │
│                                                           │   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │   │
│  │  DB 1    │  │  DB 2    │  │  Cache   │               │   │
│  │ (MySQL)  │  │ (Pg SQL) │  │  (Redis) │               │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘               │   │
│       │ Beats       │ Beats       │ Beats               │   │
│       └─────────────┴─────────────┴─────────────────────┘   │
│                              │                                │
└──────────────────────────────┼────────────────────────────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │   GRAYLOG SERVER   │
                    │  192.168.211.52    │
                    │                    │
                    │  ┌──────────────┐  │
                    │  │   Graylog    │  │
                    │  │   + Inputs   │  │
                    │  └──────────────┘  │
                    │  ┌──────────────┐  │
                    │  │  OpenSearch  │  │
                    │  └──────────────┘  │
                    │  ┌──────────────┐  │
                    │  │   MongoDB    │  │
                    │  └──────────────┘  │
                    └────────────────────┘
                               │
                               │
                               ▼
                    ┌────────────────────┐
                    │   Users / Teams    │
                    │                    │
                    │  - DevOps          │
                    │  - Developers      │
                    │  - Security Team   │
                    └────────────────────┘
```

---

## 📊 ตัวชี้วัดความสำเร็จ (KPIs)

### System Performance

| Metric | Target | วิธีตรวจสอบ |
|--------|--------|-------------|
| Log ingestion rate | > 1000 msg/sec | System → Metrics |
| Search query time | < 2 seconds | Test search queries |
| Disk usage growth | < 5GB/day | `df -h` |
| CPU usage | < 60% | `docker stats` |
| Memory usage | < 80% | `docker stats` |

### Availability

| Metric | Target | วิธีตรวจสอบ |
|--------|--------|-------------|
| Uptime | > 99.9% | Monitoring tools |
| Failed inputs | 0 | System → Inputs |
| Journal utilization | < 90% | System → Metrics |

---

## 🔗 Resources & Links

### Official Documentation

- [Graylog Documentation](https://docs.graylog.org/)
- [OpenSearch Documentation](https://opensearch.org/docs/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

### Useful Tools

- [Grok Debugger](https://grokdebugger.com/) - ทดสอบ Grok patterns
- [JSON Formatter](https://jsonformatter.org/) - format JSON logs
- [SHA256 Generator](https://emn178.github.io/online-tools/sha256.html) - สร้าง password hash

### Community

- [Graylog Community Forum](https://community.graylog.org/)
- [Graylog GitHub](https://github.com/Graylog2/graylog2-server)
- [Graylog Marketplace](https://marketplace.graylog.org/) - plugins & content packs

---

## ✅ Checklist การพัฒนาต่อ

### Phase 1: Basic Setup (เสร็จแล้ว ✅)
- [x] ติดตั้ง Docker & Docker Compose
- [x] Clone repository
- [x] ตั้งค่า .env
- [x] ปรับ RAM allocation
- [x] รัน Graylog stack
- [x] ตรวจสอบ containers healthy
- [x] ตั้งค่า Timezone Asia/Bangkok (UTC+7) ทั้ง host และทุก container

### Phase 2: Configuration (ต่อไป)
- [ ] เข้า Web UI และเปลี่ยนรหัสผ่าน admin
- [ ] สร้าง GELF UDP Input (port 12201)
- [ ] สร้าง Syslog UDP Input (port 1514)
- [ ] สร้าง Beats Input (port 5044)
- [ ] ทดสอบส่ง logs จากแต่ละ input

### Phase 3: Log Sources (ต่อไป)
- [ ] ตั้งค่า Docker containers ส่ง logs ผ่าน GELF
- [ ] ตั้งค่า rsyslog ส่ง system logs
- [ ] ติดตั้ง Filebeat สำหรับ application logs
- [ ] ตั้งค่า Nginx/Apache ส่ง access logs

### Phase 4: Organization (ต่อไป)
- [ ] สร้าง Streams แยกตาม application/severity
- [ ] สร้าง Extractors สำหรับ parse log formats
- [ ] ตั้งค่า Index retention (rotation & cleanup)
- [ ] สร้าง Dashboards สำหรับแต่ละทีม

### Phase 5: Alerting (ต่อไป)
- [ ] สร้าง Alert สำหรับ high error rate
- [ ] สร้าง Alert สำหรับ service down
- [ ] ตั้งค่า Email/Slack notifications
- [ ] ทดสอบ alert notifications

### Phase 6: Production Ready (อนาคต)
- [ ] Enable HTTPS สำหรับ Web UI
- [ ] Enable OpenSearch security
- [ ] ตั้งค่า automated backup (cron)
- [ ] ตั้งค่า monitoring สำหรับ Graylog
- [ ] เขียน runbook สำหรับ operations
- [ ] Training ทีมใช้งาน Graylog

### Phase 7: Advanced (อนาคต)
- [ ] Implement Pipeline Rules สำหรับ enrichment
- [ ] Integration กับ external systems (SIEM, ticketing)
- [ ] Custom content packs
- [ ] High Availability setup (ถ้าจำเป็น)

---

## 🎯 สรุป

โปรเจค Graylog Docker นี้เป็นระบบ log management ที่:

✅ **พร้อมใช้งาน** - สามารถรัน production ขนาดเล็ก-กลางได้  
✅ **ปรับแต่งได้** - แก้ไข RAM allocation ตาม resources  
✅ **ครอบคลุม** - รองรับ inputs หลากหลาย (Syslog, GELF, Beats)  
✅ **มีเอกสาร** - README, INSTALLATION_SUMMARY, และ PROJECT_ANALYSIS นี้  
✅ **พัฒนาต่อได้** - มี roadmap ชัดเจนสำหรับ features เพิ่มเติม  

**Next Steps:**
1. เข้า Web UI และทำ Phase 2: Configuration
2. เชื่อมต่อ log sources จริง
3. สร้าง dashboards และ alerts ตามความต้องการ

---

**เอกสารนี้จัดทำโดย:** AI Assistant  
**วันที่:** 16 เมษายน 2026  
**Version:** 1.0  
**สำหรับ:** Gray (@gray-logs)
