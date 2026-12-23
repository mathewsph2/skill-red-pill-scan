# 💊 Red Pill Scan: Projeto de teste X

## Escopo e método

- **Projeto:** Projeto de teste X (API em Java/Spring Boot 3.5 e app mobile em Expo/React Native)
- **Modo:** somente leitura durante a análise. As correções foram feitas depois, uma por vez, com a aprovação do responsável pelo projeto. Nenhuma credencial real foi testada e nenhum valor secreto foi impresso.
- **Técnicas:** busca por padrões com os valores redigidos na saída; classificação dos arquivos `.env` só por tipo e tamanho; comparação em memória para descobrir se segredos dos `.env` reaparecem em arquivos versionados; leitura manual de configuração, código de segurança, rotas da API e lógica de negócio.
- **Estado do Git:** repositório iniciado, sem commits e sem remoto. Nenhum achado chegou a ser publicado.
- **Duas rodadas:**
  1. **dados sensíveis expostos** (Achados 1 e 2);
  2. **revisão das rotas da API** (Achados 3 a 8), motivada pela pergunta "documentar os endpoints no README é uma brecha?".

## 👮 Práticas seguras encontradas

- `.gitignore` criado **antes do primeiro commit**, cobrindo `.env` e `.env.*` e liberando só o `.env.example`. Os `.env` de cada ambiente, os bancos locais e os artefatos de build ficam fora do Git (conferido com `git status --ignored`).
- Nenhum valor padrão inseguro: `${DB_PASSWORD}` e `${APP_JWT_SECRET}` não têm fallback.
- Falha segura: a API não sobe se o segredo do JWT tiver menos de 32 caracteres.
- Usuário de demonstração com senha vinda do `.env`, tamanho mínimo exigido e desligado de forma fixa em produção.
- Script gerador dos `.env` com valores aleatórios fortes (módulo `secrets`), que nunca imprime os valores e não sobrescreve arquivos.
- O app mobile só recebe o endereço da API, com aviso de que tudo o que vai para o app pode ser lido por qualquer pessoa.
- Rota de áudio protegida contra path traversal: normaliza o caminho, exige que fique dentro da pasta e que termine em `.mp3`.
- Login com mensagem genérica ("E-mail ou senha incorretos").
- Senhas guardadas com BCrypt.
- Validações já existentes na conclusão de lições: a lição precisa existir, `correct` não pode passar de `total` nem ser negativo, e a duração tem teto.

## Sobre documentar endpoints no README

Documentar as rotas **não** é uma brecha. Escondê-las seria segurança por obscuridade, e elas já podem ser descobertas pelo app mobile e pelo código. O que importa é se as rotas documentadas estão protegidas. Essa pergunta motivou a segunda rodada.

## Achados

# 🛡️ Achado 1 — Caminhos absolutos da máquina local na configuração do Claude

**Tipo:** informação do ambiente local
**Localização:** `.claude/launch.json` (entraria no primeiro commit)
**Evidência:** confirmada
**Valor:** caminhos no formato `C:/Users/<usuário>/...`
**Impacto:** baixo (revela o nome do usuário do sistema e a estrutura de pastas)
**Probabilidade:** baixa (sem commit)
**Severidade:** informativa
**Confiança:** alta
**Referência:** CWE-200
**Status:** ✅ corrigido

**Correção:** o arquivo foi incluído no `.gitignore` e continua no disco.

```gitignore
# Configuração local do Claude (caminhos absolutos desta máquina)
.claude/launch.json
```

**Verificação:** `git check-ignore -v` confirma a regra, e o arquivo saiu do `git status`. Como o repositório não tinha commits, a regra bastou. Se o arquivo já estivesse rastreado, seria preciso também `git rm --cached`, e ele continuaria no histórico.

# 🛡️ Achado 2 — Rota do console do H2 liberada em todos os perfis

