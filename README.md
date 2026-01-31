# AWS Solutions Architect – Web Application Scaling Case Study

This repository contains a cloud architecture case study completed as part of an AWS job simulation.

## Scenario
A startup was running a React single-page application with a Python (Flask) backend and PostgreSQL database on a single EC2 instance. Due to growth, the application experienced:
- Slow response times during peak traffic
- Server crashes caused by memory limits
- Downtime during deployments
- No disaster recovery strategy

## Proposed Solution
A scalable and reliable AWS architecture using:
- Elastic Beanstalk with Auto Scaling EC2 instances
- Elastic Load Balancer
- Amazon RDS (PostgreSQL)
- Amazon S3 for static frontend assets
- Route 53 for DNS management
- AWS CodePipeline for CI/CD and blue/green deployments

## Architecture Goals
- Improve performance and reliability
- Enable horizontal scaling
- Remove deployment downtime
- Ensure cost efficiency through usage-based pricing

## Key Learnings
- How Elastic Beanstalk simplifies application deployment and scaling
- Why managed services reduce operational risk
- How AWS pricing varies with traffic and resource usage
