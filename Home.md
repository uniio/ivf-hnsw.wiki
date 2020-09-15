
# 一. 依赖
## 1. git lfs
+ ubuntu 安装: `sudo apt-get install -y git-lfs`
+ 初始化lfs: `git lfs install` 
## 2. postgres数据库
+ apt-get install -y postgresql  
+ apt-get install -y libpq-dev

## 3. 其他可能依赖
+ apt-get install -y cmake  
+ apt-get install -y g++  
+ apt-get install libopenblas-dev

# 二. 编译
## 1. 下载
+ 克隆：`git clone https://github.com/orcadt/ivf-hnsw.git`
+ 切换分支：git checkout -b [local_branch_name] remotes/origin/faiss_decouple `当前主要使用此分支`
+ 更新大文件：`git lfs pull`
+ 更新 `git pull`

## 2. 初始化编译环境
+ 执行 `./setup_faiss_dev.sh`

## 3. 编译
执行 `cmake . && make -j4`
可以进入tools或test执行编译验证编译是否正常

## 4. 将ivf-hnsw编译生成的库文件和头文件添加到系统路径
执行 `./setup_env_dev.sh`

# 三. 编译并执行tools下测试用例
## 1. 创建运行需要的postgre数据库环境
  执行`./setup_db.sh`
## 2. 根据system_orca表的path_base_data和path_base_model字段内容创建相关路径
   当前默认路径 /mnt/hdd_strip/orcv_search `此路径可以修改，修改system_orca表中相应字段即可`
   ```
   sudo mkdir -p /mnt/hdd_strip/orcv_search/data
   sudo mkdir -p /mnt/hdd_strip/orcv_search/models
   ```
## 3. 添加构建量化器所需centroids文件
   ```
   sudo cp /mnt/nfs_shared/vector1b/SIFT1B/centroids_sift1b.fvecs  /mnt/hdd_strip/orcv_search/data/
   ```
## 4. 添加测试所需向量文件
   ```
   sudo mkdir -p /mnt/hdd_strip/orcv_search/data/split_1000/
   sudo cp /mnt/nfs_shared/vector1b/SIFT1B/split_1000/bigann_base_000.bvecs /mnt/hdd_strip/orcv_search/data/split_1000/
   ```

## 5. 数据库batch_info 表添加记录
   参考系列命令，按实际情况插入表记录
   ```
   psql -U postgres -d servicedb -c "TRUNCATE table batch_info; INSERT INTO batch_info(batch,start_id,  ts, valid, no_precomputed_idx) VALUES(0, 0, current_timestamp, TRUE, TRUE);"
   ```

## 6. 执行tools下创建为向量文件创建预索引
   cd ivf-hnsw/tools/build_precomputed_index  
   编译：`make clean && make`  
   执行：`sudo ./build_precomputed_index`  
   >注意：
    每次为之前创建过的向量文件创建预索引，都需要先重复执行上一步，修改batch_info表中对应向量文件记录最后两个字段为true  
    因此，也可以登入数据库 `psql -U postgres -d servicedb`  
    执行  `UPDATE batch_info SET valid=true, no_precomputed_idx where  batch=[对应向量文件id];`  
        
# 四. 常见问题总结
## 1. postgres数据库常见错误
### 1.1  端口不是默认5432
  + 现象：
  > 报错：connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
  
  + 解决方案：
  > 执行 `netstat -a | grep PGSQL` 查看默认端口  
    执行 `ps -ef | grep postgres` 查看默认配置文件   
    打开配置文件（例如：`vi /etc/postgresql/12/main/postgresql.conf`）修改 `port = 5432`  
    重启服务：`sudo systemctl restart postgresql.service`  
### 1.2 其他用户没有权限访问postgres 
   + 现象：
   > 报错：psql: error: could not connect to server: FATAL:  Peer authentication failed for user "postgres"
   
   + 解决方案： 
   > 打开pg_hba.conf (例如：`sudo vi /etc/postgresql/12/main/pg_hba.conf`) 修改 第一个非注释行为 `local   all  all   trust`  
     修改pg_hba.conf  所有的md5 为 trust  
     重启服务：`sudo systemctl restart postgresql.service`  
