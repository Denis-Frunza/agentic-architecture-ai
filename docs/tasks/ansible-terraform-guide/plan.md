# Local infrastructure guide

## One documentation task

The documentation owner uses grill-me, plan and isolate for
`feat/ansible-terraform-guide`. Add a Russian guide in
`docs/ansible-terraform.md` and link it from the test environment section
of the README. Use the existing runner, sandbox rules and upstream references.

Include a container edit example with no writable host mount. Check the
exported patch in a clean worktree and compare the two review paths. Check
links, local Ansible execution and Terraform syntax without provisioning VMs.
Use verify to run `make verify` after the task and on the final revision,
then use signoff to present the complete unstaged diff for human review.

## Checks on the working changes from `ac6463b`

- The offline container returned a README patch without editing the host
  checkout. Import in a disposable clone rejected the wrong branch, a different
  base and a dirty tree. On a clean task branch it left the change unstaged.
- Ansible Core 2.22.1 ran the local playbook through sync, tests, status and
  cleanup. Terraform 1.17.3 validated the example with libvirt 0.9.9. KVM
  provisioning and the SSH path were outside this documentation task.
- `make verify` exited 0 with seven import contracts kept and 955 unit,
  108 integration and 11 E2E tests passed. No test failures or skips.
