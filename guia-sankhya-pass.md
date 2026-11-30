# Guia — Produto Mitra dentro do Sankhya OM (Sankhya Pass)

> Arquivo carregado **sob demanda** pela IA que desenvolve no projeto (gate no `system_prompt.md`, mesmo mecanismo do
> `guia-mobile-pwa.md`). Leia **inteiro** antes de codar. Tudo aqui é o que funciona **hoje**; o que ainda depende da
> plataforma está na seção 9 e marcado com **[LIMITAÇÃO]**.

---

## 0. Alinhamento obrigatório (uma rodada de perguntas, antes de qualquer código)

Confirme com o usuário e registre as respostas em `featuresearquitetura.md`:

1. **É mesmo um produto para o Sankhya OM via Sankhya Pass?** Não confundir com:
   - **Sankhya Analytics** (`isSankhya: true` no `getProjectContextMitra`): é o addon de BI, outro mecanismo de auto-login;
   - **Integração comum com a API do Sankhya** (o projeto lê/grava no ERP, mas roda fora do Sankhya): use o guia de integrações.
2. **Modelo de dados — multitenant ou single-tenant?** (seção 4). Explique as duas opções em linguagem simples e
   **sugira o multitenant**, sem impor:
   - **Multitenant (recomendado):** um único projeto atende todos os clientes; cada linha de dado carrega o CODPARC do
     cliente e a separação é lógica, feita no servidor. Uma correção ou feature nova chega a todos os clientes de uma vez.
   - **Single-tenant:** cada cliente ganha uma cópia do projeto original. Isolamento físico e liberdade para
     personalizar por cliente, mas cada correção precisa ser replicada em cada cópia, e o número de cópias cresce com a venda.
3. **De onde vêm os dados?** API do Sankhya de cada cliente (via Gateway, com o token que o cliente gera), JDBC externo,
   banco do próprio projeto, ou uma mistura. Cada origem tem uma regra de isolamento (seção 4).
4. **O produto terá agente de IA para o usuário final?** Se sim, a seção 5 é obrigatória.
5. **Quem decide quais pessoas do cliente entram?** A Sankhya (padrão: qualquer usuário do Sankhya do cliente que abrir
   a tela entra) ou o dono do produto (lista de e-mails por cliente).
6. **O produto já está cadastrado no Sankhya Pass?** Se não, siga a seção 7.

Não implemente nada que o usuário não confirmou.

---

## 1. Como funciona (e o que você NÃO constrói)

```
Sankhya OM do cliente (usuário já logado lá)
 └─ tela do produto no menu
     └─ iframe  https://skw-agent.mitralab.io/sankhya-auth/{productHash}     ← PÁGINA DA PLATAFORMA
          1. pede ao Sankhya o token do usuário (postMessage)
          2. valida no Keycloak do Sankhya Pass e descobre o CODPARC
          3. confere se esse CODPARC contratou o produto
          4. cria o usuário no projeto se ainda não existe (sem convite, sem senha)
          5. abre o APP PUBLICADO em outro iframe:
             https://{ws}-{projeto}.prod.mitralab.io/?wl=skw#tokenMitra=Bearer …&backURLMitra=…
```

- **A autenticação é toda da plataforma.** O `initMitra()` do template já lê o `#tokenMitra` e grava a sessão.
  **Não mexa nisso**, não crie tela de login alternativa, não peça token ao usuário.
- **Sem tela de login e sem botão de logout** quando o app roda dentro do Sankhya (mesma regra dos projetos
  `isSankhya: true`). Detecte o modo embarcado na carga — `window.parent !== window` **e** chegou `#tokenMitra` ou
  `?wl=skw` — e guarde num estado do app, porque depois do `cleanHash()` a URL não diz mais nada. Nesse modo, a rota
  `/login` mostra só "Sessão indisponível, reabra a tela pelo menu do Sankhya", nunca o formulário.
