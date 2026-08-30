# Implementation Plan

## Phase 1 — Foundation
- Deploy Windows Server 2022 and Windows 11 VMs.
- Configure static IP addresses.
- Configure the Proxmox virtual network.
- Establish basic connectivity.

## Phase 2 — Active Directory
- Install AD DS.
- Create the `mylab.local` domain.
- Configure DNS.
- Create OUs for CyberSec, IT, HR, and Finance.
- Create users and security groups.

## Phase 3 — Endpoint Integration
- Join Windows 11 to the domain.
- Validate domain authentication.
- Verify standard-user and administrator separation.
- Test DNS and domain discovery.

## Phase 4 — Domain Controller Redundancy
- Deploy DC02 with a unique hostname and IP.
- Add DC02 as a domain controller to the existing domain.
- Configure DNS and Global Catalog.
- Test AD replication using `repadmin`.
- Test DNS health using `dcdiag`.

## Phase 5 — Centralized Policy
- Design GPO structure.
- Apply security baselines.
- Configure endpoint firewall and auditing.
- Apply least-privilege controls.

## Phase 6 — Application Control
- Evaluate Software Restriction Policies versus AppLocker.
- Implement application control using the selected architecture.
- Test trusted and unauthorized applications.

## Phase 7 — Software Deployment
- Create a secured software repository.
- Deploy approved MSI packages using Computer Configuration GPO.
- Validate deployment on domain clients.
- Ensure normal users do not require local administrator rights for approved software.

## Phase 8 — Validation
- Perform vulnerability assessment.
- Test authentication, authorization, DNS, replication, GPO application, application control, and software deployment.
- Capture screenshots, logs, command outputs, and remediation evidence.

## Phase 9 — Documentation
- Document architecture and security decisions.
- Document test cases and results.
- Record limitations and future improvements.
