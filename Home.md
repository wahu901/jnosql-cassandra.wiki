A. For ColumnApp.java, just run it directly. It used embedded Casandra with port# 9142 (setup in resources/diana-cassandra.properties)

B. For ColumnApp2.java  (Use native protocol clients by port# 9042)

1. docker run -d --name cassandradb -p 9042:9042 cassandra

2. docker exec -it cassandradb bash

3. Execute "cqlsh"

In cqlsh shell :

a. CREATE KEYSPACE IF NOT EXISTS myKeySpace WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 3};

b. CREATE COLUMNFAMILY IF NOT EXISTS myKeySpace.books (id bigint PRIMARY KEY, name text);

4. Run ColumnApp2, it has hardcoding port# 9042

In cqlsh shell:

a. use mykeyspace;

b. select * from books;

PS : cqlsh tutorial : https://data-flair.training/blogs/cqlsh/
