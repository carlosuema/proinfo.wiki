# Perfis "3 terminais, 2 hubs" e "3 terminais, 3 hubs"

Nestes casos, os arquivos de pré-configuração do multiterminal estão preparados de tal forma que um terminal secundário utilize a porta **USB2** em conjunto com a saída de vídeo **LVDS**, enquanto outro utilize a porta **USB4** em conjunto com a saída de vídeo **VGA**. As portas **USB1** e **USB3** ficam disponíveis para o terminal primário, que pode utilizar, ou não, um hub USB para conectar teclado e mouse.

> Mesmo que os seus computadores utilizem apenas dois terminais, é interessante configurá-los para três, deixando-os, assim, preparados para um eventual remanejamento dos terminais (caso outro computador do laboratório apresente defeito, por exemplo). Neste caso, recomendamos usar a porta **USB2**, com a saída de vídeo **LVDS**, para o segundo terminal.

<img src="http://gitlab.se-pmmc.com.br/pte/proinfo-debian-config/blob/master/doc/3seats.jpg" width="600">

Estes perfis exigem a instalação de uma versão modificada do pacote *xserver-xorg-video-nested* ([64 bits](http://download.opensuse.org/repositories/home:/lbssousa:/multiseat:/debian/Debian_8.0/amd64/xserver-xorg-video-nested_0.1.2-1~1_amd64.deb), [32 bits](http://download.opensuse.org/repositories/home:/lbssousa:/multiseat:/debian/Debian_8.0/i386/xserver-xorg-video-nested_0.1.2-1~1_amd64.deb)), ou *xserver-xephyr* ([64 bits](http://download.opensuse.org/repositories/home:/lbssousa:/multiseat:/debian/Debian_8.0/amd64/xserver-xephyr_1.16.4-1+deb8u1~multiseat1_amd64.deb), [32 bits](http://download.opensuse.org/repositories/home:/lbssousa:/multiseat:/debian/Debian_8.0/amd64/xserver-xephyr_1.16.4-1+deb8u1~multiseat1_i386.deb)) e sua dependência *xserver-common*  ([64 bits](http://download.opensuse.org/repositories/home:/lbssousa:/multiseat:/debian/Debian_8.0/amd64/xserver-common_1.16.4-1+deb8u1~multiseat1_amd64.deb), [32 bits](http://download.opensuse.org/repositories/home:/lbssousa:/multiseat:/debian/Debian_8.0/amd64/xserver-common_1.16.4-1+deb8u1~multiseat1_i386.deb)), mas os scripts de auto-configuração do multiterminal se encarregam de instalar esses pacotes, o que não deve trazer grandes dificuldades para o administrador. Tais modificações já foram [submetidas para revisão](http://lists.x.org/archives/xorg-devel/2015-July/046985.html) aos desenvolvedores do projeto X.Org.

[Próximo](perfil-5-terminais)

[Anterior](perfil-2-terminais-2-hubs)

[Índice](home)