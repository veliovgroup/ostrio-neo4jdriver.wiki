To connect to Neo4j server you need to create new instance of `Neo4jDB`, passing `url` and `auth` credentials. This driver supports both `http://` and `https://` protocol.

You may use locally installed Neo4j as well, as remote, like [GrapheneDB](http://www.graphenedb.com). This package was tested to be used within [GrapheneDB](http://www.graphenedb.com) hosting on free dev plans as well, as on paid plans and features.

##### `Neo4jDB([url], [auth])`
 - `url` {*String*} - Absolute URL to Neo4j server, support both `http://` and `https://` protocols
 - `auth` {*Object*} - User credentials
 - `auth.password` {*String*}
 - `auth.username` {*String*}
Create `Neo4jDB` instance and connect to Neo4j
```coffeescript
db = new Neo4jDB 'http://localhost:7474'
, 
  username: 'neo4j'
  password: '1234'
```

By the way you may connect to multiply servers:
```coffeescript
db_local = new Neo4jDB 'http://localhost:7474', {username: 'neo4j', password: '1234'}
db_remote = new Neo4jDB 'https://db-name.graphenedb.com:24780', {username: 'neo4j', password: '1234'}
```