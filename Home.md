

## Fluxo de Versionamento


### TASK-FLOW

Para iniciar a tarefa

```
git checkout develop

git pull --rebase

git checkout -b task-id

```

Após concluir o desenvolvimento da tarefa

```
git add .
git commit -m "[task-id] - Descrição da tarefa"
```

Atualize a branch develop
```
git checkout develop
git pull --rebase
```

Utualize sua task

```
git checkout task-id
git rebase develop
```

Faça o envio para o repositório
```
git push origin task-id
```


Crie um pull request e aguarde ser aprovado.