**Tipo:** configuração inicial permissiva
**Localização:** `SecurityConfig.java`
**Evidência:** confirmada
**Impacto:** baixo (o console estava desligado em homologação e produção)
**Probabilidade:** baixa
**Severidade:** informativa
**Confiança:** alta
**Por quê:** a proteção dependia de uma única configuração, e a exceção de iframe (`frameOptions(sameOrigin)`), necessária só para o console, valia para a API inteira.
**Referência:** CWE-1188
**Status:** ✅ corrigido e coberto por testes

**Alternativas avaliadas:**

| Opção | Decisão |
|---|---|
| Condicionar a rota na cadeia principal | Descartada: mistura condições e exige lembrar de condicionar o `frameOptions` |
| Cadeia de segurança exclusiva do console, criada só quando ele está ligado | **Adotada** |
| Tirar o H2 de produção (banco gerenciado) | Planejada como evolução; sozinha, não fecharia o achado |

**Correção:** uma cadeia `h2ConsoleChain` com `@Order(1)` e `@ConditionalOnProperty(spring.h2.console.enabled=true)`, restrita a `PathRequest.toH2Console()`. A cadeia principal perdeu a rota do console e o `sameOrigin`, e a API voltou ao padrão `DENY` (proteção contra clickjacking).

| Perfil | `/h2-console` |
|---|---|
| local (console ligado) | abre pela cadeia própria, com `SAMEORIGIN` |
| homologação, produção e testes | a regra não existe e a rota exige login (401) |

**Verificação:** 4 testes contra um servidor real em porta aleatória (`H2ConsoleDisabledTest` e `H2ConsoleEnabledTest`): 401 com o console desligado; 2xx e `SAMEORIGIN` com ele ligado; a API com `DENY` nos dois casos.

# 🛡️ Achado 3 — Sem limite de tentativas no login e no cadastro

**Tipo:** proteção ausente contra força bruta
**Localização:** `POST /api/auth/login` e `POST /api/auth/register`
**Evidência:** confirmada
**Impacto:** médio (contas de alunos invadidas; senhas vazadas de outros sites testadas em massa)
**Probabilidade:** baixa hoje, alta quando publicado
**Severidade:** baixa hoje, **alta** quando publicado
**Confiança:** média (um proxy ou CDN poderia limitar as tentativas, e isso não foi avaliado)
**Referência:** CWE-307
**Status:** ✅ corrigido e coberto por testes

**Alternativas avaliadas:**

| Opção | Decisão |
|---|---|
| Contador em memória no próprio Spring | **Adotada** (API de instância única, sem dependência nova) |
| Biblioteca Bucket4j | Descartada por ora: dependência a mais para o tamanho atual |
| Bloqueio na borda (proxy ou CDN) | Complemento futuro; hoje não há proxy |
| Bloquear a conta no banco | Descartada: qualquer pessoa poderia bloquear a conta de outra errando a senha de propósito |

**Correção:** `LoginAttemptService`
- 5 falhas por e-mail ou 20 por IP em 15 minutos bloqueiam o login por 15 minutos; o cadastro tem limite de 10 por IP.
- O bloqueio é verificado **antes** da senha: durante o bloqueio, nem a senha certa entra.
- Um login certo zera só o contador do e-mail, não o do IP.
- Responde 429 com a mesma mensagem para qualquer e-mail, sem reabrir a enumeração do Achado 4.
- Os limites são configuráveis em `app.auth.*`.

**Verificação:** 15 testes. São 10 de regra com relógio controlado (bloqueio, fim do bloqueio aos 15 minutos, janela de contagem, chaves independentes, limpeza da memória) e 5 pela API, incluindo "depois de 5 erros, nem a senha certa entra" e "corpo da resposta de bloqueio idêntico para e-mail existente e inexistente".

**Limitações:** os contadores zeram quando a API reinicia e valem para uma instância. Atrás de um proxy, o IP real só deve ser lido de um proxy confiável (`server.forward-headers-strategy`).

# 🛡️ Achado 4 — Cadastro revela e-mails já existentes

