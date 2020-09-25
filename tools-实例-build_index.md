### 1. 说明：
* 启动时检查index_info中的版本信息，在models下对应目录生成新的索引，结束后insert index_info

### 2. 作用：
* 生成models/下索引文件

### 3. 依赖
#### 3.1 库依赖
确保ivf-hnsw成功编译且执行./setup_env_dev.sh

#### 3.2 文件依赖
```
1. 质心文件：data/centroids_sift1b.fvecs
2. leanrn : data/bigann_learn.bvecs
3. 量化器 ：models/hnsw_M16_ef210.bin 和 models/hnsw_M16_ef210.ivecs
4. 码本：modes/1/matrix_pq16_nsubc64.opq 和 norm_pq16_nsubc64.opq 以及 pq16_nsubc64.opq
5. 预索引文件: precomputed_idxs_000.ivecs  //注意检查文件名不带sift1b且是03lu%形式
   修改文件名命令：ls precomputed_idxs_sift1b_* | awk -F_ '{print "mv "$0" "$1"_"$2"_"$4""}' | sudo bash
```
#### 3.3 数据库依赖
可以先执行`./setup_db.sh`生成所有数据库依赖
```
// 根据实际情况修改 index_info，初次最好执行truncate table index info;
servicedb=# select * from index_info ;
 ver | batch_start | batch_end
-----+-------------+-----------
(0 rows)

// batch_info 表想要创建索引的列最后两个字段必须是true和false
select * from batch_info ;
 batch | start_id |             ts             | valid | no_precomputed_idx
-------+----------+----------------------------+-------+--------------------
     0 |        0 | 2020-09-12 21:18:15.857633 | t     | f
     1 |        0 | 2020-09-12 21:18:15.858242 | t     | f

// pq_info
servicedb=# select * from pq_info ;
 ver | with_opq | nsubc
-----+----------+-------
   1 | t        |    64
```

### 4. 编译执行
```
cd ivf-hnsw/tools/build_index
make clean && make
sudo ./build_index
```

### 5. 最终产出
1. 生成索引文件
```
models/1/ivfhnsw_OPQ16_nsubc64_1.index // 第一次执行
models/2/ivfhnsw_OPQ16_nsubc64_2.index // 第二次执行
```
2. 表index_info插入数据 (执行一次插入一条)：
```
servicedb=# select * from index_info ;
 ver | batch_start | batch_end
-----+-------------+-----------
   1 |           0 |         1
```