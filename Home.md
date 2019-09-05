1. For ColumnApp.java, just run it directly. It used embedded Casandra with port# 9142 (setup in resources/diana-cassandra.properties)

2. For ColumnApp2.java

a. docker run -d --name cassandradb -p 9042:9042 cassandra

b. docker exec -it cassandradb bash

b. Run ColumnApp2, it has hardcoding port# 9042
