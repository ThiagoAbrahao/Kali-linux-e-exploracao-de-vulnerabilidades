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

* **O que ficou evidente:** Sem mecanismos de proteção na camada web (como limitação de taxa ou CAPTCHA), formulários de login ficam expostos a scripts automat