- **`?wl=skw`** indica o whitelabel do Sankhya: aplique o visual do Sankhya definido no `design.md` e não mostre marca Mitra.
- **O app precisa estar publicado externamente.** A página da plataforma só abre app publicado.
- **Dentro de iframe:** nada de popup, nada de `window.top`, nada de cookie. `localStorage` pode vir vazio a cada abertura
  (navegador particiona o armazenamento de iframe): a sessão chega de novo no fragmento a cada abertura, então não dependa
  de nada salvo além dela. Links externos em `target="_blank"`.

---

## 2. Os fluxos do usuário final

| # | Situação | O que acontece | O que o app faz |
|---|---|---|---|
| 1 | O cliente (CODPARC) **não contratou** o produto e um usuário abre a tela no menu | A tela aparece no menu de **todo** Sankhya OM, contratado ou não. A página da plataforma recusa o login | Nada — o app nem chega a abrir. **[LIMITAÇÃO]** hoje o usuário vê a mensagem genérica "Falha ao autenticar no Mitra…", não um aviso de "produto não contratado" (seção 9) |
| 2 | Cliente contratou, usuário **nunca acessou** | A plataforma cria o usuário no projeto como **business**, vinculado ao CODPARC, e abre o app | Registrar o vínculo usuário→cliente (4.1) e decidir o que ele vê. **Atenção ao perfil** (4.5) |
| 3 | Cliente contratou, usuário **já acessou** | Login automático | Nada além do normal |
| — | Cliente contratou, mas o produto está no **controle do dono** e o e-mail não está na lista | A plataforma recusa, com a mesma mensagem genérica do fluxo 1 | Nada |

**Nunca decida acesso no front.** O que o usuário vê é decidido pelas SFs, com o CODPARC resolvido no servidor.

### 2.1 UX recomendada do primeiro acesso (o produto tem que parecer módulo do Sankhya)

O CODPARC da sessão já prova que o cliente contratou. Por isso **não existe tela de "criar conta", "criar empresa" nem
"entrar com código"** para quem chega pelo Sankhya Pass:

1. **Primeiro usuário de um CODPARC:** o cliente é criado automaticamente (4.1), esse usuário vira o **administrador do
   cliente** e cai direto no **onboarding**: conectar o Sankhya dele (o token do Gateway é gerado por ele mesmo, no
   Sankhya dele) e ajustar os parâmetros do produto.
2. **Demais usuários do mesmo CODPARC:** entram direto no cliente já existente. Se o onboarding ainda não terminou,
   veem uma tela de espera ("o produto está sendo configurado por <nome do administrador>"), não o onboarding.
3. **Usuário recorrente:** vai direto para a tela principal do cliente.
4. **Quem abre a URL publicada fora do Sankhya** (sem CODPARC na sessão): só desenvolvedores e administradores do
   produto têm o que fazer ali (tela de administração, seção 6). Qualquer outro vê "Acesse pelo menu do Sankhya".

Se o produto **já tinha clientes** cadastrados antes do Sankhya Pass, vincule cada um ao seu CODPARC **antes** de
liberar o produto a esse CODPARC; senão o primeiro acesso cria um cliente novo e vazio ao lado do antigo.

---

## 3. Como obter o CODPARC do usuário logado

> **Existem dois CODPARC diferentes — não misture.** O CODPARC do **Sankhya Pass** é o código do **cliente que
> contratou** o produto, no cadastro da própria Sankhya. Já `TGFPAR.CODPARC`, `TGFCAB.CODPARC` e afins, dentro do ERP
> **do cliente**, são os parceiros **dele** (fornecedores, clientes dele). São numerações sem relação. O CODPARC do
> Sankhya Pass serve para descobrir **qual cliente** está usando o produto (qual tenant, qual integração); ele **nunca**
> entra num `WHERE` de tabela do ERP do cliente. Os dados do ERP do cliente já estão isolados pela própria integração
> daquele cliente.

O CODPARC vem do **token da sessão**, resolvido pela plataforma. **Nunca** receba CODPARC pelo `input` de uma SF, pela
URL ou por um campo de tela para filtrar dado: qualquer usuário trocaria o valor e veria os dados de outro cliente.

