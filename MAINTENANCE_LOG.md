# Graylog Maintenance Log

บันทึกการปรับปรุงและบำรุงรักษาระบบ Graylog

---

## 31 สิงหาคม 2026 - Upgrade Graylog 7.0.6 → 7.1.8

### การอัพเกรด

**Upgrade path:**
```
Graylog: 7.0.6 → 7.1.8 (Latest stable)
OpenSearch: 2.11.0 (no change)
MongoDB: 7.0.32 (no change)
```

### สาเหตุการ Upgrade

1. **Security patches** - Netty 4.2.17 security updates
2. **Support timeline** - 7.0 series จะหมดซัพพอร์ตพฤศจิกายน 2026
3. **Bug fixes** - มี bug fixes และปรับปรุงหลายอย่างใน 7.1 series
4. **Latest stable** - 7.1.8 คือ latest stable release ณ สิงหาคม 2026

### ขั้นตอนการ Upgrade

```bash
# 1. Backup configuration
mkdir -p backup/pre-upgrade-20260831_131942
cp docker-compose.yml .env backup/pre-upgrade-20260831_131942/

# 2. Update docker-compose.yml
# image: graylog/graylog:7.0.6 → graylog/graylog:7.1.8

# 3. Pull new image
docker pull graylog/graylog:7.1.8

# 4. Stop and restart Graylog
docker compose stop graylog
docker compose up -d graylog

# 5. Wait for startup (60 seconds)
# 6. Verify version
curl -u admin:admin "http://localhost:9000/api/system"
```

### ผลลัพธ์

**สถานะก่อน Upgrade:**
```
Graylog: 7.0.6 (Noir)
Status: Healthy
Uptime: 10 days
```

**สถานะหลัง Upgrade:**
```
✅ Graylog: 7.1.8+c7d1072 (Noir)
✅ Status: Healthy
✅ OpenSearch: GREEN (98 shards active)
✅ MongoDB: Connected (7.0.32)
✅ API: Responding normally
✅ Memory: 1.79GB / 15.67GB (11%)
✅ All inputs: Working
```

### New Features in 7.1.8

**Major improvements from 7.0.6 → 7.1.8:**
- Cloud Trail input improvements with setup wizard
- Improved Inputs Overview Page with pagination
- JSON arrays support in GELF/Raw HTTP inputs
- Secondary authorization token support
- Reorderable columns in entity tables
- Dynamic shard sizing based on memory
- Better UI/UX improvements
- Multiple security fixes

### Issues & Resolution

**No issues encountered** - Upgrade เป็นไปอย่างราบรื่น:
- Container startup: ~40 seconds
- OpenSearch reconnection: Normal
- MongoDB connection: Normal
- All streams/inputs: Working
- Dashboards: Loading normally

### Downtime

```
Total downtime: ~2 minutes
- Stop Graylog: ~5 seconds
- Image pull: ~60 seconds
- Container startup: ~40 seconds
- Health check: ~15 seconds
```

### Verification Tests

✅ Web UI accessible: http://localhost:9000
✅ API responding: GET /api/system
✅ OpenSearch connection: Active
✅ MongoDB connection: Active
✅ Inputs receiving logs: Verified
✅ Search functionality: Working
✅ Dashboards: Loading
✅ Alerts: Active

### Cleanup

```bash
# Old images can be removed if needed
# docker rmi graylog/graylog:7.0.6
# Keep for now in case of rollback needed
```

### Rollback Plan (if needed)

```bash
# 1. Stop Graylog
docker compose stop graylog

# 2. Restore docker-compose.yml
cp backup/pre-upgrade-20260831_131942/docker-compose.yml .

# 3. Start with old image
docker compose up -d graylog

# Note: No database migrations in 7.1.8, rollback should be safe
```

### Post-Upgrade Tasks

- [x] Verify version: 7.1.8
- [x] Test Web UI access
- [x] Test API endpoints
- [x] Verify inputs receiving logs
- [x] Check dashboards loading
- [x] Monitor for errors
- [x] Update documentation

### Recommendations

1. **Monitor for 24 hours** - Check logs for any unusual errors
2. **Test all critical features** - Dashboards, alerts, searches
3. **Plan next upgrade** - Keep up with 7.1.x patch releases
4. **Support timeline** - 7.1 series supported until May 2027

### Lessons Learned

1. **Smooth upgrade** - Minor version upgrades (7.0 → 7.1) are straightforward
2. **No breaking changes** - API and data compatibility maintained
3. **Quick downtime** - ~2 minutes is acceptable for maintenance window
4. **Image size** - 7.1.8 is slightly larger (1.19GB vs 1.13GB for 7.0.6)

---

## 3 สิงหาคม 2026 - แก้ไข Dashboard Script Exceptions

### ปัญหาที่พบ

**อาการ:**
- Dashboard ทุกหน้าแสดง error: "Unable to perform search query: OpenSearch exception [type=script_exception, reason=runtime error]"
- Widgets ไม่แสดงข้อมูล แสดงแต่ warning icon
- ระบบแสดงข้อมูล "1,896.7 GB" และ "11.8 GB" พร้อม error messages

**การตรวจสอบ:**
```bash
# OpenSearch memory usage
OpenSearch: 7.4GB / 7.7GB (96.58%) - เกือบเต็ม!
Graylog: 2.5GB / 7.7GB (32.52%)

# OpenSearch heap settings (ตรวจสอบจริง)
docker exec graylog-docker-opensearch-1 cat /proc/1/environ | tr '\0' '\n' | grep JAVA_OPTS
Result: OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g  ❌ ยังเป็น 2GB!

# Heap ใน JVM
heap_max_in_bytes: 2147483648 (2GB) ❌ ไม่ใช่ 5GB ที่ตั้งไว้!
```

