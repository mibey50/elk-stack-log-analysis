# ELK Stack Log Analysis

[![Technology](https://img.shields.io/badge/Technology-ELK%20Stack-005571?logo=elastic&logoColor=white)](https://www.elastic.co/)
[![Platform](https://img.shields.io/badge/Platform-Linux-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Focus](https://img.shields.io/badge/Focus-Centralized%20Logging-4E9A06)](#learning-coverage)
[![Status](https://img.shields.io/badge/Status-Hands--On%20Lab-blue)](#project-status)

A structured hands-on project demonstrating centralized log ingestion, parsing, analysis, search, and visualization using the Elasticsearch, Logstash, and Kibana (ELK) Stack.

## Overview

This repository documents an ELK Stack monitoring lab used to collect and process log data from Linux systems, transform it into searchable records, and present operational insights through Kibana dashboards.

The project focuses on the complete log-analysis workflow: source log collection, ingestion pipelines, parsing and field extraction, indexed search, filtering, and dashboard visualization.

## Learning Coverage

| Area | Topics and skills studied |
|---|---|
| **Log ingestion** | Collecting system and application logs into a centralized processing pipeline |
| **Logstash pipelines** | Defining inputs, filters, and outputs for structured log processing |
| **Elasticsearch** | Indexing, storing, searching, aggregating, and managing analyzed log data |
| **Kibana** | Creating searches, visualizations, dashboards, and operational views |
| **Data parsing** | Extracting fields, normalizing values, and improving log readability |
| **Linux administration** | Installing, configuring, and troubleshooting services in an Ubuntu environment |
| **Troubleshooting** | Diagnosing ingestion failures, parsing issues, and service connectivity |

## Architecture

```text
Linux Log Sources
        |
        v
Logstash Input and Filter Pipeline
        |
        v
Elasticsearch Indexes
        |
        v
Kibana Dashboards and Searches
```

## Core Concepts

### Centralized logging

- Collect logs from multiple sources into a single searchable platform.
- Separate raw log collection from indexed, structured log analysis.
- Use time-based indexing to support investigation and historical review.

### Log processing

- Configure Logstash inputs for log sources.
- Apply filters to parse, normalize, enrich, and structure event data.
- Send processed documents to Elasticsearch indexes.

### Search and visualization

- Query indexed documents using Elasticsearch and Kibana.
- Filter events by fields, time ranges, severity, host, or application.
- Build visualizations that expose trends and anomalous activity.

## Practical Workflow

1. Install and configure Elasticsearch, Logstash, and Kibana on Ubuntu Linux.
2. Identify relevant system and application log sources.
3. Create a Logstash pipeline with appropriate input, filter, and output stages.
4. Generate or collect representative log events.
5. Verify ingestion and document structure in Elasticsearch.
6. Create searches and visualizations in Kibana.
7. Build a dashboard and troubleshoot pipeline or connectivity issues.

## Key Operations

- Deploy and start the ELK Stack services.
- Configure Logstash input and filter plugins.
- Send parsed events to Elasticsearch indexes.
- Verify indexed records and field mappings.
- Search and filter log data in Kibana.
- Create dashboards for log trends and operational visibility.
- Diagnose broken pipelines and data quality problems.

## Technologies

- Elasticsearch
- Logstash
- Kibana
- Ubuntu Linux
- Linux system and application logs
- JSON and structured event data
- Grok and Logstash filters

## Learning Goals

- Understand the components of a centralized logging architecture.
- Build repeatable log ingestion and parsing pipelines.
- Improve raw log data through parsing and field normalization.
- Perform efficient searches across indexed log events.
- Create dashboards that communicate system and application trends.
- Develop practical Linux troubleshooting and monitoring skills.

## Project Status

This repository represents a hands-on learning project and lab environment. Configuration details may be extended over time to include additional log sources, parsers, dashboards, and security-focused detections.

## Repository Purpose

This repository provides a professional reference for centralized logging and ELK Stack fundamentals. It documents the environment, architecture, workflow, and practical skills developed while building a log-analysis lab.
