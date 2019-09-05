A. For ColumnApp.java, just run it directly. It used embedded Casandra with port# 9142 (setup in resources/diana-cassandra.properties)

B. For ColumnApp2.java

1. docker run -d --name cassandradb -p 9042:9042 cassandra

2. docker exec -it cassandradb bash

3. Execute "cqlsh"

In cqlsh shell :

a. 

4. Run ColumnApp2, it has hardcoding port# 9042
