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
* `/wordlists` — Listas de usuários e senhas criadas para os testes de laboratório.
* `/images` — Capturas de tela mostrando os comandos executados no terminal, os scripts/wordlists utilizados e os resultados obtidos em cada etapa (FTP, DVWA e SMB).

---

## 🖼️ Evidências dos Testes

*(Espaço reservado para vincular suas imagens da pasta `/images` após fazer o upload no GitHub — basta ajustar os nomes dos arquivos abaixo)*

* **Configuração de Rede e Reconhecimento:** `![Ambiente](images/ambiente.png)`
* **Ataque de Força Bruta no FTP:** `![Teste FTP](images/teste-ftp.png)`
* **Automação de Login no DVWA:** `![Teste DVWA](images/teste-dvwa.png)`
* **Password Spraying no SMB:** `![Teste SMB](images/teste-smb.png)`

---

## 🛡️ Como Mitigar esses Ataques na Prática

Mais importante do que executar os ataques é saber como evitá-los. Com base no que foi observado nos testes, as principais medidas de defesa são:

1. **Políticas de Senhas Fortes:** Exigir senhas longas, complexas e proibição de senhas padrão ou já conhecidas em vazamentos.
2. **Bloqueio e Limitação de Tentativas (Rate Limiting / Account Lockout):** Configurar ferramentas como *Fail2Ban* no Linux e políticas de bloqueio temporário após poucas falhas de login para frear tanto força bruta quanto *password spraying*.
3. **Autenticação Multifator (MFA):** Adicionar uma segunda camada de verificação impede que o invasor entre mesmo que descubra a senha.
4. **Desativar Protocolos Inseguros e Reduzir Superfície de Exposição:** Substituir FTP puro por SFTP/FTPS, restringir o acesso ao SMB apenas às redes internas necessárias e desativar versões antigas do protocolo (como SMBv1).
5. **Proteção em Aplicações Web:** Implementar tokens anti-CSRF, atrasos progressivos (*throttling*) após erros de senha e CAPTCHA em formulários de autenticação.
6. **Monitoramento e Logs:** Acompanhar tentativas repetidas de falha de autenticação nos logs do sistema para identificar varreduras e ataques logo no início.
