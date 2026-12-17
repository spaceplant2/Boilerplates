[:m: Main](/README.md) [:arrow_left: Back](Ansible_controller.md)

# Automation Standardization

I use Ansible on a dedicated controller so that I can have a specific toolset available in a controlled and repeatable configuration for quick re-tooling in case of disaster. Since this is working well for me and since I also have not seen much discussion of what people were actually doing with the available tools, I thought I would share how I use the things I found.

Everything I use in my controller is freely available and several of these items are either available in a licensed version also, or available as part of larger commercial offerings. My focus is two-fold in this regard, I wanted to put together the highest possible quality collection, and I wanted it to be available to anyone who wanted to learn how to use it. I feel I have suceeded fairly well in this regard, having found a way to version control, change track, visualize, and ensure baseline security and quality standards.

# Ansible Controller Setup

The [Ansible Initial Setup](Ansible_initial_setup.md) guide documents a working setup of Ansible with an ARA server and a GUI application all running via Docker or pip on Debian 13, along with a supporting set of creation, analysis, and security tools. The assumption is this will be used on a fresh Debian 13 install and includes ideas and thoughts on how to use the tools. Usage and automation ideas are supplied where applicable.

# Supplementary Tools

Once the setup has been completed, follow these links to learn more about the individual tools that I have chosen for inclusion. Getting tools installed is only the beginning, and the biggest hurdle I found with most of these tools is figuring out what their actual usefulness is.

| Group | Tools | Use Case |
| ----- | ----- | -------- |
| [Ansible Inventory Management](Ansible_inventory_management.md) | [ansible-roster](https://gitlab.com/jlecomte/ansible/ansible-roster), [ansible-inventory-grapher](https://github.com/willthames/ansible-inventory-grapher) | When writing inventory and viewing topology. |
| [Ansible Quality Checking](Ansible_quality_checking.md) | [ansible-static-lint](https://github.com/arhuman/ansible-static-lint), [ansible-lint](https://github.com/willthames/ansible-inventory-grapher) | Editor save, pre-commit, seconds-level response.<br>CI, merge before, runtime-related rules. |
| [Ansible td4a](Ansible_td4a.md) | [TD4A](https://github.com/cidrblock/td4a) | When writing/maintaining Jinja2 templates. |
| [Ansible security](Ansible_security.md) | [ansible-security-scanner](https://github.com/cpeoples/ansible-security-scanner), [KICS](https://github.com/Checkmarx/kics) | Before CI/merge, vulnerability and compliance checks. |
| [Ansible GUI Management](Ansible_gui.md) | [Semaphore-UI](https://github.com/semaphoreui/semaphore) | Modern UI for Ansible, Terraform/OpenTofu/Terragrunt, PowerShell and other DevOps tools.     |
