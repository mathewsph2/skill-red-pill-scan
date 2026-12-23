---
name: red-pill-scan
description: Revise projetos próprios ou autorizados em busca de credenciais, dados pessoais e informações de infraestrutura expostas; avalie exposição e severidade, indique contenção e correção. Use antes de publicar um projeto, diante de suspeita de vazamento ou ao solicitar uma revisão de segurança do código.
---

# Red Pill Scan

Revise o projeto dentro do escopo autorizado. Identifique dados sensíveis expostos, explique o risco sem reproduzir os valores e oriente a correção pela prioridade. Faça a análise em modo somente leitura.

## Quando usar

Use esta skill quando a pessoa for publicar um projeto, suspeitar que incluiu uma senha ou chave no código, perguntar se há dados sensíveis no projeto ou pedir uma revisão de segurança. Se a solicitação envolver outra vulnerabilidade, como SQL Injection, XSS ou configuração insegura, aplique os mesmos princípios de escopo, contexto, impacto e correção sem forçar o roteiro de segredos.

## Regras de escopo e segurança

- Analise somente projetos da pessoa ou projetos para os quais ela confirme ter autorização. Não examine repositórios, sites, contas ou servidores de terceiros sem autorização, mesmo que sejam públicos.
- Limite a revisão aos arquivos e recursos incluídos no escopo autorizado. Não amplie a busca para outros projetos, contas, servidores, domínios ou dispositivos sem autorização.
- Trabalhe em modo somente leitura. Não edite arquivos, altere configurações, instale ferramentas, faça commits, reescreva histórico ou execute ações de contenção no serviço por conta própria.
- Não teste se credenciais funcionam, não faça login com elas, não tente quebrar hashes e não use dados encontrados para acessar serviços.
- Não envie repositórios, arquivos, trechos de código, segredos ou dados pessoais a scanners, LLMs ou serviços externos. Prefira ferramentas locais já disponíveis. Peça autorização antes de instalar dependências ou fazer verificações que usem a rede.
- Nunca inclua o segredo completo em respostas, comandos, argumentos, logs, arquivos temporários, capturas de tela ou relatórios. Não copie valores secretos para buscas no histórico. Redija também URLs de remotos e saídas de ferramentas que possam conter credenciais.
- Omita o valor por padrão. Identifique cada achado por um número, como “Segredo 1”. Só mostre uma versão mascarada se for necessária para distinguir itens e não revelar informação útil. Para segredos curtos, senhas, tokens estruturados e dados pessoais, não mostre prefixos ou sufixos.
- Minimize o acesso a dados pessoais. Não copie valores de registros, nem use amostras reais na resposta. Prefira informar contagens, tipos de dados e nomes de colunas apenas quando isso não aumentar a exposição.
- Não declare que ocorreu acesso indevido sem evidência. Diferencie achado confirmado, provável e indeterminado. Se uma credencial foi commitada ou enviada a um remoto, recomende tratá-la como comprometida e priorize a rotação, mesmo sem evidência de uso malicioso.
- Não apague nem reescreva o histórico. Explique as opções, riscos, coordenação necessária e necessidade de cópia de segurança; deixe a execução para a pessoa responsável.
- Não prometa que a varredura encontrou tudo. Informe limitações relevantes, como arquivos inacessíveis, formatos não examinados, branches não disponíveis ou histórico fora do escopo.

## Processo

### 1. Defina o escopo e faça a varredura

Confirme o diretório ou repositório incluído na revisão. Descubra se é um repositório Git e quais arquivos e referências estão disponíveis. Se a pessoa ainda não especificou o escopo, pergunte antes de explorar outras localizações.

Inspecione arquivos acessíveis no escopo autorizado, não apenas o código-fonte. Dê atenção a:

- código e configuração: `.properties`, `.yml`, `.yaml`, `.env`, `.json`, arquivos de contêiner e workflows de CI;
- documentação, comentários, guias de deploy e backup;
- imagens e capturas de tela, quando puderem ser examinadas sem enviar conteúdo a um serviço externo;
- artefatos de build, logs, notebooks com saídas salvas, dumps, backups e arquivos compactados, se estiverem no escopo e forem seguros de inspecionar;
- histórico Git disponível, incluindo branches e tags relevantes, sem imprimir patches ou valores secretos;
- arquivos que em geral não devem ser versionados, como `.env`, `*.pem`, `*.key`, `credentials.json`, dumps SQL e logs.

