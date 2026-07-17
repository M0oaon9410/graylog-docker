# Graylog Maintenance Log

บันทึกการปรับปรุงและบำรุงรักษาระบบ Graylog

---

## 17 กรกฎาคม 2026 - การปรับปรุงระบบครั้งใหญ่

### ปัญหาที่พบ

**อาการ:**
- GUI บาง module ไม่แสดง
- API timeout เกิดขึ้นบ่อย
- ระบบช้า query ไม่ทัน

**การวิเคราะห์:**
1. **RAM ไม่เพียงพอ** - มีเพียง 7.7GB แต่ใช้ไปแล้ว 6.3GB (82%)
2. **OpenSearch หมดหน่วยความจำ** - Heap memory เต็ม (824MB/819MB)
3. **System ใช้ Swap** - 1.7GB จาก 4GB (ระบบช้า)
4. **Memory Errors ใน OpenSearch:**
   - `[fielddata] New used memory 864082365 [824mb] for data of [source] would be larger than configured breaker: 858993459 [819.1mb], breaking`
   - Tasks ถูก cancel เนื่องจาก high resource consumption
5. **Graylog Timeout:**
   - `Failed to call API on node, cause: timeout (duration: 1886 ms)`

### การแก้ไข

#### 1. เพิ่ม RAM เป็น 16GB
```
เดิม: 7.7GB
ใหม่: 16GB (เพิ่ม 108%)
```

#### 2. ปรับ Memory Allocation

**OpenSearch:**
```yaml
# เดิม
OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g

# ใหม่
OPENSEARCH_JAVA_OPTS=-Xms5g -Xmx5g
```

**Graylog:**
```yaml
# เดิม
GRAYLOG_SERVER_JAVA_OPTS=-Xms2g -Xmx2g

# ใหม่
GRAYLOG_SERVER_JAVA_OPTS=-Xms3g -Xmx3g
```

#### 3. ปรับ Data Retention

เนื่องจากต้องเก็บข้อมูลตาม พรบ. 90 วัน:

```
เดิม: 95 วัน (95 indices max)
ใหม่: 100 วัน (100 indices max)
เหตุผล: 90 วัน (ตาม พรบ.) + 10 วัน buffer
```

**API Command ที่ใช้:**
```bash
curl -s -u admin:admin -X PUT \
  -H "Content-Type: application/json" \
  -H "X-Requested-By: cli" \
  "http://localhost:9000/api/system/indices/index_sets/69e0aeb3e2b3b57485b44a58" \
  -d '{
    "id": "69e0aeb3e2b3b57485b44a58",
    "title": "Default index set",
    "description": "The Graylog default index set - เก็บ 100 วัน ตาม พรบ. (90 วัน + buffer)",
    "retention_strategy": {
      "type": "org.graylog2.indexer.retention.strategies.DeletionRetentionStrategyConfig",
      "max_number_of_indices": 100
    },
    ...
  }'
```

#### 4. Restart Services

```bash
cd /home/gray/graylog-docker
docker compose restart opensearch graylog
```

### ผลลัพธ์

**สถานะก่อนแก้ไข:**
```
RAM Total: 7.7GB
RAM Free: 157MB (2%)
RAM Available: 1.4GB
Swap Used: 1.7GB / 4GB
OpenSearch: 2.97GB (39%) + memory errors
Graylog: 2.09GB (27%) + API timeouts
```

**สถานะหลังแก้ไข:**
```
RAM Total: 16GB
RAM Free: 5.1GB (32%)
RAM Available: 9.3GB (58%)
Swap Used: 636MB / 4GB (ลดลง 62%)
OpenSearch: 4.71GB (29%) - ไม่มี memory errors ✅
Graylog: 1.95GB (12%) - ไม่มี timeouts ✅
Cluster Health: GREEN ✅
```

**การปรับปรุง:**
- RAM ว่างเพิ่มขึ้น **3150%** (157MB → 5.1GB)
- Swap usage ลดลง **62%** (1.7GB → 636MB)
- ไม่มี memory errors ใน OpenSearch
- ไม่มี API timeouts ใน Graylog
- GUI แสดง modules ครบ
- Query เร็วขึ้นอย่างชัดเจน

### ข้อมูล Storage

