# NVMe/TCP no TrueNAS com Proxmox: como resolver o erro `failed to map data` (MDTS = 0)

> 💡 **Resumo:** ao usar um subsistema NVMe over TCP do TrueNAS como storage do Proxmox, a criação de containers (LXC) e a instalação de VMs por ISO falham com erros de I/O, enquanto o mesmo uso em iSCSI funciona. A causa é o driver `nvmet-tcp` do kernel Linux (usado pelo TrueNAS), que anuncia "sem limite" de tamanho de transferência (MDTS = 0) e depois rejeita comandos grandes. A contenção é limitar o tamanho máximo do I/O no lado do Proxmox (`max_sectors_kb`), **em todos os dispositivos NVMe, inclusive os de caminho do multipath**, e de forma persistente. Com isso, a criação de CT e a instalação de VM por ISO funcionaram, inclusive depois de vários reinícios do host.

📅 Data do teste: 03/12/2026 · Última atualização: 04/12/2026 (persistência validada)

---

## 📑 Índice

- [🖥️ 1. Ambiente](#s1)
- [🚨 2. Sintoma](#s2)
- [🔍 3. Causa](#s3)
- [🧪 4. Teste opcional para isolar o problema](#s4)
- [🛠️ 5. Solução: limitar o tamanho do I/O no Proxmox](#s5)
  - [⚡ 5.1 Aplicar na hora](#s5-1)
  - [💾 5.2 Tornar persistente](#s5-2)
  - [🔌 5.3 Plugin do TrueNAS](#s5-3)
  - [✅ 5.4 Resultado do teste](#s5-4)
  - [🎯 5.5 Qual valor usar](#s5-5)
  - [📈 5.6 Desempenho](#s5-6)
- [⚠️ 6. Cuidados](#s6)
- [🩹 7. Existe correção definitiva?](#s7)
- [🏭 8. Observação sobre o uso em produção](#s8)
- [📚 9. Referências](#s9)

---

<a id="s1"></a>

## 🖥️ 1. Ambiente

| Item | Valor |
|---|---|
| Storage | TrueNAS Community 27.0.0-RC.1 (kernel `6.18.52-production+truenas`) |
| Protocolo | NVMe over Fabrics, transporte TCP (porta 4420) |
| Hypervisor | Proxmox VE (versão mais recente na data do teste) |
| Comparação | iSCSI no mesmo TrueNAS funciona normalmente |

---

<a id="s2"></a>

## 🚨 2. Sintoma

### 🟠 No Proxmox

Ao criar um container (LXC) sobre o volume NVMe/TCP, a tarefa termina com erro:

```
TASK ERROR: unable to create CT 101 - command 'tar xpf - --zstd --totals --one-file-system ... -C /var/lib/lxc/101/rootfs ...' failed: exit code 2
```

O `exit code 2` do `tar` é um erro fatal genérico, então ele sozinho não aponta a causa. A pista está no log do kernel dos dois lados.

### 💿 Instalação de VM por ISO

O mesmo storage também impediu a instalação de uma VM a partir de um ISO: durante a instalação o sistema apresentou **erro de kernel** e a instalação **não avançou**. O disco da VM estava no volume NVMe/TCP, e o iSCSI no mesmo ambiente não apresentou o problema.

**Erro capturado no instalador do Debian:** a etapa *Install the base system* falha com a mensagem *Unable to install the selected kernel*. O instalador informa que ocorreu um erro ao instalar o kernel no sistema de destino (pacote `linux-image-amd64`) e manda consultar o `/var/log/syslog` ou o console virtual 4. A instalação não avança depois disso.

A instalação de um pacote de kernel grava muitos arquivos grandes de uma vez (módulos e initramfs), o que combina com o padrão de I/O que o alvo rejeita. A mensagem do instalador é genérica, então ela sozinha não prova a causa. A confirmação veio do resultado: depois de limitar o tamanho do I/O em **todos** os dispositivos NVMe do host (seção 5), a mesma instalação por ISO concluiu normalmente.

> *(Coloque aqui o print da tela do instalador.)*

**Por que a instalação sofre mais:** instaladores de sistema operacional gravam muitos dados de uma vez, em blocos grandes, no disco virtual, que é justamente o padrão que o alvo rejeita. Um usuário do fórum do TrueNAS relatou sintoma parecido com NVMe/TCP: erros de escrita dentro da VM durante uma instalação do Debian, junto com a mensagem `failed to map data` no TrueNAS.

**Como confirmar que a causa é o alvo (e registrar o erro):**

- No console da VM (noVNC/SPICE do Proxmox), tire um print da tela do instalador no momento do erro.
- Dentro do instalador, abra um terminal (em muitos instaladores, `Ctrl+Alt+F2`) e rode `dmesg | tail -50` para ver as mensagens do kernel sobre o disco.
- No host Proxmox e no TrueNAS, rode `dmesg -T | grep -iE 'nvme|i/o error'` (no TrueNAS, com `sudo`) logo depois da falha, para guardar as mensagens do kernel dos dois lados.

> ✅ **Resultado:** esse erro de instalação apareceu num subsistema/namespace NVMe **novo**, criado depois de o limite de I/O ter sido aplicado com `echo` em outro dispositivo. O `echo` vale só para os dispositivos que existem na hora, e um dispositivo novo nasce com o valor padrão (32768 KB). Depois de limitar o I/O em todos os dispositivos NVMe, **inclusive os de caminho do multipath** (`nvmeXcYnZ`, veja a seção 6), a instalação por ISO concluiu normalmente.

### 🔵 No TrueNAS

```bash
sudo dmesg -T | grep -iE 'nvmet|nvme' | tail -40
```

```
nvmet_tcp: queue 1: failed to map data
nvmet_tcp: queue 2: failed to map data
nvmet_tcp: queue 3: failed to map data
```

Essas mensagens se repetem a cada tentativa de escrita grande.

---

<a id="s3"></a>

## 🔍 3. Causa

O alvo NVMe/TCP do Linux, usado pelo TrueNAS, **não define um limite de transferência**:

- O controlador anuncia **MDTS = 0**, que na especificação NVMe significa "sem limite".
- O iniciador (Proxmox, Linux) leva isso ao pé da letra. O padrão do bloco NVMe do Linux é `max_sectors_kb = 32768`, ou seja, requisições de até 16 MB.
- Quando chega uma requisição grande, a função `nvmet_tcp_map_data()` do alvo não consegue alocar o mapa de dados e rejeita o comando com erro interno.
- O resultado no iniciador é erro de I/O no meio da escrita. Criar CT (extração de muitos dados) e instalar por ISO (escrita em blocos grandes) disparam o problema com facilidade.

O iSCSI não é afetado, porque usa outro caminho no kernel.

> 📌 Não é um problema do Proxmox, da rede nem do disco. É uma limitação do lado do alvo (kernel do TrueNAS).

### ❓ Isso é só do TrueNAS?

**Não.** O defeito está no `nvmet-tcp`, o alvo NVMe/TCP em software do **kernel Linux**. Na lista do kernel (linux-nvme), um patch descreve a origem: diferente de outros transportes de fabric, o alvo TCP não define um MDTS padrão, e o valor na configuração fica em 0 (sem limite). Qualquer produto ou servidor que exporte NVMe/TCP com esse driver tem o mesmo comportamento, inclusive um Debian, Ubuntu ou RHEL comum exportando com `nvmetcli`. O TrueNAS é apenas o caso mais visível, e usa o driver do kernel sem modificações.

**Storages comerciais (Dell e outros):** usam pilhas próprias de alvo, não o `nvmet-tcp`. Não encontrei relato desse erro específico em nenhum deles, mas **não testei** esses produtos. Para saber o que o seu storage anuncia, rode no host Linux, com o storage conectado:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

- `mdts : 0` → o alvo não anuncia limite (é o caso do TrueNAS testado aqui).
- Outro valor → o alvo anuncia um limite, em potências de 2 da página mínima (por exemplo, `9` equivale a 2 MiB).

**TrueNAS CORE (FreeBSD) x TrueNAS baseado em Linux:** só a versão baseada em Linux tem NVMe-oF. A documentação do TrueNAS diz que o NVMe/TCP usa o driver NVMe over TCP do kernel Linux, e o NVMe-oF chegou na versão 25.10. Não encontrei NVMe-oF no TrueNAS CORE. O FreeBSD tem implementação própria de NVMe-oF (o módulo `nvmf_tcp` apareceu no FreeBSD 15.0), com código diferente do Linux; não encontrei relato desse problema nela, mas também não verifiquei o MDTS que o alvo do FreeBSD anuncia.

### 🔎 Como confirmar o MDTS = 0

No Proxmox:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

```
mdts      : 0
```

Também dá para ver o tamanho máximo que o iniciador está usando:

```bash
cat /sys/block/nvme0n1/queue/max_sectors_kb
cat /sys/block/nvme0n1/queue/max_hw_sectors_kb
```

---

<a id="s4"></a>

## 🧪 4. Teste opcional para isolar o problema (sem risco)

Use um volume lógico de teste **vazio**, nunca um disco em uso:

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

## 🛠️ 5. Solução (contenção): limitar o tamanho do I/O no Proxmox

O tamanho do comando é decidido pelo **iniciador**, então é lá que ele precisa ser limitado.

<a id="s5-1"></a>

### ⚡ 5.1. Aplicar na hora (não persiste após reboot)

```bash
for f in /sys/block/nvme*/queue/max_sectors_kb; do echo 1024 > "$f"; done
grep . /sys/block/nvme*/queue/max_sectors_kb
```

O `grep` deve mostrar `1024` em **todas** as linhas, inclusive nos dispositivos de caminho do multipath (`nvme0c0n1`, `nvme1c1n1`...).

Se o erro persistir, reduza para `512`. Se o `echo` retornar `Invalid argument`, o valor está acima de `max_hw_sectors_kb`; use um valor menor ou igual.

> ⚠️ **Atenção:** o `echo` **não é global**. Ele vale apenas para os dispositivos NVMe que existem naquele momento. Um novo subsistema, um novo namespace, uma reconexão ou um reboot criam dispositivos novos com o valor padrão (32768 KB), e o problema volta. Para valer para tudo, use o script e a regra do udev da seção 5.2.

<a id="s5-2"></a>

### 💾 5.2. Tornar persistente (script + regra do udev)

> ℹ️ **Por que um script além da regra:** só a regra do udev limitou os dispositivos principais (`nvmeXnY`), mas **não** os dispositivos de caminho ocultos do multipath (`nvmeXcYnZ`), que continuaram em 32768 KB. A regra abaixo chama também um script que percorre todos os dispositivos NVMe, e essa combinação foi a que funcionou nos testes (seção 5.4).

Crie o script:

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

Crie a regra `/etc/udev/rules.d/99-nvme-iosize.rules`:

```bash
cat > /etc/udev/rules.d/99-nvme-iosize.rules <<'EOF'
ACTION=="add|change", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", KERNEL=="nvme[0-9]*n[0-9]*", ATTR{queue/max_sectors_kb}="1024", RUN+="/usr/local/sbin/nvme-cap-io.sh"
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="dm-[0-9]*", ATTR{queue/max_sectors_kb}="1024"
EOF
```

A segunda linha (dispositivos `dm-*` do LVM) é uma precaução opcional: no teste, os volumes LVM já herdavam 1024 do dispositivo NVMe abaixo deles.

Recarregue as regras:

```bash
udevadm control --reload
udevadm trigger --subsystem-match=block --action=change
```

Confira, inclusive depois de reconectar o subsistema e de reiniciar o host:

```bash
grep . /sys/block/nvme*/queue/max_sectors_kb
```

**Todas** as linhas devem mostrar `1024`, inclusive as `nvmeXcYnZ`.

<a id="s5-3"></a>

### 🔌 5.3. Se você usa o plugin do TrueNAS para Proxmox

O plugin tem uma opção equivalente na definição do storage:

```
tn_nvme_max_io_kb 1024
```

<a id="s5-4"></a>

### ✅ 5.4. Resultado do teste

Com o limite aplicado a todos os dispositivos NVMe (principais e de caminho), pelo script + regra do udev:

- a criação do CT concluiu normalmente;
- a instalação do Debian por ISO, que antes falhava com `Unable to install the selected kernel`, concluiu normalmente;
- as VMs foram **recriadas com discos novos** e a instalação passou de novo, sem erro;
- o host Proxmox foi **reiniciado 2 a 3 vezes**, com novas instalações depois de cada reinício, e o problema não voltou.

Resumo do que foi comprovado:

| Situação | Resultado |
|---|---|
| Sem limite de I/O (padrão 32768 KB) | Falha no CT e na instalação por ISO |
| `echo` manual só no dispositivo existente | Funciona só até criar novo subsistema/namespace |
| Limite nos dispositivos principais, sem os de caminho | Instalação por ISO ainda falhou |
| Limite em **todos** os dispositivos (script + udev) | Funciona, persiste após reinícios e discos novos |

Ainda não testado: storages de outros fabricantes, TrueNAS CORE e clusters com vários nós Proxmox.

<a id="s5-5"></a>

### 🎯 5.5. Qual valor usar?

O MDTS é anunciado pelo **alvo** (kernel do TrueNAS) e hoje não há opção para alterá-lo no TrueNAS. O que você controla é o `max_sectors_kb` no Proxmox, que faz o papel de teto.

- **Recomendado: 1024 KB (1 MiB).** Foi o valor que funcionou em todos os testes e é o mesmo do plugin do TrueNAS (`tn_nvme_max_io_kb 1024`).
- **Conta do MDTS:** vale 2^n × 4 KiB. Então `mdts: 8` equivale a 1 MiB e `mdts: 9` a 2 MiB. O patch proposto no kernel usa 2 MiB como padrão.
- **Máximo seguro:** não há número publicado. 32768 KB (padrão) falha; 1024 KB funciona. 2048 KB provavelmente funciona, mas **não foi testado aqui**.
- **Desempenho:** a perda é pequena. Requisições maiores que 1 MiB trazem ganho marginal, e 1 MiB já satura links de 10/25 GbE. Reduza para 512 só se o erro voltar.

Para descobrir o limite do seu ambiente, em um volume de teste vazio, rode `dd ... bs=2M oflag=direct` (e `bs=4M`) com `max_sectors_kb` em 2048 e 4096, e observe `sudo dmesg -T | grep nvmet` no TrueNAS. Se não aparecer `failed to map data`, aquele valor passou. Mesmo assim, em produção prefira 1024.

<a id="s5-6"></a>

### 📈 5.6. Desempenho: o gargalo é a rede, não o NVMe

No ambiente de teste (NVMe M.2 em pool ZFS, rede de 1 GbE), um `fio` local no TrueNAS (escrita sequencial, bloco de 1M, 1 job) deu **417 MiB/s (438 MB/s)**. Um link de 1 GbE entrega no máximo cerca de 117 MB/s, então o pool escreve mais de 3 vezes mais rápido do que a rede consegue enviar. Um pico de ~931 Mb/s no monitor de rede do TrueNAS é o link saturado, não o limite do disco.

```bash
# Crie um dataset só para o teste (nunca teste nos zvols em uso)
sudo zfs create POOL/teste-fio && cd /mnt/POOL/teste-fio
sudo fio --name=seq-write --rw=write --bs=1M --size=4G --numjobs=1 \
  --ioengine=libaio --iodepth=16 --direct=1 --runtime=30 --time_based --group_reporting
zpool iostat -v POOL 1     # em outro terminal
cd / && sudo zfs destroy POOL/teste-fio
```

Com 1 job, o `fio` ficou ~86% do tempo de CPU no kernel, então o valor local pode ser limite de CPU e não do NVMe. Para a rede, valide com `iperf3` entre Proxmox e TrueNAS (esperado ~940 Mbit/s em 1 GbE). Para ir além disso, use 10 GbE ou mais de uma NIC em agregação.

---

<a id="s6"></a>

## ⚠️ 6. Cuidados

- **Multipath nativo do NVMe:** no host testado, a regra do udev limitou os dispositivos principais (`nvme0n1`, `nvme1n1`), mas os dispositivos de caminho ocultos (`nvme0c0n1`, `nvme1c1n1`) continuaram em 32768 KB até serem ajustados manualmente. Requisições grandes continuam chegando ao alvo por esses caminhos. Por isso o script da seção 5.2 percorre `/sys/block/nvme*`. Sempre confirme com o `grep` que **todas** as linhas, inclusive as `c`, mostram `1024`.
- **Por que o script roda no evento do dispositivo principal:** a hipótese é que os dispositivos de caminho ocultos não passam pela regra de atributo do udev (não confirmado). Na prática, o script disparado quando o dispositivo principal aparece ajusta todos de uma vez, e foi isso que funcionou.
- **NVMe local:** a regra vale para todos os dispositivos NVMe do host, inclusive SSDs locais. A perda de desempenho é pequena, mas se houver NVMe local relevante, restrinja a regra ao subsistema remoto.
- **Todos os nós:** em um cluster, aplique a regra em **cada nó Proxmox** que conecta no NVMe/TCP.
- **Nomes de subsistema (NQN):** se o log do TrueNAS mostrar `connect request for invalid subsystem`, o Proxmox está tentando um NQN que não existe mais (por exemplo, depois de renomear o subsistema). Descubra o nome certo com `nvme discover -t tcp -a IP_DO_TRUENAS -s 4420` e atualize o storage.
- **NQN do host:** vários nós com o mesmo `/etc/nvme/hostnqn` podem causar conflito. Gere um por nó com `nvme gen-hostnqn > /etc/nvme/hostnqn`.
- **Mensagem `failed to allocate queue, error -107`:** costuma ser inofensiva (conexão que fecha durante o estabelecimento, como em um `nvme discover`).

---

<a id="s7"></a>

## 🩹 7. Existe correção definitiva?

No momento do teste, **não encontrei uma versão do TrueNAS que corrija isso**. O kernel `6.18.52` do RC.1 ainda anuncia `mdts: 0`.

Há patches em discussão na lista do kernel (linux-nvme), todos de 2026:

- um que define e aplica um MDTS padrão de 2 MiB para o transporte TCP;
- outro que cria uma entrada de configuração `mdts` por porta.

Não consegui confirmar se foram aceitos no kernel principal nem se o TrueNAS já os incorporou.

### 🔔 Como saber quando foi corrigido

Depois de cada atualização do TrueNAS, no Proxmox:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

Quando o valor for **diferente de 0**, o alvo já anuncia um limite. Aí a regra do udev pode ser removida:

```bash
rm /etc/udev/rules.d/99-nvme-iosize.rules /usr/local/sbin/nvme-cap-io.sh
udevadm control --reload
reboot
```

---

<a id="s8"></a>

## 🏭 8. Observação sobre o uso em produção

Neste teste o TrueNAS estava em uma versão **release candidate**. Se o storage guarda dados que importam, mantenha o iSCSI em uso até o NVMe/TCP ficar estável na sua versão.

---

<a id="s9"></a>

## 📚 9. Referências

- Limitações conhecidas do plugin TrueNAS para Proxmox (descrição da causa): https://github.com/truenas/truenas-proxmox-plugin/blob/main/wiki/Known-Limitations.md
- Issue com os mesmos sintomas e a regra do udev: https://github.com/truenas/truenas-proxmox-plugin/issues/45
- Documentação sobre limitar também os dispositivos de caminho no multipath: https://github.com/truenas/truenas-proxmox-plugin/pull/158
- Relato no anúncio do TrueNAS 27.0.0-RC.1: https://forums.truenas.com/t/truenas-27-0-0-rc-1-is-now-available/68265/8
- Relato de outro usuário: NVMe/TCP com `failed to map data` e erros de escrita na VM durante uma instalação do Debian: https://forums.truenas.com/t/nvme-tcp-instability-moved-to-iscsi-scst-now-sgv-allocation-failures/67381
- Análise do MDTS em produção (PVE + SCALE 25.10): https://forums.truenas.com/t/proxmox-ve-against-scale-25-10-over-nvme-tcp-in-production-a-target-side-mdts-finding-and-notes-on-the-storage-plugin/67985
- Patch linux-nvme: MDTS padrão para nvmet-tcp: https://lists.infradead.org/pipermail/linux-nvme/2026-May/062790.html
- Patch linux-nvme: nova entrada de configuração `mdts`: https://lkml.iu.edu/hypermail/linux/kernel/2604.0/00639.html
- Documentação do TrueNAS sobre NVMe-oF (usa o driver NVMe/TCP do kernel Linux): https://www.truenas.com/docs/scale/shares/nvme-of
- Anúncio do NVMe-oF no TrueNAS 25.10: https://heise.de/-11056664
- Página de manual do `nvmf_tcp` no FreeBSD (apareceu no FreeBSD 15.0): https://man.freebsd.org/nvmf_tcp/4
