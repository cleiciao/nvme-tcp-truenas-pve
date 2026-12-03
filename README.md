# NVMe/TCP do TrueNAS no Proxmox: erro `failed to map data` ao criar CT ou instalar VM (MDTS = 0)

> **Resumo:** ao usar um subsistema NVMe over TCP do TrueNAS como storage do Proxmox, a criação de containers (LXC) e a instalação de VMs por ISO falham com erros de I/O, enquanto o mesmo uso em iSCSI funciona. A causa é o driver `nvmet-tcp` do kernel Linux (usado pelo TrueNAS), que anuncia "sem limite" de tamanho de transferência (MDTS = 0) e depois rejeita comandos grandes. A contenção é limitar o tamanho máximo do I/O no lado do Proxmox (`max_sectors_kb`).

Data do teste: 03/12/2026

---

## 1. Ambiente

| Item | Valor |
|---|---|
| Storage | TrueNAS Community 27.0.0-RC.1 (kernel `6.18.52-production+truenas`) |
| Protocolo | NVMe over Fabrics, transporte TCP (porta 4420) |
| Hypervisor | Proxmox VE (versão mais recente na data do teste) |
| Comparação | iSCSI no mesmo TrueNAS funciona normalmente |

---

## 2. Sintoma

### No Proxmox

Ao criar um container (LXC) sobre o volume NVMe/TCP, a tarefa termina com erro:

```
TASK ERROR: unable to create CT 101 - command 'tar xpf - --zstd --totals --one-file-system ... -C /var/lib/lxc/101/rootfs ...' failed: exit code 2
```

A instalação de uma VM a partir de ISO no mesmo storage também falha. O `exit code 2` do `tar` é um erro fatal genérico, então ele sozinho não aponta a causa. A pista está no log do kernel dos dois lados.

### No TrueNAS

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

## 3. Causa

O alvo NVMe/TCP do Linux, usado pelo TrueNAS, **não define um limite de transferência**:

- O controlador anuncia **MDTS = 0**, que na especificação NVMe significa "sem limite".
- O iniciador (Proxmox, Linux) leva isso ao pé da letra. O padrão do bloco NVMe do Linux é `max_sectors_kb = 32768`, ou seja, requisições de até 16 MB.
- Quando chega uma requisição grande, a função `nvmet_tcp_map_data()` do alvo não consegue alocar o mapa de dados e rejeita o comando com erro interno.
- O resultado no iniciador é erro de I/O no meio da escrita. Criar CT (extração de muitos dados) e instalar por ISO (escrita em blocos grandes) disparam o problema com facilidade.

O iSCSI não é afetado, porque usa outro caminho no kernel.

> Não é um problema do Proxmox, da rede nem do disco. É uma limitação do lado do alvo (kernel do TrueNAS).

### Isso é só do TrueNAS?

**Não.** O defeito está no `nvmet-tcp`, o alvo NVMe/TCP em software do **kernel Linux**. Na lista do kernel (linux-nvme), um patch descreve a origem: diferente de outros transportes de fabric, o alvo TCP não define um MDTS padrão, e o valor na configuração fica em 0 (sem limite). Qualquer produto ou servidor que exporte NVMe/TCP com esse driver tem o mesmo comportamento, inclusive um Debian, Ubuntu ou RHEL comum exportando com `nvmetcli`. O TrueNAS é apenas o caso mais visível, e usa o driver do kernel sem modificações.

**Storages comerciais (Dell e outros):** usam pilhas próprias de alvo, não o `nvmet-tcp`. Não encontrei relato desse erro específico em nenhum deles, mas **não testei** esses produtos. Para saber o que o seu storage anuncia, rode no host Linux, com o storage conectado:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

- `mdts : 0` → o alvo não anuncia limite (é o caso do TrueNAS testado aqui).
- Outro valor → o alvo anuncia um limite, em potências de 2 da página mínima (por exemplo, `9` equivale a 2 MiB).

**TrueNAS CORE (FreeBSD) x TrueNAS baseado em Linux:** só a versão baseada em Linux tem NVMe-oF. A documentação do TrueNAS diz que o NVMe/TCP usa o driver NVMe over TCP do kernel Linux, e o NVMe-oF chegou na versão 25.10. Não encontrei NVMe-oF no TrueNAS CORE. O FreeBSD tem implementação própria de NVMe-oF (o módulo `nvmf_tcp` apareceu no FreeBSD 15.0), com código diferente do Linux; não encontrei relato desse problema nela, mas também não verifiquei o MDTS que o alvo do FreeBSD anuncia.

### Como confirmar o MDTS = 0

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

## 4. Teste opcional para isolar o problema (sem risco)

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

## 5. Solução (contenção): limitar o tamanho do I/O no Proxmox

O tamanho do comando é decidido pelo **iniciador**, então é lá que ele precisa ser limitado.

### 5.1. Aplicar na hora (não persiste após reboot)

```bash
for f in /sys/block/nvme*n*/queue/max_sectors_kb; do echo 1024 > "$f"; cat "$f"; done
```

Se o erro persistir, reduza para `512`. Se o `echo` retornar `Invalid argument`, o valor está acima de `max_hw_sectors_kb`; use um valor menor ou igual.

