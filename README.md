# 🔐 Miniguia de Cibersegurança com NotebookLM

## 📌 Contexto e Objetivos

Este caderno temático foi criado como parte do Bootcamp de Cibersegurança
da Riachuelo em parceria com a DIO, utilizando o NotebookLM como ferramenta
de aprendizagem ativa e organização do conhecimento.

**Assunto escolhido:** Fundamentos de Cibersegurança — Ataques de Força Bruta,
Análise de Vulnerabilidades e Segurança Defensiva.

**Objetivos:**
- Consolidar os conceitos aprendidos nas aulas do bootcamp
- Criar um material de revisão estruturado e reutilizável
- Praticar engenharia de prompts aplicada ao estudo técnico
- Organizar fontes confiáveis sobre o tema em um único caderno

---

## 📚 Curadoria de Fontes

As seguintes fontes abertas foram selecionadas e inseridas no NotebookLM:

| # | Fonte | Descrição |
|---|-------|-----------|
| 1 | [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Lista oficial das 10 vulnerabilidades web mais críticas |
| 2 | [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | Framework de segurança do Instituto Nacional de Padrões dos EUA |
| 3 | [Guia de Segurança — CERT.br](https://cartilha.cert.br/) | Cartilha de segurança para internet em português |
| 4 | [Kali Linux Documentation](https://www.kali.org/docs/) | Documentação oficial das ferramentas do Kali Linux |
| 5 | [MITRE ATT&CK Framework](https://attack.mitre.org/) | Base de conhecimento de táticas e técnicas de ataque reais |

---

## 🧪 Engenharia de Prompts e Cicatrizes

### Prompts utilizados no NotebookLM

**Prompt 1 — Conceito inicial:**
```
O que é um ataque de força bruta e quais são suas principais variações
(brute force, dictionary attack e password spraying)?
```
✅ Resultado: O NotebookLM trouxe definições claras com referência direta
às fontes inseridas, diferenciando bem cada tipo de ataque.

---

**Prompt 2 — Aprofundamento técnico:**
```
Como a ferramenta Medusa realiza ataques de força bruta e quais protocolos
ela suporta? Quais são suas diferenças em relação ao Hydra?
```
✅ Resultado: Boa comparação entre as ferramentas, com foco nos módulos
de protocolo suportados.

⚠️ Dificuldade encontrada: O NotebookLM limitou a resposta às fontes
inseridas. Como a documentação do Medusa não estava no caderno, a resposta
foi superficial. Solução: inseri a documentação oficial do Medusa como
fonte adicional e refiz o prompt.

---

**Prompt 3 — Aplicação prática:**
```
Quais medidas de mitigação são recomendadas pelo OWASP e pelo NIST para
prevenir ataques de força bruta em serviços web e de rede?
```
✅ Resultado: Resposta estruturada com referências diretas ao OWASP Top 10
e ao NIST CSF, ideal para a seção de recomendações do projeto.

---

**Prompt 4 — Glossário:**
```
Com base nas fontes do caderno, gere um glossário com os 10 principais
termos técnicos relacionados a ataques de força bruta e análise
de vulnerabilidades.
```
✅ Resultado: Glossário completo e bem referenciado — usado diretamente
na seção abaixo.

---

**Prompt 5 — Revisão:**
```
Crie um conjunto de perguntas de revisão sobre força bruta, enumeração
de usuários e medidas defensivas que eu possa usar para estudar antes
de uma prova ou entrevista técnica.
```
⚠️ Dificuldade encontrada: As primeiras perguntas geradas eram muito
genéricas. Refinei o prompt adicionando: "foque em cenários práticos
com Kali Linux e serviços FTP, SMB e HTTP" e o resultado melhorou
significativamente.

---

## 📖 Miniguia de Estudo

### Resumos Estruturados

**Ataques de força bruta**
São tentativas sistemáticas de adivinhar credenciais testando combinações
de usuários e senhas. As principais variações são:
- **Brute force puro:** testa todas as combinações possíveis
- **Dictionary attack:** usa listas de palavras conhecidas (wordlists)
- **Password spraying:** testa uma senha comum contra muitos usuários,
  evitando bloqueio de contas

**Enumeração de usuários (SMB)**
A enumeração via SMB permite listar usuários de um sistema sem autenticação
quando sessões nulas estão habilitadas. Ferramentas como enum4linux exploram
essa falha de configuração para mapear contas antes de um ataque direcionado.

**Segurança defensiva (Blue Team)**
A defesa contra força bruta envolve múltiplas camadas: bloqueio de conta
após tentativas falhas, rate limiting, MFA, monitoramento de logs e
desativação de protocolos legados como SMBv1 e FTP.

---

### 📝 Glossário

| Termo | Definição |
|-------|-----------|
| Brute Force | Ataque que testa todas as combinações possíveis de credenciais |
| Password Spraying | Teste de uma senha contra múltiplos usuários para evitar bloqueio |
| Wordlist | Lista de palavras/senhas usada em ataques de dicionário |
| Enumeração | Processo de listar recursos de um sistema (usuários, serviços, portas) |
| SMB | Protocolo de compartilhamento de arquivos em redes Windows |
| CVE | Identificador único de vulnerabilidades conhecidas publicamente |
| CVSS | Pontuação padronizada de severidade de vulnerabilidades (0 a 10) |
| Fail2ban | Ferramenta que bloqueia IPs após tentativas de login malsucedidas |
| MFA | Autenticação multifator — exige mais de um fator para login |
| Host-only | Tipo de rede virtual isolada, sem acesso à rede externa |
| Sessão nula | Conexão SMB anônima sem credenciais, explorada para enumeração |
| Payload | Código ou dado enviado em um ataque para executar uma ação |

---

### 🔁 Prompts Reutilizáveis para Revisão

Use estes prompts em qualquer sessão futura no NotebookLM ou em outra IA:

```
1. Explique a diferença entre brute force, dictionary attack e
   password spraying com exemplos práticos.

2. Quais são as principais ferramentas de força bruta disponíveis
   no Kali Linux e para quais protocolos cada uma é mais indicada?

3. Como o MITRE ATT&CK classifica ataques de força bruta?
   Qual é a técnica e o ID correspondente?

4. Quais configurações do SMB tornam um sistema vulnerável à
   enumeração anônima e como corrigi-las?

5. Descreva um plano de resposta a incidentes para um ataque de
   força bruta detectado em um servidor FTP corporativo.

6. Quais controles do NIST Cybersecurity Framework se aplicam
   diretamente à prevenção de ataques de força bruta?
```

---

## 🛠️ Ferramentas utilizadas

- **NotebookLM** — organização e curadoria do conhecimento com IA
- **Kali Linux** — ambiente de testes de segurança
- **Medusa v2.3** — ferramenta de força bruta
- **Metasploitable 2** — ambiente vulnerável para prática
- **enum4linux** — enumeração de usuários via SMB
- **VirtualBox** — virtualização em rede isolada (host-only)

---

## ✅ Conclusão

Este caderno temático demonstrou como a IA pode acelerar o aprendizado
técnico quando usada de forma estratégica. A engenharia de prompts foi
essencial para extrair respostas relevantes e referenciadas, e o processo
de refinamento dos prompts foi tão valioso quanto os resultados obtidos.
