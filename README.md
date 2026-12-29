# Proposal for a managed FossID and Syft CLI

**Pilot a command-line tool for one software release.** For teams that scan occasionally or work on isolated PCs, a local tool can standardize release scans without requiring a GitHub repository or a dedicated CI runner.

## Release workflow

1. **Confirm the release.** An engineer runs the proposed `release-scan` command from an IDE or terminal, selects an authorized project and enters the version. The tool previews the files, destination and generated scan names.
2. **Scan the approved inputs.** The tool sends the source package to [FossID Workbench](https://github.com/fossid-ab/workbench-agent-ce/wiki/scan) with the approved scan settings. It runs [Syft](https://oss.anchore.com/docs/reference/syft/cli/) on the release files or on a reference PC running the golden image. The image stays on that PC.
3. **Verify both scans.** The tool [imports the CycloneDX software bill of materials (SBOM)](https://github.com/fossid-ab/workbench-agent-ce/wiki/import-sbom) as a separate scan, records the release and image revisions, and links engineers to unresolved findings.

## Why start with a local tool

| Consideration | Managed CLI | GitHub Actions |
| --- | --- | --- |
| Security | Uses individual permissions and avoids sending scan output through CI logs or artifacts. IT must secure each workstation. | Can also keep images local, but requires controls for [runner access](https://docs.github.com/en/actions/reference/security/secure-use), secrets, logs and artifacts. |
| Setup | IT distributes one package. Engineers initiate scans wherever the release files reside. | Teams configure workflows, runner access and network connectivity. Automated checks can prevent missed scans. |

A future pipeline can call the same CLI when release volume or policy warrants automatic checks.

## Updates and enforcement

- **Security publishes** signed settings for naming, project selection and scanning. Before each scan, the CLI retrieves updates from an approved internal location and verifies the [signature, version and expiration](https://theupdateframework.io/docs/metadata/) before applying them.
- **IT deploys** signed replacements as required updates through device management, such as [Intune on Windows](https://learn.microsoft.com/en-us/intune/app-management/deployment/configure-win32-supersedence). Isolated PCs receive a verified offline bundle.
- **The CLI blocks** submission if its version is below the approved minimum or it cannot verify current policy. Direct Workbench uploads could bypass that check. For mandatory enforcement, restrict uploads to a service that independently validates scan evidence against current policy.

## Pilot decision

Expand only after matching manual results, retrying a failed import without duplicates and demonstrating that a required patch restores a blocked submission. Compare hands-on effort with the current process.