> **Parâmetro na URL não chega pelo Sankhya Pass.** A página da plataforma abre o app com uma URL própria
> (`?t=…&wl=skw#tokenMitra=…`) e não repassa parâmetros. Um deep-link por cliente (`?client=N`) não funciona nesse
> caminho: o cliente tem que ser descoberto pelo CODPARC da sessão.

| Onde | Como | Sem parceiro na sessão |
|---|---|---|
| **SF SQL** (qualquer conexão, inclusive JDBC externo e Athena) | `:VAR_CODPARC` direto no SQL. Ex.: `WHERE CODPARC = :VAR_CODPARC` | vira `NULL` → não casa nenhuma linha |
| **RSL policy** (regra por tabela) | critério `CODPARC = :VAR_CODPARC` | `NULL` → a policy continua valendo e não mostra nada |
| **SF INTEGRATION** | placeholder `mitra.codParc` em `endpoint`, `body` ou `params` (não vale em `integrationSlug`/`connection` nem em headers) | a execução é **recusada** |
| **SF JAVASCRIPT** | chame uma SF SQL `SELECT :VAR_CODPARC AS CODPARC` (ou leia a claim `codParc` do `process.env.MITRA_TOKEN`) | `null` → trate como "sem cliente" e pare |
| **Tela (só para exibir)** | uma SF SQL sem parâmetro que devolve `:VAR_CODPARC` e o nome do cliente (4.1) | — |

- O valor é **numérico** e entra sem aspas: compare com coluna numérica.
- **[LIMITAÇÃO] Agente de IA:** as chamadas feitas pelo agente de negócio usam outra credencial, **sem** o CODPARC.
  Nelas, `:VAR_CODPARC` vira `NULL` e `mitra.codParc` é recusado. Por isso SFs e tabelas usadas pelo agente filtram pela
  tabela de vínculo com `:VAR_USER` (4.1 e seção 5), que funciona nos dois caminhos.

---

## 4. Arquitetura por modelo

### 4.1 Multitenant (recomendado) — base comum

**Tabelas mínimas no banco do projeto:**

```sql
-- clientes que contrataram (nasce no primeiro acesso do CODPARC; a tela de administração também edita)
CREATE TABLE CLIENTE (
  CODPARC         INT PRIMARY KEY,
  NOME            VARCHAR(200),
  ATIVO           TINYINT NOT NULL DEFAULT 1,
  ONBOARDING_OK   TINYINT NOT NULL DEFAULT 0,
  INTEGRACAO_SLUG VARCHAR(120),        -- integração com o Sankhya DESTE cliente (4.2)
  CRIADO_EM       VARCHAR(32)
);

-- vínculo usuário → cliente, gravado SÓ com valores do servidor
CREATE TABLE USUARIO_CLIENTE (
  USUARIO_ID     INT PRIMARY KEY,      -- :VAR_USER
  CODPARC        INT NOT NULL,         -- :VAR_CODPARC
  PAPEL          VARCHAR(20) NOT NULL DEFAULT 'membro',   -- 'admin' | 'membro'
  ATUALIZADO_EM  VARCHAR(32)
);
```

A entrada do cliente (2.1) é uma SF **sem nenhum parâmetro de identidade**, chamada pela tela logo depois do login,
que resolve tudo com `:VAR_USER` e `:VAR_CODPARC`: se o CODPARC ainda não tem `CLIENTE`, cria (o nome pode vir do input,
porque é só rótulo) e grava o usuário como `admin`; se já tem, grava o usuário como `membro`. Tem que ser idempotente e
resistir a dois primeiros acessos simultâneos (a chave primária de `CLIENTE.CODPARC` é a trava). Sem Sankhya Pass
(`:VAR_CODPARC` NULL), não faz nada. A versão mínima, só o vínculo, é esta:

**SF SQL `registrarAcessoCliente`** — sem nenhum parâmetro, chamada pela tela uma vez na carga do app:

