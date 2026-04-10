**Alert Log**
***

**What is Alert Log ?**

The alert log records all important database activities such as startup, shutdown, and errors.

It helps us understand what is happening in the database and identify problems.

Whatever happens in the database is recorded in the alert log, and it can be viewed using tools like ADRCI.

***

**What is the Contents of Alert Log ?**

* Database startup and shutdown details
* Tablespace changes, including ADD, DROP, and datafile modifications
* Redo log switch and archivelog details
* Error messages and numbers (ORA- errors) and checkpoint messages
* Background process messages (SMON, PMON, DBWR, LGWR)

***
**ADRCI (Automatic Diagnostic Repository Command Interpreter) is tool**

**How to start Alert log ?**

<img width="780" height="524" alt="image" src="https://github.com/user-attachments/assets/3a7437cb-dcb3-4e9e-8628-f5496661b6d4" />

<img width="786" height="522" alt="image" src="https://github.com/user-attachments/assets/8823cdfe-13b7-46f2-8fad-4fc8a2c462e2" />

***
**The adrci show home command displays the locations of all ADRCI database homes, which are directories where Oracle stores diagnostic files for databases, listeners, and ASM instances.**

<img width="724" height="113" alt="image" src="https://github.com/user-attachments/assets/b20714a1-122d-472a-8d6a-a3a65ccd4c32" />

***

The adrci "show alert" command lets DBAs select an ADR home and view its alert log, which records important database and listener activities, errors, and events for monitoring and troubleshooting.

<img width="725" height="213" alt="image" src="https://github.com/user-attachments/assets/f882afc9-f2dd-4e6f-82f2-c67bc95c26c1" />

<img width="753" height="520" alt="image" src="https://github.com/user-attachments/assets/77c752d4-8005-4327-b3af-397626f759f5" />

***

**We can display all database incidents using the ADRCI command ‘show incident’, which provides details of critical errors for troubleshooting.**

<img width="759" height="520" alt="image" src="https://github.com/user-attachments/assets/5c3f1d13-103a-47f6-8a70-8ec73246ac4b" />

***
**Normally, the Oracle alert log is located in the ADR trace directory under**

<img width="726" height="422" alt="image" src="https://github.com/user-attachments/assets/40aa8c4b-9f58-47b6-8e43-178402d25ad3" />

***

**1. The alert log as the “diary of a database"**

**2. A trace file, also called an error dump file, is created when a database process encounters an error or abnormal condition, storing detailed diagnostic information**

**3. The alert log is prepared by the database background processes, server, user actions, and system events, recording all important events, errors.**
***

**tail -10f alert_prod.log shows the last 10 lines of the database alert log in real-time, letting DBAs monitor recent events, errors, and background processes for immediate troubleshooting.**

<img width="730" height="351" alt="image" src="https://github.com/user-attachments/assets/f20c6d13-e69e-4d33-a12a-1e7c6fe98578" />

***

**We can manually switch redo log files using **alter system switch logfile;** to force the database to start a new redo log, ensuring continuous logging and archiving**

<img width="739" height="177" alt="image" src="https://github.com/user-attachments/assets/3353f745-3f93-460e-87a4-f050667e2e5a" />

***

**If the database is running but the alert log is deleted, Oracle will create a new one automatically. The old log and its history are lost permanently, and only new events will be recorded. To keep history, it is best to back up or archive alert logs regularly.**

**Dead Lock**

***
<img width="1331" height="151" alt="image" src="https://github.com/user-attachments/assets/04e50e4c-3084-44cf-9e17-19c4b4906db3" />

<img width="1366" height="148" alt="image" src="https://github.com/user-attachments/assets/baebced6-7c5c-4915-9352-422a9ed9c71d" />

<img width="1344" height="311" alt="image" src="https://github.com/user-attachments/assets/fff783ae-d231-41f7-b112-56efef792aad" />

<img width="1353" height="346" alt="image" src="https://github.com/user-attachments/assets/70e91270-02f2-40b4-adab-6daad015bf9a" />
