> BLUETOOTH NO ARCH LINUX

* Essa dica é mais para aquelas pessoas que já tentaram instalar o Blueman/bluez e mesmo assim o bluetooth não foi reconhecido.

<pre><code># pacman -S blueman
# pacman -S bluez
# pacman -S bluez-hid2hci
# systemctl enable bluetooth.service
# systemctl start bluetooth.service</code></pre>

* Depois disso eu reiniciei meu linux

* Não sei se funciona em outras distros. Para saber qual é o nome do seu bluetooth, use o comando:
<pre><code># lsusb</code></pre>

Done!