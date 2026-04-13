# Project 4 - Real-Time Infrastructure Monitoring and Alerting using Prometheus and Grafana on EC2

## Introduction

This project implements a real-time infrastructure monitoring system using Prometheus and Grafana on AWS EC2. It helps in tracking server health metrics like CPU, memory, and disk usage. Alerts are configured to notify when resource usage exceeds defined thresholds, reducing the risk of downtime.

## Architecture diagram

![real15](./images/real15.png)

## Requirements



AWS account with 3 EC2 instances

Linux OS (Amazon Linux / Ubuntu)

Prometheus, Grafana, Node Exporter

Open ports: 22, 3000, 9090, 9100

Basic Linux command knowledge

Internet access

## Steps of Deployment

### Step1 - Launch 3 EC2 instances (1 Monitoring Server, 2 Application Servers)

![real1](./images/real1.png)

### Step2 - Install Prometheus and Grafana on Monitoring Server

![real2](./images/real2.png)

![real3](./images/real3.png)

![real4](./images/real4.png)

![real5](./images/real5.png)

### Step3 - Install Node Exporter on Application Servers

![real6](./images/real6.png)

![real7](./images/real7.png)

Do same steps on another app-server

![real8](./images/real8.png)

### Step4 - Configure Prometheus to scrape metrics from both servers

![real9](./images/real9.png)

![real10](./images/real10.png)

here, we can see both app-server gets up.

### Step5 - Add Prometheus as a data source in Grafana

![real11](./images/real11.png)

### Step6 - Import dashboard to visualize CPU, memory, and disk usage

![real16](./images/real16.png)

### Step7 - Configure alert rules for CPU usage (>70%)

![real12](./images/real12.png)

### Step8 - Test alerts by generating load on servers

![real13](./images/real13.png)

![real14](./images/real14.png)

This is the final output of our monitoring project. The Prometheus alert HighCPUUsage is in Firing state, confirming that our entire monitoring stack — Node Exporter → Prometheus → Grafana — is working successfully. The alert was triggered when CPU usage exceeded 70% on the app server, validating our alerting configuration end to end.

## Conclusion

This project demonstrates how to implement real-time monitoring using Prometheus and Grafana on AWS EC2. It helps in tracking system performance and detecting issues early through alerts. The solution improves reliability and reduces downtime. It can be easily scaled for larger infrastructure environments.