```sql
INSERT INTO USUARIO_CLIENTE (USUARIO_ID, CODPARC, ATUALIZADO_EM)
SELECT :VAR_USER, :VAR_CODPARC, DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s')
FROM DUAL
WHERE :VAR_CODPARC IS NOT NULL
ON DUPLICATE KEY UPDATE
  PAPEL = IF(CODPARC = VALUES(CODPARC), PAPEL, 'membro'),   -- trocou de cliente: não leva o papel junto
  CODPARC = VALUES(CODPARC),
  ATUALIZADO_EM = VALUES(ATUALIZADO_EM)
```

Ela é segura para qualquer usuário: só consegue gravar **o próprio** usuário com **o próprio** CODPARC. A ordem das
atribuições importa: o `PAPEL` é avaliado com o `CODPARC` antigo, antes de ele ser trocado. Em seguida a
tela chama **`meuCliente`** (SF SQL sem parâmetro) para exibir nome e status:

```sql
SELECT c.CODPARC, c.NOME, c.ATIVO
FROM USUARIO_CLIENTE u JOIN CLIENTE c ON c.CODPARC = u.CODPARC
WHERE u.USUARIO_ID = :VAR_USER
```

**Toda tabela de dado de negócio tem a coluna `CODPARC`**, e toda SF de dado filtra pelo vínculo:

```sql
SELECT p.*
FROM PEDIDO p
JOIN USUARIO_CLIENTE u ON u.CODPARC = p.CODPARC AND u.USUARIO_ID = :VAR_USER
WHERE p.STATUS = '{{status}}'
ORDER BY p.ID
```

Use o `JOIN` com `:VAR_USER` como padrão (funciona para a tela **e** para o agente). `:VAR_CODPARC` direto só na
`registrarAcessoCliente` e em SFs que nunca serão usadas pelo agente. Na escrita, o `CODPARC` gravado sai do vínculo
(`INSERT … SELECT … FROM USUARIO_CLIENTE WHERE USUARIO_ID = :VAR_USER`), nunca do input.

### 4.2 Dados na API do Sankhya de cada cliente (uma integração por CODPARC)

O padrão comercial hoje é: **cada cliente gera um token do Gateway no próprio Sankhya**, e o projeto ganha **uma
integração por cliente** (slug sugerido: `sankhya-<CODPARC>`), registrada em `CLIENTE.INTEGRACAO_SLUG`.

**Quem cria a integração: o administrador do cliente, no onboarding (2.1)** — recomendado, porque o token nasce e
fica com o cliente, sem passar por e-mail até o dono do produto. Uma SF JS recebe o token e a URL do Sankhya do
cliente, **deriva o slug do CODPARC do servidor** (nunca do input), cria a integração, testa e só então grava
`INTEGRACAO_SLUG` e `ONBOARDING_OK = 1`. Antes de tudo ela confere que o chamador é `admin` do próprio cliente. Um
projeto real já faz esse fluxo com usuário business criando a integração pela SF. A alternativa é o dono do produto
cadastrar na tela de administração (seção 6).

O campo que escolhe a integração numa SF INTEGRATION **não aceita** `mitra.codParc` **[LIMITAÇÃO]**, e o slug nunca pode
vir do input. Então o caminho é uma **SF JAVASCRIPT portão**, que descobre o cliente no servidor e chama a integração
**daquele** cliente:

```javascript
// code da SF JS "sankhyaConsultarPedidos" — recebe só filtros de negócio; nunca CODPARC, slug ou token
const { executeServerFunctionMitra, callIntegrationMitra } = require('mitra-sdk');
const projectId = 12345;          // id deste projeto
const SF_MEU_CLIENTE = 101;       // id da SF SQL meuCliente (4.1)

// 1. cliente do chamador: SF SQL sem parâmetro, resolvida por :VAR_USER no servidor
const r = await executeServerFunctionMitra({ projectId, serverFunctionId: SF_MEU_CLIENTE, input: {} });
const cliente = r.result.output.rows[0];
if (!cliente || !cliente.ATIVO || !cliente.INTEGRACAO_SLUG) return { erro: 'CLIENTE_SEM_INTEGRACAO' };

// 2. só valores de negócio vindos do input, validados; o SQL do Sankhya é montado aqui, nunca recebido pronto
const status = ['A', 'L', 'P'].includes(event.status) ? event.status : 'L';

// 3. chama SOMENTE a integração desse cliente
return await callIntegrationMitra({
  projectId,
  integrationSlug: cliente.INTEGRACAO_SLUG,
  method: 'POST',
  endpoint: '/gateway/v1/mge/service.sbr?serviceName=DbExplorerSP.executeQuery&outputType=json',
  body: { serviceName: 'DbExplorerSP.executeQuery', requestBody: { sql: `SELECT NUNOTA, DTNEG FROM TGFCAB WHERE STATUSNOTA = '${status}'` } }
});
```

