

## Fluxo de Versionamento


### TASK-FLOW

Para iniciar a tarefa

```
git checkout develop

git pull --rebase

git checkout -b task-id

```

Realize os commits seguindo o padrão:

`git commit -m "[task-id] - Descrição da tarefa"`

Atualize a branch develop
```
git checkout develop
git pull --rebase
```


```
git checkout task-id
git rebase develop
git push origin task-id
```
