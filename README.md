# Oracle Database XE 21c – Complete Setup Guide (Windows + Docker)

This README provides a **complete, beginner‑friendly, step‑by‑step guide** to:

* Install Docker on Windows
* Install Oracle Database XE 21c using Docker
* Create a new username and password
* Start, stop, and access Oracle anytime

This guide is written in **simple language** and is suitable for **college labs, GitHub projects, and viva preparation**.

---

## System Requirements

* Windows 10 / Windows 11 (64‑bit)
* Minimum 8 GB RAM (recommended)
* Internet connection
* Virtualization enabled in BIOS

---

## STEP 1: Enable Virtualization

1. Restart the system
2. Enter BIOS (F2 / DEL / ESC depending on system)
3. Enable **Intel VT‑x** or **AMD‑V / SVM**
4. Save and exit

Virtualization is mandatory for Docker.

---

## STEP 2: Install Docker Desktop

1. Download Docker Desktop:
   [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
2. Install using default options
3. Enable **Use WSL 2 backend** during installation
4. Restart the system

---

## STEP 3: Verify Docker Installation

Open **Command Prompt** and run:

```bash
docker run hello-world
```

If you see **"Hello from Docker"**, Docker is installed correctly.

---

## STEP 4: Install Oracle Database XE 21c Using Docker

We use **Oracle Database XE 21c**, which is free and lightweight.

Run the following command:

```bash
docker run -d \
--name oracle-xe \
-p 1521:1521 \
-e ORACLE_PASSWORD=Oracle@123 \
gvenzl/oracle-xe
```

Wait for the database to start:

```bash
docker logs -f oracle-xe
```

When you see:

```
DATABASE IS READY TO USE!
```

Oracle is running successfully.

---

## STEP 5: Connect to Oracle as Administrator (SYS)

Enter the Oracle container:

```bash
docker exec -it oracle-xe bash
```

Login as SYSDBA:

```bash
sqlplus / as sysdba
```

---

## STEP 6: Switch to Pluggable Database (PDB)

Check current container:

```sql
SHOW CON_NAME;
```

Switch to the PDB:

```sql
ALTER SESSION SET CONTAINER=XEPDB1;
```

Verify:

```sql
SHOW CON_NAME;
```

Output should be:

```
XEPDB1
```

---

## STEP 7: Create New Username and Password

Example (dummy credentials):

```sql
CREATE USER app_user IDENTIFIED BY app_password;
GRANT CONNECT, RESOURCE TO app_user;
ALTER USER app_user QUOTA UNLIMITED ON USERS;
```

User is now created successfully.

---

## STEP 8: Login Using New User

Exit SYS session:

```sql
EXIT;
```

Login as normal user:

```bash
docker exec -it oracle-xe sqlplus app_user/app_password@XEPDB1
```

Verify:

```sql
SHOW USER;
```

Expected output:

```
USER is "APP_USER"
```

---

## STEP 9: Test the User

```sql
CREATE TABLE demo (
  id NUMBER,
  name VARCHAR2(30)
);

INSERT INTO demo VALUES (1, 'Oracle XE');
SELECT * FROM demo;
```

---

## STEP 10: Stop Oracle Database Safely

Exit SQL*Plus:

```sql
EXIT;
```

Stop the container **from Windows terminal**:

```bash
docker stop oracle-xe
```

---

## STEP 11: Access Oracle Anytime (Daily Usage)

### Start Oracle

```bash
docker start oracle-xe
```

### Connect

```bash
docker exec -it oracle-xe sqlplus app_user/app_password@XEPDB1
```

### Stop Oracle

```bash
docker stop oracle-xe
```

---

## Important Notes

* Do NOT run `docker rm oracle-xe`
* Do NOT uninstall Docker
* Do NOT delete Docker volumes

These actions will permanently delete the database.

---

## Conclusion

Oracle Database XE 21c has been successfully installed using Docker.
A new user was created, tested, and the database can now be accessed anytime.

This setup is ideal for:

* College labs
* SQL and PL/SQL practice
* Learning Oracle Database

---



