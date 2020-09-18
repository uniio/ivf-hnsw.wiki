## 1. 下载
+ 克隆：`git clone https://github.com/orcadt/ivf-hnsw.git`
+ 切换分支：`git checkout -b [local_branch_name] remotes/origin/faiss_decouple`
+ 更新大文件：`git lfs pull`
+ 更新 `git pull`

## 2. 初始化编译环境
执行 `./setup_faiss_dev.sh`

## 3. 编译
执行 `./setup_env_dev.sh` 设置ivf-hnsw头文件    
执行 `cmake . && make -j4`  
可以进入tools或test执行编译验证编译是否正常

## 4. 将ivf-hnsw编译生成的库文件和头文件添加到系统路径
执行 `./setup_env_dev.sh`