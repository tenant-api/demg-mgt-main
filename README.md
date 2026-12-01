# demg-mgt-main
demg-mgt-main

The virtual machines keep a system-assigned managed identity enabled to remain compatible with subscription policies that require one. This prevents subsequent Terraform applies from trying to remove the policy-managed identity.

Subscription policies may install monitoring and security extensions. Their provisioning can lengthen VM updates; the workshop does not disable these policies or increase VM sizes.
