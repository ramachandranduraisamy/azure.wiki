# Azure Monitor

* Collect, analyse and act on telemetry data and log from your Azure and on-premises environments

* Store and analyse all telemetry date in a centralised store.

* Help one to understand how applications perform and pro-actively identify issues affecting them.

## How to Use?

* Detect and diagnose application  and dependencies with Application Insights

* Capture and correlate infrastructure problems with Azure Monitor for VMs and Monitor for Containers

* Drill into your monitoring data using Log Analytics

* Create and Manage (smart) alerts based on Metrics and (automated) actions

* Automate the elasticity and scale using Metrics

* User Azure Monitor - Visualization tools to visualize and analyse telemetry and logs

* Add Agent to VMs and Containers to extend the data collection

* Enable App Insights for App Service and VM Scale sets to collect detailed information like page views, requests, exceptions, etc.


## Types of Stores

### Metrics 

* Numerical values of different aspect of a system e.g response time, CPU load, memory usage, etc.

### Logs

* Data with different set of properties like errors, traces, audit logs etc.

## Sources of Metrics and Log Data

### Application monitoring data 

* Your application metrics and log

### Guest OS Monitoring Data 

* CPU usage, memory, etc

### Azure resource monitoring data 

* metrics and logs of cosmos, storage, queues etc.

### Subscription monitoring data 

* cost to date, service health etc.

### Azure Tenant

* Data about the operations of tenant level services, such as Azure AD

### Custom Services

## What can you do with Monitor data?

### Insights

* Application Insights
* Container Insights
* VM insights
* Monitoring Solutions Insights

### Visualize

* Dashboards
* Views
* Power BI
* Workbooks

### Analyse

* Metric Analytics
* Log Analytics

### Respond

* Alerts
* Auto Scale

### Integrate

* Logic Apps
* Export APIs


## Activity Logs

* As soon as a resource is created, Monitor starts collecting Activity Logs for resources



# Microsoft Azure Developer: Monitoring Performance 

by Fabien Ruffin

https://app.pluralsight.com/library/courses/microsoft-azure-performance-monitoring/recommended-courses


## Topics

Exploring resource metrics
Configuring Alerts
Monitoring performance metrics
Viewing application dependencies


# Tools and services

## Tools to Analyse and View Monitoring Data

### Metric Explorer 

* allows us to create interactive charts of one or more metrics

### Log Analytics

* provides rich query language to analyse log data

## Following Azure monitoring Services provides us insight of applications and resources using the monitoring data

# Insights

## Services available to Analyse Monitoring Data

### Application Insights  

* service for monitoring web applications like availability, performance, usage etc

### Azure Monitor for container services

* Azure monitor for container services - helps us monitor application running in container instances and analyse its metrics and logs

### Azure Monitor for VMs

* Provides insights into the application running in VM, its OS, etc.

# Visualization

## Azure Dashboard 

* You can create your own dashboard with metrics and logs
* Show Health and Performance Metrics(graphs)
* Show Activity Log(tables), 
* Show Usage Charts 
* Show Output of a Query from Log Analytics

## Custom Views to show Log Analytics Data

* Used to Visualize log records - summarize Log Analytics Data
* Custom views can be added to dashboard

## Power BI

* It is a data analytics tool
* Power BI can be used to analyse Azure Monitor data

## Workbooks

# Respond

## Alerts

* setup Alerts to notify potential issues with application and infrastructure
* Send an Email or Text message to one or a group of people
* Alert can also trigger a web-hook


## Auto Scale

* You can setup Auto Scale based on Metrics

# Integrate

## You can integration with other system and build custom solution with azure monitor data

## Event Hubs 

* you can stream your monitoring data to a analytics tool

## Logs Apps

* Integrate with logic app to transform your log data before using it with a analytics tool


# Azure Monitor 

##  Activity Log 

* List of events representing activities in a SUBSCRIPTION like Resource Creation, Resource State Change like stopped to started, Critical errors 


## Alerts

## Metrics (Explorer)

* First step to view a metric is to choose a resource. To Choose a resource, you have to filter from Subscription, Resource Group and Resource Types and then Metric Namespace, Metric and finally Aggregation

* You can add more than one metric to a graph

* You can also More than One Graph/Chart to the metrics page

* You can add filter to graph for example filter out a instances of website you are not interested

* You can change type of graph - Area, Bar, Scatter  or Line

* You can Change to duration of Graph - default is 24 hours with 15 minutes interval

* You can access the metrics EITHER in the Monitor Metrics OR the Resource(in Resource Blade) Metrics. 

* Every Resource has a Monitoring Section in addition to Monitor

* Metrics for the Graph on the Resource blade comes from Azure Monitor


# Monitoring VMs

* Metrics on the VM has limited access to metrics. It only shows physical machine specific metrics that includes CPU Usage Metrics, Disk Usage Metrics and Network Metrics.

* It doesn't show metrics about what is happening inside of a machine.

* To gather additional metrics, one SHOULD install an agent

* Agent can be installed during VM Creation or later

* To Install/Enable Metrics/Diagnostics Agent, Click Diagnostics Settings and ENABLE 'guest-level monitoring'

* Installing Diagnostics Agent adds one more 'Guest' Namespace t Metric Namespace and related counters


# Diagnostics Settings 

* has Performance Counters, Logs, Crash Dumps, Sinks and Agent metrics

## Performance Counters

* has Basic and Custom Metrics

## Logs 

* has options to configure a storage account to export windows log events

## Crash Dumps

* has options to setup storage account to store memory dumps

## Sinks

* has options to setup Other service (like App Insight) to send metrics from the Agent


## Agent

* has storage acccount setup for the agent to send data to.

* Agent also has option to setup Disk Quote, Log Levels

* Agent also has an OPTION to remove Agent from the VM
