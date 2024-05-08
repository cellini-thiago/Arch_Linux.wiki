### Habilite snaps no Arch Linux e instale o Opera

* Snaps são aplicativos empacotados com todas as suas dependências para serem executados em todas as distribuições populares do Linux a partir de uma única compilação. Eles são atualizados automaticamente e revertidos normalmente.

* Os Snaps podem ser descobertos e instalados na Snap Store, uma loja de aplicativos com um público de milhões de pessoas.

#### Ativar snapd
* No Arch Linux, o snap pode ser instalado a partir do Arch User Repository (AUR). O processo de construção manual é o método de instalação suportado pelo Arch para pacotes AUR, e você precisará dos pré-requisitos instalados antes de instalar qualquer pacote AUR. 

* Você pode então instalar o snap com o seguinte:

<pre><code>[cellini@archlinux ~]$ git clone https://aur.archlinux.org/snapd.git
[cellini@archlinux ~]$ cd snapd
[cellini@archlinux ~]$ makepkg -si</code></pre>

* Uma vez instalada, a unidade systemd que gerencia o soquete de comunicação snap principal precisa ser habilitada:

<pre><code>[cellini@archlinux ~]$ sudo systemctl enable --now snapd.socket</code></pre>

* Se o AppArmor estiver habilitado em seu sistema, habilite o serviço que carrega perfis do AppArmor para snaps:

<pre><code>[cellini@archlinux ~]$ sudo systemctl enable --now snapd.apparmor.service</code></pre>

* Para ativar o suporte ao snap clássico, digite o seguinte para criar um link simbólico entre /var/lib/snapd/snap e /snap:

<pre><code>[cellini@archlinux ~]$ sudo ln -s /var/lib/snapd/snap /snap</code></pre>

### Faça logout e login novamente ou reinicie o sistema para garantir que os caminhos do snap sejam atualizados corretamente.

#### Instale o Ópera

* Para instalar o Opera, basta usar o seguinte comando:

<pre><code>[cellini@archlinux ~]$ sudo snap install opera</code></pre>

* Reinicie o sistema para garantir que os caminhos do snap sejam atualizados corretamente.

DONE!



