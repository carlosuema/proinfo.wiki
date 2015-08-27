# Instalação do Debian 8

A instalação do Debian em si não deve trazer grandes desafios para o administrador, então não vamos entrar em detalhes aqui. No entanto, vale a pena fazer algumas observações:

## Arquiteturas de 64 e 32 bits

Antes de instalar o Debian, é necessário escolher a arquitetura apropriada para os seus computadores. Para computadores do pregão 71/2010 (ou que tenham recebido upgrade de memória RAM para 4GB ou mais), deve-se escolher, obrigatoriamente, a arquitetura de **64 bits**. Para computadores dos demais pregões (com menos de 4GB de memória RAM), pode-se escolher entre as arquiteturas de 64 e 32 bits, mas recomendamos utilizar sempre a de 64 bits, por uma questão de uniformidade.

## Mídias de instalação

Se o seu laboratório de informática possui boa conectividade com a Internet (largura de banda superior a 4Mbps), recomenda-se baixar a mídia de instalação [via rede](http://cdimage.debian.org/debian-cd/8.1.0/multi-arch/iso-cd/debian-8.1.0-amd64-i386-netinst.iso), que se encarrega de baixar os pacotes pela Internet. Caso contrário, recomendamos baixar a imagem completa para DVD de instalação ([64 bits](http://cdimage.debian.org/debian-cd/8.1.0/amd64/iso-dvd/), [32 bits](http://cdimage.debian.org/debian-cd/8.1.0/i386/iso-dvd/)).

O repositório completo de pacotes do Debian 8 está disponível para instalação off-line em 13 imagens de DVD, além das imagens com as atualizações de segurança que são lançadas periodicamente. Apenas a primeira imagem da coleção (DVD-1) é necessária para a instalação do sistema, enquanto as demais (DVD-2 e seguintes) são interessantes para laboratórios com pouca ou nenhuma conectividade com a Internet. Apenas as primeiras imagens (DVD-1 a DVD-3), que contém os pacotes mais populares, estão disponíveis para download direto. As outras 10 imagens (DVD-4 a DVD-13) contém pacotes menos populares e estão disponíveis para obtenção exclusivamente a partir da ferramenta [jigdo](https://www.debian.org/CD/jigdo-cd/) ([64 bits](http://cdimage.debian.org/debian-cd/8.1.0/amd64/jigdo-dvd/), [32 bits](http://cdimage.debian.org/debian-cd/8.1.0/i386/jigdo-dvd/)).

## Senha de root

Diferentemente do instalador do Ubuntu, por exemplo, o instalador do Debian permite configurar explicitamente a senha de *root*. Caso o administrador não deseje criá-la, basta deixar o campo da senha em branco (neste caso, o usuário comum que será criado em seguida será o administrador do sistema, com pregorrativa de uso do comando *sudo* para executar comandos como *root*, assim como no Ubuntu).

## Particionamento do disco rígido

É possível que o administrador não se sinta muito confortável com o particionador de disco do Debian. Neste caso, sugerimos fazer o particionamento prévio do disco utilizando um LiveCD de outro sistema (Ubuntu, por exemplo) que ofereça a ferramenta gráfica de particionamento **GParted**, antes de executar o instalador do Debian.

**Não exclua nem formate sua partição do Linux Educacional (sda1)!** Ela pode ser importante para contornar um eventual [bug da tela listrada](o-bug-da-tela-listrada). Em vez disso, reduza o seu tamanho e instale o Debian lado a lado no espaço restante.

No momento, sugerimos a seguinte tabela de partições para o disco rígido:

* **sda1** (primária)
  * Reduzir o tamanho para um valor apropriado (entre 6 e 10 GB, dependendo da intenção de continuar usando o Linux Educacional)
  * Usar com o sistema de arquivos **ext4**
  * **Não formatar**
  * Montar em `/mnt/le` **[opcional]**
* **sda2** (primária)
  * Tamanho: 2 GB
  * Usar como partição de troca (swap)
* **sda3** (primária)
  * Tamanho: 500 MB
  * Usar com o sistema de arquivos **ext2**
  * Formatar
  * Marcar como inicializável **[opcional]**
  * Montar em `/boot`
* **sda4** (primária) ou **sda5** (lógica)
  * Usar todo o espaço restante do disco
  * Usar com o sistema de arquivos **btrfs** ou **ext4**
  * Formatar
  * Montar em `/`

## Desinstalando o GRUB da partição do Linux Educacional

Após a correta instalação do Debian lado a lado com o Linux Educacional, é recomendável desinstalar o gerenciador de boot (GRUB) deste último, para evitar conflitos com o do Debian (sobretudo se você costuma clonar computadores com o Clonezilla, por exemplo). Para fazer isto, inicialize o Debian e execute o seguite comando como *root*:

```
chroot /mnt/le apt-get purge grub-pc
```

[Próximo](instalacao-normal-x-instalacao-minima)

[Anterior](perfil-5-terminais)

[Índice](home)