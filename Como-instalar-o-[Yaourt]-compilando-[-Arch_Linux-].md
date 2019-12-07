#### 1. Abra um terminal
#### 2. Acesse o home de seu usuário
<pre><code>$ cd /home/tjcellini/git</code></pre>

#### 3. Clone a consulta de pacotes
<pre><code>$ git clone https://aur.archlinux.org/package-query.git</code></pre>

#### 4. Insira o diretório de pacotes
<pre><code>$ cd package-query</code></pre>

#### 5. Compile o pacote;
<pre><code>$ makepkg -si</code></pre>

#### 6. Agora clone o repositório yaourt;
<pre><code>$ git clone https://aur.archlinux.org/yaourt.git</code></pre>

#### 7. Faça o mesmo para o próprio pacote yaourt;
<pre><code>$ cd /home/tjcellini/git/yaourt</code></pre>
<pre><code>$ makepkg -si</code></pre>

#### 8. Atualize o"yaourt";
<pre><code>$ yaourt -Syua</code></pre>

Feito. [**Yaourt**] instalado!
