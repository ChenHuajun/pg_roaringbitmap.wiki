pg_roaringbitmap插件开发完成后，新版本发布参考以下步骤

## 1. 测试
### 1.1 回归测试
编译安装待发布版本
```
export PATH=/pg_install_path/bin:$PATH
make 
sudo PATH=/pg_install_path/bin:$PATH make install
```

启动PostgreSQL数据库，创建插件
```
pg_ctl -D /pg_data_dir/ start -l logfile
psql postgres -c "create extension roaringbitmap"
```

运行回归测试用例
```
make installcheck
```

### 1.2 性能测试
对比之前版本，检查性能是否下降
```
cd benchmark
bash benchmark.sh postgres
bash benchmark_rb64.sh postgres
```

### 1.3 内存泄漏检查(roaringbitmap)

去除回归测试集中的异常测试，生成临时测试SQL脚本。
```
cd sql
cp roaringbitmap.sql roaringbitmap_tmp.sql
psql postgres -c 'create database memcheck_db32'
psql memcheck_db32 -f roaringbitmap.sql 2>&1|grep 'psql:roaringbitmap.sql:'|grep 'ERROR'|cut -d: -f3 | sed "$(printf '%ds/^/--/;' $(cat))" -i roaringbitmap_tmp.sql
psql postgres -c 'drop database memcheck_db32'
```

基于临时测试SQL脚本，通过pgbench长时间重复运行
```
pgbench -n -T 100000 -f roaringbitmap_tmp.sql memcheck_db32
```

再开一个窗口，运行top观察postgres进程内存（RES输出字段），检查长时间运行内存使用量是否有持续增长
```
top -c
```

注：在PR [#52](https://github.com/ChenHuajun/pg_roaringbitmap/pull/52)修复前，测试集中由于反复建表，会导致会话上的内存持续增长。

### 1.4 内存泄漏检查(roaringbitmap64)

去除回归测试集中的异常测试，生成临时测试SQL脚本。
```
cd sql
cp roaringbitmap64.sql roaringbitmap64_tmp.sql
psql postgres -c 'create database memcheck_db64'
psql memcheck_db64 -f roaringbitmap64.sql 2>&1|grep 'psql:roaringbitmap64.sql:'|grep 'ERROR'|cut -d: -f3 | sed "$(printf '%ds/^/--/;' $(cat))" -i roaringbitmap64_tmp.sql
psql postgres -c 'drop database memcheck_db64'
```

基于临时测试SQL脚本，通过pgbench长时间重复运行
```
pgbench -n -T 100000 -f roaringbitmap64_tmp.sql memcheck_db64
```

再开一个窗口，运行top观察postgres进程内存（RES输出字段），检查长时间运行内存使用量是否有持续增长
```
top -c
```

## 2. 发布版本
### 2.1 更新版本号
修改以下文件，更新版本号和修订历史，然后提交
- ‎CHANGELOG.md
- META.json
- docker-example/Dockerfile

### 2.2 github上发布新版本
进入Releases页面,点击"Draft a new releases"，发布版本
- https://github.com/ChenHuajun/pg_roaringbitmap/releases

## 3. 上传插件到PGXN
### 3.1 下载新发布版的干净源码
进入github Releases页面，点击Source code(zip)下载新发布版本的源码
- https://github.com/ChenHuajun/pg_roaringbitmap/releases

### 3.2 发布新版本插件到PGXN
登录PGXN管理页面，然后点击进入"Upload a Distribution"页面，上传新版本源码zip文件
- https://manager.pgxn.org/

新版本源码zip文件上传后，可以通过PGXN页面访问新版插件
- https://pgxn.org/dist/pg_roaringbitmap/

