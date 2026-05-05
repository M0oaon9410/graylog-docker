# บันทึกการ Upgrade Graylog Stack

**วันที่:** 5 พฤษภาคม 2026  
**เวลา:** 11:54 - 13:18 น. (UTC+7)  
**ระยะเวลารวม:** ~1 ชั่วโมง 24 นาที (รวม backup 17GB)  
**สถานะ:** ✅ **สำเร็จ**

---

## 📊 สรุปการเปลี่ยนแปลง

| Component | ก่อน Upgrade | หลัง Upgrade | สถานะ |
|-----------|--------------|---------------|-------|
| **Graylog** | 6.1 | **7.0.6** (codename: Noir) | ✅ Healthy |
| **MongoDB** | 6.0 | **7.0.32** (FCV: 7.0) | ✅ Running |
| **OpenSearch** | 2.11.0 | 2.11.0 (ไม่เปลี่ยน) | ✅ Green |
| **Docker** | 29.4.0 | 29.4.0 (ไม่เปลี่ยน) | ✅ |

---

## 🔍 ทำไมต้อง Upgrade

1. **Graylog 7.0.6** มี features และ bug fixes ใหม่ที่ดีกว่า 6.1
2. **Graylog 7.0** ต้องการ MongoDB 7.0+ ดังนั้นต้อง upgrade MongoDB ด้วย
3. **OpenSearch 2.11.0** ยังรองรับ Graylog 7.0 (compat: 1.1.x - 2.19.4) ไม่ต้อง upgrade

---

## 📋 ขั้นตอนที่ทำ

### 1. Backup ก่อน Upgrade ✅

```bash
# Created backup directory
mkdir -p backup/pre-upgrade-20260505_115407
```

**Backup Files:**
| File | ขนาด | คำอธิบาย |
|------|------|----------|
| `docker-compose.yml.backup` | 2.1 KB | Config file เดิม |
| `.env.backup` | 181 B | Environment variables |
| `mongodb_data.tar.gz` | 203 MB | MongoDB metadata |
| `opensearch_data.tar.gz` | 17 GB | Logs ทั้งหมด |
| `graylog_data.tar.gz` | 1.7 MB | Graylog config & journal |

**Total backup size:** ~17 GB

### 2. หยุด Services ✅

```bash
sudo docker compose stop
```

### 3. Upgrade MongoDB 6.0 → 7.0 ✅

**ขั้นตอน:**

a. ตรวจสอบ FCV เริ่มต้น:
```bash
sudo docker exec graylog-docker-mongodb-1 mongosh --quiet --eval \
  "db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})"
# Result: { featureCompatibilityVersion: { version: '6.0' }, ok: 1 }
```

b. แก้ไข `docker-compose.yml`:
```yaml
mongodb:
  image: mongo:7.0  # เปลี่ยนจาก mongo:6.0
```

c. Start MongoDB 7.0:
```bash
sudo docker compose up -d mongodb
# MongoDB 7.0 อ่าน data จาก 6.0 ได้ปกติ (compatible)
```

d. Update Feature Compatibility Version:
```bash
sudo docker exec graylog-docker-mongodb-1 mongosh --quiet --eval \
  'db.adminCommand({setFeatureCompatibilityVersion: "7.0", confirm: true})'
# Result: { ok: 1 }
```

e. Verify FCV updated:
```bash
sudo docker exec graylog-docker-mongodb-1 mongosh --quiet --eval \
  "db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})"
# Result: { featureCompatibilityVersion: { version: '7.0' }, ok: 1 }
```

### 4. Upgrade Graylog 6.1 → 7.0.6 ✅

a. แก้ไข `docker-compose.yml`:
```yaml
graylog:
  image: graylog/graylog:7.0.6  # เปลี่ยนจาก graylog/graylog:6.1
```

b. Start ทุก services:
```bash
sudo docker compose up -d
# Image graylog/graylog:7.0.6 Pulled
# Container graylog-docker-graylog-1 Started
```

### 5. Verify ✅

a. ตรวจสอบ container status:
```bash
sudo docker compose ps
# graylog-docker-graylog-1      Up (healthy)
# graylog-docker-mongodb-1      Up
# graylog-docker-opensearch-1   Up
```

b. ตรวจสอบ Graylog API:
```bash
sudo docker exec graylog-docker-graylog-1 curl -s -u "admin:admin" \
  http://localhost:9000/api/cluster
```

**ผลลัพธ์:**
```json
{
  "version": "7.0.6+711d207",
  "codename": "Noir",
  "lifecycle": "running",
  "lb_status": "alive",
  "is_leader": true,
  "is_processing": true,
  "timezone": "Asia/Bangkok"
}
```

c. ตรวจสอบ MongoDB:
```bash
# Version: 7.0.32
# FCV: 7.0
```

d. ตรวจสอบ OpenSearch:
```bash
# Cluster status: green
# Active shards: 25 (100%)
# Number of nodes: 1
```

---

## 📈 การเปรียบเทียบ Resources

### ก่อน Upgrade (Graylog 6.1)
```
CONTAINER         CPU %    MEM USAGE      MEM %
graylog-1         1.01%    1.093 GiB     14.26%
mongodb-1         1.01%    97.09 MiB      1.24%
opensearch-1      0.85%    2.567 GiB     33.49%
```
**Total:** 3.7 GB RAM (48%)

### หลัง Upgrade (Graylog 7.0.6)
```
CONTAINER         CPU %    MEM USAGE      MEM %
graylog-1        18.86%    2.052 GiB     26.76%
mongodb-1         3.40%    210.7 MiB      2.68%
opensearch-1      1.53%    2.864 GiB     37.35%
```
**Total:** 5.1 GB RAM (66%)