**Tipo:** enumeração de usuários
**Localização:** `POST /api/auth/register` (409 "Este e-mail já está cadastrado" contra 201 com token)
**Evidência:** confirmada
**Impacto:** baixo (revela só que o e-mail tem conta num app de estudo de inglês)
**Probabilidade:** baixa a média (limitada pelo Achado 3)
**Severidade:** informativa hoje, baixa quando publicado
**Confiança:** alta
**Por quê:** permite montar uma lista de usuários, útil para ataques direcionados às senhas e para phishing convincente.
**Referência:** CWE-204
**Status:** ✅ **risco aceito**, mitigado pelo limite de tentativas

| Opção | Decisão |
|---|---|
| Confirmação por e-mail, com resposta idêntica nos dois casos | Adiada: exige envio de e-mail e muda a experiência (hoje o aluno entra direto) |
| Só trocar a mensagem | Descartada: o 409 e a falta do token continuariam revelando (segurança aparente) |
| Aceitar o risco, com o limite de tentativas | **Adotada** |

> **Registro de aceitação de risco:** o cadastro revela se o e-mail já tem conta. O risco está mitigado pelo limite de cadastros por IP. O impacto é baixo: saber que alguém usa um app de estudo de inglês expõe pouco. O risco residual mais realista é o phishing direcionado. A correção completa (confirmação por e-mail) fica para quando o app tiver envio de e-mail. **Reavaliar se o app passar a guardar dados mais sensíveis ou ganhar envio de e-mail.**

# 🛡️ Achado 5 — Nome real de outros alunos no ranking

**Tipo:** exposição de dado pessoal
**Localização:** `GET /api/leaderboard`
**Evidência:** confirmada
**Detalhes:** o ranking mostrava o nome completo de até 30 alunos, **inclusive os que não estudaram na semana**, sem que eles tivessem escolhido aparecer.
**Impacto:** baixo
**Probabilidade:** baixa hoje, alta quando publicado
**Severidade:** informativa hoje, média quando publicado
**Confiança:** alta
**Referência:** CWE-359
**Status:** ✅ corrigido, coberto por testes e testado no app

| Opção | Decisão |
|---|---|
| Abreviar o nome | Não escolhida: o primeiro nome continuaria identificando |
| Apelido escolhido pelo aluno | Futuro |
| Aparecer no ranking só se quiser | **Adotada, com padrão oculto (opt-in)** |
| Tirar o `userId` da resposta | Melhoria futura (minimização de dados) |
| Mostrar só quem estudou na semana | Não escolhida |

**Correção:** privacidade desde a concepção (LGPD)
- Campo `showInLeaderboard` no `AppUser`, **falso por padrão**, inclusive para as contas que já existiam (`default false` no banco).
- Endpoint `PUT /api/me/leaderboard-visibility`. O campo é obrigatório: um corpo vazio recebe 400 em vez de ocultar o aluno sem querer.
- O ranking mostra só quem escolheu participar, mais o próprio aluno, que sempre vê a sua posição.
- Tela da liga com um cartão que explica o que fica visível (nome e XP da semana) e o botão "Participar da liga" ou "Sair da liga".

**Verificação:** 6 testes pela API (começa oculto; o oculto se vê; quem participa aparece; quem sai some; corpo vazio recebe 400; exige login). Também foi testado no app real sobre o banco local existente: a migração deixou as contas antigas ocultas, a escolha persiste depois de recarregar a página, e outro aluno vê ou deixa de ver conforme a escolha.

**Efeito na implantação:** ao subir esta versão, todos os alunos atuais somem da liga até escolherem participar. É o comportamento correto do opt-in, mas vale avisá-los.

# 🛡️ Achado 6 — Resultado das lições informado pelo app

**Tipo:** confiança no cliente
**Localização:** `POST /api/lessons/{id}/complete` (`ProgressService.complete()`)
**Evidência:** confirmada (código lido). O app envia `correct` e `total`, e o servidor calcula o XP sem conferir as respostas.
**Proteções existentes:** a lição precisa existir; `correct` não passa de `total` nem é negativo; a duração tem teto; itens desconhecidos são ignorados; uma lição normal rende no máximo 40 XP por envio.
**Impacto:** baixo (o ranking é só motivacional, sem prêmio, nota nem competição oficial)
**Probabilidade:** baixa hoje, média quando publicado
**Severidade:** informativa
**Confiança:** alta
**Referência:** CWE-602
**Status:** ✅ **risco aceito**

