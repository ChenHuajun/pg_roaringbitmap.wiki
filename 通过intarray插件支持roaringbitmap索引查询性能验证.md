## 1. 概述
有用户提出roaringbitmap类型支持索引的需求
- https://github.com/ChenHuajun/pg_roaringbitmap/issues/36

关于这个问题，我之前也考虑过，但不确定索引是否真有实际的用户需求。既然现在有人提出来了，我想可以考虑它的实现方案了。

逻辑可以把roaringbitmap看成一个压缩存储的int数组，因此可以参考intarray插件对int数组的索引实现。
intarray插件支持GIST和GIN两种索引，下面通过一个简单的测试，对比下这两种索引的效果。

## 2. 测试场景

测试场景为，1000条存储bitmap的记录，bitmap的基数为10w,范围100w，从中找出包含bitmap（基数5）的记录，实际命中1条记录。

插件安装
```
CREATE EXTENSION roaringbitmap;
CREATE EXTENSION intarray;
```

建表语句
```
create table tb_test_bitmaps as
  select id,rb_build_agg((random()*1000000)::int) bitmap
    from generate_series(1,1000)id, generate_series(1,100000)b
    group by id;
```

测试SQL
```
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE bitmap @> (SELECT rb_select(bitmap,5) FROM tb_test_bitmaps limit 1);
```

## 3. 性能对比

### 3.1 全表扫描

```
postgres=# explain(analyze,buffers)
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE bitmap @> (SELECT rb_select(bitmap,5) FROM tb_test_bitmaps limit 1);
                                                                   QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------
 Seq Scan on tb_test_bitmaps  (cost=0.02..20.52 rows=1 width=36) (actual time=0.323..44.263 rows=1.00 loops=1)
   Filter: (bitmap @> (InitPlan 1).col1)
   Rows Removed by Filter: 999
   Buffers: shared hit=18046
   InitPlan 1
     ->  Limit  (cost=0.00..0.02 rows=1 width=32) (actual time=0.179..0.180 rows=1.00 loops=1)
           Buffers: shared hit=20
           ->  Seq Scan on tb_test_bitmaps tb_test_bitmaps_1  (cost=0.00..20.50 rows=1000 width=32) (actual time=0.177..0.178 rows=1.00 loops=1)
                 Buffers: shared hit=20
 Planning Time: 0.131 ms
 Execution Time: 44.294 ms
(11 rows)
```

### 3.2 GIST索引扫描

将bitmap转成数组类型，创建GIST索引,siglen设置为允许的最大值，提供索引项匹配的准确性。
```
postgres=# CREATE INDEX tb_test_bitmaps_gist ON tb_test_bitmaps USING GIST (rb_to_array(bitmap) gist__intbig_ops(siglen = 2024));
CREATE INDEX
Time: 33757.162 ms (00:33.757)
```

执行查询
```
postgres=# explain(analyze,buffers)
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE rb_to_array(bitmap) @> (SELECT rb_to_array(rb_select(bitmap,5)) FROM tb_test_bitmaps limit 1);
                                                                    QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using tb_test_bitmaps_gist on tb_test_bitmaps  (cost=0.42..3348.52 rows=5 width=36) (actual time=528.948..2826.391 rows=1.00 loops=1)
   Index Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
   Rows Removed by Index Recheck: 986
   Index Searches: 1
   Buffers: shared hit=2667 read=179574 written=3
   InitPlan 1
     ->  Limit  (cost=0.00..0.02 rows=1 width=32) (actual time=0.139..0.140 rows=1.00 loops=1)
           Buffers: shared hit=20
           ->  Seq Scan on tb_test_bitmaps tb_test_bitmaps_1  (cost=0.00..23.00 rows=1000 width=32) (actual time=0.138..0.138 rows=1.00 loops=1)
                 Disabled: true
                 Buffers: shared hit=20
 Planning Time: 0.153 ms
 Execution Time: 2826.426 ms
(13 rows)
```

对高基数的数据，上面Gist索引对大部分（98.6%）记录都需要回表Recheck，性能很差。

### 3.3 GIN索引扫描

将bitmap转成数组类型，创建GINT索引

```
postgres=# CREATE INDEX tb_test_bitmaps_gin ON tb_test_bitmaps USING GIN (rb_to_array(bitmap) gin__int_ops);
CREATE INDEX
Time: 204617.526 ms (03:24.618)
```