### ข้อสังเกต:
- ✅ Graylog 7.0 ใช้ RAM มากขึ้น (~1 GB) เพราะ Java 21 และ features ใหม่
- ✅ MongoDB 7.0 ใช้ RAM มากขึ้น (~110 MB) เพราะมี features ใหม่
- ✅ ระบบยังมี RAM เหลือเพียงพอ (~2.6 GB)

---

## 🆕 Features ใหม่ใน Graylog 7.0

### Major Changes
1. **Java 21** - Performance ดีขึ้น
2. **MongoDB 7.0 required** - Modern features
3. **Data Lake** - เปลี่ยนชื่อจาก Data Warehouse
4. **New Permission System** - Cluster Configuration Reader role
5. **Kafka 4.x** - รองรับ Kafka brokers 2.1+

### New Features
- Improved search performance
- Better dashboard rendering
- Enhanced security plugins
- Updated UI components

---

## 🔙 Rollback Procedure (ถ้าจำเป็น)

หาก upgrade มีปัญหา สามารถ rollback ได้ตามขั้นตอน:

### 1. หยุด services
```bash
cd /home/gray/graylog-docker
sudo docker compose down
```

### 2. Restore docker-compose.yml
```bash
cp backup/pre-upgrade-20260505_115407/docker-compose.yml.backup \
   docker-compose.yml
cp backup/pre-upgrade-20260505_115407/.env.backup .env
```

### 3. ลบ volumes ปัจจุบัน
```bash
sudo docker volume rm graylog-docker_mongodb_data
sudo docker volume rm graylog-docker_graylog_data
# OpenSearch ไม่จำเป็นต้อง restore
```

### 4. Restore volumes
```bash
# MongoDB
sudo docker volume create graylog-docker_mongodb_data
sudo docker run --rm \
  -v graylog-docker_mongodb_data:/data \
  -v $(pwd)/backup/pre-upgrade-20260505_115407:/backup \
  ubuntu tar xzf /backup/mongodb_data.tar.gz -C /

# Graylog
sudo docker volume create graylog-docker_graylog_data
sudo docker run --rm \
  -v graylog-docker_graylog_data:/data \
  -v $(pwd)/backup/pre-upgrade-20260505_115407:/backup \
  ubuntu tar xzf /backup/graylog_data.tar.gz -C /
```

### 5. Start services
```bash
sudo docker compose up -d
```

⚠️ **คำเตือน:** Logs ที่เก็บใน OpenSearch หลังจาก upgrade จะคงอยู่ในระบบเดิม

---

## 🛡️ ข้อควรระวังสำหรับการ Upgrade ครั้งถัดไป

### Graylog 7.1.x (เมื่อ stable)
- รอประมาณ 2-4 สัปดาห์หลัง release
- ตรวจสอบ release notes
- Backup ก่อนเสมอ

### MongoDB 8.x (อนาคต)
- Graylog ต้องประกาศรองรับก่อน
- ต้อง upgrade FCV ตามลำดับ: 7.0 → 8.0
- ห้ามข้าม version (เช่น 7.0 → 9.0)

### OpenSearch 3.x
- ⚠️ **ห้าม upgrade** จนกว่า Graylog จะรองรับ
- ปัจจุบัน Graylog รองรับ OpenSearch 1.1.x - 2.19.4

---

## 📝 บันทึกปัญหาและวิธีแก้ไข

### ปัญหา: backup OpenSearch ใช้เวลานาน
- **สาเหตุ:** OpenSearch มีข้อมูล 27 GB
- **เวลาที่ใช้:** ~22 นาที
- **วิธีลด:** ใช้ `xz` หรือ `pigz` แทน `gzip`

### ไม่พบปัญหาอื่น ✅
การ upgrade เป็นไปอย่างราบรื่น ไม่มี error หรือ data loss

---

## 🎯 ขั้นตอนถัดไป

### 1. ทดสอบ Web UI
- เข้า http://192.168.211.52:9000
- Login: admin / admin
- ตรวจสอบ Dashboards, Streams, Alerts ที่มีอยู่

### 2. ตรวจสอบ Inputs
- ทุก inputs ที่ตั้งค่าไว้ควรทำงานได้ปกติ
- ทดสอบส่ง log ใหม่

### 3. Performance Monitoring
- ติดตามการใช้ RAM (อาจต้องปรับ heap size)
- ติดตาม CPU usage
- ดูว่า log ingestion rate เป็นปกติหรือไม่

### 4. ลบ Backup เก่า (เมื่อแน่ใจว่าระบบเสถียร)
```bash
# เก็บ backup ไว้ 1-2 สัปดาห์
# จากนั้นค่อยลบ
rm -rf backup/pre-upgrade-20260505_115407/
```

---

## 📚 เอกสารอ้างอิง

- [Graylog 7.0 Upgrade Guide](https://go2docs.graylog.org/current/upgrading_graylog/upgrade_to_graylog_7.0.htm)
- [MongoDB 7.0 Upgrade Guide](https://www.mongodb.com/docs/manual/release-notes/7.0/)
- [Graylog Compatibility Matrix](https://go2docs.graylog.org/current/downloading_and_installing_graylog/compatibility_matrix.htm)

---

**บันทึกโดย:** AI Assistant  
**วันที่:** 5 พฤษภาคม 2026  
**ระบบ:** gray-logs (192.168.211.52)
