# A quais pregões do ProInfo este material se aplica?

O procedimento aqui descrito foi testado em computadores dos pregões FNDE **83/2008** e **71/2010**, que possuem 2 ou 3 terminais e utilizam uma placa de vídeo [ThinNetworks TN-502 Dual](http://www.thinnetworks.com.br/wp-content/files_mf/1330608460DatasheetTN502DualQuadEight.pdf), baseada no chip [Silicon Motion SM501](http://d1.amobbs.com/bbs_upload782111/files_27/ourdev_538633.pdf). Essa placa utiliza o driver de vídeo [xf86-video-siliconmotion](http://cgit.freedesktop.org/xorg/driver/xf86-video-siliconmotion/), que, apesar de antigo, ainda funciona em distribuições Linux modernas, com algumas ressalvas (ver [bug da tela listrada](O-bug-da-tela-listrada)).

Os computadores dos pregões FNDE **69/2008** e **68/2009 (1º lote)**, que possuem uma placa de vídeo [ThinNetworks ATI Rage XL Quad](http://wiki.thinnetworks.com.br/Especifica%C3%A7%C3%B5es-ATI-Rage-XL-Editando.html), utilizariam o driver de vídeo [xf86-video-mach64](http://cgit.freedesktop.org/xorg/driver/xf86-video-mach64/). Infelizmente, porém, esse driver não é mais mantido pela comunidade e deixou de funcionar corretamente nessa placa em distribuições Linux lançadas nos últimos 5 anos. Portanto, os computadores destes pregões **não** são elegíveis à utilização do multiterminal no Debian 8, a menos que seja feita a substituição da placa de vídeo por outra compatível.

Os computadores do pregão FNDE **68/2009 (2º lote)**, que possuem um par de placas TN-502 Dual, são elegíveis à utilização do multiterminal no Debian 8. No entanto, algumas adaptações se fazem necessárias nos scripts e arquivos de configuração, o que ainda não fizemos por não dispormos de equipamentos deste pregão para realizar os testes.

Não sabemos se este procedimento se aplica aos computadores do pregão FNDE **23/2012**, pois não temos informações sobre as suas especificações de *hardware* e não dispomos de equipamentos deste pregão para testes.

[Próximo](Perfis-de-configuração-do-multiterminal)

[Anterior](A-quais-pregões-do-ProInfo-este-material-se-aplica%3F)

[Índice](https://github.com/oiteam/proinfo-debian-config/wiki)