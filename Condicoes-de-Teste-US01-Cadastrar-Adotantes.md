# Condições de Teste

Baseado na ISO-29119-3.

## Requisitos testados

### RN01 – Seleção de animais exige login

Somente usuários autenticados podem selecionar animais para adoção. Cada usuário só pode adotar um animal por vez.

Tentativas de acesso não autorizados devem ser bloqueadas pelo backend:

- **HTTP 401** – É necessário estar logado (token ausente)

| ID | Condição de Teste | Prioridade |
| --- | --- | --- |
| CT-01 | Listar animais sem estar autenticado | Alta |

### RN02 – Fazer login exige cadastro prévio

Somente usuários previamente cadastrados podem fazer login.

Tentativas de acesso não cadastrados devem ser bloqueadas pelo backend:

- **HTTP 404** – Usuário não cadastrado. Faça seu cadastro antes de entrar.

| ID | Condição de Teste | Prioridade |
| --- | --- | --- |
| CT-02 | Tentar fazer login sem o e-mail estar cadastrado | Alta |

### RN03 – Fazer um segundo pedido de adoção com outro pendente

Segundo pedido de adoção pelo usuário só é possível quando não existir nenhum pedido pendente para ele.

Tentativas de novos pedidos com algum pendente devem ser bloqueadas pelo backend:

- **HTTP 409** – Você já possui um pedido de adoção pendente. Aguarde a resposta antes de enviar outro.

| ID | Condição de Teste | Prioridade |
| --- | --- | --- |
| CT-03 | Fazer um segundo pedido de adoção tendo um outro pendente | Alta |
