# config.ini do trigger NFCe

Troca o `C:\NFCe\src\trigger\config\config.ini` de uma máquina Windows usando o inventário e a credencial do Semaphore.

## Uso

1. **Buscar:** rode `nfce-trigger/playbooks/buscar_config.yml` com a variável `alvo` = máquina do inventário (ex.: `10.197.0.73`). O conteúdo atual aparece no log.
2. **Corrigir:** salve o texto em `nfce-trigger/configs/<alvo>/config.ini`, corrija e faça commit/push.
3. **Enviar:** rode `nfce-trigger/playbooks/enviar_config.yml` com o mesmo `alvo`. O arquivo é substituído e o antigo fica salvo com data no nome, na mesma pasta da máquina.

O nome da pasta em `configs/` deve ser exatamente o nome da máquina no inventário (o IP, se o inventário usa IPs).

## Semaphore

Crie um Task Template para cada playbook, com o inventário que tem a máquina e uma variável `alvo` (Survey). Use `--check` para simular o envio antes.

Os hotéis usam as mesmas faixas `10.197.x.x`: use o inventário (e a VPN/rede) do hotel da máquina.