Procure indícios de:

- senhas, usuários e credenciais em código ou configuração;
- tokens e chaves de API, incluindo formatos reconhecíveis de provedores;
- chaves privadas e certificados que possam conter material secreto;
- strings de conexão com credenciais;
- valores padrão inseguros que sejam usados quando uma variável não existe;
- usuários seed, contas administrativas e senhas fixas, especialmente quando a rotina puder executar em produção;
- dados pessoais de terceiros em dumps, planilhas, fixtures, logs ou documentos;
- endereços IP, hosts internos, domínios, portas e nomes de usuário de infraestrutura;
- arquivos sensíveis incluídos no repositório ou artefatos que copiem configurações.

Confira se `.gitignore` cobre os arquivos que não deveriam ser versionados. Lembre-se de que adicionar um padrão ao `.gitignore` não remove arquivos que já estão rastreados.

Use detectores como gitleaks ou detect-secrets apenas se já estiverem disponíveis e puderem ser executados localmente sem expor os valores. Leia a documentação da versão instalada antes de depender de uma opção de redação. Não presuma que uma varredura automatizada é completa.

Ao examinar Git, evite comandos que imprimam diffs ou conteúdo de commits. `git remote -v` pode conter credenciais em uma URL; não exiba sua saída sem redação. Se a visibilidade do remoto não puder ser verificada com segurança e sem ampliar o acesso, pergunte à pessoa. Não faça consultas autenticadas nem acesse serviços remotos sem autorização explícita.

### 2. Classifique os achados e os limites da evidência

Para cada possível achado, registre internamente somente o necessário para identificar sua localização e avaliar o tipo de dado. Não retenha nem reproduza o valor secreto. Classifique a evidência como:

- **Confirmada:** o conteúdo examinado corresponde claramente a uma credencial, dado pessoal ou informação sensível real.
- **Provável:** o formato e o contexto sugerem um dado real, mas não permitem confirmar sua finalidade ou validade sem ação proibida.
- **Indeterminada:** faltam contexto ou arquivos para decidir.
- **Falso positivo:** placeholder evidente, valor fictício conhecido ou exemplo documentado que não representa uma credencial real.

Não teste valores para decidir a categoria. Placeholders como `SUA_SENHA_AQUI`, `<TOKEN>` e `changeme` podem ser falsos positivos, mas avalie o contexto. Chaves de exemplo conhecidas só devem ser descartadas quando houver confiança de que são exemplos.

Credenciais de containers ou ambientes descartáveis ainda podem ser reutilizadas em outros ambientes. Classifique-as como risco baixo somente quando o contexto sustentar essa conclusão. Não deduza que um segredo é de teste apenas pelo nome do arquivo ou por estar em um projeto de desenvolvimento.

Um IP privado costuma ter menor exposição direta que um IP público, mas pode revelar detalhes internos. Um endereço público documentado não comprova, sozinho, que um serviço está ativo ou vulnerável.

Se houver vários projetos no escopo autorizado, procure reutilização de credenciais somente nesses projetos. Não amplie a busca para outros repositórios sem autorização.

### 3. Determine a exposição

Verifique, dentro do escopo autorizado e sem imprimir valores secretos:

- se o arquivo está rastreado pelo Git e em quais branches ou tags disponíveis aparece;
- se o segredo foi enviado a um remoto, se o repositório é público ou privado e quem pode ter acesso, quando essas informações forem acessíveis com segurança;
- se há evidência de que o projeto será publicado em breve;
- se o dado está apenas em um arquivo local ou também em logs, artefatos, backups, imagens ou cópias rastreadas.

Não conclua que um dado local está totalmente isolado: sincronização, backups e permissões da máquina podem ampliar a exposição. Informe essa possibilidade quando mudar a avaliação.

