<!--
Copy this file to member-proposals/{your-github-username}.md and fill it in.
This is YOUR proposal — the relative-project you built in Chapter 2.
Sections 1-3 (Gist/Story/Why) due Chapter 2. Sections 4-6 due Chapter 3.
-->

# AutoNetX — Proposal by @royallyre7

## Gist
It is GUI base customize Network automation tool

## Story
There are many powerful engines in the network world today—Ansible for automation, NetBox for inventory, Batfish for validation, monitoring platforms for visibility, and Git for change control. But they all live in separate silos, and engineers are forced to glue them together with ad‑hoc scripts and manual processes.

**AutoNetX** aims to combine these engines into a single, compact, and powerful network automation platform. It provides a unified place where device inventory, configuration backup, safe config push, software upgrades, traffic analysis, and AI‑assisted troubleshooting all work together through a consistent CI/CD‑style workflow.

Instead of “just running playbooks”, AutoNetX treats the network as code: every change is versioned, validated, approved, and observable—so engineers gain speed _and_ confidence at the same time.

## Why
AutoNetX exists because modern network operations rely on too many disconnected tools—Ansible for automation, NetBox for inventory, Git for change tracking, Batfish for validation, and various monitoring systems—forcing engineers to manually stitch workflows together and increasing the risk of human error. AutoNetX unifies these engines into a single intelligent automation platform that performs automatic pre‑checks, post‑checks, impact analysis, and safe config deployment, while AI assists with natural‑language task creation and root‑cause analysis. By standardizing workflows, validating every change before execution, and automating repetitive tasks like backups, upgrades, and troubleshooting, AutoNetX reduces outages, prevents mistakes, and dramatically increases engineer productivity

## Why Not
--

## Tech Spec
### Full system architecture
#### 1. High‑level view
                          +---------------------------+
                          |         Frontend          |
                          |     React / Next.js UI    |
                          |  - Dashboards             |
                          |  - Pipelines & Jobs       |
                          |  - Change Requests        |
                          +-------------+-------------+
                                        |
                                        | REST / WebSocket
                                        v
+-----------------------------------------------------------------------+
|                           Backend (API)                               |
|                              FastAPI                                  |
|                                                                       |
|   +---------------------------------------------------------------+   |
|   |                    Core Backend Services                      |   |
|   |  - Auth & RBAC                                                |   |
|   |  - Projects / Pipelines / Jobs                                |   |
|   |  - Device & Inventory Sync (NetBox)                           |   |
|   |  - Config Backup & History (Git)                              |   |
|   |  - Change Requests & Approvals                                |   |
|   |  - AI Assistant (NLP, RCA)                                    |   |
|   +-------------+---------------------------+---------------------+   |
|                 |                           |                         |
|                 |                           |                         |
|      +----------v----------+      +----------v----------+             |
|      |   Task / Job Queue  |      |    Webhook Engine   |             |
|      |    (Celery / RQ)    |      | (GitHub, Monitors)  |             |
|      +----------+----------+      +----------+----------+             |
+-----------------+----------------------------+-------------------------+
                  |                            |
                  v                            v
        +-----------------------+     +-----------------------+
        |   Automation Workers  |     |     Event Triggers    |
        | (Docker containers    |     |   (alerts, PRs, etc.) |
        |   running Ansible)    |     +-----------------------+
        +-----------+-----------+
                    |
                    v
        +-------------------------------+
        |   Network Devices / Fabric    |
        | (routers, switches, firewalls)|
        +-------------------------------+

#### 2. Core components and responsibilities

Frontend (React / Next.js)

    Dashboards: device status, jobs, pipelines, change history.

    Pipelines UI: create/edit pipelines (backup, push, upgrade, validate).

    Change Requests: submit, review, approve, execute.

    Natural Language Automation: text box → “Upgrade all access switches in Site A”.

Backend API (FastAPI)

    Auth & RBAC: users, roles (admin, operator, auditor).

    Pipelines & Jobs: create, schedule, run, track status.

    Inventory Sync: pull devices, sites, interfaces from NetBox.

    Config Backup & History: trigger Ansible jobs, commit configs to GitHub.

    Change Impact Analysis: call Batfish with proposed config.

    AI Layer Integration:

        Natural language → pipeline definition.

        Root cause analysis from logs, metrics, diffs.

    Approval Workflow:

        Pending → approved → executed → logged.

Task / Job Queue (Celery / RQ)

    Runs long‑lived operations:

        Config backup

        Config push

        Software upgrade workflows

        Batfish validations

    Ensures retries, timeouts, and parallelism.

Automation Engine (Ansible)

    Playbooks / Roles for:

        Backup configs

        Push configs (with pre/post checks)

        Software upgrade (image copy, install, reload, verify)

        Port‑mapping discovery (LLDP/CDP)

        Traffic‑block checks (ACLs, routes, interfaces)

    Uses NetBox as dynamic inventory.

    Uses GitHub repo for templates and desired state.

Inventory (NetBox)

    Source of truth for:

        Devices, sites, racks, interfaces

        IP addresses, VLANs, VRFs

        Custom fields (e.g., upgrade group, maintenance window)

    Synced regularly by backend.

Database (PostgreSQL)

    Stores:

        Users, roles, sessions

        Pipelines, jobs, job logs

        Change requests, approvals

        AI analysis summaries

        Mappings to Git commits and NetBox objects.

GitOps (GitHub)

    Holds:

        Ansible playbooks, roles, inventories

        Jinja templates

        Desired‑state configs

    Every change → Pull Request → CI → merge → AutoNetX pipeline.

AI Layer (OpenAI / Claude)

    Natural Language Automation:

        Input: “Backup all core routers tonight at 1 AM.”

        Output: pipeline spec (targets, tasks, schedule).

    AI Root Cause Analysis:

        Input: logs, interface stats, config diffs, traceroute, Batfish results.

        Output: probable cause + suggested actions.

Network Validation (Batfish)

    Pre‑change:

        Simulate reachability, ACL impact, routing changes.

    Post‑change:

        Confirm policies still hold (e.g., “DB not reachable from internet”).

Containerization (Docker)

    Each component runs as a service:

        frontend (Next.js)

        api (FastAPI)

        worker (Ansible + Celery)

        db (PostgreSQL)

        netbox

        batfish