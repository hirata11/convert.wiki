# Github-Jira

1. Criar o branch da Feature a ser desenvolvida com a Key do Jira no nome para integrar as ferramentas.
![image](https://user-images.githubusercontent.com/82471361/196942374-2ed7b9e1-89e4-4b7a-a226-0da7ed2685d1.png)
2. Ao criar o branch utlizando a chave do Jira a integração irá rodar a automação que colocará a tarefa linkada no status _in progress_ .
3. Ao realizar commtis na branch da feature adicionar o chave do jira no comentário do commmit.          
![image](https://user-images.githubusercontent.com/82471361/196943060-5324e28b-b9cc-4ff8-9f21-b4b3c10514e9.png)
4. Ao finalizar o desenvolvimento na branch de feature criar o PR da branch de feature para a branch developer adicionando o a chave do jira no nome do PR para rodar a automação que colocará as tarefas linkadas no status _wait code review_ .
5. Ao aprovar o PR o Github irá rodar o pipeline que atualizará o am,binete dev com a branch de feature.