> **Registro de aceitação de risco:** o resultado das lições é informado pelo app e pode ser falsificado dentro dos limites acima: uma trapaça rende o mesmo que um desempenho perfeito. O impacto é baixo porque o ranking é só motivacional, e o Achado 5 tornou a participação opcional. Corrigir exigiria mover a correção das respostas para o servidor. **Reavaliar se o ranking passar a ter prêmio, nota ou competição oficial.**

# 🛡️ Achado 7 — XP sem limite na revisão e estouro de inteiro

**Tipo:** validação de entrada ausente e estouro numérico
**Localização:** `POST /api/review/complete`. Fórmula `xp = 5 + correct / 2`, sem limite para `total`; XP guardado como `int`.
**Evidência:** confirmada (código lido). Esta falha foi descoberta ao confirmar o Achado 6.
**Impacto:** médio. Uma requisição rendia cerca de 1 bilhão de XP e colocava o aluno no topo do ranking de todos. Uma segunda estourava o `int` e deixava o XP negativo, corrompendo os dados.
**Probabilidade:** baixa hoje, média quando publicado
**Severidade:** baixa hoje, **média** quando publicado
**Confiança:** alta
**Referência:** CWE-20; CWE-190
**Status:** ✅ corrigido e coberto por testes

| Opção | Decisão |
|---|---|
| Limite genérico no DTO | **Adotada** (camada 1) |
| Limite pelo tamanho real de cada tipo de sessão | **Adotada** (camada 2) |
| Exigir `total` igual ao número de exercícios | Descartada: frágil, porque a lição desafio varia conforme a semente |
| Trocar `int` por `long` | Desnecessária com os limites; exigiria migração do banco |

**Correção (defesa em profundidade):**
- **Camada 1:** `@Max(100)` em `correct` e `total`.
- **Camada 2:** no serviço, `total` vai até `ReviewService.SESSION_SIZE` (12) na revisão e até `MAX_LESSON_EXERCISES` (30) na lição.

Uma revisão forjada rende no máximo 11 XP, o mesmo que uma revisão perfeita real.

**Verificação:** 6 testes: o ataque original com o maior `int` recebe 400; revisão com 13 e lição com 31 e 1000 recebem 400; os usos legítimos no limite continuam funcionando. Um teste extra garante que nenhuma das 72 lições geradas ultrapassa o teto do servidor, para o limite nunca bloquear um aluno de verdade.

# 🛡️ Achado 8 — Login revela e-mails existentes pelo tempo de resposta

**Tipo:** enumeração de usuários por temporização
**Localização:** `POST /api/auth/login`. Com e-mail inexistente, o BCrypt não rodava e a resposta saía mais rápido.
**Evidência:** provável (deduzida do código; o tempo não foi medido)
**Impacto:** baixo
**Probabilidade:** baixa
**Severidade:** informativa
**Confiança:** média
**Referência:** CWE-208
**Status:** ✅ corrigido e coberto por testes

| Opção | Decisão |
|---|---|
| BCrypt contra um hash falso | Não escolhida |
| `AuthenticationManager` do Spring Security | **Adotada**, porque o projeto vai ganhar outras formas de login |
| Tempo mínimo ou atraso aleatório | Descartada: o atraso aleatório se anula com a média de muitas medições |
| Aceitar o risco | Descartada: a correção é barata |

**Correção:**
- O login passou a usar `AuthenticationManager` com `DaoAuthenticationProvider`, que roda o BCrypt contra um hash falso quando o e-mail não existe.
- Um `AppUserDetailsService` próprio carrega o aluno pelo e-mail.
- O limite de tentativas do Achado 3 continua valendo.
- Novas formas de login entram como outros providers.

**Verificação:** 5 testes. O BCrypt roda exatamente uma vez para e-mail inexistente e para senha errada, e as respostas são idênticas. Medir tempo seria instável, por isso o teste confere a causa.