**Indices ปัจจุบัน:**
```
จำนวน: 93 indices (93 วัน)
ขนาดเฉลี่ย: 6-9 GB ต่อ index
ขนาดรวม: ~700 GB
Disk ใช้: 664GB / 2TB (35%)
```

**ตัวอย่าง Indices:**
```
graylog_92 → 2.6 GB
graylog_91 → 8.6 GB
graylog_90 → 8.9 GB
graylog_89 → 8.5 GB
graylog_88 → 8.6 GB
```

### คำสั่งที่ใช้ในการแก้ไข

```bash
# 1. ตรวจสอบสถานะเดิม
docker ps -a
docker stats --no-stream
free -h
df -h

# 2. ดู logs เพื่อหาปัญหา
docker logs --tail 100 graylog-docker-graylog-1 2>&1 | grep -i error
docker logs --tail 100 graylog-docker-opensearch-1 2>&1 | grep -i "heap\|memory"

# 3. แก้ไข docker-compose.yml
# (ปรับ OPENSEARCH_JAVA_OPTS และ GRAYLOG_SERVER_JAVA_OPTS)

# 4. ปรับ retention ผ่าน API
curl -s -u admin:admin -X PUT -H "Content-Type: application/json" -H "X-Requested-By: cli" \
  "http://localhost:9000/api/system/indices/index_sets/69e0aeb3e2b3b57485b44a58" \
  -d '{ ... }'

# 5. Restart services
docker compose restart opensearch graylog

# 6. ตรวจสอบสถานะหลังแก้
docker ps
docker stats --no-stream
free -h
docker logs --tail 30 graylog-docker-opensearch-1 2>&1 | grep -i "started\|ready\|health"
```

### การอัพเดทเอกสาร

อัพเดทไฟล์ต่อไปนี้:
- [x] `docker-compose.yml` - ปรับ RAM allocation
- [x] `README.md` - เพิ่มข้อมูล system status และ retention
- [x] `QUICK_START.md` - อัพเดทสถานะและเพิ่ม data retention section
- [x] `INSTALLATION_SUMMARY.md` - ปรับข้อมูล RAM requirements
- [x] `MAINTENANCE_LOG.md` - สร้างไฟล์นี้

### Lessons Learned

1. **OpenSearch ต้องการ RAM มาก** - แนะนำให้ใช้อย่างน้อย 4-6GB สำหรับ production
2. **Monitor Heap Memory** - fielddata breaker warning เป็นสัญญาณแรกที่ RAM ไม่พอ
3. **Swap = Performance Issue** - ถ้าเห็นระบบใช้ swap มากกว่า 1GB ต้องเพิ่ม RAM
4. **Data Retention vs Performance** - เก็บ logs 90-100 วันต้องใช้ RAM และ Disk มาก
5. **Legal Compliance** - ระบบควรมี buffer 10-15 วันเผื่อกรณีฉุกเฉิน

### แนวทางการ Monitor

**Daily:**
```bash
# เช็ค memory usage
docker stats --no-stream

# เช็ค disk space
df -h /
```

**Weekly:**
```bash
# เช็คจำนวน indices
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cat/indices/graylog_*" | wc -l

# เช็ค cluster health
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cluster/health"
```

**Monthly:**
```bash
# ดู logs errors
docker logs --since 24h graylog-docker-opensearch-1 2>&1 | grep -i "error\|warn" | tail -20
docker logs --since 24h graylog-docker-graylog-1 2>&1 | grep -i "error\|warn" | tail -20
```

### Alert Thresholds (แนะนำ)

ควรตั้ง alert เมื่อ:
- [ ] RAM free < 2GB
- [ ] Swap usage > 2GB
- [ ] Disk usage > 70%
- [ ] Indices count > 95
- [ ] OpenSearch cluster health = YELLOW หรือ RED
- [ ] Graylog API response time > 5s

---

## Template สำหรับบันทึกครั้งถัดไป

```markdown
## [วันที่] - [หัวข้อการปรับปรุง]

### ปัญหาที่พบ
[อธิบายปัญหา]

### การแก้ไข
[วิธีแก้ไข]

### ผลลัพธ์
[ผลที่ได้]

### คำสั่งที่ใช้
[คำสั่ง bash]
```

---

**หมายเหตุ**: ไฟล์นี้ใช้บันทึกการปรับปรุงและแก้ไขปัญหาสำคัญทั้งหมด เพื่อให้ทีมสามารถอ้างอิงได้ในอนาคต