- A SF `meuCliente` (4.1) entra no perfil de negócio; é segura porque não tem parâmetro.
- **Nunca** crie SF INTEGRATION que o usuário final ou o agente consiga chamar apontando para uma integração de cliente:
  ela chamaria o Sankhya daquele cliente para qualquer um. As integrações por cliente só são usadas **dentro** das SFs portão.
- Teste cedo com um usuário business de verdade (4.5): SF JS herda o tipo do chamador.

### 4.3 Dados em JDBC externo (Athena, Postgres do cliente, …)

SF SQL com `jdbcId` externo e `WHERE CODPARC = :VAR_CODPARC` funciona direto para as telas. Para SFs que o agente vai usar,
o `:VAR_USER` não existe do lado do banco externo: use uma SF JS portão que lê o CODPARC por `meuCliente` e chama uma SF SQL
interna que recebe `{{codparc}}` — essa SF interna **não** entra em perfil de usuário final nem de agente. Particionar a tabela
externa por CODPARC (ex.: Athena) reduz custo e reforça, mas não substitui o filtro.

### 4.4 Single-tenant

Cada cliente tem **a própria cópia** do projeto. Na tela de administração (seção 6), ao liberar o produto a um CODPARC,
aponte o vínculo para o **projeto daquele cliente** (o mesmo produto pode apontar cada CODPARC para um projeto diferente).
O isolamento é pelo projeto; ainda assim, grave o vínculo com `registrarAcessoCliente` para conferir que o CODPARC da
sessão é o do projeto e recusar qualquer outro. Cada projeto tem uma única integração com o Sankhya do seu cliente.

### 4.5 Perfil de quem chega pelo Sankhya Pass

O usuário criado automaticamente no primeiro acesso entra como **business sem perfil**. Consequências conhecidas:
usuário business sem perfil **não usa o agente** e pode ter SF JAVASCRIPT recusada ("User has no profile assigned").
**[LIMITAÇÃO]** hoje o Sankhya Pass não atribui perfil padrão.

- Se o projeto **não tem agente** e as telas só usam SF SQL: teste o fluxo 2 com um usuário novo; pode não haver nada a fazer.
- Se o projeto **tem agente ou SF JS**: prepare o perfil padrão e uma SF agendada (cron, mínimo 5 min) que acrescenta ao
  perfil padrão os usuários que ainda não têm perfil, usando `setProfileUsersMitra`. **Essa função substitui a lista
  inteira do perfil:** leia a lista atual, acrescente, e nunca grave uma lista menor que a lida. Valide com o usuário antes.
- Explique ao usuário que, até o cron rodar, o primeiro acesso pode ter até 5 minutos de funções limitadas.

---

## 5. Agente de IA para o usuário final (segurança obrigatória)

O agente só pode agir sobre os dados **do cliente de quem conversa**, inclusive nas chamadas à API do Sankhya.

1. **Perfil do agente:** libere só tabelas que tenham `CODPARC` **e** policy RSL
   `CODPARC IN (SELECT CODPARC FROM USUARIO_CLIENTE WHERE USUARIO_ID = :VAR_USER)`, e só SFs **portão** (4.2/4.3) ou SFs
   SQL com o `JOIN` de 4.1.
2. **Nunca** exponha ao agente SF que receba `codparc`, `integrationSlug`, token, URL ou SQL livre no input, nem SF
   INTEGRATION de cliente.
3. Não use `:VAR_CODPARC` nem `mitra.codParc` em nada que o agente chame **[LIMITAÇÃO]** (a credencial do agente não
   carrega o CODPARC; o resultado seria vazio ou recusa).
