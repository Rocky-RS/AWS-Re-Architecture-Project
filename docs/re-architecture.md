# AWS Re-Architecture Project – vProfile

## Objective
Re-architect the vProfile application from an EC2-based Lift & Shift model
to a cloud-native AWS architecture using managed services.

This project focuses on improving scalability, availability, security,
and operational efficiency without changing application functionality.

---

## Source Architecture
- Manual setup on local / VM
- Lift & Shift on AWS EC2
- Custom scripts for provisioning
- EC2-based MySQL, Memcached, RabbitMQ

---

## Target AWS Architecture
- DNS: Amazon Route 53
- CDN: Amazon CloudFront
- Load Balancer: Application Load Balancer (ALB)
- Application Platform: Elastic Beanstalk (Tomcat)
- Artifacts Storage: Amazon S3
- Database: Amazon RDS (MySQL)
- Cache: Amazon ElastiCache (Memcached)
- Messaging: Amazon MQ
- Monitoring: Amazon CloudWatch

---

## Migration Approach
The migration is performed incrementally to reduce risk:

1. Migrate application tier to Elastic Beanstalk
2. Migrate database from EC2 to Amazon RDS
3. Replace RabbitMQ with Amazon MQ
4. Replace Memcached with ElastiCache
5. Add CloudFront and Route 53

Each step is validated before moving to the next phase.



## Implementation Phases
- Phase 1: Elastic Beanstalk (Application Tier)
- Phase 2: Amazon RDS (Database)
- Phase 3: Amazon MQ (Messaging)
- Phase 4: ElastiCache (Cache)
- Phase 5: CloudFront & Route 53

