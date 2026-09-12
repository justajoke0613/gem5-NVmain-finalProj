## 多層快取架構對非揮發性記憶體系統效能之模擬

### 簡介
使用 GEM5 模擬器結合 NVMain 非揮發性記憶體模擬器，建構完整的記憶體系統模擬環境。
透過修改 GEM5 底層程式碼，實作三層快取架構（L1/L2/L3 Cache），並分析不同cache setting、replacement policy與寫入方式對記憶體系統效能的影響。

---

### Q1 - GEM5 + NVMain 環境建置

#### 測試指令
```bash
./build/X86/gem5.opt configs/example/se.py \
-c tests/test-progs/hello/bin/x86/linux/hello \
--cpu-type=TimingSimpleCPU --caches --l2cache \
--mem-type=NVMainMemory \
--nvmain-config=../NVmain/Config/PCM_ISSCC_2012_4GB.config
```

#### predicted outcome
終端機輸出 `Hello world!`，代表環境建置成功。

#### 輸出檔案
- `m5out/stats.txt`：GEM5 模擬統計結果
- 終端機輸出：NVMain log

---
### Q2 - Enable L3 Last Level Cache

#### 修改檔案

#### L3Cache 設定
```python
class L3Cache(Cache):
    assoc = 4
    tag_latency = 32
    data_latency = 32
    response_latency = 32
    mshrs = 32
    tgts_per_mshr = 24
    write_buffers = 16
    size = '1MB'
```

#### Cache 連接順序

CPU → L1 → tol2bus(L2XBar) → L2 → tol3bus(L3XBar) → L3 → membus → PCM 主記憶體

#### 執行指令
```bash
./build/X86/gem5.opt configs/example/se.py \
-c tests/test-progs/hello/bin/x86/linux/hello \
--cpu-type=TimingSimpleCPU --caches --l2cache --l3cache \
--mem-type=NVMainMemory \
--nvmain-config=../NVmain/Config/PCM_ISSCC_2012_4GB.config
```
---
### Q3 - 2-way vs Full-way Associative Cache

#### 說明
在 L3 cache 上分別設定 2-way 和 full-way associative，
跑 quicksort benchmark 比較兩者 miss rate 差異。

#### 修改檔案
`configs/common/Caches.py` 的 L3Cache class 中修改 `assoc` 參數

### 2-way 設定
```python
class L3Cache(Cache):
    assoc = 2
    size = '1MB'
    ...
```

### Full-way 設定
```python
class L3Cache(Cache):
    assoc = 16384  # 1MB / 64B = 16384
    size = '1MB'
    ...
```

### 執行指令
```bash
# 2-way
./build/X86/gem5.opt configs/example/se.py \
-c ~/benchmark/quicksort \
--cpu-type=TimingSimpleCPU --caches --l2cache --l3cache \
--mem-type=NVMainMemory \
--nvmain-config=../NVmain/Config/PCM_ISSCC_2012_4GB.config \
2>&1 | tee q3_2way.log
cp m5out/stats.txt q3_2way_stats.txt

# Full-way
./build/X86/gem5.opt configs/example/se.py \
-c ~/benchmark/quicksort \
--cpu-type=TimingSimpleCPU --caches --l2cache --l3cache \
--mem-type=NVMainMemory \
--nvmain-config=../NVmain/Config/PCM_ISSCC_2012_4GB.config \
2>&1 | tee q3_fullway.log
cp m5out/stats.txt q3_fullway_stats.txt
```
### Q4 - Frequency-based Replacement Policy

#### 說明
將 L3 cache 的替換政策從預設 LRU 改為 Frequency-based（LFURP），
比較兩者的 miss rate 差異。

#### LRU vs LFURP
| 政策 | 替換依據 | 適用情境 |
|------|---------|---------|
| LRU | 最久沒有被存取的 block | 有temporal locality的存取 |
| LFURP | 被存取次數最少的 block | frequency分布不均 |

#### 修改檔案
`configs/common/Caches.py` 的 L3Cache class 中加入replace policy：

```python
# LRU
class L3Cache(Cache):
    assoc = 4
    ...

# LFURP（Frequency-based）
class L3Cache(Cache):
    assoc = 4
    ...
    replacement_policy = LFURP()
```

#### 執行指令
```bash
# LRU（移除 replacement_policy 行）
./build/X86/gem5.opt configs/example/se.py \
-c ~/benchmark/quicksort \
--cpu-type=TimingSimpleCPU --caches --l2cache --l3cache \
--mem-type=NVMainMemory \
--nvmain-config=../NVmain/Config/PCM_ISSCC_2012_4GB.config \
2>&1 | tee q4_lru.log
cp m5out/stats.txt q4_lru_stats.txt

# LFURP（加入 replacement_policy = LFURP()）
./build/X86/gem5.opt configs/example/se.py \
-c ~/benchmark/quicksort \
--cpu-type=TimingSimpleCPU --caches --l2cache --l3cache \
--mem-type=NVMainMemory \
--nvmain-config=../NVmain/Config/PCM_ISSCC_2012_4GB.config \
2>&1 | tee q4_lfu.log
cp m5out/stats.txt q4_lfu_stats.txt
```
