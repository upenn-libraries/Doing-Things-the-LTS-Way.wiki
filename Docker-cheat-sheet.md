## Deployment

### For local development

```bash
ansible-playbook -c local -i inventories/development/ --vault-id=vault_password.py site.yml
```

To run with local authentication for sudo:

```bash
ansible-playbook -K -c local -i inventories/development/ --vault-id=vault_password.py site.yml
```
---

## Configuration management

### Updating the playbook

To update steps in the deployment workflow, update the Ansible playbook at [ansible/roles/swarm_manager/tasks/main.yml](ansible/roles/swarm_manager/tasks/main.yml).  View the [Ansible Playbooks documentation](https://docs.ansible.com/ansible/latest/user_guide/playbooks.html) for more information.

Variables from inventories can be referenced in the playbook as follows (the `become_user` line):

```yml
- name: install git
  become: yes
  become_user: '{{ remote_user }}'
  package:
    name: git
    state: present
```

### Adding to the inventories

To add to inventories, update the appropriate file under `inventories/$ENVIRONMENT/group_vars/swarm_managers/vars.yml` where `$ENVIRONMENT` equals the deployment environment (example: development or production) you're running against.

As a design pattern, add all Ansible-only variables to the top of the vault file, and any environment variables needed inside Docker services under the `docker_stack_env` stanza.

Vaulted (secret) variables can be referenced as follow:

```yml
mysql_root_password: '{{ vault_mysql_root_password }}'
```

### Adding/updating secrets

To take action on secrets using Ansible Vault:

1. Set the environment variable `ANSIBLE_VAULT_PASSWORD` to the defined password for the encrypted vault.
2. From the root of this repository, run the following:

```bash
cd ansible/
ansible-vault edit inventories/$ENVIRONMENT/group_vars/swarm_managers/vault.yml --vault-id=vault_password.py
```

Where `$ENVIRONMENT` equals the deployment environment (example: development or production) you're running against.

This will open the file for editing with `vi` controls.

---
## Commands to remember

### Docker swarm commands

#### To initialize a swarm

```bash
docker swarm init
```

You should only have to do this once unless you leave the swarm.

#### To leave a swarm

```bash
docker swarm leave
```

You should only have to do this in development if the swarm gets into an uneven state.

### Docker stack commands

#### To deploy a stack manually

```bash
docker stack deploy -c docker-compose.yml $STACK_NAME
```

Where `$STACK_NAME` corresponds to the application's stack.  

This is handled automatically by Ansible when running against the playbook.

#### To remove a running stack

```bash
docker stack rm $STACK_NAME
```

Where `$STACK_NAME` corresponds to the application's stack.  

When running in docker-swarm, this is not necessary for deploying code changes; it is only needed for full application shutdowns.

Note: Containers and networks sometimes take up to 10 seconds to disappear from the Docker environment when shut down this way.  Run `docker ps` and/or `docker service ls` to ensure that all stack artifacts are gone before redeploying.

---

### Docker service commands

### To inspect services running in the stack

```bash
docker service ls
```

### To verbosely inspect the process(es) running in a service

```bash
docker service ps $SERVICE_NAME --no-trunc
```

Where `$SERVICE_NAME` is the service to which the processes you want to inspect belongs.

### To display logs for a service within the Docker stack:

```bash
docker service logs $SERVICE_NAME
```

Where `$SERVICE_NAME` is the service to which the logs you want to inspect belongs.

To inspect a service's logs with a self-updating view:

```bash
watch docker service logs $SERVICE_NAME
```

### To restart a service within a stack, without redeploying:

```bash
docker service scale $SERVICE_NAME=0
docker service scale $SERVICE_NAME=1
```

Where `$SERVICE_NAME` is the service to be restarted.

Note: If the number of replicas defined for that service in its service definition ([example here](https://github.com/upenn-libraries/bulwark/blob/stable/docker-compose.yml#L75)) is defined as greater than 1, the `1` should be replaced with the number from the definition to match deployment conditions.

### To update a running service:

```bash
docker service update $OPTIONS $SERVICE_NAME
```

Where `$SERVICE_NAME` is the service to be updated and `$OPTIONS` are [service update options](https://docs.docker.com/engine/reference/commandline/service_update/#options).

To force tasks within a service to update regardless of whether the update description necessarily requires it:

```bash
docker service update --force $SERVICE_NAME
```

---

### Docker commands

### To clean up unneeded Docker artifacts

If the server is low on space, run the following to remove stale containers, partial Docker images, and other unused artifacts:

```bash
docker system prune -a
```

### To reference containers by service name

To get a container ID dynamically based on the name of the service running these processes, you can do the following:

```bash
docker ps -qf "name=colenda_web" | head -n1
```

To run as part of orchestration:

```bash
docker exec $(docker ps -qf "name=$SERVICE_NAME" | head -n1) $COMMAND

```

Note: `| head -n1` is specifically required for services running as more than one container, but will work for services with a scale of one container as well.

---

## License

This code is available as open source under the terms of the [Apache 2.0 License](https://opensource.org/licenses/Apache-2.0).