**Efeito extra:** o Spring deixou de criar o usuário em memória com "senha gerada" que aparecia no log.

## Falsos positivos

O endereço padrão do emulador Android, um IP de exemplo na tela de login, o segredo fictício dos testes, os termos `tokens` (palavras dos exercícios) e `TOKEN_KEY` (nome de uma chave de armazenamento), e-mails de demonstração e de teste, e valores repetidos entre os `.env` e o script gerador (caminhos do banco, nome de usuário e placeholders). Nenhuma senha ou chave se repete fora dos `.env`.

## Resumo

**Severidade antes das correções:**

| Cenário | Crítica | Alta | Média | Baixa | Informativa |
|---|---|---|---|---|---|
| Hoje (local, sem usuários) | 0 | 0 | 0 | 2 | 6 |
| Se publicado sem correções | 0 | 1 | 2 | 1 | 4 |

**Status final:**

| Achado | Status |
|---|---|
| 1 — Caminhos locais no `launch.json` | ✅ corrigido |
| 2 — Rota do console do H2 | ✅ corrigido e testado |
| 3 — Sem limite de tentativas | ✅ corrigido e testado |
| 4 — Enumeração de e-mails no cadastro | ✅ risco aceito (mitigado pelo Achado 3) |
| 5 — Nome real no ranking | ✅ corrigido, testado e validado no app |
| 6 — Resultado informado pelo app | ✅ risco aceito (dentro dos limites confirmados) |
| 7 — XP sem limite na revisão | ✅ corrigido e testado |
| 8 — Enumeração pelo tempo do login | ✅ corrigido e testado |

**Testes:** a suíte foi de 13 para **49 testes**, todos passando. São 36 testes novos de segurança. O app compila sem erros de tipo.

## Lições desta análise

1. **Uma pergunta simples abriu uma rodada inteira.** "Documentar endpoints é brecha?" levou de "dados expostos" a falhas de autenticação, privacidade e lógica.
2. **Confirmar antes de aceitar um risco.** A aceitação do Achado 6 foi decidida com evidência "provável". Ler o código confirmou a decisão e revelou o Achado 7, que a decisão não cobria.
3. **Aceitar o risco é decisão por canal, não por achado.** A enumeração no cadastro custa caro para fechar e foi aceita (Achado 4). No login, a correção era barata e foi feita (Achado 8).
4. **Uma proteção pode criar um risco novo.** Bloquear a conta no banco permitiria que qualquer pessoa bloqueasse a conta de outra, e uma mensagem de bloqueio específica reabriria a enumeração.
5. **Um limite de segurança também precisa proteger o uso legítimo.** Um teste garante que nenhuma lição real ultrapassa o teto do servidor.
6. **Testar a causa quando o efeito é instável.** Medir tempo varia; contar as chamadas ao BCrypt não varia.

## Limitações

- Não havia detector automático (como o gitleaks). A busca foi feita com padrões e leitura manual.
- Os segredos dos `.env` foram só classificados, sem avaliar a força.
- Não foram analisados o banco H2 local, os áudios, as imagens do app nem as dependências (`node_modules` e bibliotecas Maven, sem checagem de CVEs).
- Os `.env` reais ficam em texto puro no disco. Se a pasta for sincronizada com uma nuvem ou incluída em backups, essas cópias saem do controle do projeto.
- O tempo de resposta do login não foi medido; a correção foi verificada pela causa.
- O app foi testado na versão web local, não em celular.
- A ausência de outros achados vale só para o que foi examinado e não garante que o sistema está seguro.

## Próximos passos

- Avisar os alunos de que a liga passou a ser opcional.
- Tirar o `userId` da resposta do ranking (minimização de dados).
- Quando houver envio de e-mail: confirmação de cadastro (reavaliar o Achado 4) e recuperação de senha.
- Antes de ter usuários reais: banco gerenciado em produção no lugar do H2.
- Quando houver proxy na frente da API: limite também na borda e `forward-headers-strategy` só com proxy confiável.
- Checagem de dependências com CVEs conhecidas (por exemplo, OWASP Dependency-Check e `npm audit`).