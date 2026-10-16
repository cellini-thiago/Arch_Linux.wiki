# AJUSTAR A MEMÓRIA DE UMA VM PELO `VIRSH` (VIRTUAL MACHINE MANAGER/LIBVIRT)

## 1. Objetivo

Alterar a memória configurada para a máquina virtual `oraclelinux-7.9`, utilizando `virsh` com a conexão `qemu:///system`.

## 2. Escopo e valores deste exemplo

- **VM:** `oraclelinux-7.9`
- **Memória máxima configurada:** 8 GiB
- **Memória configurada para a inicialização:** 6 GiB
- **Conexão libvirt:** `qemu:///system`

> **Atenção:** os valores deste procedimento são específicos para o exemplo. Antes de aplicá-los a outra VM, confirme o nome do domínio, a capacidade disponível no host e os requisitos do sistema convidado.

## 3. Pré-requisitos

- Acesso autorizado à conexão libvirt `qemu:///system`.
- Janela de manutenção aprovada, se a VM prestar algum serviço.
- Confirmação de que o host tem memória RAM suficiente para acomodar a alteração.
- Backup ou cópia da configuração atual da VM.
- Acesso ao console da VM ou outro meio de administração após a inicialização.

## 4. Conferir a configuração atual

Confirme que o domínio existe e consulte os valores de memória:

```bash
virsh -c qemu:///system dominfo oraclelinux-7.9 | grep -i mem
```

Exemplo de saída antes da alteração:

```text
Max memory:     1048576 KiB
Used memory:    1048576 KiB
```

Os valores acima correspondem a 1 GiB. No `dominfo`, **`Used memory` representa a memória atualmente atribuída/configurada para o domínio**, e não a quantidade de RAM efetivamente consumida pelos processos dentro do sistema convidado.

Salve uma cópia da configuração XML atual antes de alterá-la:

```bash
virsh -c qemu:///system dumpxml oraclelinux-7.9 > oraclelinux-7.9-before-memory-change.xml
```

Confirme o estado das máquinas virtuais:

```bash
virsh -c qemu:///system list --all
```

## 5. Desligar a VM

Solicite o desligamento normal:

```bash
virsh -c qemu:///system shutdown oraclelinux-7.9
```

Aguarde até que o domínio esteja desligado. Verifique com:

```bash
virsh -c qemu:///system domstate oraclelinux-7.9
```

Prossiga somente quando o resultado indicar `shut off`. Se a VM não desligar, investigue a causa; não use desligamento forçado sem avaliar o risco de corrupção ou perda de dados.

## 6. Configurar a memória

Os comandos abaixo alteram a **configuração persistente** da VM, pois usam `--config`. Os valores de memória do `virsh` são expressos em KiB neste exemplo.

Defina a memória máxima permitida como 8 GiB:

```bash
virsh -c qemu:///system setmaxmem oraclelinux-7.9 8388608 --config
```

Defina a memória para a próxima inicialização como 6 GiB:

```bash
virsh -c qemu:///system setmem oraclelinux-7.9 6291456 --config
```

Conversões utilizadas:

| Valor | KiB |
|---|---:|
| 1 GiB | 1.048.576 |
| 2 GiB | 2.097.152 |
| 6 GiB | 6.291.456 |
| 8 GiB | 8.388.608 |

> **Importante:** `2097152` KiB corresponde a **2 GiB**, não 6 GiB. Para configurar 6 GiB, use `6291456`. A memória máxima deve ser igual ou superior à memória configurada para a inicialização. Definir um máximo maior, por si só, não garante que a memória possa ser aumentada online: isso depende da configuração da VM, do dispositivo de memória e do suporte do sistema convidado.

## 7. Validar a configuração antes de ligar

Consulte novamente os dados do domínio:

```bash
virsh -c qemu:///system dominfo oraclelinux-7.9 | grep -i mem
```

Confirme que a memória máxima está em 8 GiB e que a memória configurada está em 6 GiB. Se os valores não corresponderem ao esperado, não prossiga até entender a divergência.

## 8. Iniciar a VM

```bash
virsh -c qemu:///system start oraclelinux-7.9
```

Confirme que o domínio está em execução:

```bash
virsh -c qemu:///system domstate oraclelinux-7.9
```

Resultado esperado:

```text
running
```

## 9. Validar dentro do sistema convidado

Acesse a VM pelo método administrativo aprovado. Exemplo via SSH:

```bash
ssh root@192.168.122.7
```

> Substitua o endereço pelo IP correto da VM. Não registre senhas ou credenciais no procedimento.

Dentro da VM, execute:

```bash
free -h
```

Confira se o sistema operacional reconhece aproximadamente 6 GiB de RAM. A memória apresentada pode ser ligeiramente inferior à memória configurada devido à reserva de memória para dispositivos virtuais e outras necessidades do sistema.

Se a VM não reconhecer a memória esperada, verifique os logs, a configuração do domínio e o suporte do sistema convidado antes de considerar a mudança concluída.

## 10. Critérios de sucesso

- [ ] A VM iniciou sem erros.
- [ ] `virsh dominfo` mostra o máximo configurado de 8 GiB.
- [ ] A memória atribuída à VM corresponde a 6 GiB.
- [ ] `free -h`, dentro da VM, mostra aproximadamente 6 GiB.
- [ ] Serviços e aplicações da VM foram verificados.
- [ ] Evidências e resultado da mudança foram registrados.

## 11. Rollback

Execute este procedimento somente se for necessário retornar à configuração anterior de 1 GiB e após confirmar que esse valor atende aos requisitos da VM.

1. Solicite o desligamento normal:

   ```bash
   virsh -c qemu:///system shutdown oraclelinux-7.9
   ```

2. Aguarde o estado `shut off`:

   ```bash
   virsh -c qemu:///system domstate oraclelinux-7.9
   ```

3. Restaure a memória configurada para 1 GiB:

   ```bash
   virsh -c qemu:///system setmem oraclelinux-7.9 1048576 --config
   ```

4. Restaure a memória máxima para 1 GiB:

   ```bash
   virsh -c qemu:///system setmaxmem oraclelinux-7.9 1048576 --config
   ```

5. Confira a configuração e inicie a VM:

   ```bash
   virsh -c qemu:///system dominfo oraclelinux-7.9 | grep -i mem
   virsh -c qemu:///system start oraclelinux-7.9
   ```

6. Valide o estado da VM e os serviços dentro do sistema convidado.

Se a configuração anterior não era realmente 1 GiB, use os valores registrados no XML salvo e nas evidências da etapa inicial, em vez de assumir os valores deste exemplo.

## 12. Evidências da execução

Registre no ticket ou sistema de mudanças:

- Data e horário da execução.
- Responsável pela alteração.
- Nome da VM.
- Valores antes e depois.
- Resultado de `dominfo`, estado da VM e `free -h`.
- Resultado das validações dos serviços.
- Ocorrências ou desvios observados.

## 13. Histórico de alterações

| Versão | Data | Alteração |
|---|---|---|
| 1.0 | 2026-10-16 | Revisão da estrutura, validações e correção do valor de memória para 6 GiB. |
