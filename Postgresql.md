#### Batch Insert
* [working-with-postgresql-in-go-using-pgx](https://donchev.is/post/working-with-postgresql-in-go-using-pgx/)

### Articles
* https://www.thenile.dev/blog/pgvector-080
* https://www.timescale.com/blog/vector-databases-are-the-wrong-abstraction/
* https://www.timescale.com/blog/pgai-giving-postgresql-developers-ai-engineering-superpowers/

### Vector
* https://github.com/timescale/pgvectorscale/
* https://github.com/pgvector/pgvector/blob/master/README.md
* https://github.com/timescale/pgai

### Graph DB
* [Apache AGE™ Graph Database for PostgreSQL](https://age.apache.org)
* [github.com/apache/age](https://github.com/apache/age)
* [2024-05-01-what-is-a-graph-database](https://age.apache.org/blog/2024-05-01-what-is-a-graph-database/)
* [the-role-of-graph-modeling-in-fraud-detection-systems](https://agedb.io/the-role-of-graph-modeling-in-fraud-detection-systems.jsp)
* [principle-of-a-recommendation-system-using-raph-database](https://agedb.io/principle-of-a-recommendation-system-using-raph-database.jsp)

### Awesome
* [awesome-postgres](https://github.com/dhamaniasad/awesome-postgres)

### New



***


### Articles
* [postgresql-magic](http://goto.project-a.com/postgresql-magic/)
* [in-postgresql-as-in-life-dont-wait-too-long-to-commit](http://blog.lerner.co.il/in-postgresql-as-in-life-dont-wait-too-long-to-commit)
* [10-How-does-CLUSTER-ON-improve-index-performance.html](http://www.postgresonline.com/journal/archives/10-How-does-CLUSTER-ON-improve-index-performance.html)
* [10-beginner-postgresql-tasks-you-should-know](https://eye.raze.mx/10-beginner-postgresql-tasks-you-should-know)
* [sql-vs-nosql-ko-postgres-vs-mongo](https://www.airpair.com/postgresql/posts/sql-vs-nosql-ko-postgres-vs-mongo)
* [postgresguide](http://postgresguide.com/)
* [more-out-of-psql](http://www.craigkerstiens.com/2013/02/21/more-out-of-psql/)
* [postgresql-awesomeness-for-rails-developers](http://www.amberbit.com/blog/2014/2/4/postgresql-awesomeness-for-rails-developers)

### Tutorials
* [Thoughtbots Postgres links](https://learn.thoughtbot.com/sql)
* [postgresql-command-line-cheat-sheet](http://blog.jasonmeridth.com/posts/postgresql-command-line-cheat-sheet)
* [postgresql-awesomeness-for-rails-developers](https://www.amberbit.com/blog/2014/2/4/postgresql-awesomeness-for-rails-developers/)
* [smarter-synchronization-of-your-postgresql-development-and-production-dbs](http://www.csinaction.com/2015/01/17/smarter-synchronization-of-your-postgresql-development-and-production-dbs/)
* [dear-postgresql-where-are-my-logs.html](http://blog.endpoint.com/2014/11/dear-postgresql-where-are-my-logs.html)
* [fast postgresql-pagination](http://chrisdone.com/posts/postgresql-pagination)
* [discovering-the-computer-science-behind-postgres-indexes](http://patshaughnessy.net/2014/11/11/discovering-the-computer-science-behind-postgres-indexes)
* [configuring - optimizing-your-psql.html](https://www.periscope.io/blog/optimizing-your-psql.html)

### Heroku Postgress articles
* [heroku-postgres](https://devcenter.heroku.com/categories/heroku-postgres)

### HStore
* [how-to-persist-hashes-in-rails-applications-with-postgresql](http://blog.arkency.com/2014/10/how-to-persist-hashes-in-rails-applications-with-postgresql)

### Migrations
* [how-to-create-postgres-indexes-concurrently-in rails](http://robots.thoughtbot.com/how-to-create-postgres-indexes-concurrently-in)

### Connections (Pooling)
* [connection_limit_guidance](https://blog.heroku.com/archives/2013/11/22/connection_limit_guidance)

### Transactions
* [PostgreSQL's transaction system is a three-layer system](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/README)

### Charts
* [pgcharts](https://github.com/dimitri/pgcharts)
* [pghero](https://github.com/ankane/pghero)

### Caching
* [caching-expensive-queries-with-materialized-views-in-postgresql](http://www.csinaction.com/2014/07/21/caching-expensive-queries-with-materialized-views-in-postgresql/)

### Amazon
* [rds-postgres-read-replicas](https://aws.amazon.com/blogs/aws/rds-postgres-read-replicas)
* [3-2-1-backup-of-postgres-on-aws-to-s3-and-offsite-server](http://engineroom.trackmaven.com/blog/3-2-1-backup-of-postgres-on-aws-to-s3-and-offsite-server)

### Client
* [pgweb](https://github.com/sosedoff/pgweb)
* [pgcommander](https://eggerapps.at/pgcommander/)

### Postgres documentation
* [auth-pg-hba-conf](http://www.postgresql.org/docs/9.0/static/auth-pg-hba-conf.html)
* [Secure TCP/IP Connections with SSL](http://www.postgresql.org/docs/9.0/static/ssl-tcp.html)

#### Commands

    psql -l -U root # list all databases
    psql -U root dbname_test # log into database dbname_test
    \help
    \h
    \l - list all databases
    \dt - list all tables in the database
    \q 
    createdb -Oroot -Eutf8 dbname_development
    createdb -Oroot -Eutf8 dbname_test
    ps auxwww | grep postgres
    lunchy stop postgres
    lunchy start postgres

    \d - List tables in the database
    \d employees - describe a table
    createuser -P username
   

   ALTER USER username WITH PASSWORD password