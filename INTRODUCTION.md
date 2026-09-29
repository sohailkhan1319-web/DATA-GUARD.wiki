                                                             Welcome to the DATA-GUARD wiki!

<img width="282" height="212" alt="Screenshot 2026-09-29 192010" src="https://github.com/user-attachments/assets/c9809ab6-445e-4e90-8e4e-347983eb055b" />


What is data guard?
ANS- 
     Oracle Data Guard is a high-availability and disaster-recovery solution that maintains a standby database synchronized with the primary database. It helps protect data and provides quick recovery if the primary database fails.

What is the architecture of dataguard?
ANS-
    Data Guard architecture consists of a Primary Database and one or more Standby Databases. On the primary, LGWR writes redo to the online redo logs, and LNS transports the redo to the standby. RFS receives the redo and writes it to the Standby Redo Logs. MRP then applies the redo to the standby database, keeping it synchronized with the primary.

Data Guard Architecture – Complete Flow

1. Primary Database
↓
2. User Transaction → Redo Generated
↓
3. LGWR – writes redo to Online Redo Logs
↓
4. LNS (Log Network Server) – sends redo over the network
↓
5. Network / Redo Transport
↓
6. RFS (Remote File Server) – receives redo on standby
↓
7. Standby Redo Logs (SRLs) – stores received redo
↓
8. MRP (Managed Recovery Process) – applies redo
↓
9. Standby Database – remains synchronized


How many standby we can create?
ANS- 
     30

How many type of Standby?
ANS- 
     Physical Standby – Exact physical copy of the primary; redo is applied using MRP.
     Logical Standby – Redo is converted into SQL and applied using SQL Apply.
     Snapshot Standby – A physical standby temporarily opened for read/write testing; later converted back to physical standby.

