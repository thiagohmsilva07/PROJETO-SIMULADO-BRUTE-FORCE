# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

## 📋 Sobre o Projeto

Breve descrição do objetivo do desafio: simular ataques de força bruta em ambiente controlado (Metasploitable 2 e DVWA), usando o Kali Linux e a ferramenta Medusa, para fins de estudo e conscientização sobre segurança.

> ⚠️ **Aviso**: Todos os testes foram realizados em ambiente de laboratório isolado (rede host-only), contra máquinas intencionalmente vulneráveis (Metasploitable 2 / DVWA). Nenhum sistema de terceiros foi atacado.

---

## 🎯 Objetivos de Aprendizagem

- [x] Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB)
- [x] Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado
- [x] Documentar processos técnicos de forma clara e estruturada
- [x] Reconhecer vulnerabilidades comuns e propor medidas de mitigação
- [x] Utilizar o GitHub como portfólio técnico

---

## 🖥️ Ambiente de Laboratório

| Máquina | Função | Sistema | IP |
|---|---|---|---|
| Kali Linux | Atacante | _preencher_ | _preencher_ |
| Metasploitable 2 | Alvo | _preencher_ | _preencher_ |

**Configuração de rede:** _descrever a rede host-only/interna usada no VirtualBox_

---

## 📁 Criação de Wordlists

### Arquivo de usuários (`users.txt`)

```bash
echo -e "user\nadmin\nadmin\nroot" > users.txt
```

### Arquivo de senhas (`pass.txt`)

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > pass.txt
```

---

## 🔑 Ataque 1 — Força Bruta em FTP

### Comando utilizado

```bash
# preencher
```

### Resultado

```
# preencher saída do Medusa/Hydra
```

### Observações

_descrever se houve sucesso, quais credenciais foram encontradas, tempo gasto, etc._

---

## 🌐 Ataque 2 — Força Bruta em Formulário Web (DVWA)

### Comando utilizado

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

### Resultado

```
# preencher saída completa do Medusa, incluindo credenciais válidas encontradas
```

### Observações

_descrever o resultado, se o login foi validado manualmente no DVWA, nível de segurança da DVWA usado (low/medium/high), etc._

---

## 🧑‍🤝‍🧑 Ataque 3 — Password Spraying em SMB com Enumeração de Usuários

### Enumeração de usuários

```bash
# preencher comando de enumeração (ex: enum4linux, smbclient, crackmapexec)
```

### Comando de password spraying

```bash
# preencher
```

### Resultado

```
# preencher
```

### Observações

_explicar a diferença entre brute force tradicional e password spraying, e por que essa técnica evita bloqueios de conta_

---

## ✅ Validação de Acessos

_descrever como foi confirmado que as credenciais encontradas realmente funcionam (login manual, captura de tela, etc.)_

---

## 🛡️ Recomendações de Mitigação

- [ ] Política de senhas fortes e únicas
- [ ] Bloqueio de conta após N tentativas (rate limiting / lockout)
- [ ] Autenticação multifator (MFA)
- [ ] Monitoramento e alertas de tentativas de login (SIEM/logs)
- [ ] Desabilitar enumeração de usuários (SMB null sessions, mensagens de erro genéricas)
- [ ] CAPTCHA em formulários de login web
- [ ] _adicionar outras recomendações específicas observadas_

---

## 📸 Evidências

Capturas de tela organizadas na pasta [`/images`](./images).

---

## 📚 Referências

- Documentação do Medusa
- Documentação do DVWA
- _adicionar outras fontes consultadas_

---

## 🧠 Conclusão

_resumo do que foi aprendido, dificuldades encontradas e próximos passos de estudo_
