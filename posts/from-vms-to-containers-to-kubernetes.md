---
title: "\"It Works on My Machine\": Why We Need Containers, and Where Kubernetes Fits"
slug: from-vms-to-containers-to-kubernetes
date: 2026-12-01
description: "The journey from VMs to containers to Kubernetes: why apps break between machines, how containers fix it, and why we still need an orchestrator to keep them running."
tags: ["Docker", "Kubernetes", "Containers", "DevOps"]
cover: "https://raw.githubusercontent.com/Vishal287/blog-posts/main/images/from-vms-to-containers-to-kubernetes-cover.png"
draft: false
---

A feature works perfectly on your laptop. Your teammate runs the same code and it breaks. You fix it together, deploy to production, and it breaks again.

A few years ago, this was normal. Building software was hard, and deploying it was even harder. Most of the pain came from one thing: **compatibility issues** between the machines we developed on and the VMs we deployed to.

This post covers how we got from VMs to containers to Kubernetes, and why each step was needed.

## Why were VM deployments so difficult?

Deploying to a VM isn't wrong in itself. But it's a delicate process, and when something goes wrong, the cause is hard to find and fix.

Two developers are working on the same project:

1. **Developer A uses Windows.** They install the runtime and dependencies for Windows, build a feature, and test it. It works fine.
2. **Developer B uses a Mac.** They install everything for macOS, start the application, and Developer A's feature fails.

The two operating systems differ in file paths, filesystem rules and dependency versions.

Let's say they fix it somehow and the feature is ready to deploy. But the production server runs Linux, so the environment changes again, and the feature breaks in production. A common cause: the code imports `./User`, but the file is named `user.js`. Windows and macOS ignore filename case by default, so it works on both laptops. Linux doesn't.

For a big project, like a financial, accounting or banking service, that's a serious problem. The application isn't reliable anymore. And debugging in production is risky, so the developers have to set up Linux on their own machines just to reproduce the issue.

## Doesn't using Linux everywhere fix it?

Not really. Suppose both developers switch to Linux, fix the bug and deploy again. The same thing can still happen, because their OS versions, installed packages and hardware may still differ from each other and from the server.

## Containers: ship the environment with the app

**Containerization** solves this problem. In real life, a container holds things so they're easy to move and manage. In software, it's the same idea. A container packages your application together with all the dependencies, packages and configuration it needs to run.

Now the application doesn't depend on each developer's OS. It runs inside its own isolated environment, on top of a container runtime. That changes a lot:

- **Everyone runs the same environment.** Windows, Mac or Linux, the app sees the same setup.
- **Fixes carry over.** When one developer fixes an environment issue in the container, the others won't hit that same issue again.
- **Production matches development.** We don't deploy the raw application anymore. We deploy the container, so deployment and debugging become much easier.

Containers don't remove every difference. Environment variables, CPU architecture and real production data can still cause bugs. But the classic "it works on my machine" problem mostly goes away.

## Why teams moved to containers

**They're easier to manage and scale.** A new VM takes minutes to boot and carries a full operating system. A new container starts in seconds and carries only what the app needs.

**They let many apps share one machine.** Say one application needs an old version of a library and another needs the latest one. With VMs, you'd often run a separate VM for each, which needs powerful servers, virtualization and a lot of money. With containers, each app carries its own dependencies, so both can run side by side on the same host.

There's one catch. Containers share the host's kernel, so Linux containers need a Linux host and Windows containers need a Windows host. On Windows and Mac, Docker Desktop handles this by running a small Linux VM in the background.

If you remember one line from this section, make it this one:

> **VMs isolate operating systems. Containers isolate processes.**

## Docker, containerd and OCI

Docker is the most popular container tool because it's easy to use and has a huge community. But Docker isn't the only option. There are several container runtimes, and Kubernetes itself usually uses one called **containerd**. Docker uses containerd under the hood too.

An image built with Docker can run on a completely different runtime because of the **OCI (Open Container Initiative)**, which defines standard formats for container images and runtimes, so tools that follow it can work with each other.

## If Docker solved the VM problem, why do we need Kubernetes?

Moving from VMs to containers changed *how* we deploy. But some old problems were still there.

On a VM, I'd use a process manager like **pm2**. It watches my Node.js process, and if the process stops, pm2 restarts it so the server stays available.

Containers need the same care. When a container stops or becomes unhealthy, something has to bring it back. You could put pm2 inside the container, but containers are meant to be small and run one main process. Adding a process manager makes them bigger and harder to manage.

Docker already handles the simple case. If you start a container with a restart policy, Docker restarts it whenever the process exits:

```bash
docker run -d --restart=unless-stopped my-api
```

That only works on one machine, though. Docker won't restart a container that is still running but unhealthy. It won't move your app to another server if this one goes down, and it won't add containers when traffic grows. Once you run many containers across several machines, you need something that manages all of them together.

This is where **Kubernetes (K8s)** comes in. It's a **container orchestrator**, with built-in components made for exactly these cases:

- **Self-healing:** it keeps watching your containers. If one crashes or becomes unhealthy, Kubernetes restarts or replaces it automatically.
- **Scaling:** it can scale your containers up or down based on load.
- **High availability:** it spreads your app across machines, so one failure doesn't take everything down.

Kubernetes isn't the only orchestrator. Docker Swarm is another option, for example. But Kubernetes has become the standard.

## From VMs to a scalable system

1. **VMs** gave us isolated servers, but every environment was a little different.
2. **Containers** packaged the app with its environment, so it runs the same everywhere.
3. **Kubernetes** keeps those containers healthy and scales them, so the whole system stays available.

If you're still deploying straight to VMs, try containerizing one small project first. Once you're running more than a few containers, that's the time to look at Kubernetes.

Have you faced a nasty "it works on my machine" bug? Or are you in the middle of moving to Kubernetes?
