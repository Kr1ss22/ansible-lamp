# LAMP Stack Ansible

## Autor
Kristjan Mustkivi

## Kirjeldus
See projekt paigaldab automaatselt LAMP stack'i (Linux, Apache, MySQL, PHP) Ansible abil.

## Kasutamine
1. Kloonige repo  
2. Muutke `inventory.ini` ja `group_vars/all/main.yml`  
3. Käivitage:  
   ```bash
   ansible-playbook playbooks/site.yml --ask-become-pass
