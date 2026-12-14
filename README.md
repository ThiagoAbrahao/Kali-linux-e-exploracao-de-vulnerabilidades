# 🛡️ Laboratório de Segurança: Testes de Força Bruta com Medusa e Kali Linux

Este repositório reúne a documentação, os comandos utilizados e as evidências práticas do desafio de cibersegurança (DIO). O objetivo aqui foi simular cenários reais de ataques de força bruta e *password spraying* em um ambiente totalmente controlado e isolado, entendendo na prática como essas falhas ocorrem e, principalmente, como proteger os serviços contra elas.

---

## 🖥️ Como o Ambiente foi Montado

Para rodar os testes com segurança sem expor nada para fora, subi duas máquinas virtuais no **Oracle VirtualBox** comunicando-se exclusivamente através de uma rede isolada (**Host-Only**):

* **Máquina Atacante:** Kali Linux (utilizando principalmente a ferramenta **Medusa** e utilitários de enumeração).
* **Máquina Alvo:** Metasploitable 2 (sistema intencionalmente vulnerável, onde também acessei a aplicação web **DVWA** — *Damn Vulnerable Web Application*).

> **Aviso:** Todos os testes registrados aqui foram executados exclusivamente em ambiente local de laboratório para fins de estudo e aprendizado.

---

## 🧪 Cenários Executados

Durante os testes, criei wordlists personalizadas de usuários e senhas e explorei três vetores diferentes:

### 1. Força Bruta no Serviço FTP
O primeiro teste foi direcionado ao servidor **FTP** rodando no Metasploitable 2. Usando o **Medusa** com listas simples de usuários e senhas comuns, foi possível automatizar as tentativas de autenticação até encontrar credenciais válidas e confirmar o acesso ao servidor de arquivos.

* **O que ficou evidente:** Serviços que permitem tentativas ilimitadas de login sem bloqueio ou atraso facilitam muito a descoberta de senhas fracas ou padrão.

### 2. Automação de Tentativas em Formulário Web (DVWA)
No segundo cenário, o foco foi a aplicação web **DVWA** (configurada no nível de segurança *Low*). A ideia aqui foi simular ataques automatizados diretamente na página de login HTTP, enviando requisições sucessivas com combinações da wordlist até identificar a resposta de sucesso da aplicação.

* **O que ficou evidente:** Sem mecanismos de proteção na camada web (como limitação de taxa ou CAPTCHA), formulários de login ficam expostos a scripts automatizados.

### 3. Enumeração e Password Spraying em SMB
Por fim, realizei testes no protocolo **SMB** (compartilhamento de arquivos/rede). Em vez de testar centenas de senhas em um único usuário — o que geralmente dispara bloqueios de conta rápido —, primeiro enumerei usuários válidos no sistema e depois apliquei a técnica de **Password Spraying** com o Medusa: testei poucas senhas muito comuns contra toda a lista de usuários identificados.

* **O que ficou evidente:** O *password spraying* é especialmente perigoso em ambientes corporativos porque contorna políticas tradicionais de bloqueio por tentativas consecutivas na mesma conta, explorando usuários que mantêm senhas previsíveis.

---

## 📂 Estrutura do Repositório

Organizei os arquivos deste projeto da seguinte forma para facilitar a visualização:

* `README.md` — Este documento com o resumo dos testes e conclusões.
* `/images` — Capturas de tela mostrando os comandos executados no terminal, os scripts/wordlists utilizados e os resultados obtidos em cada etapa (FTP, DVWA e SMB).

---

## 🖼️ Evidências dos Testes

* **Configuração de Rede e Reconhecimento:** ![Ambiente](imagens/virtualbox.png)`
* **Teste FTP:** ![FTP](imagens/ftp.png)
* **Teste DVWA:** ![DVWA](imagens/dvwa1.png)
* **Teste SMB:** ![SMB](imagens/smb.png)

---

## 🔍 Vulnerabilidades Identificadas e Medidas de Mitigação

Durante os testes no laboratório, ficou claro que ataques de força bruta e *password spraying* não dependem de técnicas super complexas quando o ambiente tem brechas básicas de configuração e autenticação. Abaixo estão as principais vulnerabilidades observadas nos cenários testados e como mitigar cada uma:

* **Senhas fracas, padrão ou previsíveis (`123456`, `password`, `qwerty`, `msfadmin`):** Contas com credenciais simples ou repetidas em vários usuários facilitam tanto o ataque direto quanto o *password spraying*.
  * **Mitigação:** Exigir senhas mais longas e complexas, bloquear senhas padrão/comuns e adotar MFA (autenticação multifator) sempre que possível.
* **Ausência de bloqueio ou limitação de tentativas de login:** Serviços que aceitam centenas de tentativas seguidas sem atraso ou bloqueio deixam o ataque automatizado rodar livremente.
  * **Mitigação:** Configurar bloqueio temporário de conta ou IP após falhas repetidas, usar *rate limiting* e implementar ferramentas como *Fail2Ban* em servidores Linux.
* **Formulários web sem proteção contra automação (cenário DVWA):** Páginas de login sem limitação de requisições, atraso progressivo ou desafio anti-bot permitem testar combinações de usuário e senha de forma automatizada.
  * **Mitigação:** Aplicar *rate limiting* na rota de login, adicionar atraso após erros consecutivos e usar CAPTCHA ou bloqueio temporário em caso de comportamento suspeito.
* **Exposição de informações e serviços legados em rede/SMB:** A enumeração via SMB pode revelar usuários, grupos e detalhes do sistema que ajudam a montar ataques mais direcionados, e protocolos antigos como FTP puro ou SMBv1 trazem riscos extras.
  * **Mitigação:** Restringir o acesso ao SMB apenas às redes e máquinas necessárias, desativar versões legadas inseguras, preferir SFTP/FTPS no lugar de FTP sem criptografia e monitorar logs de autenticação para detectar varreduras logo no início.
