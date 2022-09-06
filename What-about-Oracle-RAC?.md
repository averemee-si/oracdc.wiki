- This is problem?
- No.

Let's imagine we have an [Oracle RAC](https://www.oracle.com/database/real-application-clusters/) database with service name `ORCL` with 4 instances: `INST1`, `INST2`, `INST3`, and `INST4` and see how to run CDC in Oracle RAC environment. This is possible in three ways.

## 1. Manual configuration with producing data to different Kafka topics
Starting from **oracdc** [version 1.1.0](https://github.com/averemee-si/oracdc/releases/v1.1.0), after connecting to an Oracle Database instance, **oracdc** executes a query against [V$INSTANCE](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/V-INSTANCE.html) dynamic performance views and reads value of this instance redo thread from `THREAD#` column
```
select VERSION, INSTANCE_NUMBER, INSTANCE_NAME, HOST_NAME, THREAD#,
       (select nvl(CPU_CORE_COUNT_CURRENT, CPU_COUNT_CURRENT) from V$LICENSE) CPU_CORE_COUNT_CURRENT
from   V$INSTANCE;
```
Then only archived redo which belongs to this thread is processed. In this case for our 4-node RAC we need to create 4 connectors with a2.jdbc.url pointing to specific instance, and unique value for a2.topic.prefix for any connector


## 2. Manual configuration with producing data same topic but different topic partition

## 3. Automatic configuration with producing data same topic but different topic partition
