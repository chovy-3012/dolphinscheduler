# NebulaGraph 数据源

![nebulagraph](../../../../img/new_ui/dev/datasource/nebulagraph-zh.png)

- 数据源：选择 NEBULAGRAPH
- 数据源名称：输入数据源的名称
- 描述：输入数据源的描述
- IP 主机名：输入连接 NebulaGraph graphd 服务的 IP
- 端口：输入连接 NebulaGraph graphd 服务的端口（默认：9669）
- 数据库名：输入要连接的图空间（Graph Space）名称
- 用户名：设置连接 NebulaGraph 的用户名
- 密码：设置连接 NebulaGraph 的密码
- JDBC 连接参数：用于 NebulaGraph 连接的参数设置，以 JSON 形式填写

## 是否原生支持

- 否，使用前需请参考 [pseudo-cluster](../installation/pseudo-cluster.md) 中的 "下载插件依赖" 章节激活数据源。
- JDBC驱动配置参考文档 [NebulaGraph JDBC 驱动](https://github.com/nebula-contrib/nebula-jdbc)
- 驱动Maven依赖 [org.nebula-contrib:nebula-jdbc:3.3.0](https://central.sonatype.com/artifact/org.nebula-contrib/nebula-jdbc)
- SQL 任务：SQL 语句遵循 nGQL 语法。查询（SELECT）模式下 JDBC 驱动仅接受包含 `MATCH`、`LOOKUP`、`GO`、`FETCH`、`FIND`、`SUBGRAPH` 关键字的语句（例如 `MATCH (v:player) RETURN v;`）；如 `SHOW SPACES;`、`YIELD 1 AS answer;` 等语句请使用非查询模式。

## 校验查询

DolphinScheduler 使用的校验查询为 `YIELD 1`，这是一条合法的 nGQL 语句。
