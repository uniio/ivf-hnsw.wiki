### 1. 说明：
### 2. 作用：
* 生成models/下 乘积量化文件
* 生成models/1/下 codebook文件

### 3. 依赖
#### 3.1 库依赖
确保ivf-hnsw成功编译且执行./setup_env_dev.sh

#### 3.2 文件依赖
```
learn 文件 ：data/bigann_learn.bvecs [使用sift1b数据]
centroids 文件: data/centroids_sift1b.fvecs
```
#### 3.3 数据库依赖
可以执行`./setup_db.sh`生成所有数据库依赖
```
// 初始需要 truncate 这张表
servicedb=# select * from pq_info ;
 ver | with_opq | nsubc
-----+----------+-------
```

### 4. 编译执行
```
cd ivf-hnsw/tools/build_pq
make clean && make
sudo ./build_pq
```

### 5. 最终产出
1. 生成文件 ：models/hnsw_M16_ef210.bin  modles/hnsw_M16_ef210.ivecs
2. 生成PQ book :models/1/pq16_nsubc64.opq
3. 生成Norm PQ codebook：models/1/norm_pq16_nsubc64.opq
4. 生成OPQ ：models/1/matrix_pq16_nsubc64.opq
5. 表pq_info插入一条记录:VALUES(1, TRUE, 64)
```
servicedb=# select * from pq_info;
 ver | with_opq | nsubc
-----+----------+-------
   1 | t        |    64
(1 row)
```
