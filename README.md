# homelab

I was running a bunch of different services w/ proxmox for my homelab on a minipc. It started to get a little annoying to have to do the same setup for each little lxc service, bootstrap debian, setup sync scripts for the app, etc.

The tech stack is:
1. Proxmox VE 9 running a node on a Beelink MiniPC
    1. k8scontrolplane0: Virtual machine running Talos linux 2CPU 4gb RAM
    1. node0: Virtual machine running Talos linux 4CPU 8gb RAM
1. Flux/Kustomize for managing the k8s installation and services
1. GitHub for packages and outside-of-flux automation
1. Tailscale + their k8s operator for any connectivity, the only thing exposed publicly is the OTEL collector endpoint via [Tailscale funnel](https://tailscale.com/docs/features/tailscale-funnel) so I can get traces from unauthenticated (to tailscale) places.

I'm running things like:
1. A [soil monitor](https://github.com/brooksmtownsend/soil-monitor) for my plants
1. A Hermes agent, primarily for the gateway, may extend beyond that later.
1. An OTEL collector and Jaeger dashboard

