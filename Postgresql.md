### Articles
* [postgresguide](http://postgresguide.com/)
* [more-out-of-psql](http://www.craigkerstiens.com/2013/02/21/more-out-of-psql/)
* [postgresql-awesomeness-for-rails-developers](http://www.amberbit.com/blog/2014/2/4/postgresql-awesomeness-for-rails-developers)
### Tutorials
* [Thoughtbots Postgres links](https://learn.thoughtbot.com/sql)
* [postgresql-command-line-cheat-sheet](http://blog.jasonmeridth.com/posts/postgresql-command-line-cheat-sheet)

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