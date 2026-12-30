# homelab

My home lab from 2022. All services ran as stacks on a Docker Swarm cluster behind one nginx reverse proxy.

| Folder | What it is |
| --- | --- |
| `reverse-proxy/` | nginx-proxy with an ACME companion for Let's Encrypt certificates; routes traffic to the other stacks |
| `jenkins/` | Jenkins server for CI/CD |
| `portfolio/` | Portfolio website: nginx image, Jenkins pipelines for staging and production, Terraform config for Yandex Cloud |
| `nextcloud/` | Nextcloud personal cloud storage with PostgreSQL, Redis and an nginx web container |

Each folder was a separate repository (`jenkins`, `reverse-proxy`, `portfolio`, `nextcloud`). On 2026-12-30 they were merged into this one with their full git history. Use `git log --follow <file>` to see a file's history from before the move.

This repository is archived and no longer maintained.
