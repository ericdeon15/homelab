# Homelab

I started this homelab to gain hands-on experience administering a Linux server and running services outside of a local development environment. The initial goal is to host a private Jellyfin media server for my family, while using the system as a safe environment to get more familiar with Docker, networking, storage, security, backups, monitoring, and infrastructure automation. These are things I have had previous experience with through coursework and other personal projects, but my hope is that an environment such as a self-hosted server will give me more practical and fun experience. Over time, I plan to expand the lab with additional self-hosted services and explore tools such as Kubernetes, Grafana, and GitOps.

This repository serves as the source for all of the configurations of my Docker container services, notes documenting my process, and any additional information or scripts pertaining to my homelab setup.

## Hardware

I am currently running a single `HP Elitedesk 800 G4 SFF` with an `Intel i-5 8500` CPU, `256GB NVMe` storage, and `8GB RAM`.

## OS

I am running `Ubuntu 26.04 LTS` on bare metal.

## Services

Currently, the services I hav running are:

- `Jellyfin`: 10.x
    - Open-source media streaming system for self-hosted media
