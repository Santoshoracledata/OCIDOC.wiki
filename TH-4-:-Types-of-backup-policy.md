# OCI backup policies 

OCI backup policies, primarily used for block and boot volumes, are categorized into Predefined (Oracle-defined) and Custom (User-defined) policies. Oracle-defined policies (Bronze, Silver, Gold) offer fixed, non-modifiable schedules, while user-defined policies allow full control over backup frequency, retention, and cross-region copies

***

## Key Types of Backup Policies in OCI:
### Oracle-Defined Backup Policies (Predefined):

Bronze: Includes monthly incremental backups (retained for twelve months) and a yearly full backup (retained for five years).

Silver: Includes weekly incremental backups (retained for four weeks), monthly incremental backups (retained for twelve months), and a yearly full backup (retained for five years).

Gold: Includes daily incremental backups (retained for seven days), weekly incremental backups (four weeks), monthly incremental backups (twelve months), and a yearly full backup (five years).Note: As of Nov 2021, Oracle-defined policies no longer include full backups.

### User-Defined Backup Policies (Custom):
- Allows users to define custom backup frequencies (e.g., hourly, daily, weekly, monthly, yearly).
- Provides control over retention periods.
- Enables optional cross-region copy for DR purposes.

###  Database Backup Policy (Database Service):
 - Oracle-Recommended Backup - Strategy: For databases, this typically includes weekly full backups and daily incremental backups

These policies help automate backups to ensure data protection while reducing the administrative overhead of manual backups.













