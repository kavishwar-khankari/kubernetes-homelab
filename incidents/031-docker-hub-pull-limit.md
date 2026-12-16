# Incident 031: Docker Hub rate limit during app upgrades

**Date:** 2026-12-17 (IST)  
**Severity:** High

## Symptoms

Argo CD synced `8d5235e`, but seven rollouts stalled in `ErrImagePull` or `ImagePullBackOff`. Kubernetes events on all three nodes showed HTTP 429 from `registry-1.docker.io` with an explicit unauthenticated pull limit message.

## Affected

Apprise, Dashy, ntfy, Rclone and Stirling PDF returned HTTP 503 after their `Recreate` deployments stopped the old pods. Homepage and OpenSpeedTest retained their old replicas while the new pods waited for images.

## Root Cause

Docker Hub's anonymous pull quota was exhausted. The Stirling PDF registry also used Docker Hub for the failed pull. Verifying a manifest before rollout did not guarantee enough quota for the nodes to fetch it again.

## Fix Steps

1. Matched the seven image index digests against `mirror.gcr.io`.
2. Changed only the registry for those images in `ca77d74`, including Apprise's init container and ntfy bridge. Argo CD reconciled the updated pod templates.
3. Verified all seven apps were synced and healthy, matched their running digests to the release pins, and confirmed the five affected endpoints returned HTTP 200.

## Prevention

Use authenticated pulls or a pull-through cache for Docker Hub. Limit repeated registry lookups during audits and stage single-replica upgrades in small batches. Check actual image IDs and readiness after sync. Google’s mirror can evict images; verify availability before future rollouts.
