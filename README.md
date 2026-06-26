<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Security Monitoring System

**Project Link:** [View Project](http://nextwork.ai/projects/aws-security-monitoring)

**Author:** Jimil Prabtani  
**Email:** jimilprabtani0816@gmail.com
---
<img src="./assets/architecture-complete.png" alt="architecture" align="center" />
---
---

![Image](http://nextwork.ai/affectionate_green_mysterious_penguin/uploads/aws-security-monitoring_reghtjy)

---

## Introducing Today's Project!

In this project, I will demonstrate how to set up a security monitoring system that track, log and alert the secret access events, I am going to use AWS CloudTrails to trach the access, CloudWatch to monitor the logs and SNS to email the admin if their is an alert. I'm doing this project to learn credentials and security monitoring using AWS solutions.

### Tools and concepts

Services I used were secretsmanager, CloudTrail, CloudWatch and SMS. Key concepts I learnt include the how to save sensitive business information securly, track and monitor secret access and usage. At the end create an alert and email it using SMS service.

### Project reflection

This project took me approximately 90 minutes. The most challenging part was to make all of the services to work together. It was most rewarding to get the logs and alerts.

---

<img src="./assets/architecture-1.png" alt="architecture" align="center" />


## Create a Secret

Secrets Manager is like a secure key vault where we can use to store store sensitive credentials, API keys, and passwords. Because we dont want to use them directly in the code or store them in the S3 bucket otherwise we would get into big trouble. 😵‍💫

To set up for my project, I created a secret called tmdbkey, that contains the fake api key of the movie database.

---
<img src="./assets/architecture-2.png" alt="architecture" align="center" />

---

![Image](http://nextwork.ai/affectionate_green_mysterious_penguin/uploads/aws-security-monitoring_o5p6q7r8)



## Set Up CloudTrail

CloudTrail is like a tracking system for the kids in the house, which keep track of the activities that are happening acress the house in our case AWS Account. A trail tells CloudTrail exactly what activity to record and where to save those recordings.

CloudTrail events include types like management, data, network and insight events. Which helps cloudtrail to monitor the activites that are happend in all differernt areas. and API activites are such as read and write functions. 

### Read vs Write Activity

Read API activity involves four types of function and two of them are read and write. Write API activity occurs when changes happen - creating, deleting, modifying resources, or even retrieving the value of a secret (which is what we want to monitor). And Read API activity happens when someone views but doesn't change anything. For this project, we need both Read and Write.

---

## Verifying CloudTrail

I retrieved the secret in two ways: First through the GUI interface of AWS by gone in the secrets manager tab and retriving the secret. Second using cloudshell cli by using this command.
```
aws secretsmanager get-secret-value --secret-id "YOUR_SECRET_NAME" --region YOUR_REGION_NAME
```

To analyze my CloudTrail events, I visited the CloudTrail dashboard and in their I went to Event History and filter out the history by looking up secretsmanager.amazonaws.com in Event sources in look up attribute. I found there are multiple logs for the secret that I have created This tells me their is someone who has been messing around with the secret in this case its me! 

---
<img src="./assets/architecture-4.png" alt="architecture" align="center" />

---

![Image](http://nextwork.ai/affectionate_green_mysterious_penguin/uploads/aws-security-monitoring_s8t9u0v1)
---

## CloudWatch Metrics

CloudWatch Logs is a service that helps bring together logs from different AWS services, including CloudTrail, for visibility, troubleshooting, and analysis. It's important for monitoring because we're sending our CloudTrail logs to CloudWatch Logs so we can set up alerts when someone accesses our secret.

CloudTrail's Event History is useful for to track the access and uses of the resources. while CloudWatch Logs are better for to analyze the detailed logs and create alerts.

A CloudWatch metric is... When setting up a metric, the metric value 1 represents that someone has accessed the secret. Default value 0 is used when we want to create a baseline that do not create any logs if no one has access the secret.

![Image](http://nextwork.ai/affectionate_green_mysterious_penguin/uploads/aws-security-monitoring_a9b0c1d2)
---
<img src="./assets/screenshot-73.png" alt="architecture" align="center" />

---
## CloudWatch Alarm

A CloudWatch alarm is an alert that notifies the admin that something wrong has happned. I set my CloudWatch alarm threshold to >=, so the alarm will trigger when when someone will access the key once or more than once. 

I created an SNS topic along the way. An SNS (Simple Notification Service) topic is like a broadcast channel for your notifications. First, you create the channel (topic), then you invite subscribers (such as your email), and finally, you send messages to the topic. SNS automatically delivers that message to all subscribers.

AWS requires email confirmation because AWS want to make sure it's really you asking for these alerts. That's why they've sent a confirmation email to your inbox. This helps prevent unwanted email and alerts.

![Image](http://nextwork.ai/affectionate_green_mysterious_penguin/uploads/aws-security-monitoring_fsdghstt)

---

## Troubleshooting Notification Errors

To test my monitoring system, I saved a secret in the AWS secrets manager, and to monitor it I usedAWS CloudTrail to keep track of the secret (Who accessed it and when), then used AWS CloudWatch to get the logs and analyse them and set alarm if the thrreshold value is crossed, to notify the admin I used SMS to send the email to the admin for the alert that is created by CloudWatch alaram. The results were I got logs of the secrets access in the Cloudwatch logs section. 

When troubleshooting the notification issues I check all the services that I used in the monitoring system. 

I initially didn't receive an email before because the SMS subscription was not confirmend, I had to confirm it by clicking the confirm subscription link in the email that was sent by AWS. But still I didn't get the email of alert then the key solution as to publish message in the SMS dashboard. 

---

## Success!

To validate the SMS subscription is confirmed and I'm reciving emails. I checked SMS dashboard and but everything was working fine, I didn't recive emails because I as using Free AWS subscription, and SMS requires pay-as-you go subscription.

![Image](http://nextwork.ai/affectionate_green_mysterious_penguin/uploads/aws-security-monitoring_ageraergearge)

---