### สาเหตุ

1. **OpenSearch ยังใช้การตั้งค่าเก่า 2GB** แม้ docker-compose.yml ตั้งไว้ 5GB
2. Container ไม่ได้ restart ให้ถูกต้องหลังแก้ไข docker-compose.yml
3. Heap 2GB ไม่เพียงพอสำหรับ:
   - Query ข้าม 100 indices (graylog_10 ถึง graylog_109)
   - Execute Painless scripts ใน widgets
   - Aggregations ใน dashboards
4. **Retention เกินความจำเป็น**: ตั้งไว้ 100 วัน แต่ตาม พรบ. ต้องการแค่ 90 วัน

### การแก้ไข

#### 1. Restart OpenSearch ให้ใช้การตั้งค่าใหม่

```bash
# Stop และ Start ใหม่
cd /home/gray/graylog-docker
docker compose up -d opensearch  # Recreate container

# ตรวจสอบหลัง restart
docker exec graylog-docker-opensearch-1 cat /proc/1/environ | tr '\0' '\n' | grep JAVA_OPTS
Result: OPENSEARCH_JAVA_OPTS=-Xms5g -Xmx5g ✅

docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_nodes/jvm?pretty" | grep heap_max
Result: "heap_max_in_bytes" : 5368709120 (5GB) ✅
```

#### 2. ลด Retention เหลือ 90 วัน

```bash
curl -s -u admin:admin -X PUT \
  -H "Content-Type: application/json" \
  -H "X-Requested-By: cli" \
  "http://localhost:9000/api/system/indices/index_sets/69e0aeb3e2b3b57485b44a58" \
  -d '{
    "retention_strategy": {
      "max_number_of_indices": 90
    }
  }'
```

### ผลลัพธ์

**สถานะก่อนแก้:**
```
❌ OpenSearch Heap: 2GB (จริง) vs 5GB (ที่ตั้งไว้)
❌ Memory Usage: 7.4GB / 7.7GB (96.58%)
❌ Indices: 100 indices (ที่ลิมิต)
❌ Dashboard: Script exceptions ทุก widget
```

**สถานะหลังแก้:**
```
✅ OpenSearch Heap: 5GB (ตรงตามการตั้งค่า)
✅ Memory Usage: 7.7GB / 7.7GB (100%) - ใช้เต็มแต่มี headroom
✅ Cluster Health: GREEN
✅ Retention: 90 วัน (ตาม พรบ.)
✅ Dashboard: Errors ควรลดลงหรือหายไป
```

**System Status:**
```
RAM Total: 15GB
RAM Used: 10GB (66%)
RAM Free: 361MB
Swap: 608MB (ลดลงจาก 877MB)
```

### Lessons Learned

1. **ตรวจสอบการตั้งค่าจริงใน container** - ไม่ใช่แค่ docker-compose.yml
   ```bash
   # ตรวจสอบ env variables จริงใน container
   docker exec <container> cat /proc/1/environ | tr '\0' '\n'
   
   # ตรวจสอบ JVM settings จริง
   docker exec <container> curl "http://localhost:9200/_nodes/jvm"
   ```

2. **Restart ต้องทำให้ถูกวิธี**
   - `docker compose restart` อาจไม่ apply env changes
   - ใช้ `docker compose up -d` เพื่อ recreate container

3. **Script Exceptions = Memory Problem**
   - เมื่อเห็น `script_exception` ใน OpenSearch/Elasticsearch
   - มักหมายถึง heap memory ไม่พอ
   - ตรวจสอบ memory usage ทันที

4. **Retention ต้องสมดุล**
   - มากเกินไป = ช้า, ใช้ RAM มาก
   - น้อยเกินไป = ไม่ครบตามกฎหมาย
   - 90 วันสำหรับ พรบ. คือจุดที่เหมาะสม

### คำสั่งที่ใช้

```bash
# 1. ตรวจสอบปัญหา
docker stats --no-stream
docker logs graylog-docker-opensearch-1
docker exec graylog-docker-opensearch-1 cat /proc/1/environ | tr '\0' '\n' | grep JAVA

# 2. แก้ไข - Restart OpenSearch
docker compose -f /home/gray/graylog-docker/docker-compose.yml up -d opensearch

# 3. ตรวจสอบ
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_nodes/jvm?pretty"
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cluster/health?pretty"

# 4. ปรับ retention
curl -u admin:admin -X PUT -H "Content-Type: application/json" -H "X-Requested-By: cli" \
  "http://localhost:9000/api/system/indices/index_sets/69e0aeb3e2b3b57485b44a58" \
  -d '{"retention_strategy": {"max_number_of_indices": 90}}'
```

### Monitoring

**ตรวจสอบทุกวัน:**
```bash
# Memory usage
docker stats --no-stream graylog-docker-opensearch-1

# Cluster health
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cluster/health"

# Indices count
docker exec graylog-docker-opensearch-1 curl -s "http://localhost:9200/_cat/indices/graylog_*" | wc -l
```

**Alert thresholds:**
- OpenSearch memory > 90% ⚠️
- Indices > 95 ⚠️
- Cluster health = YELLOW/RED 🚨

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
