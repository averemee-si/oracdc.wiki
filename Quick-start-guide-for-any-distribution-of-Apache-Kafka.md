
Instructions below are with assumptions that you are running [multitenant container database (CDB)](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/introduction-to-the-multitenant-architecture.html#GUID-267F7D12-D33F-4AC9-AA45-E9CD671B6F22) ([The non-CDB architecture was deprecated in Oracle Database 12c. It can be desupported and unavailable in a release after Oracle Database 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/behavior-changes-deprecated-desupport-oracle-database.html#GUID-3BAFD95E-4D00-4F0F-BC80-6064F497F878)).
1) Create non-privileged user for accessing data and grant required privileges:
```
create user C##ORACDC identified by ORACDC
  default tablespace SYSAUX
  temporary tablespace TEMP
  quota unlimited on SYSAUX
CONTAINER=ALL;
alter user C##ORACDC SET CONTAINER_DATA=ALL CONTAINER=CURRENT;
grant
  CREATE SESSION,
  SET CONTAINER,
  SELECT ANY TRANSACTION,
  SELECT ANY DICTIONARY,
  EXECUTE_CATALOG_ROLE,
  LOGMINING
to C##ORACDC
CONTAINER=ALL;
```
_N.B._ Grant privileges as shown above - directly for user!
 
2) Optional step - create [Oracle wallet to store credentials](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-authentication.html#GUID-3EA07020-A9F3-4FF9-9518-E1AEA3BDDBBE) for user C##ORACDC
```
mkstore -wrl $A2_CDC_HOME/wallets/ -create
mkstore -wrl $A2_CDC_HOME/wallets/ -createCredential <TNS_ALIAS> C##ORACDC
```

3) Enable minimal supplemental logging at database level
```
sqlplus / as sysdba
alter database add supplemental log data;
```

4) Enable supplemental logging for required tables, below examples for schema SCOTT ([The story behind scott/tiger - the default login/pass for Oracle](https://community.spiceworks.com/topic/559730-the-story-behind-scott-tiger-the-default-login-pass-for-oracle))
```
sqlplus scott/tiger
alter table DEPT add supplemental log data (ALL) columns;
alter table EMP add supplemental log data (ALL) columns;
alter table BONUS add supplemental log data (ALL) columns;
alter table SALGRADE add supplemental log data (ALL) columns;
```
5) Set valid parameters in $KAFKA_HOME/config/connect-standalone.properties:
```
....
bootstrap.servers=<KAFKA-BROKER-HOST>:<KAFKA-BROKER-PORT>
....
offset.storage.file.filename=<FILE-NAME-WHERE-CONNECT-WILL-STORE-OFFSET>
....
plugin.path=<PATH-TO-DIRECTORY-WITH-oracdc-XXXX-standalone.jar>
```
6) Create oracdc configuration file $KAFKA_HOME/config/oracdc-test01.properties:

6.1) Without Oracle wallet configured

```
name=oracdc-test01
connector.class=eu.solutions.a2.cdc.oracle.OraCdcLogMinerConnector
tasks.max=1

a2.jdbc.url=jdbc:oracle:thin:@//<ORACLE_HOST>:<ORACLE_PORT>/<ORACLE_SID>
a2.jdbc.username=C##ORACDC
a2.jdbc.password=ORACDC

a2.tmpdir=<PATH-TO-STORE-TEMPORARY-TRANSACTION-INFORMATION>
```
6.2) With Oracle wallet configured at step 2)
```
name=oracdc-test01
connector.class=eu.solutions.a2.cdc.oracle.OraCdcLogMinerConnector
tasks.max=1

a2.wallet.location=<PATH-TO-ORACLE_WALLET>
a2.tns.admin=<TNS_ADMIN>
a2.tns.alias=<TNS-ALIAS>

a2.tmpdir=<PATH-TO-STORE-TEMPORARY-TRANSACTION-INFORMATION>
```
7) Create oracdc startup script $KAFKA_HOME/bin/oracdc-test01.sh:
```
#!/bin/sh
KAFKA_HOME=<PATH-TO-TOP-KAFKA-DIRECTORY>
ORACDC_HOME=<PATH-TO-ORACDC-TOP-DIR>
$KAFKA_HOME/bin/connect-standalone.sh $KAFKA_HOME/config/connect-standalone.properties $KAFKA_HOME/config/oracdc-test01.properties
```
8) Run script created at previous step


It's much easier to work with [Confluent Platform](https://www.confluent.io/product/confluent-platform/), there are more configuration and tuning options but for start this is enough