### 5.2. Tornar persistente (regra do udev)

Crie `/etc/udev/rules.d/99-nvme-iosize.rules`:

```
ACTION=="add|change", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", KERNEL=="nvme[0-9]*n[0-9]*", ATTR{queue/max_sectors_kb}="1024"
```

Recarregue as regras:

```bash
udevadm control --reload
udevadm trigger --subsystem-match=block --action=change
```

Confira, inclusive depois de reiniciar o host:

```bash
grep . /sys/block/nvme*/queue/max_sectors_kb
```

Todos os dispositivos NVMe devem mostrar `1024`.

### 5.3. Se você usa o plugin do TrueNAS para Proxmox

O plugin tem uma opção equivalente na definição do storage:

```
tn_nvme_max_io_kb 1024
```

### 5.4. Resultado do teste

Após limitar o I/O, a criação do CT concluiu normalmente, inclusive depois de reiniciar o host.

---

## 6. Cuidados

- **Multipath nativo do NVMe:** em alguns casos, uma regra que mira apenas o dispositivo principal (`nvme0n1`) não limita os dispositivos de caminho (`nvme0c0n1`), e requisições grandes continuam chegando ao alvo. O padrão de `KERNEL` acima cobre os dois. Sempre confirme com o `grep` da seção 5.2.
- **NVMe local:** a regra vale para todos os dispositivos NVMe do host, inclusive SSDs locais. A perda de desempenho é pequena, mas se houver NVMe local relevante, restrinja a regra ao subsistema remoto.
- **Todos os nós:** em um cluster, aplique a regra em **cada nó Proxmox** que conecta no NVMe/TCP.
- **Nomes de subsistema (NQN):** se o log do TrueNAS mostrar `connect request for invalid subsystem`, o Proxmox está tentando um NQN que não existe mais (por exemplo, depois de renomear o subsistema). Descubra o nome certo com `nvme discover -t tcp -a IP_DO_TRUENAS -s 4420` e atualize o storage.
- **NQN do host:** vários nós com o mesmo `/etc/nvme/hostnqn` podem causar conflito. Gere um por nó com `nvme gen-hostnqn > /etc/nvme/hostnqn`.
- **Mensagem `failed to allocate queue, error -107`:** costuma ser inofensiva (conexão que fecha durante o estabelecimento, como em um `nvme discover`).

---

## 7. Existe correção definitiva?

No momento do teste, **não encontrei uma versão do TrueNAS que corrija isso**. O kernel `6.18.52` do RC.1 ainda anuncia `mdts: 0`.

Há patches em discussão na lista do kernel (linux-nvme), todos de 2026:

- um que define e aplica um MDTS padrão de 2 MiB para o transporte TCP;
- outro que cria uma entrada de configuração `mdts` por porta.

Não consegui confirmar se foram aceitos no kernel principal nem se o TrueNAS já os incorporou.

### Como saber quando foi corrigido

Depois de cada atualização do TrueNAS, no Proxmox:

```bash
nvme id-ctrl /dev/nvme0 | grep -i mdts
```

Quando o valor for **diferente de 0**, o alvo já anuncia um limite. Aí a regra do udev pode ser removida:

```bash
rm /etc/udev/rules.d/99-nvme-iosize.rules
udevadm control --reload
reboot
```

---

## 8. Observação sobre o uso em produção

Neste teste o TrueNAS estava em uma versão **release candidate**. Se o storage guarda dados que importam, mantenha o iSCSI em uso até o NVMe/TCP ficar estável na sua versão.

---

## 9. Referências

- Limitações conhecidas do plugin TrueNAS para Proxmox (descrição da causa): https://github.com/truenas/truenas-proxmox-plugin/blob/main/wiki/Known-Limitations.md
- Issue com os mesmos sintomas e a regra do udev: https://github.com/truenas/truenas-proxmox-plugin/issues/45
- Documentação sobre limitar também os dispositivos de caminho no multipath: https://github.com/truenas/truenas-proxmox-plugin/pull/158
- Relato no anúncio do TrueNAS 27.0.0-RC.1: https://forums.truenas.com/t/truenas-27-0-0-rc-1-is-now-available/68265/8
- Análise do MDTS em produção (PVE + SCALE 25.10): https://forums.truenas.com/t/proxmox-ve-against-scale-25-10-over-nvme-tcp-in-production-a-target-side-mdts-finding-and-notes-on-the-storage-plugin/67985
- Patch linux-nvme: MDTS padrão para nvmet-tcp: https://lists.infradead.org/pipermail/linux-nvme/2026-May/062790.html
- Patch linux-nvme: nova entrada de configuração `mdts`: https://lkml.iu.edu/hypermail/linux/kernel/2604.0/00639.html
- Documentação do TrueNAS sobre NVMe-oF (usa o driver NVMe/TCP do kernel Linux): https://www.truenas.com/docs/scale/shares/nvme-of
- Anúncio do NVMe-oF no TrueNAS 25.10: https://heise.de/-11056664
- Página de manual do `nvmf_tcp` no FreeBSD (apareceu no FreeBSD 15.0): https://man.freebsd.org/nvmf_tcp/4
