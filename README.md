# Домашнее задание к занятию «Базы данных в облаке» — Пак Владислав

---

## Задание

### Создание кластера

Кластер PostgreSQL 16 создан в **Google Cloud SQL** (Managed Service for PostgreSQL) со следующими параметрами:

| Параметр | Значение |
|---|---|
| Облако | Google Cloud Platform |
| Проект | `terraform-demo-478609` |
| Database version | PostgreSQL 16 |
| Tier | `db-f1-micro` |
| Edition | Enterprise |
| Storage | SSD, 10 GB |
| Master | `pg-master` — asia-southeast1-c (34.87.19.35) |
| Replica | `pg-replica` — asia-southeast1-b (34.142.156.126) |

Кластер создан через `gcloud` CLI:

```bash
# Master
gcloud sql instances create pg-master \
  --database-version=POSTGRES_16 \
  --tier=db-f1-micro \
  --edition=enterprise \
  --region=asia-southeast1 \
  --availability-type=zonal \
  --storage-type=SSD \
  --storage-size=10GB \
  --root-password=netology2026 \
  --assign-ip

# Read Replica (другая зона доступности)
gcloud sql instances create pg-replica \
  --master-instance-name=pg-master \
  --tier=db-f1-micro \
  --edition=enterprise \
  --zone=asia-southeast1-b \
  --assign-ip

# Пользователь и БД
gcloud sql users create netology --instance=pg-master --password=netology2026
gcloud sql databases create testdb --instance=pg-master
```

**Скриншот — созданная база данных:**

![cloud_sql_instances](img/cloud_sql_instances.png)

---

### Подключение к мастеру и реплике

#### Подключение к master-узлу

```bash
psql -h 34.87.19.35 -U netology -d testdb
```

**Проверка, что это master:**

```sql
select case when pg_is_in_recovery() then 'REPLICA' else 'MASTER' end;
```
```
  case  
--------
 MASTER
(1 row)
```

**Количество подключённых реплик:**

```sql
select count(*) from pg_stat_replication;
```
```
 count 
-------
     1
(1 row)
```

**Скриншот — master node:**

![master_node](img/master_node.png)

---

### Проверка работоспособности репликации

**Создание таблицы и вставка данных на master:**

```sql
CREATE TABLE test_table(text varchar);
INSERT INTO test_table VALUES('Строка 1');
INSERT INTO test_table VALUES('Строка 2');
```

#### Подключение к узлу-реплике

```bash
psql -h 34.142.156.126 -U netology -d testdb
```

**Проверка, что это реплика:**

```sql
select case when pg_is_in_recovery() then 'REPLICA' else 'MASTER' end;
```
```
  case   
---------
 REPLICA
(1 row)
```

**Состояние репликации:**

```sql
select status from pg_stat_wal_receiver;
```
```
  status   
-----------
 streaming
(1 row)
```

**Проверка реплицированных данных:**

```sql
select * from test_table;
```
```
   text   
----------
 Строка 1
 Строка 2
(2 rows)
```

**Скриншот — `select * from test_table` на реплике:**

![replica_data](img/replica_data.png)

---

### Удаление кластера

После выполнения задания кластер удалён для экономии средств:

```bash
gcloud sql instances delete pg-replica --quiet
gcloud sql instances delete pg-master --quiet
```
