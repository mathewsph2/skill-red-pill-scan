# 💊 Red Pill Scan

> "Você toma a pílula vermelha e descobre o que o seu repositório está escondendo."

Skill do DIO Agent que revisa **projetos seus ou que você está autorizado a analisar** em busca de dados sensíveis expostos: senhas, tokens, chaves de API, chaves privadas, strings de conexão, valores padrão inseguros, usuários seed com senha fixa, dados pessoais de terceiros e detalhes de infraestrutura. Ela explica o risco de cada achado e conduz você pela correção, na ordem que um profissional de segurança seguiria.

## Por que essa skill existe

Credenciais esquecidas no código estão entre as falhas mais comuns em projetos reais. Robôs varrem o GitHub o tempo todo atrás delas, e uma chave de nuvem publicada pode ser usada em minutos.

Uma ferramenta automática encontra o segredo. Esta skill vai além: ela ensina **por que** aquilo é um risco, **quão grave** ele é no seu caso e **o que fazer primeiro**.

## Como ela funciona

1. **Define o escopo e varre** o projeto inteiro: código, configuração, documentação, imagens, artefatos de build, dumps e o histórico do Git, sem imprimir diffs nem valores secretos. Se houver vários projetos no escopo, procura senhas reutilizadas entre eles.
2. **Classifica a evidência** de cada achado como confirmada, provável, indeterminada ou falso positivo, sem nunca testar o valor para decidir.
3. **Determina a exposição:** o arquivo está no Git? Foi para um remoto? O remoto é público? Existem cópias em backups, logs ou imagens? Pergunta só o que muda a prioridade, uma pergunta por vez, e não atrasa uma contenção urgente esperando respostas.
4. **Avalia impacto e probabilidade** e cruza os dois numa matriz de triagem para chegar à severidade, de Informativa a Crítica. A confiança no achado é registrada à parte, sem se misturar com a severidade. Dados pessoais de terceiros podem elevar a prioridade conforme sensibilidade, volume e exposição, e casos que envolvem a LGPD são encaminhados a quem responde por privacidade.
5. **Orienta a resposta** em sete passos: conter → avaliar o alcance → corrigir a origem → corrigir arquivos e configuração → limpar o histórico, se necessário → prevenir → verificar a correção.
6. **Entrega um relatório** sempre no mesmo formato, com as limitações da revisão, para comparar casos.

## Regras de segurança

- Analisa **apenas projetos seus ou autorizados**, e só dentro do escopo combinado. Repositórios, sites, contas e servidores de terceiros estão fora.
- Trabalha em **modo somente leitura**: não edita arquivos, não faz commits, não instala ferramentas e não executa a contenção por você.
- **Nunca mostra o segredo**, nem mascarado. Cada achado ganha um identificador, como "Segredo 1".
- **Não expõe dados pessoais:** em dumps e planilhas, informa contagens, tipos de dado e nomes de colunas, nunca valores.
- Não testa se uma credencial funciona, não faz login com ela e não tenta quebrar hashes.
- Não envia código, segredos nem dados a scanners ou serviços externos. Prefere ferramentas locais e pede autorização antes de usar a rede.
- Não reescreve o histórico do Git: explica as opções e os riscos e deixa a decisão com você.
- Não afirma que houve ataque sem evidência e **não promete que encontrou tudo**. "Nenhum achado" vale só para o que foi examinado.

## A regra de ouro

**Segredo que foi para um repositório remoto deve ser tratado como comprometido.** Apagar o arquivo não resolve, porque ele continua no histórico e em cópias que você não controla. A primeira correção é revogar ou trocar a credencial. Limpar o código vem depois.

## Experimente pedir

- "Posso subir esse projeto pro GitHub? Tem algo sensível aqui?"
- "Acho que commitei minha chave da API, e agora?"
- "Faz uma revisão de segurança nos arquivos de configuração."

## Referências

- [CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html)
- [CWE-200: Exposure of Sensitive Information](https://cwe.mitre.org/data/definitions/200.html)
- [CWE-1188: Initialization of a Resource with an Insecure Default](https://cwe.mitre.org/data/definitions/1188.html)
- [CWE-1392: Use of Default Credentials](https://cwe.mitre.org/data/definitions/1392.html)
- [CWE-359: Exposure of Private Personal Information](https://cwe.mitre.org/data/definitions/359.html)
- [CWE-312: Cleartext Storage of Sensitive Information](https://cwe.mitre.org/data/definitions/312.html)
- [MITRE ATT&CK T1552.001: Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- Ferramentas para o hook de pre-commit e para o CI: [gitleaks](https://github.com/gitleaks/gitleaks) e [detect-secrets](https://github.com/Yelp/detect-secrets)

---

- O roteiro que o agente segue está em [`SKILL.md`](SKILL.md).

- Um exemplo prático do uso dessa skill desenvolvida para o desafio está em  [`Estudo-de-Caso.md`](Estudo-de-Caso.md).
