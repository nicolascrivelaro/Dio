# Projeto DIO: testes de autenticação com Kali e Medusa

Esta atividade prática demonstra reconhecimento de serviços e testes controlados de autenticação em ambientes de laboratório. Os testes serão feitos com contas descartáveis; não serão usadas senhas reais nem o painel do Pi-hole.

## Ambiente

Kali Linux NetHunter no Moto G84 (ARM64), conectado ao servidor de laboratório Boshi por Tailscale. Segundo o ambiente informado, Nmap, Medusa e ferramentas SMB já estão instalados.

## Etapas e checkpoint — 02/12/2026

- Reconhecimento Nmap e enumeração SMB: concluídos conforme resultados registrados.
- Login da conta descartável `dio_lab`: confirmado com `smbclient -m SMB3`; acesso a `dados` continua restrito à conta `nas`.
- Medusa `smbnt`: não concluiu. A negociação automática retorna código desconhecido e o modo SMB2 falha na negociação, embora o servidor aceite SMB2_02–SMB3. Sem resultado Medusa válido.
- A conta `dio_lab` permanece no contêiner Samba; nenhuma configuração do serviço foi alterada. Remoção da conta e limpeza de `/tmp/dio-medusa-smb.txt` no Kali estão pendentes.
- Próximo passo: retomar com a limpeza das credenciais temporárias e preparar FTP isolado, sem instalar serviço no Boshi. DVWA e mitigação seguem pendentes.

O repositório guarda comandos e resultados. As saídas compartilhadas até agora foram transcritas; não há capturas ou arquivos brutos em `evidencias/`.

## Atualizacao - 04/12/2026

- Etapa SMB encerrada: conta dio_lab removida, lista temporaria apagada, evidencias brutas salvas em evidencias/.
- Proximo passo: preparar FTP isolado, sem instalar servico no Boshi.
- Fase FTP em montagem: vsftpd local no Kali (localhost), conta descartavel criada; teste pendente para o estudante rodar.
- FTP: teste automatizado com Medusa concluido com sucesso (04/12); limpeza do FTP pendente.
- FTP: etapa encerrada e limpa (04/12).
- DVWA: acesso HTTP local e pela WLAN verificado; o PC `.191` ja recebeu `/login.php` com HTTP 200. Usar explicitamente `http://192.168.2.187:42001`; detalhes e causa das falhas anteriores em `resultados.txt`.

## Estado atual — 05/12/2026

### Escopo da atividade

A atividade pede: força bruta em FTP, tentativas automatizadas em formulário web (DVWA), password spraying em SMB com enumeração de usuários, wordlists simples, validação de acessos, recomendações de mitigação, documentação em README e publicação de repositório público no GitHub.

### Adaptação do laboratório

O enunciado permite adaptar o laboratório à realidade do aluno. O projeto foi feito no Moto G84, Android 17, com Termux e Kali NetHunter ARM64 em chroot, sem VirtualBox e sem duas VMs. Não foram usadas VMs: o isolamento veio de contêineres descartáveis no Boshi (SMB) e do chroot do Kali com serviços em localhost (FTP e DVWA).

### O que foi executado

- Reconhecimento Nmap e enumeração SMB no Boshi; evidências brutas em `evidencias/`.
- Teste FTP com Medusa em localhost (127.0.0.1:21), com conta descartável; evidência redigida em `evidencias/`.
- DVWA instalado e iniciado no Kali (MariaDB, nginx na porta 42001, PHP 8.4); formulário Brute Force inspecionado manualmente; módulo web-form do Medusa consultado e testado com senhas inválidas, com validação independente da detecção de sucesso (ACCOUNT FOUND para a credencial válida no nível Low) e validação final no nível Impossible.

### O que teve sucesso confirmado

- Enumeração SMB anônima (compartilhamentos e usuário listados; acesso anônimo ao conteúdo negado).
- Autenticação SMB da conta de laboratório confirmada com smbclient em SMB3.
- Autenticação FTP manual (230 Login successful) e teste automatizado com Medusa (ACCOUNT FOUND) — credencial de laboratório identificada, sem registro do valor da senha.
- DVWA acessível em http://127.0.0.1:42001 e pela WLAN; login manual validado; resposta de falha do formulário identificada.
- Detecção de sucesso do módulo web-form validada (ACCOUNT FOUND para a credencial válida no nível Low).
- Mitigação demonstrada no nível Impossible (bloqueio após falhas consecutivas, com orientação de aguardar 15 minutos).

### O que foi tentado, mas não concluiu

- Medusa `smbnt`: negociação SMB não concluída; resultado inconclusivo, registrado como limitação da ferramenta neste ambiente.

### Mitigações (uma demonstrada; demais, recomendações não implementadas)

Bloqueio temporário após falhas consecutivas demonstrado no nível Impossible do DVWA (ver `resultados.txt` e `evidencias/dvwa-impossible-mitigacao-2026-12-05.png`). Demais recomendações em `resultados.txt`: senhas fortes e únicas, limitação de tentativas, MFA, monitoramento de logs, desativação de serviços desnecessários, restrição de FTP/SMB por firewall, preferência por SFTP/SSH, consultas parametrizadas e proteção CSRF em aplicações web, e hash de senhas com salt e custo apropriado (não MD5).

### Correção ao checkpoint de 02/12

As saídas brutas passaram a existir em `evidencias/`: nmap-recon-2026-12-04.txt, smb-enum-2026-12-04.txt, ftp-validacao-2026-12-04.txt e medusa-ftp-2026-12-04.txt (este último com a senha de teste redigida). Também em `evidencias/`: capturas do DVWA de 05/12/2026 (mitigação no nível Impossible, confirmação do nível, logins válido e inválido no Low e códigos-fonte dos níveis Low e Impossible).

### Pendente

- Finalizar a documentação e publicar o repositório público no GitHub (no final, com a conta do estudante).