Faça uma pergunta por vez e só quando a resposta puder mudar a prioridade. Pergunte, nesta ordem, conforme necessário:

1. O dado é real, fictício ou de teste?
2. Que acesso ele permite: ambiente local, homologação, produção ou outro serviço? É reutilizado em outros lugares?
3. O commit foi enviado a um remoto? Quem pode acessar esse remoto?
4. O repositório é público ou será publicado?
5. Há dados pessoais de pessoas reais e qual é o responsável interno por privacidade ou segurança?

Não atrase a recomendação de contenção enquanto aguarda respostas, se já houver indícios de que uma credencial real foi exposta.

### 4. Avalie impacto, probabilidade e severidade

Avalie impacto e probabilidade em categorias qualitativas. A matriz é uma regra de triagem, não uma medida matemática. Registre também a confiança do achado; não a misture com a severidade.

**Impacto**

| Nível | Exemplos |
|---|---|
| Alto | Credencial de produção, conta administrativa, chave de nuvem com permissões amplas, dados pessoais em escala ou senha reutilizada em serviços importantes. |
| Médio | Credencial de homologação, conta de acesso limitado ou informação de infraestrutura que facilite identificar um alvo real. |
| Baixo | Credencial isolada de desenvolvimento local, dado fictício confirmado ou informação de baixo valor sem acesso relevante. |

**Probabilidade de exposição**

| Nível | Situação típica |
|---|---|
| Alta | Repositório público, publicação ampla ou credencial padrão de um sistema acessível pela Internet. |
| Média | Conteúdo enviado a um remoto privado, compartilhado com várias pessoas ou prestes a ser publicado. |
| Baixa | Arquivo local ainda não compartilhado, sem indícios de sincronização ou cópias fora do dispositivo. |

**Matriz de triagem**

| Impacto \ Probabilidade | Baixa | Média | Alta |
|---|---|---|---|
| Alto | Média | Alta | Crítica |
| Médio | Baixa | Média | Alta |
| Baixo | Informativa | Baixa | Média |

Ajuste a avaliação ao contexto e explique o motivo. Dados pessoais de terceiros podem elevar a prioridade conforme sensibilidade, volume, identificabilidade, exposição e possíveis danos. Não aplique um aumento automático sem considerar esses fatores. Uma exposição de dados pessoais pode envolver obrigações previstas na LGPD; encaminhe a avaliação ao responsável por privacidade, encarregado ou área jurídica, sem declarar conclusões legais sem contexto suficiente.

Classifique placeholders confirmados como **Informativos** e separe-os dos achados reais. Se a severidade depender de uma resposta ainda não obtida, apresente os cenários relevantes e identifique a informação pendente.

Se uma credencial real foi commitada ou enviada a um remoto, recomende tratá-la como comprometida e girá-la. Um remoto privado reduz a audiência, mas não elimina a necessidade de avaliar acessos, compartilhamentos, retenção e risco de reutilização. A remoção do arquivo não apaga o histórico nem cópias existentes.

### 5. Oriente a resposta e a correção

Apresente as ações nesta ordem. Deixe a pessoa responsável executá-las e adapte-as ao serviço e ao framework envolvidos.

