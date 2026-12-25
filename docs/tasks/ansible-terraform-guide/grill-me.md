# Ansible and Terraform for local testing

Document the examples discussed for AB Platform in Russian. Explain how a
local Ansible playbook can use existing Make targets, when to introduce roles,
and when a separate local KVM guest per agent justifies Terraform. Compare
direct Docker provisioning with the current Compose workflow.

The owner also wants edits isolated in a container. Show how to review a
patch and bring it back into a worktree, and how publication could instead
use a trusted container. The choice of publication workflow remains open.

Make it clear what works today, where the proposed files would live and how
to keep two environments independent. Cover failures, permissions and cleanup.
This is documentation only. No infrastructure, deployment or toolchain changes.
Leave the files unstaged for review.
