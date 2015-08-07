# O *bug* da tela listrada

Após instalar o Debian e reiniciar o computador, é possível que alguns dos seus computadores apresentem o seguinte problema:
![bug-tela-listrada](../blob/master/doc/bug-tela-listrada.jpg)

Não sabemos se o problema está ligado a algum bug no driver de vídeo ou alguma inconsistência deste em relação ao hardware em particular da placa TN-502, mas sabemos que ele somente se manifesta quando o computador é desligado e ligado novamente. É possível contornar o problema iniciando o computador uma vez no Linux Educacional e depois reiniciando de volta para o Debian.

Os scripts de auto-configuração do multiterminal já instalam serviços do systemd para agendar o próximo boot para o Linux Educacional quando o computador é desligado, mas não reiniciado. No Linux Educacional, por sua vez, é possível criar um script para automatizar o reinício automático de volta para o Debian, após certificar-se de que a placa TN-502 voltou ao normal.

## Agendando o próximo boot para o Linux Educacional

Para agendar o próximo boot para o Linux Educacional nos computadores que manifestarem o problema da tela listrada, escolha uma das seguintes alternativas:

### Alternativa 1 (mais simples)

A primeira alternativa envolve um único serviço, que agenda o próximo boot quando o computador é desligado. Para ativar o serviço, execute o seguinte comando, como *root*:

```
systemctl enable le-nextboot-poweroff@2
```

O número 2 no exemplo acima refere-se à terceira entrada, de cima para baixo, no menu do GRUB, onde normalmente está a opção do Linux Educacional. Se o seu caso for diferente, troque o número acima de acordo. Vale ressaltar que esta alternativa vai falhar se o seu computador for desligado à força (queda de energia, por exemplo).

### Alternativa 2 (mais robusta)

A segunda alternativa envolve dois serviços, um que agenda o próximo boot quando o computador é ligado e outro que cancela o agendamento quando ele é reiniciado. Para ativar os serviços, execute os seguintes comandos, como *root*:

```
systemctl enable le-nextboot-read-write@2
systemctl enable le-nextboot-reboot
```

Esta alternativa deve funcionar mesmo se o computador for desligado à força, mas deve falhar caso o equipamento seja reiniciado pelo botão *Reset*.

## Reinicializando automaticamente o Linux Educacional de volta para o Debian

Para configurar o Linux Educacional para reiniciar automaticamente assim que as saídas de vídeo voltarem ao normal, precisamos criar e modificar alguns arquivos na partição desse sistema. Para o que segue, vamos assumir que esta partição esteja montada na pasta `/mnt/le` no Debian.

* Crie um script chamado `/mnt/le/usr/local/sbin/auto-reboot.sh` com o seguinte conteúdo:
```
#!/bin/sh
timeout=10 # Mude este valor de acordo com a sua preferência
echo "Reiniciando em $timeout segundos..."
sleep $timeout
reboot
```
* Execute o comando abaixo (como *root*) para tornar o script acima executável:
```
chmod +x /mnt/le/usr/local/sbin/auto-reboot.sh
```
* Acrescente a seguinte linha ao final do arquivo `/mnt/le/etc/kde4/kdm/Xsetup` (apenas no Linux Educacional 4.0) ou  `/mnt/le/etc/kde3/kdm/Xsetup` (apenas no Linux Educacional 3.0):
```
xterm -e auto-reboot.sh
```

[Anterior](obtencao-dos-arquivos-de-auto-configuracao-dos-multiterminais)

[Índice](home)