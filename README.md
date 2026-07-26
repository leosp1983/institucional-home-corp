# institucional-home-corp

## Objetivo

Automatiza a publicação e o rollback do site estático institucional (home), em ambiente Windows/IIS.

## Como funciona

O playbook (`institucional.yml`) roda em duas etapas:

1. Em `localhost`, registra dinamicamente o host de destino no grupo `windows` (role `inventory`), a partir da variável `hostname`.
2. No host registrado (via WinRM):
   - Se `urlestatico != "rollback"`: cria uma pasta de backup com a data atual (role `backup`), baixa o pacote do site a partir de `urlestatico`, descompacta em `E:\Sites\Estatico` e publica, reiniciando o IIS (role `estatico`).
   - Se `urlestatico == "rollback"`: restaura o backup mais recente de `E:\Sites\rollback` (role `rollback`).

## Requisitos

- Ansible com WinRM habilitado no servidor de destino.
- IIS com o site `Institucional` configurado.

## Uso

```bash
# Publicação
ansible-playbook institucional.yml --vault-password-file .vault_pass \
  -e hostname=nome-do-servidor -e urlestatico=https://url-do-pacote

# Rollback
ansible-playbook institucional.yml --vault-password-file .vault_pass \
  -e hostname=nome-do-servidor -e urlestatico=rollback
```

## Variáveis

- `hostname`: servidor Windows de destino.
- `urlestatico`: URL do pacote a publicar, ou `rollback` para reverter a última publicação.
- `userwin` / `passwin`: credencial WinRM do servidor (vault, `group_vars/all`).

## Segurança

O arquivo `topologia/institucional-corp.png` foi removido do repositório por conter o logotipo da empresa e hostnames internos reais (AWX e servidores de desenvolvimento/homologação). O `group_vars/all` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