4. No `additionalBusinessInstructions`, diga ao agente que ele atende um único cliente e que não deve tentar consultar
   outro — reforço, não controle: o controle é o servidor.
5. **Teste obrigatório:** com um usuário do cliente A, peça ao agente os dados do cliente B (pelo nome, pelo CODPARC,
   por SQL). Tem que voltar vazio ou recusado.

---

## 6. Tela de administração do produto (só para desenvolvedores do projeto)

O dono do produto administra tudo **sozinho**, por uma tela do próprio projeto — nenhum passo depende do time Mitra.
Siga a regra da chain "Telas com funções dev-only": guard no `App.tsx` (`userType !== 'dev'` redireciona), link escondido
para business, aviso visível no topo da tela, registro em `featuresearquitetura.md`.

**O que a tela faz** (API do MitraSpace, controller `/product`, com o JWT da sessão do dev):

| Ação | Chamada | Regras que a tela precisa tratar |
|---|---|---|
| Listar meus produtos (árvore completa: clientes, projeto, usuários) | `GET /mitraspace/product/owner` | alimenta a tela inteira numa chamada |
| Criar produto | `POST /mitraspace/product` `{ name }` | qualquer usuário autenticado cria e vira o dono; nasce **pendente de credenciais** e **no controle da Sankhya** |
| Mostrar a **URL do produto** com botão Copiar | composição no front: `https://skw-agent.mitralab.io/sankhya-auth/{productHash}` | **use o `productHash`**, nunca o `id` (com o `id` o login falha com "product not found") |
| Preencher client-id/secret que a Sankhya devolveu | `PUT /mitraspace/product/{id}` `{ clientId, clientSecret }` | secret mascarado por padrão; não gravar em tabela do projeto |
| Quem controla o acesso | `PUT /mitraspace/product/{id}/access` `{ partnerManagedAccess: true\|false }` | `true` (padrão) = qualquer usuário do Sankhya do cliente entra; `false` = só a lista de e-mails. Desligar não tira quem já entrou |
| **Liberar o produto a um cliente** | `POST /mitraspace/product/{id}/partner` `{ codParc, projectId, name, emails? }` | multitenant: `projectId` = **este projeto**; single-tenant: o projeto daquele cliente. O projeto precisa ser do dono do produto (senão 403). **409** enquanto o produto estiver pendente de credenciais |
| Trocar projeto/nome do cliente | `PUT /mitraspace/product/{id}/partner/{codParc}` | idem |
| Liberar/remover pessoas (controle do dono) | `PUT /mitraspace/product/{id}/partner/{codParc}/users` `[{ email, action: 'grant'\|'remove' }]` | `remove` tira o usuário do projeto; com controle da Sankhya ligado, ele volta no próximo acesso |

Além das chamadas acima, a tela mantém as tabelas do projeto:

- ao liberar um cliente com sucesso, faz upsert em `CLIENTE` (CODPARC, nome, ativo);
- vincula clientes que já existiam no projeto ao CODPARC deles, **antes** de liberar o produto a esse CODPARC (2.1);
- mostra o estado de cada cliente (onboarding feito ou não, integração ok, administradores) e permite trocar o
  administrador ou desativar o cliente;
- opcionalmente cadastra a integração do cliente, quando ele não fizer isso no próprio onboarding (4.2).

**Como chamar a API do MitraSpace:** a base não é o `baseURL` da sessão (que responde 404 para `/mitraspace/product`). Use
`window.__mitraEnv.apiBaseURL`; em dev/sandbox, derive de `VITE_MITRA_AUTH_URL` (`https://agent.mitralab.io/sdk-auth/` →
`https://api2.mitrasheet.com:4133`). O header é `Authorization: <token da sessão>` (o template guarda com o prefixo
`Bearer`). Nesta tela dev-only a chamada é feita **direto do front**, por exceção documentada: o token é o do próprio dev e
assim não fica gravado no log de execução de SF. 401/403 em todas as chamadas = sessão expirada, peça para sair e entrar.

