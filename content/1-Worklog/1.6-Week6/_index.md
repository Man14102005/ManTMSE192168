---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}
# Week 6 Worklog

### Week 6 Objectives:
- Learn the fundamentals of Elastic Load Balancing (ELB) on AWS.
- Understand the role of Amazon EC2 Auto Scaling in improving application availability and scalability.
- Practice deploying an Application Load Balancer and an Auto Scaling Group.
- Learn how to build a highly available and scalable application architecture on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| **Mon** | - Review the Amazon RDS concepts learned in the previous week.<br>- Learn the fundamentals of Elastic Load Balancing (ELB) and the different types of load balancers available on AWS. | 19/10/2026 | 19/10/2026 | [AWS Study Group - Introduce](https://aws.amazon.com/vi/rds/features/) |
| **Tue** | - Study how the Application Load Balancer (ALB) works.<br>- Practice creating a Target Group and configuring Health Checks for EC2 instances. | 19/10/2026 | 20/10/2026 | [AWS Study Group - Prerequisite](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| **Wed** | - Deploy an Application Load Balancer.<br>- Register multiple EC2 instances with the Target Group.<br>- Test traffic distribution across the EC2 instances. | 20/10/2026 | 22/10/2026 | [AWS Study Group - Create ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html) |
| **Thu** | - Learn about Amazon EC2 Auto Scaling.<br>- Create a Launch Template and an Auto Scaling Group.<br>- Configure scaling policies based on CPU utilization. | 23/10/2026 | 24/10/2026 | [AWS Study Group - Create ASG](https://docs.aws.amazon.com/autoscaling/ec2/userguide/get-started-with-ec2-auto-scaling.html) |
| **Fri** | - Verify the operation of the Load Balancer and Auto Scaling Group.<br>- Simulate application traffic to observe Scale Out and Scale In events.<br>- Review the week’s topics and complete the hands-on lab. | 24/10/2026 | 25/10/2026 | [AWS Study Group - Cleanup](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html) | 

### Week 6 Achievements:
* Grasped the core function of Elastic Load Balancing (ELB) in routing incoming network traffic efficiently across multiple EC2 instances.
* Familiarized myself with the primary components of ELB, specifically:
  * Application Load Balancers (ALB)
  * Target Groups
  * Listeners
  * Health Checks
* Successfully provisioned an Application Load Balancer and mapped a Target Group to multiple underlying EC2 instances.
* Comprehended the mechanics of Health Checks and learned to track the operational status of EC2 instances managed by the Load Balancer.
* Mastered the basics of Amazon EC2 Auto Scaling, recognizing its vital role in dynamically adjusting compute capacity to match fluctuating application demands.
* Successfully established and configured essential scaling components:
  * Launch Templates
  * Auto Scaling Groups
  * Scaling Policies
* Monitored Scale Out and Scale In activities by simulating traffic loads, deepening my understanding of how AWS ensures consistent application performance and high availability.
* Finished all practical lab exercises focused on Elastic Load Balancing and Auto Scaling within the Cloud Journey curriculum.
* Established a robust framework for architecting highly available, scalable, and fault-tolerant cloud environments on AWS.
