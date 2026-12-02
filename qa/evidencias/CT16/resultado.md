# CT16 – Semana 5, ciclo 1

- Data: 01/12/2026 (executado depois dos demais casos do ciclo, que rodaram em 18/11/2026)
- Executor: Vinícius
- Commit testado: 352d1cf (backend, frontend e banco idênticos ao 6c7d34f)
- Técnica: Manual, com duas sessões simultâneas e gravação de tela
- Status: **Reprovado**

## Ambiente

| Item | Valor |
|---|---|
| Banco | `omar404_test`, PostgreSQL 16 em Docker, porta 5434 |
| Redis | Redis 8.0.5 no WSL (Ubuntu), porta 6379 |
| API | http://localhost:3000 |
| Frontend | http://localhost:5173 |
| Massa de dados | restaurada antes da execução (`reset-test-db.js` + `seed-test.js`), descrita em [../week5/massa-dados.md](../week5/massa-dados.md) |
| Navegador | Brave, janela normal (janela 1) e janela privada (janela 2) |

Senha de todos os usuários: `Senha@123`.

## Preparação

1. Gravação da tela iniciada antes do primeiro login.
2. Janela 1 (normal): login como `admina@teste.com` (Admin A).
3. Janela 2 (privada): login conforme o cenário.
4. As duas janelas ficaram lado a lado, ambas visíveis na gravação.
5. Antes de cada ação, a janela 2 foi deixada na tela indicada na coluna "Tela aberta na janela 2".
6. Após cada ação, a janela 2 foi observada sem recarregar a página.

## Cenário A – mesmo administrador

Janela 1: Admin A. Janela 2: Operador A1 (`operadora1@teste.com`).

**Esperado:** a janela 2 é atualizada sozinha, sem recarregar a página.

| # | Ação na janela 1 (Admin A) | Tela aberta na janela 2 | O que mudou na janela 2 | Resultado |
|---|---|---|---|---|
| A1 | Cadastrar cliente "CT16 A" (CPF 153.509.460-56) | Clientes | O cliente apareceu na lista na hora, sem atraso perceptível. | OK |
| A2 | Cadastrar cliente "CT16 A2" (CPF 862.247.380-50) | Início | Os números foram atualizados na hora. | OK |
| A3 | Editar o cliente "CT16 A" (trocar o telefone) | Clientes | O telefone foi atualizado na hora. | OK |
| A4 | Cadastrar falecido vinculado ao "CT16 A" | Falecidos | O falecido apareceu na lista na hora. | OK |
| A5 | Cadastrar contrato com esse cliente e esse falecido | Contratos | O contrato apareceu na lista na hora. | OK |
| A6 | Mudar o status do contrato para "Concluído" | Contratos | O status mudou na hora. | OK |
| A7 | Remover o cliente "CT16 A2" | Clientes | O cliente sumiu da lista na hora. | OK |

**Cenário A: aprovado.** Todas as ações apareceram na sessão do operador sem atraso perceptível.

## Cenário B – administradores diferentes

Janela 1: Admin A. Janela 2: saída do Operador A1 e entrada como Admin B (`adminb@teste.com`).

**Esperado:** nada muda na janela 2, e nenhum dado do Admin A aparece para o Admin B.

| # | Ação na janela 1 (Admin A) | Tela aberta na janela 2 | O que mudou na janela 2 | Resultado |
|---|---|---|---|---|
| B1 | Cadastrar cliente "CT16 B" (CPF 280.012.389-38) | Clientes | O cliente do Admin A **apareceu na lista do Admin B**. | Falhou |
| B2 | Cadastrar cliente "CT16 B2" (CPF 714.602.380-01) | Início | O **número de clientes do Admin B aumentou**. | Falhou |
| B3 | Cadastrar falecido vinculado ao "CT16 B" | Falecidos | O falecido do Admin A **apareceu na lista do Admin B**. | Falhou |
| B4 | Cadastrar contrato com esse cliente e esse falecido | Contratos | O contrato do Admin A **apareceu na lista do Admin B**. | Falhou |
| B5 | Mudar o status do contrato para "Cancelado" | Contratos | O status do contrato do Admin A **mudou na lista do Admin B**. | Falhou |
| B6 | Recarregar a janela 2 (F5) em Clientes, Falecidos e Contratos | as três telas | Os registros do Admin A **sumiram das três telas**. Ficaram só os dados do Admin B. | Ver nota |

**Cenário B: reprovado.** Todas as ações do Admin A apareceram na sessão do Admin B, que deveria ficar inalterada.

### Verificações extras

- **F5 na janela 1 (Admin A):** depois de recarregar, o Admin A manteve todos os registros que cadastrou. Os dados foram gravados corretamente.
- **Consulta à API após a gravação** (01/12/2026, mesma massa de dados):
  - `GET /clientes` como Admin A retornou 5 clientes: Cliente A1, Cliente A2, CT16 A, CT16 B e CT16 B2.
  - `GET /clientes` como Admin B retornou 2 clientes: Cliente B1 e Cliente B2.
  - Ou seja, a API isola os dados corretamente. O vazamento acontece só no evento em tempo real enviado à tela.

**Nota sobre o B6:** o F5 resolve a tela porque a lista volta a ser carregada pela API, que filtra por administrador. Isso não corrige o defeito: até recarregar, o Admin B vê nome, CPF e demais dados dos registros do Admin A.

**Nota sobre o B2:** pelo código, a tela Início consulta a API de novo a cada evento, e a API retorna só os 2 clientes do Admin B. O aumento do número observado não condiz com isso. Vale conferir esse trecho no vídeo para ver se o número mostrado foi o da tela Início ou o de outra tela.

## Resultado obtido

Na mesma conta (Admin A e Operador A1), todas as ações foram refletidas em tempo real, como esperado. Entre contas diferentes (Admin A e Admin B), todas as ações do Admin A também apareceram na tela do Admin B, que deveria permanecer inalterada. Os dados vazados somem só quando a página é recarregada.

## Evidências

- Vídeo da execução (Google Drive, 45 MB, acesso por link): [testes_de_software.mp4](https://drive.google.com/file/d/1sh-kwx8X0i56AhHHKFzwBSfjl00sRtJD/view?usp=drivesdk)
- Pasta no Drive: https://drive.google.com/drive/folders/1PAGANPKpI7v0SAGUYzoxdOdj5CXYU9v0
- Ambiente: [../week5/relatorio-transmissao.md](../week5/relatorio-transmissao.md)

## Observações para a análise (Elton)

- O backend envia cada evento para todos os sockets conectados (`io.emit` em [subscriber.js:32](../../../backend/events/subscriber.js#L32)), sem salas por administrador. É a mesma causa da reprovação do CT15.
- As telas Clientes, Falecidos e Contratos inserem na lista o dado recebido no evento, sem consultar a API de novo (por exemplo, [Clientes.jsx:16-22](../../../frontend/src/pages/Clientes.jsx#L16-L22)). Por isso o vazamento aparece na interface.
- Sugestão do executor: severidade **Alta** e vínculo ao defeito do CT15. Aqui o vazamento fica visível na interface do usuário, com dados pessoais de clientes.
