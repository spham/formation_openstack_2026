<!-- OPENSPEC:START -->
# OpenSpec Instructions

These instructions are for AI assistants working in this project.

Always open `@/openspec/AGENTS.md` when the request:
- Mentions planning or proposals (words like proposal, spec, change, plan)
- Introduces new capabilities, breaking changes, architecture shifts, or big performance/security work
- Sounds ambiguous and you need the authoritative spec before coding

Use `@/openspec/AGENTS.md` to learn:
- How to create and apply change proposals
- Spec format and conventions
- Project structure and guidelines

Keep this managed block so 'openspec update' can refresh the instructions.

<!-- OPENSPEC:END -->

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Obsidian vault containing a comprehensive French-language learning curriculum for OpenStack deployment and operations. Target deployment: Hetzner dedicated servers using Kolla-Ansible, with Terraform/Ansible for IaC.

## Structure

```
openstack-roadmap.md              # Main entry point - learning phases and progression
openstack-learning/
├── 00-prerequis/                 # Hetzner setup, networking, OS prep
├── 01-concepts/                  # OpenStack architecture and core services
├── 02-deploiement/               # Kolla-Ansible deployment
├── 03-utilisation/               # CLI, API, SDK usage
├── 04-terraform/                 # Terraform provider and modules
├── 05-provisioning/              # Ansible, Packer, Kubernetes
├── 06-maintenance/               # Monitoring, backup, troubleshooting
└── 99-ressources/                # Documentation links, glossary, FAQ
```

## Content Conventions

- **Language**: All content is in French
- **Links**: Uses Obsidian wiki-link format `[[folder/filename]]`
- **Cross-references**: Each module links to previous/next files and related topics
- **Structure per file**: Introduction, learning points, code examples, Mermaid diagrams, common errors table, resources

## Key Topics

- **Kolla-Ansible**: Containerized OpenStack deployment (Phase 2)
- **Core Services**: Keystone, Nova, Neutron, Glance, Cinder, Horizon (Phase 1)
- **Terraform**: OpenStack provider, modules, GitLab CI integration (Phase 4)
- **Ansible**: openstack.cloud collection, dynamic inventory (Phase 5)
- **Kubernetes**: Kubespray deployment on OpenStack (Phase 5)

## Target Environment

- Hetzner servers: AX41 (dev), AX52 (light prod), AX102 (prod)
- OpenStack version: 2025.1 Epoxy or 2025.2 Flamingo
- All-in-one deployment with optional multi-node expansion
