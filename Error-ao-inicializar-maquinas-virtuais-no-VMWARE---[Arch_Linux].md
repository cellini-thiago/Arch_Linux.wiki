#### ERROR
> Could not open [**/dev/vmmon**]: No such file or directory.
> Please make sure that the kernel module [**vmmon**] is loaded. Failed to initialize monitor device.

#### Run these commands in the terminal:-
##### Atenção! Verificar a versão correta do [VMWARE] e alterar a mesma antes de executar a linha do comando [wget].
<pre><code>vmware -v
wget https://github.com/mkubecek/vmware-host-modules/archive/workstation-15.0.4.tar.gz
tar -xzf workstation-15.0.4.tar.gz
cd vmware-host-modules-workstation-15.0.4</code></pre>

> **Error 2**:- Could not open [**/dev/vmmon**]: No such file or directory.
   Please make sure that the kernel module [**vmmon**] is loaded.

> **Error 3**:- Failed to initialize monitor device.

#### FIX:-

<pre><code>tar -cf vmmon.tar vmmon-only
tar -cf vmnet.tar vmnet-only
sudo cp -v vmmon.tar vmnet.tar /usr/lib/vmware/modules/source/
sudo vmware-modconfig --console --install-all</code></pre>

Done!