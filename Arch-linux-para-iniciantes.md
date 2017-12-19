Bem vindo ao Arch Linux para iniciantes. Espero que esse tutorial possa ajudar novatos (como eu!).

**Nota:** Esse tutorial é uma tradução do [Arch Linux for dummies](https://github.com/jieverson/dotfiles/wiki/arch-linux-for-dummies), levemente modificado para o sistema funcionar em meu ambiente de trabalho.

# Arch
A instalação com todos os pacotes ```base``` deve consumir apenas 800MB de espaço em disco. A última versão do Arch Linux pode ser encontrada em [archlinux.org/download/](https://www.archlinux.org/download/)(Recomenda-se baixar por torrent). A imagem pode ser gravada em um CD, montada como um arquivo ISO ou diretamente escrita a um drive USB utilizando a ferramenta ```dd```([Universal USB Installer](https://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/) no Windows). Caso o Arch seja instalado em uma máquina virtual (como o [Virtual Box](https://www.virtualbox.org/)), apenas crie seu disco, e a inicie com a imagem ```ISO```. A ISO têm suporte para sistemas 32bit e 64bit.

Depois de dar boot na mídia de instalação, você será automaticamente logado como usuário _root_ e apresentado com um prompt ```zsh```. Para modificar ou criar arquivos de configuração durante esse tutorial, recomenda-se o uso do ```nano```. Sinta-se a vontade para utilizar o ```vim``` caso tenha experiência com ele.

## Modo UEFI

Esse tutorial considera que você têm uma placa mãe com [UEFI](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface) ativo. Para verificar que você fez boot pelo modo UEFI, verifique se a pasta a seguir está populada:

```
# ls /sys/firmware/efi/efivars
``` 

**Nota:** _Se o Arch foi instalado em uma Máquina Virtual, lembre de mudar as configurações dela para dar suporte ao UEFI_

## Preparação

Mude o teclado padrão permanentemente abrindo o arquivo:

```
# nano /etc/vconsole.conf
```

E adicionando ```br-abnt2``` no local logo após o ```KEYMAP=```.

Rode também o seguinte comando, para forçar a utilização do abnt2 durante todo o processo:

```
# loadkeys br-abnt2
```

**Nota:** Mude o modelo do teclado para o padrão do seu atual, seja ele ```br-abnt``` ou ```us-international```

Agora seu teclado deve estar no modelo ABNT2.

Tenha certeza de estar conectado com a internet:

```
# ping google.com
```

Se nenhuma conexão com a internet estiver disponível, veja as configurações do [Network Manager](https://wiki.archlinux.org/index.php/Network_configuration). Você pode também utilizar o:

```
# wifi-menu
```

Para se conectar a uma rede WiFi.

Tenha certeza que o relógio do sistema esteja ajustado:

```
# timedatectl set-np true
# timedatectl status
```
## Particionando

Identifique os discos onde o novo sistema será instalado:

```
# lsblk
```

**Nota:** _Nessa seção, a notação "sd**xy**" será utilizada, onde **x** representa um disco e **y** representa uma partição (ex. sd**a1**, sd**a2**, sd**b1**, etc...)_

Vamos começar particionando nosso disco (ex. sda,sdb, etc...):

```
# parted /dev/sdx
```

Se você rodar um ```print```, verá que a o rótulo da partição não foi definido. Vamos mudar o rótulo dela para gpt:

```
(parted) mklabel gpt
```

Se você rodar ```print``` novamente, verá que agora temos uma partição vazia. Nesse tutorial, vamos criar um modelo básico gpt com 3 partições (a primeira para o boot, a segunda para o swap e a terceira para nossos dados). A partição de boot pode ter um tamanho entre 260Mb e 512Mb. A partição swap precisa ter pelo menos o tamanho da sua memória RAM (é recomendado ter 2x o tamanho da RAM). O restante do espaço disponível será alocado para nossos dados. Vamos formatar:

```
(parted) mkpart ESP fat32 1MiB 513MiB
(parted) set 1 boot on
(parted) mkpart primary linux-swap 513M 8G
(parted) mkpart primary ext4 8G 100%
```

**Nota:** _No exemplo dado, é utilizado 8Gb como quantidade de swap, modifique conforme necessário._

Você pode rodar ```print``` novamente para verificar que sua partição está ok. Saia do _parted_ com:

```
(parted) quit
```

## Formatando

Você precisa formatar cada uma das suas partições, exceto o swap. Todas as partições do disco podem ser listadas com o seguinte comando:

```
# lsblk /dev/sdx
```

Formate a partição boot para fat32:

```
# mkfs.fat -F32 /dev/sdx1
```

Prepare a partição do swap:


```
# mkswap /dev/sdx2
# swapon /dev/sdx2
```

Depois, formate sua partição de dados:

```
#mkfs.ext4 /dev/sdx3
```

Caso queira, verifique suas partições com ```lsblk``` novamente.

## Montando partições

Monte a partição _root_ para a pasta _/mnt_ no sistema:


```
# mount /dev/sdx3 /mnt
```

Agora, monte a partição de boot:

```
# mkdir /mnt/boot
# mount /dev/sdx1 /mnt/boot
```

## Instalação

Execute o ```pacstrap``` para instalar os pacotes base:

```
# pacstrap /mnt base base-devel
```

Gere o arquivo fstab, para definir como suas partições devem ser montadas no sistema de arquivos:

```
# genfstab -U /mnt >> /mnt/etc/fstab
```

O próximo passo da instalação precisa ser executado dentro do novo sistema, para mudar para ele, execute:

```
# arch-chroot /mnt /bin/bash
```

Edite o seguinte arquivo com o ```nano```:

```
# nano /etc/locale.gen
```

Retire o comentário da frente de ```pt_BR.UTF-8 UTF-8``` e ```pt_BR ISO-8859-1```, salve e saia do arquivo, e gere um novo arquivo de localização:

```
# locale-gen
```

Mude o idioma do sistema:

```
# echo LANG=pt_BR.UTF-8 >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_CTYPE="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_NUMERIC="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_TIME="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_COLLATE="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_MONETARY="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_MESSAGES="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_PAPER="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_NAME="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_ADDRESS="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_TELEPHONE="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_MEASUREMENT="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_IDENTIFICATION="pt_BR.UTF-8" >> /etc/locale.confLANG=pt_BR.UTF-8
# echo LC_ALL=pt_BR.UTF-8 >> /etc/locale.conf
```

Vá para ```/usr/share/zoneinfo/``` e encontre seu **Local**:

```
# cd /usr/share/zoneinfo
# ls
```

Vá para a pasta do seu local, e encontre seu fuso horário:

```
# cd MEU_LOCAL
# ls
```

Crie um link simbólico ```/etc/localtime``` para seu **Local** e **fuso horário**:

```
# ln -s /usr/share/zoneinfo/MEU_LOCAL/MEU_FUSO_HORARIO /etc/localtime
```

É recomendado que você mude o padrão para UTC:

```
# hwclock --systohc --utc
```

## Obtendo meu sistema

A partir daqui você já têm uma instalação limpa do Arch, os próximos passos irão o guiar para obter meu ambiente de trabalho e todas suas configurações:

Obtenha o script para instalação rápida e em seguida o execute:

```
# curl -LO https://raw.githubusercontent.com/Timoteohss/SATPX/master/satpx.sh
# bash satpx.sh
```

Agora basta seguir as instruções na tela, e ao final da instalação, use a seguinte combinação de teclas para abrir meu arquivo de ajuda:

```
Super + F1
```