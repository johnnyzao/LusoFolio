# AGENTS.md

## Ficheiros temporários e limpeza de testes

- Usa uma pasta temporária isolada por execução, respeitando a convenção do projeto. Não cries ficheiros temporários volumosos. Usa amostras pequenas e limita logs, capturas, exports e outros resultados ao mínimo necessário para validar a alteração.
- Assim que cada teste terminar, mesmo se falhar ou for interrompido, limpa os temporários dessa execução (por exemplo em `finally` ou no teardown). Depois de implementar e validar a alteração, remove também os scripts e dados descartáveis usados para diagnóstico e confirma que não ficaram temporários desse trabalho.
- Limita a limpeza ao que criaste para a tarefa. Preserva testes de regressão, fixtures reutilizáveis, alterações de terceiros e entregáveis pedidos, incluindo previews ainda em revisão.
