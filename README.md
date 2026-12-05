# Projeto DIO — Testes de autenticação com Kali e Medusa

Atividade prática do bootcamp de Cibersegurança da DIO. A proposta era testar autenticação por força bruta em três cenários — SMB, FTP e um formulário web (DVWA) — e depois mostrar o que impede esse tipo de ataque de funcionar.

## O laboratório

A atividade pedia duas máquinas virtuais, mas eu fiz tudo no meu celular: um Moto G84 com Kali NetHunter, ligado ao meu servidor em casa (Boshi) por Tailscale. O isolamento veio de contêineres descartáveis no servidor e de serviços rodando só em localhost no Kali. Todas as contas de teste eram descartáveis e foram apagadas no final. Nada foi testado em produção, e o Samba do servidor não foi alterado.

## O que eu testei

**SMB no Boshi.** Varri as portas com Nmap — a 445 estava aberta, com Samba — e enumerei os compartilhamentos anonimamente: apareceram os compartilhamentos e o usuário `nas`, mas o acesso anônimo ao conteúdo foi negado. O login da conta de teste funcionou com SMB3. O Medusa, por outro lado, não conseguiu negociar com o Samba: o modo automático retornou um erro que o módulo não reconhece, e o modo SMB2 falhou na negociação. Registrei isso como limitação da ferramenta nesse ambiente — não ativei SMB1 nem mudei nada no servidor para contornar.

**FTP no Kali.** Subi um vsftpd só em localhost, com uma conta descartável. O login manual funcionou, e o Medusa encontrou a credencial de teste. Depois desliguei o serviço e apaguei a conta, a lista de senhas e a configuração.

**DVWA, o formulário web.** Instalei o DVWA no Kali (MariaDB, nginx na porta 42001) e testei o módulo web-form do Medusa no formulário de Brute Force. Com senhas inválidas, ele processou as tentativas sem encontrar nada — era o esperado. Depois validei a detecção com a credencial válida: no nível Low, o Medusa encontrou a credencial e retornou ACCOUNT FOUND.

## A mitigação

Mudei o DVWA para o nível Impossible e tentei entrar com a senha errada. O formulário recusou e avisou que a conta pode ser bloqueada após falhas consecutivas, pedindo para aguardar 15 minutos. É o bloqueio por tentativas que faltava no nível Low: no código do Impossible, a conta trava depois de 3 falhas e só libera depois de 15 minutos.

## O que ficou

- SMB: enumeração e login confirmados; o teste com Medusa ficou inconclusivo por limitação da ferramenta.
- FTP: credencial de teste encontrada pelo Medusa.
- DVWA: detecção validada no nível Low e bloqueio demonstrado no nível Impossible.
- Além do bloqueio, que foi demonstrado, as outras mitigações recomendadas são senhas fortes e únicas, MFA, monitoramento de logs, restrição de serviços por firewall e preferência por SFTP/SSH em vez de FTP.

## Evidências

Tudo o que foi registrado está em `evidencias/`: as saídas do Nmap e da enumeração SMB, as validações do FTP e as capturas do DVWA (o nível Impossible, os logins no nível Low e o código-fonte dos dois níveis). Os detalhes de cada teste estão em `resultados.txt`, e os comandos usados em `comandos.txt`.
