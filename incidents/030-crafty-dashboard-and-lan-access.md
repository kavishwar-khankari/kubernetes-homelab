# Incident 030: Crafty dashboard and Minecraft LAN access failed

**Date:** 2026-12-11  
**Severity:** Medium

## Symptoms

After scaling Crafty back up, Argo CD reported the app healthy. The saved Minecraft server started and responded over Tailscale, but the dashboard returned HTTP 404 and the LAN endpoint refused connections.

## Affected

- Crafty dashboard at `crafty.techtronics.top` on `nginx-private`.
- Minecraft Java LAN endpoint at `192.168.0.41:25565`.

## Root Cause

- The private ingress controller rejected Crafty's `upstream-hash-by` annotation under its `Medium` annotation risk policy, leaving the hostname out of the generated NGINX configuration.
- The LAN Service targeted pod port `25565`. The Minecraft server that Crafty started listens on `25566`, which is also the backend used by Tailscale Serve.

## Fix Steps

1. Removed the unused hash annotation from the single-backend Crafty ingress. After the controller reloaded, the private URL returned the Crafty login page.
2. Changed `minecraft-lan` to target `25566`, keeping client port `25565`. After the EndpointSlice updated, connections succeeded through the MetalLB address.

## Prevention

- Check the ingress controller's annotation policy before adding annotations.
- When changing the port of the Crafty-managed server, verify both `minecraft-lan` and Tailscale Serve still forward to that port. Test the Minecraft server-list response from both networks.
