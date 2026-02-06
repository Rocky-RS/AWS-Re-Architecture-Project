# Phase 1 – Application Tier Migration to Elastic Beanstalk

## Objective
Migrate the vProfile application tier from EC2-based deployment
to AWS Elastic Beanstalk using a Tomcat platform.

This phase introduces managed scaling, load balancing,
and health monitoring without changing application code.

---

## Why Elastic Beanstalk
- Simplifies application deployment
- Automatically manages:
  - EC2
  - Auto Scaling Group
  - Application Load Balancer
- Reduces operational overhead

---

## Platform Choice
- Platform: Tomcat on Amazon Linux
- Application type: Java WAR
- Deployment source: Amazon S3

---

## Architecture Changes
Before:
User → EC2 → Tomcat

After:
User → ALB → Elastic Beanstalk → Tomcat (Auto Scaling)

---

## Scope
Included:
- Elastic Beanstalk environment creation
- WAR deployment
- Health checks and scaling

Excluded (future phases):
- Database migration to RDS
- Messaging migration to Amazon MQ
- Cache migration to ElastiCache

