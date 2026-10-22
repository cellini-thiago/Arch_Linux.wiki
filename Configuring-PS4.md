# Configurando o controle PS4 / Q300 via Bluetooth (bluetoothctl) no Arch Linux

Guia para configurar e parear o controle PS4 / Q300 por Bluetooth usando `bluetoothctl`.

## Índice

- [[1. Pré-requisito: downgrade do BlueZ](https://claude.ai/chat/49d44c66-5138-4c8a-8708-ce2625abb22d#1-pr%C3%A9-requisito-downgrade-do-bluez)](#1-pré-requisito-downgrade-do-bluez)
- [[2. Configuração do serviço Bluetooth](https://claude.ai/chat/49d44c66-5138-4c8a-8708-ce2625abb22d#2-configura%C3%A7%C3%A3o-do-servi%C3%A7o-bluetooth)](#2-configuração-do-serviço-bluetooth)
- [[3. Regra udev para desativar sensores de movimento e touchpad](https://claude.ai/chat/49d44c66-5138-4c8a-8708-ce2625abb22d#3-regra-udev-para-desativar-sensores-de-movimento-e-touchpad)](#3-regra-udev-para-desativar-sensores-de-movimento-e-touchpad)
- [[4. Reiniciar o serviço](https://claude.ai/chat/49d44c66-5138-4c8a-8708-ce2625abb22d#4-reiniciar-o-servi%C3%A7o)](#4-reiniciar-o-serviço)
- [[5. Pareamento via bluetoothctl](https://claude.ai/chat/49d44c66-5138-4c8a-8708-ce2625abb22d#5-pareamento-via-bluetoothctl)](#5-pareamento-via-bluetoothctl)
- [[6. Troubleshooting: controle não conecta após uso no PS5](https://claude.ai/chat/49d44c66-5138-4c8a-8708-ce2625abb22d#6-troubleshooting-controle-n%C3%A3o-conecta-ap%C3%B3s-uso-no-ps5)](#6-troubleshooting-controle-não-conecta-após-uso-no-ps5)

---

## 1. Pré-requisito: downgrade do BlueZ

> [!IMPORTANT]
> Certifique-se de que o **BlueZ** esteja na versão antiga **5.68**. A versão mais recente apresentou erros/bugs com o controle.

### Verificar a versão instalada

```bash
pacman -Ss bluez | grep installed
```

Saída (BlueZ na última versão):

```text
extra/bluez 5.76-1 [installed]
extra/bluez-deprecated-tools 5.76-1 [installed]
extra/bluez-hid2hci 5.76-1 [installed]
extra/bluez-libs 5.76-1 [installed]
extra/bluez-qt 6.3.0-1 (kf6) [installed]
extra/bluez-tools 0.2.0-5 [installed]
extra/bluez-utils 5.76-1 [installed]
```

### Fazer o downgrade para a 5.68

```bash
sudo pacman -U \
  https://archive.archlinux.org/packages/b/bluez/bluez-5.68-1-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/b/bluez-libs/bluez-libs-5.68-1-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/b/bluez-plugins/bluez-plugins-5.68-1-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/b/bluez-utils/bluez-utils-5.68-1-x86_64.pkg.tar.zst
```

### Validar o downgrade

```bash
pacman -Ss bluez | grep installed
```

Saída esperada (note o `[installed: 5.68-1]`):

```text
extra/bluez 5.76-1 [installed: 5.68-1]
extra/bluez-deprecated-tools 5.76-1 [installed]
extra/bluez-hid2hci 5.76-1 [installed]
extra/bluez-libs 5.76-1 [installed: 5.68-1]
extra/bluez-qt 6.3.0-1 (kf6) [installed]
extra/bluez-tools 0.2.0-5 [installed]
extra/bluez-utils 5.76-1 [installed: 5.68-1]
```

Downgrade efetuado com sucesso!

> [!TIP]
> Para evitar que um `pacman -Syu` volte a atualizar o BlueZ, adicione os pacotes em `IgnorePkg` no `/etc/pacman.conf`:
>
> ```ini
> IgnorePkg = bluez bluez-libs bluez-plugins bluez-utils
> ```

---

## 2. Configuração do serviço Bluetooth

Edite o arquivo `main.conf`:

```bash
sudo vim /etc/bluetooth/main.conf
```

Localize a seção `[Policy]` e remova o `#` (descomente) da linha:

```ini
[Policy]
AutoEnable=true
```

Salve e feche o arquivo.

---

## 3. Regra udev para desativar sensores de movimento e touchpad

Crie o arquivo de regras:

```bash
sudo vim /etc/udev/rules.d/51-disable-DS3-and-DS4-motion-controls.rules
```

Com o seguinte conteúdo:

```text
SUBSYSTEM=="input", ATTRS{name}=="*Controller Motion Sensors", RUN+="/bin/rm %E{DEVNAME}", ENV{ID_INPUT_JOYSTICK}=""
SUBSYSTEM=="input", ATTRS{name}=="*Controller Touchpad", RUN+="/bin/rm %E{DEVNAME}", ENV{ID_INPUT_JOYSTICK}=""
```

---

## 4. Reiniciar o serviço

Após alterar o `main.conf`, reinicie o serviço para aplicar as mudanças:

```bash
sudo systemctl restart bluetooth
```

Pronto! Se tudo correu bem, a partir deste ponto você já pode encontrar os dispositivos disponíveis para pareamento direto pela interface de configuração do sistema, independente do ambiente de desktop (GNOME, KDE, Xfce, etc.).

Se preferir parear via linha de comando, continue com os passos abaixo.

---

## 5. Pareamento via bluetoothctl

### 5.1 Colocar o controle em modo de pareamento

Pressione **HOME + SHARE** no controle até a luz começar a piscar.

### 5.2 Buscar, parear e conectar

```bash
bluetoothctl
```

```text
[bluetooth]# power on
Changing power on succeeded
[bluetooth]# default-agent
Default agent request successful
[bluetooth]# scan on
Discovery started
[NEW] Device A0:5A:5D:C6:81:46 Wireless Controller
[bluetooth]# devices
Device A0:5A:5D:C6:81:46 Wireless Controller
[bluetooth]# pair A0:5A:5D:C6:81:46
Attempting to pair with A0:5A:5D:C6:81:46
[CHG] Device A0:5A:5D:C6:81:46 Connected: yes
[CHG] Device A0:5A:5D:C6:81:46 Bonded: yes
[CHG] Device A0:5A:5D:C6:81:46 Modalias: usb:v054Cp05C4d0100
[CHG] Device A0:5A:5D:C6:81:46 ServicesResolved: yes
[CHG] Device A0:5A:5D:C6:81:46 Paired: yes
Pairing successful
[Wireless Controller]# trust A0:5A:5D:C6:81:46
[CHG] Device A0:5A:5D:C6:81:46 Trusted: yes
Changing A0:5A:5D:C6:81:46 trust succeeded
[Wireless Controller]# connect A0:5A:5D:C6:81:46
Attempting to connect to A0:5A:5D:C6:81:46
Connection successful
```

> [!NOTE]
> O endereço MAC `A0:5A:5D:C6:81:46` é apenas um exemplo. Use o MAC do seu controle, exibido no `scan on` / `devices`.

Referência: *como-configurar-bluetooth-arch-linux*

Done!

---

## 6. Troubleshooting: controle não conecta após uso no PS5

> [!WARNING]
> Quando o controle **Q300** é conectado ao **PS5**, ele não conecta mais no notebook. O pareamento funciona e o controle aparece na lista de dispositivos Bluetooth, mas a conexão não é estabelecida.

**Solução:** remover o dispositivo e parear novamente. Há duas formas: via alias (rápida) ou manualmente.

### Opção A: alias prático (recomendado)

Adicione ao `~/.bashrc` ou `~/.zshrc`:

```bash
alias bt-fix="bluetoothctl devices | grep -i q300 | cut -d' ' -f2 | xargs -I {} bluetoothctl remove {}"
```

Uso:

```bash
bt-fix
```

Depois, faça o pareamento novamente:

```text
scan on
# Pressione o botão de pareamento no controle: HOME + SHARE
pair [MAC_ADDRESS]
connect [MAC_ADDRESS]
trust [MAC_ADDRESS]
```

> [!TIP]
> Depois de pareado e com `trust`, o controle normalmente reconecta automaticamente quando for ligado.

Done.

### Opção B: processo manual

Conecte no `bluetoothctl` e execute:

```text
# Remover completamente o dispositivo
remove [MAC_ADDRESS]
```

Recarregue o módulo Bluetooth (às vezes é necessário):

```bash
sudo rmmod btusb
sudo modprobe btusb
```

Tente o pareamento novamente:

```text
scan on
# Pressione o botão de pareamento no controle: HOME + SHARE
pair [MAC_ADDRESS]
connect [MAC_ADDRESS]
trust [MAC_ADDRESS]
```

Feito isso, o controle será reconhecido e conectado.

Done.