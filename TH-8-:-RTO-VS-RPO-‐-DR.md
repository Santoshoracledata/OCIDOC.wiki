# RTO VS RPO - DR

## RTO vs RPO in Disaster Recovery — OCI

Think of RTO and RPO as two different questions:

* **RTO = How quickly must I recover?**
* **RPO = How much data can I afford to lose?**


***


# 1. RTO — Recovery Time Objective

## RTO is the maximum acceptable time required to restore a service after a disaster.

Example:

      Your banking application goes down at 10:00 AM.
      Your business requirement says the application must be restored within 1 hour.
      Therefore, RTO = 1 hour.

**If recovery takes 90 minutes, the RTO requirement has been missed.**


***

# 2. RPO — Recovery Point Objective

## RPO is the maximum acceptable amount of data loss measured in time.

Example:

   our database is continuously backed up every 15 minutes.
   A disaster occurs at 10:00 AM, and the latest recoverable backup is from 9:45 AM.

**You potentially lose up to 15 minutes of data.**

Therefore:

## RPO = 15 minutes

***

# RTO vs RPO

Point | RTO | RPO
-- | -- | --
Full form | Recovery Time Objective | Recovery Point Objective
Focus | Recovery time | Data loss
Question | How quickly can we recover? | How much data can we lose?
Measured in | Minutes/hours | Minutes/hours
Example | Application restored within 1 hour | Maximum 15 minutes of data loss
Main concern | Availability | Data protection
Achieved through | DR/failover/automation | Backup/replication
Lower value means | Faster recovery required | Less data loss allowed


***

### Easy way to remember

## RTO → Time to come back

## RPO → Point in time to recover to


***

# Real-Time OCI Example

**Suppose we have a 3-tier banking application running in OCI:**

                    USERS
                      |
                      v
              OCI Load Balancer
                      |
              +-------+-------+
              |               |
           Web Tier        Web Tier
              |               |
              +-------+-------+
                      |
                 App Tier
                      |
                      v
                Database
                      |
             Backup / Replication
                      |
                      v
                DR Region



Assume the business requirements are:

**RTO = 30 minutes**
**RPO = 5 minutes**

This means:

## RTO = 30 minutes
If the primary OCI environment fails:

       The DR environment must be operational and the application available within 30 minutes.

You would design the DR solution around rapid recovery/failover.

## RPO = 5 minutes
If the primary database fails:

     The business can tolerate losing a maximum of approximately 5 minutes of data.

Therefore, your database protection/replication strategy needs to support that recovery point.


***

**OCI DR Architecture**

**For a more enterprise-style OCI design:**

              
<img width="417" height="452" alt="rto rpo" src="https://github.com/user-attachments/assets/be00dc0b-3a3f-4ce0-997f-46dce7590b5b" />

The DR design depends heavily on the required RTO/RPO.

For example:

### Very low RTO + very low RPO

→ More automation, replication, standby infrastructure and potentially higher cost.

### Higher RTO + higher RPO

→ Backup-based recovery may be sufficient and can reduce infrastructure cost.

***

## Interview Question

# Q: What is the difference between RTO and RPO?

**"RTO, or Recovery Time Objective, defines the maximum acceptable time within which an application or service must be restored after a disaster. RPO, or Recovery Point Objective, defines the maximum acceptable amount of data loss measured in time. For example, if an application has an RTO of 30 minutes and an RPO of 5 minutes, the application should be restored within 30 minutes and the organization should not lose more than approximately 5 minutes of data. In OCI, these requirements influence the DR architecture, replication strategy, backup frequency, standby infrastructure, and failover automation."**


***

# RTO = How fast do I recover?
# RPO = How far back can I recover?



