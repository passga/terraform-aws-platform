# ADR 0001: Downstream Certificate Strategy

- Status: Accepted
- Date: 2026-05-26
- Related issues:
  - [#12](https://github.com/passga/terraform-aws-platform/issues/12)
  - [#16](https://github.com/passga/terraform-aws-platform/issues/16)

## Context

This repository exposes downstream applications through a delegated public DNS layer backed by Route53.

The validated platform flow is:

1. Rancher provisions a downstream RKE2 cluster on AWS.
2. Traefik is exposed through a `Service` of type `LoadBalancer`.
3. AWS provides a Network Load Balancer in front of Traefik.
4. `platform-public-dns-root` creates a delegated public hosted zone and application hostnames under that subdomain.
5. cert-manager in the downstream cluster issues certificates for application ingress resources.

Issue `#12` asks for the certificate strategy decision for application hostnames exposed through that delegated public DNS layer.

This ADR is an architecture decision record only. It does not implement wildcard TLS.

## Current Validated Model

The current validated and supported downstream TLS model in this repository is:

- one hostname per downstream application
- one ingress per application hostname
- one TLS secret per application hostname
- one certificate per application hostname
- Let’s Encrypt ACME `http01` validation through Traefik

This remains the supported path today because it matches the implemented and validated downstream issuance flow.

## Option A: Per-Hostname Certificates

Each downstream application receives its own certificate for its own public hostname, for example:

- `argocd-dev.apps.example.test`
- `grafana-dev.apps.example.test`

### Pros

- matches the current validated implementation exactly
- works with the current downstream issuer design based on ACME `http01`
- keeps TLS ownership explicit at the application ingress level
- limits issuance or renewal failures to the affected application hostname
- avoids introducing shared wildcard secret lifecycle concerns

### Cons

- certificate and secret count grows as more downstream applications are added
- ingress and certificate handling remain repetitive for a multi-application platform
- it is workable today, but it is not the cleanest long-term model for a larger shared delegated subdomain

## Option B: Wildcard Certificate

A single wildcard certificate would cover application hostnames under the delegated public subdomain, for example:

- `*.apps.example.test`

### Pros

- aligns better with a realistic multi-application platform hosted under one delegated public subdomain
- allows multiple downstream application hostnames to reuse one shared certificate
- reduces duplicate certificate issuance as more downstream applications are added
- can simplify downstream ingress patterns once the shared secret model is designed and validated

### Cons

- not supported by the current validated `http01` issuance path
- requires a future DNS-01-based ACME design for wildcard issuance
- requires Route53 automation and scoped permissions for cert-manager
- requires an explicit decision on where the shared wildcard secret lives and how application ingresses reference it
- increases blast radius if the shared certificate or shared secret handling is misconfigured

## Decision

The repository should distinguish clearly between the supported model now and the preferred strategic target.

Supported and validated now:

- per-hostname certificates remain the current supported implementation
- that remains true because the repository currently implements and validates the downstream `http01` flow through Traefik

Preferred long-term target:

- wildcard certificate coverage for the delegated public subdomain is the preferred evolution path for this repository
- that is the better strategic direction for a realistic multi-application platform because it scales more cleanly than one certificate per application hostname

This ADR therefore recommends wildcard as the target certificate strategy, while keeping per-hostname certificates as the only supported implementation until issue `#16` is designed and implemented.

## Consequences

Short term:

- future downstream applications should continue to use one hostname and one certificate per application
- repository documentation should continue to describe the per-hostname model as the validated and supported path
- no Terraform or Kubernetes implementation changes are required as part of issue `#12`

Strategic direction:

- future certificate design work should optimize toward a wildcard model for the delegated public subdomain
- wildcard should not be described as supported until the required DNS-01, Route53, permission, and shared-secret design work is completed

## Follow-Up Work

Wildcard implementation is explicitly deferred to issue `#16`:

- [#16 Add wildcard TLS support for downstream applications under the delegated public subdomain](https://github.com/passga/terraform-aws-platform/issues/16)

That follow-up should cover at least:

- selecting the wildcard scope for the delegated public subdomain
- defining the DNS-01 ACME challenge flow required for wildcard issuance
- defining how Route53 automation is integrated with cert-manager
- defining least-privilege Route53 permissions for certificate issuance and renewal
- deciding where the shared wildcard TLS secret should live
- defining how downstream application ingresses should reference the shared wildcard secret
- documenting renewal, operator workflow, and any migration path from per-hostname certificates