执行SQL
```
postgres=# explain(analyze,buffers)
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE rb_to_array(bitmap) @> (SELECT rb_to_array(rb_select(bitmap,5)) FROM tb_test_bitmaps limit 1);
                                                                   QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on tb_test_bitmaps  (cost=21.40..29.00 rows=5 width=36) (actual time=0.214..0.216 rows=1.00 loops=1)
   Recheck Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
   Heap Blocks: exact=1
   Buffers: shared hit=55
   InitPlan 1
     ->  Limit  (cost=0.00..0.02 rows=1 width=32) (actual time=0.113..0.114 rows=1.00 loops=1)
           Buffers: shared hit=20
           ->  Seq Scan on tb_test_bitmaps tb_test_bitmaps_1  (cost=0.00..23.00 rows=1000 width=32) (actual time=0.112..0.112 rows=1.00 loops=1)
                 Disabled: true
                 Buffers: shared hit=20
   ->  Bitmap Index Scan on tb_test_bitmaps_gin  (cost=0.00..21.38 rows=5 width=0) (actual time=0.159..0.159 rows=1.00 loops=1)
         Index Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
         Index Searches: 1
         Buffers: shared hit=36
 Planning:
   Buffers: shared hit=13 dirtied=2
 Planning Time: 0.229 ms
 Execution Time: 0.244 ms
(18 rows)
```

尝试增加`@>` 有操作数的基数，GIN索引耗时成直属级增长。

基数500
```
postgres=# explain(analyze,buffers)
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE rb_to_array(bitmap) @> (SELECT rb_to_array(rb_select(bitmap,500)) FROM tb_test_bitmaps limit 1);
                                                                   QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on tb_test_bitmaps  (cost=21.40..29.00 rows=5 width=36) (actual time=8.663..8.665 rows=1.00 loops=1)
   Recheck Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
   Heap Blocks: exact=1
   Buffers: shared hit=1540
   InitPlan 1
     ->  Limit  (cost=0.00..0.02 rows=1 width=32) (actual time=0.232..0.233 rows=1.00 loops=1)
           Buffers: shared hit=20
           ->  Seq Scan on tb_test_bitmaps tb_test_bitmaps_1  (cost=0.00..23.00 rows=1000 width=32) (actual time=0.231..0.231 rows=1.00 loops=1)
                 Disabled: true
                 Buffers: shared hit=20
   ->  Bitmap Index Scan on tb_test_bitmaps_gin  (cost=0.00..21.38 rows=5 width=0) (actual time=8.517..8.517 rows=1.00 loops=1)
         Index Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
         Index Searches: 1
         Buffers: shared hit=1521
 Planning:
   Buffers: shared hit=1
 Planning Time: 0.220 ms
 Execution Time: 8.737 ms
(18 rows)
```

基数5000
```
postgres=# explain(analyze,buffers)
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE rb_to_array(bitmap) @> (SELECT rb_to_array(rb_select(bitmap,5000)) FROM tb_test_bitmaps limit 1);
                                                                   QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on tb_test_bitmaps  (cost=21.40..29.00 rows=5 width=36) (actual time=192.724..192.727 rows=1.00 loops=1)
   Recheck Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
   Heap Blocks: exact=1
   Buffers: shared hit=15040
   InitPlan 1
     ->  Limit  (cost=0.00..0.02 rows=1 width=32) (actual time=0.244..0.246 rows=1.00 loops=1)
           Buffers: shared hit=20
           ->  Seq Scan on tb_test_bitmaps tb_test_bitmaps_1  (cost=0.00..23.00 rows=1000 width=32) (actual time=0.243..0.244 rows=1.00 loops=1)
                 Disabled: true
                 Buffers: shared hit=20
   ->  Bitmap Index Scan on tb_test_bitmaps_gin  (cost=0.00..21.38 rows=5 width=0) (actual time=192.488..192.488 rows=1.00 loops=1)
         Index Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
         Index Searches: 1
         Buffers: shared hit=15021
 Planning:
   Buffers: shared hit=1
 Planning Time: 0.190 ms
 Execution Time: 193.720 ms
(18 rows)
```

