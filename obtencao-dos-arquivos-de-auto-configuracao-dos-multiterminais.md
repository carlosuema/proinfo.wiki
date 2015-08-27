# Obtenção dos arquivos de auto-configuração dos multiterminais

Uma vez instalado o Debian, o próximo passo é obter e executar os scripts de auto-configuração dos multiterminais. A maneira mais fácil de obtê-los pela Internet é a partir do programa `git`. Para instalá-lo, execute o comando abaixo como *root*:

```
apt install git
```

Em seguida, execute o comando abaixo para obter os arquivos de auto-configuração:

```
git clone http://gitlab.sme-mogidascruzes.sp.gov.br/pte/proinfo-debian-config.git
```

Por fim, vá para a pasta recém-criada e execute os scripts que lá se encontram:

```
cd proinfo-debian-config
./setup-<PERFIL>.sh
```

O valor de `<PERFIL>` varia de acordo com o perfil de configuração do multiterminal desejada.

## Scripts de auto-configuração do multiterminal

* `setup-2seats-1hub.sh`: configura o multiterminal para 2 terminais com 1 hub.
* `setup-2seats-2hubs.sh`: configura o multiterminal para 2 terminais com 2 hubs.
* `setup-3seats-2hubs{,-xephyr}.sh`: configura o multiterminal para 3 terminais com 2 hubs.
* `setup-3seats-3hubs{,-xephyr}.sh`: configura o multiterminal para 3 terminais com 3 hubs.
* `setup-5seats{,-xephyr}.sh`: configura o multiterminal para 5 terminais.

## Scripts de auto-configuração para uma instalação mínima do Debian

* `setup-lxde-minimal.sh`: instala o ambiente LXDE.
* `setup-xfce-minimal.sh`: instala o ambiente XFCE.
* `setup-mate-minimal.sh`: instala o ambiente MATE.

## Outros scripts

* `setup-numix-artwork.sh`: instala o tema Numix para personalização da área de trabalho (LXDE, XFCE e MATE).
* `setup-lubuntu-artwork.sh`: instala o tema padrão do Lubuntu para personalização da área de trabalho (LXDE apenas).
* `setup-xptheme-artwork.sh`: instala um tema inspirado no Windows XP para personalização da área de trabalho (LXDE apenas).

## Sugestões de pacotes opcionais para serem instalados em um sistema mínimo

* Instalação do gerenciador de pacotes em modo gráfico:

```
apt install --no-install-recommends synaptic
```

* Instalação do navegador web Iceweasel ESR (Firefox, rebatizado):

```
apt install --no-install-recommends iceweasel iceweasel-l10n-pt-br flashplugin-nonfree icedtea-plugin
```

* Instalação do navegador web Iceweasel mais recente (Firefox, rebatizado):

```
cd proinfo-debian-config
./setup-iceweasel-release.sh
apt install -t jessie-backports --no-install-recommends iceweasel iceweasel-l10n-pt-br flashplugin-nonfree icedtea-plugin
```

* Instalação do navegador web Chromium (código-base do Google Chrome, incompatível com o plugin do Java):

```
apt install --no-install-recommends chromium chromium-l10n pepperflashplugin-nonfree
```

* Instalação mínima do LibreOffice, versão 4.3.3:

```
apt install --no-install-recommends libreoffice-writer libreoffice-calc libreoffice-impress libreoffice-l10n-pt-br libreoffice-style-sifr libreoffice-gtk
```

* Instalação mínima do LibreOffice,versão 4.4.4 ou posterior:

```
apt install -t jessie-backports --no-install-recommends libreoffice-writer libreoffice-calc libreoffice-impress libreoffice-l10n-pt-br libreoffice-style-sifr libreoffice-gtk
```

* Instalação do reprodutor multimídia VLC:

```
apt install --no-install-recommends vlc
```

* Instalação de codecs de vídeo extras para VLC:

```
apt install --no-install-recommends libavcodec-extra gstreamer0.10-plugins-ugly gstreamer0.10-plugins-bad gstreamer0.10-fluendo-mp3 gstreamer0.10-pulseaudio libgstreamer-perl libgstreamer-interfaces-perl
```

* Instalação do WINE (para executar programas compilados para Windows):

```
dpkg --add-architecture i386
apt update
apt install wine winetricks
```

* Instalação de fontes extras:

```
apt install ttf-freefont ttf-mscorefonts-installer ttf-bitstream-vera ttf-dejavu ttf-liberation
```

* Instalação de softwares educacionais diversos:

```
apt install junior-education games-education education-misc education-mathematics education-logic-games education-language education-geography education-astronomy
```

[Próximo](o-bug-da-tela-listrada)

[Anterior](instalacao-normal-x-instalacao-minima)

[Índice](home)