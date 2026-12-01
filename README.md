# demg-mgt-main
demg-mgt-main

The virtual machines keep a system-assigned managed identity and automatic platform patch assessment enabled to remain compatible with subscription policies that require these settings. This prevents subsequent Terraform applies from undoing the policy-managed configuration.

Subscription policies may install monitoring and security extensions. Their provisioning can lengthen VM updates; the workshop does not disable these policies or increase VM sizes.