基数50000
```
postgres=# explain(analyze,buffers)
SELECT id,rb_select(bitmap,5) FROM tb_test_bitmaps
 WHERE rb_to_array(bitmap) @> (SELECT rb_to_array(rb_select(bitmap,50000)) FROM tb_test_bitmaps limit 1);
                                                                   QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on tb_test_bitmaps  (cost=21.40..29.00 rows=5 width=36) (actual time=9210.318..9210.320 rows=1.00 loops=1)
   Recheck Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
   Heap Blocks: exact=1
   Buffers: shared hit=150040
   InitPlan 1
     ->  Limit  (cost=0.00..0.02 rows=1 width=32) (actual time=1.445..1.447 rows=1.00 loops=1)
           Buffers: shared hit=20
           ->  Seq Scan on tb_test_bitmaps tb_test_bitmaps_1  (cost=0.00..23.00 rows=1000 width=32) (actual time=1.444..1.445 rows=1.00 loops=1)
                 Disabled: true
                 Buffers: shared hit=20
   ->  Bitmap Index Scan on tb_test_bitmaps_gin  (cost=0.00..21.38 rows=5 width=0) (actual time=9210.150..9210.150 rows=1.00 loops=1)
         Index Cond: (rb_to_array(bitmap) @> (InitPlan 1).col1)
         Index Searches: 1
         Buffers: shared hit=150021
 Planning:
   Buffers: shared hit=1
 Planning Time: 0.241 ms
 Execution Time: 9223.045 ms
(18 rows)
```

## 4. 表和索引大小

```
postgres=# \d+
                                       List of relations
 Schema |      Name       | Type  | Owner  | Persistence | Access method |  Size  | Description
--------+-----------------+-------+--------+-------------+---------------+--------+-------------
 public | tb_test_bitmaps | table | chenhj | permanent   | heap          | 126 MB |
(1 row)
```

```
postgres=# \di+
                                                    List of indexes
 Schema |         Name         | Type  | Owner  |      Table      | Persistence | Access method |  Size   | Description
--------+----------------------+-------+--------+-----------------+-------------+---------------+---------+-------------
 public | tb_test_bitmaps_gin  | index | chenhj | tb_test_bitmaps | permanent   | gin           | 160 MB  |
 public | tb_test_bitmaps_gist | index | chenhj | tb_test_bitmaps | permanent   | gist          | 1301 MB |
(2 rows)
```

## 5. 小结

三种查询方式的性能表现和特点如下：

| 查询方式 | 执行时间 | 索引创建时间 | 索引大小 | 缓冲读取 | 适用场景 | 优缺点 |
|---------|---------|------------|---------|---------|---------|-------|
| **全表扫描** | 44.294 ms | 无 | 无 | 18,046 buffers | 数据量小，条件区分度差或查询频率低 | **优点**: 无需维护索引<br>**缺点**: 数据量大时性能线性下降 |
| **GIST索引** | 2826.426 ms | 33.757秒 | 1301 MB | 182,241 buffers | 不推荐使用 | **优点**: 索引创建时间相对较短<br>**缺点**: 性能差、索引体积大 |
| **GIN索引** | 0.244 ms | 3分24秒 | 160 MB | 55 buffers | 匹配少量数据的高频包含查询场景 | **优点**: 查询性能极佳、索引相对紧凑<br>**缺点**: 索引创建时间较长 |


对于匹配少量数据且代入搜索条件的基数的 `roaringbitmap` 的包含或其他支持索引的查询（intarray支持`&&`、`@>`和`@@`操作符的索引查询），**GIN索引**是明显的最佳选择。
对应符合以下条件的 `roaringbitmap`查询，**GIN索引**存在明显的性能优势。
1. 对 `roaringbitmap`类型字段使用包含或其他支持索引的查询（intarray支持`&&`、`@>`和`@@`操作符的索引查询）
2. 匹配查询条件的结果集占比比较少
3. 包含的右操作符的 `roaringbitmap`数据的基数比较小
虽然创建索引需要较长时间，但一次创建后可长期获得数千倍的查询性能提升。另外，需要注意GIN索引查询的cost估算偏差较大，需要人为通过修改参数等方式干预执行计划。
当前可以通过转换类型为int数组使用GIN索引，后续计划在roaringbitmap上实现GIN索引。
