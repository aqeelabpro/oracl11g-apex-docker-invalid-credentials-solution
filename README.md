# Oracle XE 11g + APEX Docker Setup Guide

This guide documents how to run Oracle 11g XE with APEX using Docker and fix common login issues.

---

## 🧠 Stack Used

- Oracle Database XE 11g
- APEX (Application Express)
- Docker container: oracleinanutshell/oracle-xe-11g

---

## 🚀 Run Container

```bash
docker run -d \
  --name oracle-11g \
  -p 15161:1521 \
  -p 8080:8080 \
  oracleinanutshell/oracle-xe-11g
````

---

## 🌐 Access Points

* APEX UI: [http://localhost:8080/apex](http://localhost:8080/apex)
* DB Listener: localhost:15161

---

## 🔑 Initial Database Access

Enter container:

```bash
docker exec -it oracle-11g bash
```

Switch to oracle user:

```bash
su - oracle
```

Set environment:

```bash
export ORACLE_SID=XE
export ORACLE_HOME=/u01/app/oracle/product/11.2.0/xe
export PATH=$ORACLE_HOME/bin:$PATH
```

Login:

```bash
sqlplus / as sysdba
```

---

## 🛠 Fix SYSDBA Issues (if needed)

If `ORA-01031` occurs:

* Ensure ORACLE_HOME and ORACLE_SID are set
* Ensure you are inside container as oracle user

---

## 🧩 APEX Login Fix

Check APEX status:

```sql
SELECT comp_name, status 
FROM dba_registry 
WHERE comp_id = 'APEX';
```

Expected:

```
VALID
```

Check users:

```sql
SELECT username FROM dba_users WHERE username LIKE 'APEX%';
```

---

## 🔐 Reset APEX Admin Password

Go to APEX directory:

```bash
cd /u01/app/oracle/product/11.2.0/xe/apex
```

Run SQL*Plus:

```bash
sqlplus / as sysdba
```

Execute:

```sql
@apxchpwd.sql
```

Set:

* Username: ADMIN
* Password: oracle (or your choice)

---

## 🔑 Fix Web User (if needed)

```sql
ALTER USER APEX_PUBLIC_USER IDENTIFIED BY oracle;
```

---

## 🌐 APEX Login Details

Open:

[http://localhost:8080/apex](http://localhost:8080/apex)

Login:

* Workspace: INTERNAL
* Username: ADMIN
* Password: (set via apxchpwd.sql)

---

## ⚠️ Common Issues

### 1. ORA-01031 in SYSDBA

Fix environment variables inside container.

### 2. APEX login not working

Run `apxchpwd.sql` again.

### 3. apxchpwd.sql not found

Make sure you are in:

```
/u01/app/oracle/product/11.2.0/xe/apex
```

---

## 🧠 Key Concept

APEX uses separate authentication:

| Layer            | Purpose        |
| ---------------- | -------------- |
| SYS / SYSTEM     | Database admin |
| APEX_PUBLIC_USER | Web gateway    |
| APEX ADMIN       | APEX login     |

---

## ✅ Final Working State

* DB accessible via SQL*Plus ✔
* APEX UI opens ✔
* ADMIN login works ✔
* Workspace INTERNAL available ✔

---

## 🧾 Notes

* This image is outdated (Oracle 11g XE)
* Works for learning only
* Not recommended for production

---
