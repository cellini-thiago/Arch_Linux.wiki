## Como instalar o Google Chrome no Arch com Git

### Para instalar o Google Chrome no Arch com Git, você deve fazer o seguinte:

##### Passo 1. Abra um terminal;
##### Passo 2. Instale o Git usando o comando abaixo;

<pre><code>sudo pacman -S git</code></pre>

##### Passo 3. Execute o comando para fazer um clone usando Git;

<pre><code>git clone https://aur.archlinux.org/google-chrome.git</code></pre>

##### Passo 4. Entre na pasta criada com o git clone;

<pre><code>cd google-chrome/</code></pre>

##### Passo 5. Execute o comando abaixo para criar um pacote para o pacman;

<pre><code>makepkg -s</code></pre>

##### Passo 6. Use o comando abaixo para instalar o pacote .pkg.tar.xz criado anteriormente (lembre-se de substituir pacote.pkg.tar.xz pelo nome correto do pacote);

<pre><code>sudo pacman -U pacote.pkg.tar.xz</code></pre>

##### Pronto! Você já pode começar a usar o Goggle Chrome no Arch!

Done!