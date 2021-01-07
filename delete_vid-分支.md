## 1. 下载
+ 克隆：`git clone https://github.com/orcadt/ivf-hnsw.git`
+ 切换分支：`git checkout -b [local_branch_name] remotes/origin/delete_vid`
+ 更新 `git pull`

## 2. 编译
执行 `./setup_env_dev.sh` 配置编译环境    
执行 `cmake . && make -j4`  
可以进入tools或test执行编译验证编译是否正常

## 4. 将ivf-hnsw编译生成的库文件和头文件打包到指定目录
执行 `make install`
当前会将所需头文件和库文件安装到`./IVF_Release`目录