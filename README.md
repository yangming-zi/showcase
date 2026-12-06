# Vanluo Manufacturing System

Internal operating system for a precision valve and fluid-equipment factory.
This repository is a public overview only. The source code, production database,
and business records stay in a private system.

Recent screens and workflow changes on this system were built with Grok.

## What it runs

One plant uses it every day to move a valve order from sale to shipment:

- Production: work orders, process cards, daily reports, and machine status
- Planning: bills of material, purchasing, in-house jobs, and outside processing
- Warehouse and finance: inbound, outbound, and inventory ledgers
- Quality: first-article standards and in-process checks
- People: employee records, approvals, and payroll support
- Delivery analytics: role load, machine yield, supplier performance,
  and pass rate by material and process step

The interface is server-rendered HTML. Planners edit rows in place.
Entering a work-order number fills the part name, specification, and quantity.

## Stack

Python, Flask, PostgreSQL 16, Docker Compose, and Jinja2.
The app, database, and HTTPS proxy run as three containers on the factory network.

## Screens

Names, job numbers, and document numbers are not shown.

![Pass rate by valve material and process step](docs/process-yield.png)

![Role load and first-pass yield](docs/role-metrics.png)

![Factory metric dictionary](docs/metric-dictionary.png)

## What this page does not include

No application source, no database dump, no customer names, no order numbers,
and no employee records.
