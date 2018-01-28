
### 测试参数

测试参数可以通过环境变量进行设置，包含有 

- ```threadCount```: 测试使用线程数;
- ```tableCount```: 测试会从表 lineitem1 ~ lineitem(tableCount - 1) 中随机选取进行CRUD;
- ```testType```: 本次测试类型，当下可选的包含有 
  - 1（顺序批量插入```insert```）;
  - 2（查询性能测试，不使用 prepare 语句）;
  - 3 (查询性能测试，使用 prepare 语句);
  - 4 (随机单条反复插入```insert```);
  - 5 (随机单条反复更新```update```)


