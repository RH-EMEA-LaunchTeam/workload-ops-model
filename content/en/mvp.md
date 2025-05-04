---
author: ["ansible-ssa"]
title: "Minimal Visable Product definitions"
description: "People, process and technology."
tags: ["mvp"]
---

# Introduction
The MVP version of a platform definition is a common good practice starting point, which we can build on, as adoption scales. We are weighing things such as ease-of-adoption and standardization against effort to implement. This is as hands-on experience of the platform is a paramount component of successful adoption. Instead of creating a so-called “big bang release”, which requires significant investments in regards to effort and people, we ensure we have just enough platform features to start getting experience with automating real life use-cases.

# Overview
![Overview](images/aap-operational-model.jpg)

# People
* We do not yet require a dedicated platform owner or platform engineering team, but should already start thinking about that.

# Process
* We ensure processes relating to product management such as Life Cycle Management, Backup and Recovery, Incident Management, Upgrades are in place. Development processes do not yet have to be defined.
* There is a basic onboarding process which commonly is completely or partially manual.

# Technology
* Ansible Automation Platform infrastructure meets the basic requirements for security and availability.
* Ansible Automation Platform features such as organizations, projects, inventories, credentials, secrets and authentication mappings are standardized.
* The development tool-chain standardization is limited making git repositories readable for everyone, to ensure easy collaboration,  and does not include further standardization. 

# Service management
* We have a Service Level Agreement and an Operational Level Agreement in place.

