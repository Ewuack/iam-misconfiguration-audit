# Remediation Guidance

## Overly Permissive Roles
Replace broad roles with predefined least-privilege roles. Validate permissions against job functions.

## Unused Accounts
Disable accounts inactive for 90+ days. Remove accounts after 180 days of inactivity.

## Missing MFA on Admin Accounts
Enforce MFA for all privileged accounts. Document exceptions and require justification.

## Service Accounts with Admin Roles
Remove admin roles from service accounts. Use workload identity or scoped permissions.

## Shared Accounts
Eliminate shared accounts. Assign unique credentials and enforce accountability.

## No Quarterly Access Reviews
Implement quarterly access reviews. Document findings and remediation actions.

## Default Roles Assigned
Replace default roles with custom roles aligned to least privilege.
