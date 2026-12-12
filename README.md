# OmniSlate private AI — Tinfoil Container configuration

This repository describes the sealed service that processes OmniSlate **private projects**. It is public so that anyone can verify what that service is.

The service runs on [Tinfoil Containers](https://docs.tinfoil.sh/containers/overview): sealed hardware (confidential computing) whose memory cannot be read by Tinfoil, by the cloud host or by OmniSlate. Before a browser sends a private project's request, it checks a signed statement from the hardware that the running code matches the release recorded here, and it encrypts the request so that only that hardware can read it.

## Status

First release pending. The service image is still being built, so `tinfoil-config.yml` holds a placeholder digest and no release has been published. Nothing runs from this repository until the first tagged release.

## What this repository contains

- `tinfoil-config.yml`, which sets out:
  - the exact image build, pinned by its SHA-256 digest;
  - the machine size;
  - the only network destinations the service may contact;
  - the settings the service runs with;
  - the names (not the values) of the secrets it needs.
- The release workflows from Tinfoil's template. Each release is measured, signed and recorded in the public Sigstore transparency log.

## What it does not contain

OmniSlate's source code, the container image itself, any user's project, script or data, and any key or secret value.

## Verifying a release

Each tagged release corresponds to one measurement in the Sigstore transparency log. Tinfoil's SDKs and CLI check a running service against a release of this repository, for example:

```
tinfoil http get https://<service-host>/health -r brndblzr1/omnislate-private-ai-config@<version>
```

See Tinfoil's [verification documentation](https://docs.tinfoil.sh/verification/verification-in-tinfoil).
