# Powershell

Ansible role that installs [Powershell](https://microsoft.com/powershell) shell.
Does not integrate PSGallery since its trust workflow is unreliable.

## Requirements

None.

## Role Variables

None.

## Dependencies

None.

## Example Playbook

```yaml
- hosts: all
  roles:
    - scruffaluff.bootware.powershell
```
