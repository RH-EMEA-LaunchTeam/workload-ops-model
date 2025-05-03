---
author: ["ansible-ssa"]
title: "Minimal Viable Product (MVP) definitions"
description: "People, process and technology."
tags: ["mvp"]
---

# People

There are people who works with Ansible Automation Platform in a more dedicated fashion, but these people often also have "other jobs" which are not "automation platform engineer", "platform owner" or etc.

Starting things off, we do not yet require a dedicated platform owner or platform engineering team, but we should already start thinking about that.

Even if it's not considered a must to have dedicated staff, it's not uncommon that organizations have requirements for dedicated platform owners and engineers, etc.

# Process

We ensure processes relating to product management are in place, such as:

* Life Cycle Management
* Backup and Recovery
* Incident Management
* Upgrading

Processes related to development are commonly not yet standardized.

There is a basic onboarding process which commonly is completely or partially manual.

# Technology

Ansible Automation Platform infrastructure meets the basic requirements for security and availability.

Ansible Automation Platform features such as organizations, projects, inventories, credentials, secrets and authentication mappings are standardized or have good practices documented.

A good way to implement a soft standardization is to create a "demo organization" where you set things up as you prefer. People working in the platform can then view how things are setup there.

The development tool-chain standardization is limited to organizing or documenting where automation is put in your version control platform. As well, making git repositories readable for everyone, to ensure easy collaboration.
