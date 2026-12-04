# NVMe/TCP no TrueNAS com Proxmox: como resolvi o erro `failed to map data` (MDTS = 0)

Atualizei meu Proxmox para a última versão e vi que ele já tem suporte a NVMe over Fabrics. Montei um target NVMe/TCP no TrueNAS e tentei usar como storage. Criar container (CT) e instalar VM por ISO falharam. No iSCSI, com o mesmo TrueNAS, tudo funcionava. Neste texto está o que descobri, como corrigi e o que ainda não consegui validar.

Resumindo: o alvo NVMe/TCP do kernel Linux (usado pelo TrueNAS) anuncia MDTS = 0, ou seja, "sem limite de tamanho de transferência", e depois rejeita os comandos grandes que o Proxmox manda. A saída que funcionou foi limitar o tamanho do I/O no lado do Proxmox (`max_sectors_kb`) em todos os dispositivos NVMe, inclusive os de caminho do multipath, e deixar isso persistente.

📅 Teste feito em 03/12/2026. Última atualização: 04/12/2026.

---

## 📑 Índice

- [🖥️ 1. Ambiente](#s1)
- [🚨 2. Sintoma](#s2)
- [🔍 3. Causa](#s3)
- [🧪 4. Teste para isolar o problema](#s4)
- [🛠️ 5. Solução: limitar o tamanho do I/O no Proxmox](#s5)
  - [⚡ 5.1 Aplicar na hora](#s5-1)
  - [💾 5.2 Tornar persistente](#s5-2)
  - [🔌 5.3 Plugin do TrueNAS](#s5-3)
  - [✅ 5.4 Resultado do teste](#s5-4)
  - [🎯 5.5 Qual valor usar](#s5-5)
  - [📈 5.6 Desempenho](#s5-6)
- [⚠️ 6. Cuidados](#s6)
- [🩹 7. Existe correção definitiva?](#s7)
- [🏭 8. Uso em produção](#s8)
- [📚 9. Referências](#s9)

---

<a id="s1"></a>

## 🖥️ 1. Ambiente

| Item | Valor |
|---|---|
| Storage | TrueNAS Community 27.0.0-RC.1 (kernel `6.18.52-production+truenas`) |
| Protocolo | NVMe over Fabrics, transporte TCP (porta 4420) |
| Hypervisor | Proxmox VE, versão mais recente na data do teste |
| Comparação | iSCSI no mesmo TrueNAS funciona normalmente |

---

<a id="s2"></a>

## 🚨 2. Sintoma

### 🟠 No Proxmox

Ao criar um container (LXC) sobre o volume NVMe/TCP, a tarefa termina assim:

```
TASK ERROR: unable to create CT 101 - command 'tar xpf - --zstd --totals --one-file-system ... -C /var/lib/lxc/101/rootfs ...' failed: exit code 2
```

O `exit code 2` do `tar` é um erro genérico e não diz muita coisa sozinho. A pista real está no log do kernel, dos dois lados.

### 💿 Instalação de VM por ISO

A instalação de uma VM por ISO também não funcionou. O disco da VM estava no volume NVMe/TCP e, no meio da instalação, o sistema deu erro de kernel e parou. Com iSCSI isso não acontecia.

No instalador do Debian, a etapa *Install the base system* falha com *Unable to install the selected kernel*. Ele diz que houve erro ao instalar o pacote `linux-image-amd64` no sistema de destino e manda olhar o `/var/log/syslog` ou o console virtual 4.

Instalar um pacote de kernel grava muitos arquivos grandes de uma vez (módulos e initramfs), o que combina com o tipo de I/O que o alvo rejeita. A mensagem do instalador é genérica e sozinha não prova nada. O que confirmou a causa foi o resultado: depois que limitei o I/O em todos os dispositivos NVMe do host (seção 5), a mesma instalação passou.

> *(Print da tela do instalador aqui.)*

Um usuário do fórum do TrueNAS relatou algo parecido: erros de escrita dentro da VM durante uma instalação do Debian em NVMe/TCP, junto com `failed to map data` no log do TrueNAS.

Se for registrar o erro no seu caso:

- No console da VM (noVNC/SPICE), tire um print do instalador na hora da falha.
- Dentro do instalador, abra um terminal (em geral `Ctrl+Alt+F2`) e rode `dmesg | tail -50`.
- No Proxmox e no TrueNAS, rode `dmesg -T | grep -iE 'nvme|i/o error'` logo depois da falha (no TrueNAS precisa de `sudo`).

Um detalhe que me confundiu: esse erro apareceu num subsistema/namespace novo, criado depois de eu ter aplicado o limite com `echo` em outro dispositivo. O `echo` só vale para os dispositivos que existem naquele momento, e um dispositivo novo nasce com o padrão de 32768 KB. Só passou quando limitei todos, inclusive os de caminho do multipath (`nvmeXcYnZ`, veja a seção 6).

### 🔵 No TrueNAS

```bash
sudo dmesg -T | grep -iE 'nvmet|nvme' | tail -40
```

```
nvmet_tcp: queue 1: failed to map data
nvmet_tcp: queue 2: failed to map data
nvmet_tcp: queue 3: failed to map data
```

Essas linhas se repetem a cada escrita grande.

---

<a id="s3"></a>

## 🔍 3. Causa

O alvo NVMe/TCP do Linux, que o TrueNAS usa, não define limite de transferência:

- O controlador anuncia MDTS = 0, que na especificação NVMe quer dizer "sem limite".
- O iniciador (o Proxmox, Linux) acredita nisso. O padrão do bloco NVMe do Linux é `max_sectors_kb = 32768`, ou seja, requisições de até 16 MB.
- Quando chega uma requisição grande, a função `nvmet_tcp_map_data()` do alvo não consegue mapear os dados e rejeita o comando.
- No iniciador isso vira erro de I/O no meio da escrita. Criar CT (extrai muitos dados) e instalar por ISO (escreve em blocos grandes) disparam o problema com facilidade.

O iSCSI não sofre com isso porque usa outro caminho no kernel. E não é problema do Proxmox, da rede nem do disco: é uma limitação do alvo.

### ❓ Isso é só do TrueNAS?

Não. O defeito está no `nvmet-tcp`, o alvo NVMe/TCP em software do kernel Linux. Na lista linux-nvme, um patch explica a origem: ao contrário de outros transportes, o alvo TCP não define um MDTS padrão, e o valor fica em 0. Qualquer servidor que exporte NVMe/TCP com esse driver se comporta igual, inclusive um Debian, Ubuntu ou RHEL comum usando `nvmetcli`. O TrueNAS só é o caso mais visível, porque usa o driver do kernel sem modificação.

Storages comerciais (Dell e outros) usam pilhas próprias de alvo, não o `nvmet-tcp`. Não achei relato desse erro neles, mas também não testei nenhum. Para ver o que o seu storage anuncia, com ele conectado:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

- `mdts : 0` quer dizer que o alvo não anuncia limite (é o caso do TrueNAS aqui).
- Qualquer outro valor é um limite em potência de 2 sobre a página mínima. Por exemplo, `9` equivale a 2 MiB.

Sobre TrueNAS CORE (FreeBSD) e o baseado em Linux: só o baseado em Linux tem NVMe-oF. A documentação do TrueNAS diz que o NVMe/TCP usa o driver NVMe over TCP do kernel Linux, e o recurso chegou na 25.10. Não achei NVMe-oF no CORE. O FreeBSD tem implementação própria (o módulo `nvmf_tcp` apareceu no FreeBSD 15.0), com código diferente do Linux. Não vi relato do problema nela, mas também não verifiquei qual MDTS ela anuncia.

### 🔎 Como confirmar o MDTS = 0

No Proxmox:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

```
mdts      : 0
```

E para ver o tamanho máximo que o iniciador está usando:

```bash
cat /sys/block/nvme0n1/queue/max_sectors_kb
cat /sys/block/nvme0n1/queue/max_hw_sectors_kb
```

---

<a id="s4"></a>

## 🧪 4. Teste para isolar o problema

Se quiser confirmar sem arriscar nada, use um volume lógico de teste vazio, nunca um disco em uso:

```bash
lvcreate -L 2G -n teste NOME_DO_VG
dd if=/dev/zero of=/dev/NOME_DO_VG/teste bs=64k count=2000 oflag=direct
dd if=/dev/zero of=/dev/NOME_DO_VG/teste bs=4M count=200 oflag=direct
dmesg -T | tail -20
lvremove NOME_DO_VG/teste
```

Se os blocos de 64k passam e os de 4M geram erro de I/O no `dmesg`, é este problema.

---

<a id="s5"></a>

## 🛠️ 5. Solução: limitar o tamanho do I/O no Proxmox

Quem decide o tamanho do comando é o iniciador, então é no Proxmox que o limite precisa ficar.

<a id="s5-1"></a>

### ⚡ 5.1. Aplicar na hora (não persiste)

```bash
for f in /sys/block/nvme*/queue/max_sectors_kb; do echo 1024 > "$f"; done
grep . /sys/block/nvme*/queue/max_sectors_kb
```

O `grep` tem que mostrar `1024` em todas as linhas, inclusive nos dispositivos de caminho (`nvme0c0n1`, `nvme1c1n1`...).

Se o erro continuar, tente `512`. Se o `echo` responder `Invalid argument`, o valor está acima do `max_hw_sectors_kb`.

Esse comando não é global. Ele só vale para os dispositivos que existem naquele momento. Novo subsistema, novo namespace, reconexão ou reboot criam dispositivos com o padrão (32768 KB) e o erro volta. Foi o que me pegou no começo. Para valer sempre, use o script e a regra da próxima seção.

<a id="s5-2"></a>

### 💾 5.2. Tornar persistente (script + regra do udev)

Só a regra do udev limitou os dispositivos principais (`nvmeXnY`) e deixou os de caminho ocultos (`nvmeXcYnZ`) em 32768 KB. Por isso a regra chama também um script que percorre todos os dispositivos NVMe. Essa combinação foi a que funcionou nos meus testes.

Script:

```bash
cat > /usr/local/sbin/nvme-cap-io.sh <<'EOF'
#!/bin/sh
# Limita o I/O de todos os dispositivos NVMe, inclusive os de caminho (nvmeXcYnZ)
for f in /sys/block/nvme*/queue/max_sectors_kb; do
  echo 1024 > "$f" 2>/dev/null
done
EOF
chmod +x /usr/local/sbin/nvme-cap-io.sh
```

Regra em `/etc/udev/rules.d/99-nvme-iosize.rules`:

```bash
cat > /etc/udev/rules.d/99-nvme-iosize.rules <<'EOF'
ACTION=="add|change", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", KERNEL=="nvme[0-9]*n[0-9]*", ATTR{queue/max_sectors_kb}="1024", RUN+="/usr/local/sbin/nvme-cap-io.sh"
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="dm-[0-9]*", ATTR{queue/max_sectors_kb}="1024"
EOF
```

A segunda linha (dispositivos `dm-*` do LVM) é só precaução. No meu teste os volumes LVM já herdavam 1024 do NVMe por baixo.

Recarregue as regras:

```bash
udevadm control --reload
udevadm trigger --subsystem-match=block --action=change
```

E confira, de preferência depois de reconectar o subsistema e de reiniciar o host:

```bash
grep . /sys/block/nvme*/queue/max_sectors_kb
```

Todas as linhas, incluindo as `nvmeXcYnZ`, devem mostrar `1024`.

<a id="s5-3"></a>

### 🔌 5.3. Se você usa o plugin do TrueNAS para Proxmox

O plugin tem uma opção equivalente na definição do storage:

```
tn_nvme_max_io_kb 1024
```

<a id="s5-4"></a>

### ✅ 5.4. Resultado do teste

Com o limite aplicado a todos os dispositivos NVMe (principais e de caminho), pelo script e pela regra do udev:

- a criação do CT concluiu normalmente;
- a instalação do Debian por ISO, que antes falhava com `Unable to install the selected kernel`, concluiu normalmente;
- recriei as VMs com discos novos e a instalação passou de novo;
- reiniciei o host Proxmox 2 ou 3 vezes, instalando de novo depois de cada reinício, e o erro não voltou.

| Situação | Resultado |
|---|---|
| Sem limite (padrão 32768 KB) | Falha no CT e na instalação por ISO |
| `echo` manual só no dispositivo existente | Funciona só até criar novo subsistema/namespace |
| Limite nos dispositivos principais, sem os de caminho | Instalação por ISO ainda falhou |
| Limite em todos os dispositivos (script + udev) | Funciona, inclusive após reinícios e discos novos |

Não testei storages de outros fabricantes, nem TrueNAS CORE, nem um cluster com vários nós Proxmox.

<a id="s5-5"></a>

### 🎯 5.5. Qual valor usar

O MDTS é anunciado pelo alvo e hoje o TrueNAS não tem opção para mudá-lo. O que dá para controlar é o `max_sectors_kb` no Proxmox, que funciona como teto.

- Usei 1024 KB (1 MiB). Funcionou em todos os testes e é o mesmo valor do plugin do TrueNAS.
- O MDTS vale 2^n × 4 KiB. Então `mdts: 8` é 1 MiB e `mdts: 9` é 2 MiB. O patch proposto para o kernel adota 2 MiB como padrão.
- Não existe um máximo publicado. 32768 KB falha e 1024 KB funciona. 2048 KB provavelmente funciona, mas não testei.
- A perda de desempenho é pequena. Requisições maiores que 1 MiB rendem pouco a mais, e 1 MiB já satura links de 10 e 25 GbE. Só reduza para 512 se o erro voltar.

Para achar o limite do seu ambiente, repita o teste da seção 4 com `bs=2M` e `bs=4M` e `max_sectors_kb` em 2048 e 4096, olhando `sudo dmesg -T | grep nvmet` no TrueNAS. Sem `failed to map data`, aquele valor passou. Em produção, eu ficaria com 1024.

<a id="s5-6"></a>

### 📈 5.6. Desempenho: o gargalo foi a rede

No meu ambiente (NVMe M.2 em pool ZFS, rede de 1 GbE), um `fio` local no TrueNAS, com escrita sequencial em blocos de 1M e 1 job, deu 417 MiB/s (438 MB/s). Um link de 1 GbE entrega no máximo uns 117 MB/s. Ou seja, o pool escreve mais de 3 vezes mais rápido do que a rede consegue enviar. O pico de 931 Mb/s no monitor de rede do TrueNAS era o link saturado, e não o limite do disco.

```bash
# Dataset só para o teste (nunca teste nos zvols em uso)
sudo zfs create POOL/teste-fio && cd /mnt/POOL/teste-fio
sudo fio --name=seq-write --rw=write --bs=1M --size=4G --numjobs=1 \
  --ioengine=libaio --iodepth=16 --direct=1 --runtime=30 --time_based --group_reporting
zpool iostat -v POOL 1     # em outro terminal
cd / && sudo zfs destroy POOL/teste-fio
```

Nesse teste o `fio` passou cerca de 86% do tempo em CPU de kernel, então o número local pode ser limite de CPU com 1 job, e não do NVMe. Para a rede, o `iperf3` entre Proxmox e TrueNAS deve dar uns 940 Mbit/s em 1 GbE. Para passar disso, só com 10 GbE ou mais de uma placa em agregação.

---

<a id="s6"></a>

## ⚠️ 6. Cuidados

- **Multipath nativo do NVMe.** No meu host, a regra do udev limitou os dispositivos principais (`nvme0n1`, `nvme1n1`), mas os de caminho ocultos (`nvme0c0n1`, `nvme1c1n1`) ficaram em 32768 KB até eu ajustar na mão, e as requisições grandes continuaram chegando ao alvo por eles. Por isso o script percorre `/sys/block/nvme*`. Minha hipótese é que esses dispositivos não passam pela regra de atributo do udev, mas não confirmei. Confira sempre com o `grep` que todas as linhas, inclusive as `c`, mostram `1024`.
- **NVMe local.** A regra vale para todos os NVMe do host, inclusive SSDs locais. A perda é pequena, mas se houver NVMe local importante, restrinja a regra ao subsistema remoto.
- **Cluster.** Aplique em cada nó Proxmox que conecta no NVMe/TCP.
- **Nome do subsistema (NQN).** Se o log do TrueNAS mostrar `connect request for invalid subsystem`, o Proxmox está tentando um NQN que não existe mais (por exemplo, depois de renomear o subsistema). Descubra o nome certo com `nvme discover -t tcp -a IP_DO_TRUENAS -s 4420` e atualize o storage.
- **NQN do host.** Nós com o mesmo `/etc/nvme/hostnqn` podem dar conflito. Gere um por nó com `nvme gen-hostnqn > /etc/nvme/hostnqn`.
- **`failed to allocate queue, error -107`.** Costuma ser inofensivo (conexão que fecha durante o estabelecimento, como num `nvme discover`).

---

<a id="s7"></a>

## 🩹 7. Existe correção definitiva?

Na data do teste não encontrei versão do TrueNAS que corrija. O kernel `6.18.52` do RC.1 ainda anuncia `mdts: 0`.

Há dois patches em discussão na lista linux-nvme, ambos de 2026: um define e aplica um MDTS padrão de 2 MiB para o transporte TCP, e outro cria uma entrada de configuração `mdts` por porta. Não consegui confirmar se entraram no kernel principal nem se o TrueNAS já os incorporou.

### 🔔 Como saber quando foi corrigido

Depois de cada atualização do TrueNAS, no Proxmox:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

Quando o valor for diferente de 0, o alvo já anuncia um limite e dá para remover a regra e o script:

```bash
rm /etc/udev/rules.d/99-nvme-iosize.rules /usr/local/sbin/nvme-cap-io.sh
udevadm control --reload
reboot
```

---

<a id="s8"></a>

## 🏭 8. Uso em produção

O TrueNAS que usei era uma release candidate. Se o storage guarda dados que importam, eu manteria o iSCSI até o NVMe/TCP ficar estável na versão que você usa.

---

<a id="s9"></a>

## 📚 9. Referências

- Limitações conhecidas do plugin TrueNAS para Proxmox (descrição da causa): https://github.com/truenas/truenas-proxmox-plugin/blob/main/wiki/Known-Limitations.md
- Issue com os mesmos sintomas e a regra do udev: https://github.com/truenas/truenas-proxmox-plugin/issues/45
- Limitar também os dispositivos de caminho no multipath: https://github.com/truenas/truenas-proxmox-plugin/pull/158
- Relato no anúncio do TrueNAS 27.0.0-RC.1: https://forums.truenas.com/t/truenas-27-0-0-rc-1-is-now-available/68265/8
- Outro usuário com NVMe/TCP, `failed to map data` e erros de escrita na VM durante instalação do Debian: https://forums.truenas.com/t/nvme-tcp-instability-moved-to-iscsi-scst-now-sgv-allocation-failures/67381
- Análise do MDTS em produção (PVE + SCALE 25.10): https://forums.truenas.com/t/proxmox-ve-against-scale-25-10-over-nvme-tcp-in-production-a-target-side-mdts-finding-and-notes-on-the-storage-plugin/67985
- Patch linux-nvme, MDTS padrão para nvmet-tcp: https://lists.infradead.org/pipermail/linux-nvme/2026-May/062790.html
- Patch linux-nvme, nova entrada de configuração `mdts`: https://lkml.iu.edu/hypermail/linux/kernel/2604.0/00639.html
- Documentação do TrueNAS sobre NVMe-oF: https://www.truenas.com/docs/scale/shares/nvme-of
- Anúncio do NVMe-oF no TrueNAS 25.10: https://heise.de/-11056664
- Página de manual do `nvmf_tcp` no FreeBSD: https://man.freebsd.org/nvmf_tcp/4