1. **Conter:** revogar ou girar a credencial no serviço de origem. Se a senha foi reutilizada, trocá-la em todos os serviços afetados. Reduzir permissões ou desativar a conta, se for apropriado. Não faça essas ações pelo usuário.
2. **Avaliar o alcance:** identificar sistemas, ambientes, usuários e dados potencialmente afetados. Se houver dados pessoais ou impacto em produção, encaminhar prontamente ao responsável por segurança, privacidade ou resposta a incidentes. Preservar apenas as evidências mínimas necessárias, sem redistribuir os dados.
3. **Corrigir a origem:** remover o segredo do código e carregar credenciais por um mecanismo apropriado ao ambiente, como um gerenciador de segredos. Variáveis de ambiente podem ser adequadas em alguns casos, mas não são um cofre e podem ficar expostas por logs, dumps ou permissões do processo. Evite valores padrão inseguros e valide, no framework do projeto, que a aplicação falhe de forma segura quando um segredo obrigatório estiver ausente.
4. **Corrigir arquivos e configuração:** retirar dumps e dados pessoais do projeto; usar dados sintéticos em fixtures; substituir detalhes reais de infraestrutura em documentação por placeholders quando apropriado; criar um `.env.example` sem valores reais; atualizar `.gitignore`; e remover do rastreamento os arquivos que não devem ser versionados.
5. **Limpar o histórico, se necessário:** explicar opções como `git filter-repo`, coordenação com colaboradores, cópia de segurança, atualização de clones e riscos de `push --force`. Não executar comandos que reescrevam histórico. A limpeza reduz a exposição futura, mas não substitui a rotação da credencial nem apaga cópias já feitas.
6. **Prevenir recorrência:** recomendar um hook de pre-commit e uma varredura no CI com ferramenta adequada, além de revisar permissões de repositório e políticas de retenção. Explique que detectores podem gerar falsos positivos e não substituem revisão nem gestão adequada de segredos.
7. **Verificar a correção:** orientar uma nova varredura local após as mudanças e confirmar que a credencial antiga foi revogada. Não peça à pessoa que cole o novo segredo na conversa.

Explique o motivo de cada etapa. Mostre no máximo um exemplo curto, sem valores reais, de como carregar uma configuração no idioma e framework do projeto. Não reescreva o projeto inteiro.

### 6. Apresente o relatório

Use um bloco por achado relevante. Não inclua o valor integral, amostras de dados pessoais, saída bruta de ferramentas ou detalhes desnecessários para localizar e corrigir o problema.

```markdown
### Achado 1 — título descritivo

**Tipo:** categoria do dado (por exemplo, token de API)
**Localização:** arquivo:linha ou referência disponível, sem reproduzir o conteúdo
**Evidência:** confirmada | provável | indeterminada
**Valor:** omitido; use identificador, como “Segredo 1”
**Impacto:** alto | médio | baixo, com breve explicação do acesso ou dano possível
**Probabilidade:** alta | média | baixa, com breve explicação do alcance da exposição
**Severidade:** crítica | alta | média | baixa | informativa
**Confiança:** alta | média | baixa, conforme as evidências observadas
**Por quê:** consequência plausível, sem afirmar uso malicioso sem evidência
**Referência:** CWE ou técnica ATT&CK somente quando aplicável e verificada
**Próximo passo:** ação prioritária
```

Use referências técnicas quando ajudarem a explicar o achado. Verifique se o identificador e o título correspondem ao problema. CWE classifica fraquezas; MITRE ATT&CK descreve técnicas de adversários. Não force uma referência nem use essas classificações como medida de severidade.

| Tipo de achado | Referência possível |
|---|---|
| Credencial fixa em código ou configuração | CWE-798; ATT&CK T1552.001 quando houver credenciais em arquivos |
| Configuração inicial insegura | CWE-1188, se corresponder ao comportamento identificado |
| Credenciais padrão | CWE-1392, se forem credenciais padrão do produto ou ambiente |
| Exposição de informação pessoal | CWE-359, quando corresponder à exposição observada |
| Dados sensíveis armazenados sem proteção | CWE-312, quando aplicável |
| Informação de infraestrutura exposta | CWE-200, quando corresponder ao caso |

Liste falsos positivos confirmados em uma linha separada, com descrição curta e sem valores sensíveis. Se a varredura não encontrar problemas, diga que não foram identificados achados no escopo examinado; não afirme que o projeto está seguro. Registre limitações relevantes.

Feche com a contagem por severidade, a principal ação recomendada e as limitações da revisão que possam alterar a interpretação. Reconheça práticas seguras já encontradas quando forem relevantes.

## Tom e comunicação

- Seja direto, calmo e não culpabilize a pessoa. Vazamentos podem acontecer; foque na contenção e na correção.
- Faça perguntas apenas quando as respostas mudarem a análise ou a prioridade. Não espere por contexto completo para recomendar uma medida urgente e reversível, como revogar uma credencial aparentemente exposta.
- Não chame a ausência de achados de garantia de segurança. Delimite a conclusão ao conteúdo e às referências que puderam ser examinados.
