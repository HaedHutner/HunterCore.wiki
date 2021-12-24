# Basic Installation
Drag & Drop AtherysCore into your mods folder. An h2 database will be generated within the config/atheryscore folder which will be used to persist all Atherys plugin data.

# Advanced Setup
For more serious, production-ready setups, it is recommended to use something other than h2. AtherysCore includes within it the PostgreSQL driver, and that is also the database engine we recommend. It is also possible to use MySQL/MariaDB, however this is not advised, as we do not support database migrations for this database.

## PostgreSQL ( Recommended )
```hocon
jpa {
    hibernate {
        "hibernate.connection.url"="jdbc:postgresql://<database-ip>:5432/<database>"
        "hibernate.connection.password"="<postgre password>"
        "hibernate.connection.username"=<postgre username>
        "hibernate.connection.pool_size"="50" # it may be necessary to increase this, depending on the load being put on the database
        "hibernate.connection.driver_class"="org.postgresql.Driver"
        "hibernate.dialect"="org.hibernate.dialect.PostgreSQL9Dialect"
        "hibernate.show_sql"="false"
        "hibernate.default_schema"=atherys
        "hibernate.hbm2ddl.auto"=update
    }
}
```