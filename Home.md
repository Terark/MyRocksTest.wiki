
### 测试参数

测试参数可以通过环境变量进行设置，包含有 

- ```host``` & ```port``` & ```db```
- ```threadCount```: 测试使用线程数，默认为 32;
- ```tableCount```: 测试会从表 lineitem1 ~ lineitem(tableCount - 1) 中随机选取进行CRUD，默认为 100;
- ```testType```: 本次测试类型，默认为 2, 当下可选的包含有 
  - InsertBulk（顺序批量插入```insert```）;
  - Query（查询性能测试，不使用 prepare 语句）;
  - QueryPrepared (查询性能测试，使用 prepare 语句);
  - Insert (随机单条反复插入```insert```);
  - Update (随机单条反复更新```update```);
  - PrepareTable (方便用户建表，在数据库 tpch 下创建 lineitem0 ~ lineitem(tableCount - 1) 张表)

可以按如下方式执行测试

```
$ make -j4
$ port=3306 threadCount=10 tableCount=100 db=tpch testType=Query ./main
```

注：本测试程序没有做防御性工作，请勿将参数设置的过大或过小；

注2：当前使用的是 tpch 格式的文件，

```
1|16605260|822776|1|17|19795.31|0.04|0.02|N|O|1996-03-13|1996-02-12|1996-03-22|DELIVER IN PERSON|TRUCK|fluffily ironic pinto beans sleep daringly pending instructions. fluffily permanent foxes mold along the furiously express ideas. ironic pinto beans cajole fluffily unusual theodolites. carefully regular theodolites across the pending pinto beans haggle even, ironic deposits. quickly special packages above the furiously regular deposits wake carefully pending requests. carefully regular courts above the pending, even accounts haggle blithely even 
```
程序启动时，会默认使用处于同一目录的 lineitem_2m.tbl 作为数据源。用户可以指定文件，但请保证是遵循同样格式

```
$ port=3306 ./main another_lineitem.tbl
```

注3：使用 search/update 之前，请确认库 tpch, 表 lineitem1 ~ lineitemN 都已经创建，且表里已经插入了数据；使用 insert 时，请确认库 tpch，表 lineitem1 ~ lineitemN 都已经创建，且表里没有插入数据。

#### 创建数据库和表

注4：以下假设数据库运行在 ```3306``` 端口，测试中使用 ```100``` 张表

手动创建一个名为 ```tpch``` 的数据库：
```
mysql> create database tpch;
```

```
port=3306 tableCount=100 testType=PrepareTable ./main
```
将会在 tpch 数据库中创建 100 张 lineitemX 表。

#### 加载数据

```
port=3306 threadCount=10 tableCount=100 testType=1 ./main
```
这里使用 10 个线程往 100 张表中插入数据，最好使用的线程数(threadCount)能够整除表的数量(tableCount)。

#### 随机读测试

```
port=3306 threadCount=32 tableCount=100 testType=Query ./main
```

#### 随机 insert 测试
执行随机 insert 测试前需要创建一个新的数据库 ```tpch_insert```
```
mysql> create database tpch_insert;
```

然后在新的数据库中创建表：
```
port=3306 db=tpch_insert tableCount=100 testType=PrepareTable ./main
```

然后执行 insert 测试：
```
port=3306 db=tpch_insert threadCount=32 tableCount=100 testType=Insert ./main
```

#### 随机 update 测试

```
port=3306 threadCount=32 tableCount=100 testType=Update ./main
```


