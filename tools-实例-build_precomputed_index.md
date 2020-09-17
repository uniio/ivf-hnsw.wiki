### 1. 说明：
### 2. 作用：
* 对指定的向量文件生成预索引文件

### 3. 依赖
#### 3.1 库依赖
确保ivf-hnsw成功编译且执行`./setup_env_dev.sh`

#### 3.2 文件依赖
```
1. 量化器文件：models/hnsw_M16_ef210.bin models/hnsw_M16_ef210.ivecs
2. 质心文件：data/centroids_sift1b.fvecs
3. 向量文件：split_1000/bigann_base_000.bvecs 等
```
#### 3.3 数据库依赖
* 可以执行`./setup_db.sh`生成所有数据库依赖
* 每个向量文件对应表batch_info中的 valid 和 no_precomputed_idx 必须都为TRUE, 才会创建预索引
* 相关sql请参考下文
```
servicedb=# INSERT INTO batch_info(batch, start_id, ts, valid, no_precomputed_idx) VALUES(0, 0, current_timestamp, TRUE, TRUE);
  INSERT 0 1
servicedb=# update batch_info set no_precomputed_idx =TRUE;
  UPDATE 2
servicedb=# select * from batch_info ;
  batch | start_id |             ts             | valid | no_precomputed_idx
-------+----------+----------------------------+-------+--------------------
     0 |        0 | 2020-09-12 21:18:15.857633 | t     | t
     1 |        0 | 2020-09-12 21:18:15.858242 | t     | t
```

### 4. 编译执行
```
cd ivf-hnsw/tools/build_precomputed_index
make clean && make
sudo ./build_precomputed_index
```

### 5. 最终产出
1. 生成预索引文件 ：`split_1000/precomputed_idxs_000.ivecs` 等
2. 表batch_info相关batch 的no_precomputed_idx 字段变为false，说明创建预索引成功
```
servicedb=# select * from batch_info ;
 batch | start_id |             ts             | valid | no_precomputed_idx
-------+----------+----------------------------+-------+--------------------
     0 |        0 | 2020-09-17 03:46:41.293771 | t     | f
     1 |        0 | 2020-09-17 03:47:57.933737 | t     | f
```