# Why nocobase? (and not mainstream framework to develop?)
Resource: https://docs.google.com/document/d/1Y_GbBvncZjb7DKvSFJWAAPA1GWGUtBIHsS_KLCN8VmA 

While it’s not suitable for many other use cases (technology not too mature yet), it is excellent for building internal tools that have many tables joined together with RBAC. It handled auth, rest API, RBAC, Views, File Storage, and connected it all together. This reduces operational overhead and greatly improves development speed. And when you need to build a custom component, you can easily extend with javascript both frontend and backend.
But unlike other frameworks, it doesn’t have built-in migration to split into dev or staging environments. It was designed to be edited directly on prod. But it should be no problem (and a blessing in disguise) for a small dev team.

# how to setup local environment
don't worry if this looks too intimidating. This is devops and not part of your job. For now, just follow the instruction.

First make sure you have docker desktop up and running on your laptop.
go to https://github.com/Bunnarin/nocobase-template and click **Use this template** to get your own repo. Then clone it to your laptop, cd into it, and run this
```bash
docker compose up -d
```
It takes a while for the first time, and after it's done, you can access localhost:13000.
default username: nocobase
default password: admin123

and you can start/stop the container stack in docker desktop

# for developer: how to export configuration as SQL dump
To submit your result, you need to dump your database. 
```bash
docker exec postgres pg_dump -Fc -U postgres -d erp > result.sql
```
and then make sure to push it to github so I can access it.