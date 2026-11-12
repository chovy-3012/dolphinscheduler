# NebulaGraph

![nebulagraph](../../../../img/new_ui/dev/datasource/nebulagraph-en.png)

- Datasource: Select NEBULAGRAPH
- Datasource Name: Enter the name of the DataSource
- Description: Enter a description of the DataSource
- IP/Host Name: Enter the NebulaGraph graphd service IP
- Port: Enter the NebulaGraph graphd service port (default: 9669)
- Database Name: Enter the name of the Graph Space to connect
- Username: Set the username for NebulaGraph connection
- Password: Set the password for NebulaGraph connection
- JDBC connection parameters: Parameter settings for NebulaGraph connection, in JSON format

## Native Supported

- No, read section example in [pseudo-cluster](../installation/pseudo-cluster.md) `Download Plugins Dependencies` section to activate this datasource.
- JDBC driver configuration reference [NebulaGraph JDBC driver](https://github.com/nebula-contrib/nebula-jdbc)
- Driver Maven dependency [org.nebula-contrib:nebula-jdbc:3.3.0](https://central.sonatype.com/artifact/org.nebula-contrib/nebula-jdbc)
- SQL task: The SQL statement follows the nGQL syntax. In query (SELECT) mode the JDBC driver only accepts statements containing the keywords `MATCH`, `LOOKUP`, `GO`, `FETCH`, `FIND` or `SUBGRAPH` (e.g. `MATCH (v:player) RETURN v;`); for statements like `SHOW SPACES;` or `YIELD 1 AS answer;` use the non-query mode.

## Verification Query

The validation query used by DolphinScheduler is `YIELD 1`, which is a valid nGQL statement.