Referência completa dos endpoints, shapes e erros: guia do Machado,
https://gist.github.com/MachadoMitra/d0105d9672dcffd333a5a0c032ad3464 (seções 3, 5, 7 e 11).

---

## 7. Cadastro do produto no Sankhya Pass (passo do desenvolvedor, fora do código)

1. Publicar o app externamente.
2. Abrir um ticket em https://suporte.mitralab.io com o texto do gate "Aplicação que usa o Sankhya Pass" (system prompt): o
   que o produto faz, o link publicado, o id do projeto e do workspace, quem usa, o acesso embutido e o responsável.
3. O suporte da Mitra cadastra o produto em nome do dono do projeto e devolve a **URL do produto**
   (`https://skw-agent.mitralab.io/sankhya-auth/{hash}`).
4. Procurar o **time do Sankhya Pass, na Sankhya**, com o **nome do produto** (nome da tela no menu) e a **URL**. Cada produto
   tem o próprio client: nunca use o `client-sankhya-om` nem o de outro produto.
5. A Sankhya devolve **client-id** e **client-secret**: preencher na tela de administração. O secret não vai para o chat, o
   ticket nem o repositório.
6. Liberar o produto a cada cliente que contratar (CODPARC) e cadastrar a integração dele.

A partir do cadastro, a tela aparece no menu de **todos** os clientes do Sankhya OM, inclusive dos que não contrataram
(fluxo 1 da seção 2).

---

## 8. Checklist de aceite (uma subtask por linha no `tasks.md`)

- [ ] `featuresearquitetura.md` registra: modelo (multi/single), origem de cada dado, se há agente, quem controla o acesso
- [ ] Abrir pela tela do Sankhya com usuário de um cliente liberado → entra sem login, visual Sankhya, sem botão de logout
- [ ] Primeiro usuário de um CODPARC novo → cliente criado sozinho, ele vira admin e cai no onboarding (2.1)
- [ ] Segundo usuário do mesmo CODPARC → entra no mesmo cliente como membro; nenhum cliente duplicado
- [ ] Nenhuma tela de "criar conta/empresa" ou "entrar com código" aparece para quem vem do Sankhya Pass
- [ ] Usuário que nunca acessou → entra, `USUARIO_CLIENTE` ganha a linha, e as funções dele funcionam (perfil, 4.5)
- [ ] Usuário de um cliente **não** liberado → não entra (hoje: mensagem genérica da plataforma)
- [ ] Nenhuma SF de tela recebe CODPARC, slug de integração ou token no input (conferir cada `executeServerFunctionMitra`)
- [ ] Com o token do usuário do cliente A, chamar as SFs de tela mandando o CODPARC do B no input → continua vendo só A
- [ ] SF portão de API chama só a integração do cliente do chamador; SFs INTEGRATION de cliente fora de qualquer perfil
- [ ] Agente: pedir dados do cliente B com usuário do A → vazio ou recusado
- [ ] Tela de administração invisível e inacessível para business; URL do produto usa o `productHash`
- [ ] Abrir a URL publicada fora do Sankhya → comportamento combinado na seção 0

---

## 9. Limitações conhecidas (hoje) — não prometa ao usuário

| Limitação | Efeito | Contorno atual |
|---|---|---|
| Cliente sem contrato vê "Falha ao autenticar no Mitra…" | Parece erro, gera chamado | Avisar o dono do produto; a mensagem é da plataforma |
| Credencial do agente não carrega CODPARC | `:VAR_CODPARC`/`mitra.codParc` não funcionam no agente | Vínculo `USUARIO_CLIENTE` + `:VAR_USER` (4.1) |
| `mitra.codParc` não escolhe a integração | Uma SF INTEGRATION não serve a vários clientes | SF JS portão (4.2) |
| Sem perfil padrão para quem entra pelo Pass | Usuário novo sem agente / SF JS | Cron de perfil padrão (4.5) |
| O login do Sankhya Pass não autentica a API do Sankhya | Cada cliente precisa gerar token do Gateway | Uma integração por cliente (4.2) |
| Não há tela nativa de administração do produto | O dev constrói a tela da seção 6 | Seção 6 |
