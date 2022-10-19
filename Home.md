# DevOps 4castHub

1. Dev criar branch feature
2. Dev Cria PR branch feature para dev
3. Pipeline compila e publica ambinete Dev
4. Fechou versão ? Cria a Release da versão no Github deispara pipeline completa
5. Pipeline cria branch release e publica ambiente dev e aguarda aprovação para ambiente HML
6. Aprovado HML? Pipeline publica ambiente HML e aguarda aprovação PRD
7. Aprovado PRD? Pipeline publica PRD e aguarda aprovação ou rollback
8. Rollback? pipeline exclui o release no github e faz o rollback para o release anterior
9. PRD ok? Pipeline faz o merge do branch release para o branch trunk