# Documentação de Ataque de Força Bruta (DIO)

> **Aviso:** Este documento registra testes realizados em ambiente controlado de laboratório com Kali Linux contra máquina alvo Metasploitable na rede local com fins exclusivamente educacionais e de conscientização em segurança defensiva.

---

## Sumário


1. [Reconhecimento e Enumeração](#reconhecimento-e-enumeração)
2. [Preparação das Wordlists](#preparação-das-wordlists)
3. [Exploração e Validação de Acesso](#exploração-e-validação-de-acesso)
4. [Vulnerabilidades e Riscos Identificados](#vulnerabilidades-e-riscos-identificados)
5. [Sugestões de Prevenção e Mitigação](#sugestões-de-prevenção-e-mitigação)
6. [Ataque 3: Força Bruta em Formulário Web (Medusa + DVWA)](#ataque-3-força-bruta-em-formulário-web-medusa--dvwa)

---


## Reconhecimento e Enumeração

### 1. Teste de Conectividade

Foi verificada a conectividade com o host alvo utilizando `ping`:

O alvo respondeu aos 3 pacotes enviados com `0%` de perda (`ttl=64`).

![Teste de conectividade ICMP com ping](Imagens/1.png)

### 2. Varredura de Portas e Serviços (Nmap)

Em seguida, foi executado o `nmap` nas portas `21,22,80,445,139`:


![Resultado da varredura Nmap](Imagens/2.png)

---

## Preparação das Wordlists

Foram criados dois arquivos de lista simples para o ataque de força bruta:

- **`users.txt`** contendo `user`, `msfadmin`, `admin` e `root`:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

![Criação da lista de usuários users.txt](Imagens/3.png)

- **`pass.txt`** contendo `123456`, `password`, `qwerty` e `msfadmin`:

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

![Criação da lista de senhas pass.txt](Imagens/4.png)

---

## Exploração e Validação de Acesso

### 1. Ataque de força bruta com Medusa

Foram testadas as combinações de `users.txt` e `pass.txt` contra o módulo `ftp`:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

O serviço não impôs bloqueio ou limitação de tentativas, permitindo a descoberta da credencial válida:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

![Execução do Medusa descobrindo credenciais válidas no FTP](Imagens/5.png)

### 2. Validação do Acesso FTP

As credenciais obtidas foram confirmadas com uma conexão manual via cliente `ftp`:

```bash
ftp 192.168.56.101
```

Após informar usuário e senha `msfadmin`, o servidor retornou `230 Login successful.`, concedendo acesso à sessão `ftp>`.

![Login bem-sucedido no servidor FTP](Imagens/6.png)

### 3. Utilizando as Credenciais no SMB

É possível executar o mesmo comando de força bruta utilizado no método ftp, trocando o método (-m) para smb, para verificar quais são as credenciais desta porta.
Nesta parte do curso, é ensinado a realizar ataques de spraying de credenciais, que consistem em tentar menos senhas para vários usuários, com o objetivo de evitar bloqueios automáticos.
Como se sabe que é o mesmo login e senha para todos os métodos, não foi executado o comando novamente.
Neste caso, foi executado o comando `smbclient` listando os compartilhamentos (`-L`):

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

Com o usuário `msfadmin`, a autenticação foi aceita via **SMB1** no servidor `Samba 3.0.20-Debian`, expondo os compartilhamentos `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin` (`Home Directories`).

![Enumeração de compartilhamentos SMB com as mesmas credenciais](Imagens/7.png)

---

## Vulnerabilidades e Riscos Identificados

1. Credenciais fracas e padrão;
2. Permissão de múltiplas tentativas paralelas consecutivas sem bloqueio de IP ou atraso progressivo;
3. Portas abertas para qualquer tentativa de ataque;

---

## Sugestões de Prevenção e Mitigação

### 1. Política de Senhas e Gestão de Contas
- Substituir imediatamente senhas padrão e proibir senhas iguais ao nome de usuário ou presentes em listas comuns.
- Exigir senhas longas, complexas e únicas por serviço, utilizando gerenciadores de senhas ou autenticação baseada em chaves (quando aplicável).
- Desabilitar ou remover contas de teste/padrão em ambientes de produção.

### 2. Proteção contra Força Bruta
- Implementar ferramentas para monitorar logs de autenticação e bloquear automaticamente IPs após determinado número de falhas consecutivas.
- Configurar limites de conexão e tentativas.


### 3. Verificação de Portas e Princípio do Menor Privilégio
- Evitar o compartilhamento de contas locais entre múltiplos serviços (FTP, SMB, SSH).
- Restringir diretórios acessíveis e limitar permissões de leitura/escrita apenas ao estritamente necessário.
- Verificar e manter as portas, principalmente as utilizadas neste teste, fechadas.

---
## Ataque 3: Força Bruta em Formulário Web (Medusa + DVWA)

### 3.1 Reconhecimento do Formulário Alvo

Antes de configurar a ferramenta de força bruta, foi inspecionado o tráfego de rede da página de login do DVWA (`http://192.168.56.101/dvwa/login.php`) pelo DevTools do navegador:

- **Método:** `POST` para `login.php`
- **Campos enviados:** `username`, `password`, `Login=Login`
- **Indicador de falha na resposta:** mensagem `Login failed`

![Inspeção do formulário de login do DVWA na aba Network](Imagens/Captura%20de%20tela%202026-11-10%20045637.png)

### 3.2 Ajustes e Execução do Medusa

Foram realizados testes de força bruta utilizando listas de usuários (`users.txt`) e senhas (`pass.txt`), assim como no método ftp, porém alterando estes arquivos para que eles contenham as credenciais corretas para a página do DVWA, obtidas com uma simples inspeção de página no próprio HTML da página:

![Comando inicial medusa -M http](Imagens/Captura%20de%20tela%202026-11-10%20044451.png)

Execução ajustada do `medusa` com o módulo `web-form` contra `192.168.56.101`:

![Execução ajustada do Medusa com módulo web-form](Imagens/Captura%20de%20tela%202026-11-10%20054629.png)

Após a execução do comando, o resultado obtido não foi o esperado, pois houve falsos positivos. Lembrando que, no caso do DVWA, nós sabíamos as credenciais previamente.
OBS: o que está documentado aqui foram tentativas diferentes das aulas, porém o máximo que consegui foram estes resultados, utilizando tanto os comandos das aulas quanto estes.

### 3.3 Sugestões de Prevenção à Força Bruta em Formulários Web

- **CAPTCHA / Desafios Anti-Bot:** exigir desafio (ex.: Turnstile/reCAPTCHA) após múltiplas tentativas malsucedidas.
- **Tokens Anti-CSRF no Login:** incluir tokens únicos por sessão/requisição no formulário de login, dificultando automações simples de requisição `POST`.
- **Política de Senhas Fortes:** proibir senhas comuns/vazadas (como `123456`, `password`, `qwerty`) e exigir autenticação multifator.
- **Mensagens de Erro Genéricas:** retornar respostas consistentes sem vazar se o usuário existe.




