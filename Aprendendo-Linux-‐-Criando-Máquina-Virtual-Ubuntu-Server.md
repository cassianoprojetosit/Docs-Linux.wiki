<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
</head>

<body>

<h1>📘 Aprendendo Linux</h1>

<h2>📂 Menu</h2>
<ul>
<li><a href="#criando-vm">Criando Máquina Virtual Ubuntu Server no VirtualBox</a></li>
</ul>

<hr>

<h2 id="criando-vm">💻 Criando Máquina Virtual Ubuntu Server no VirtualBox</h2>

<h3>🎯 Objetivo</h3>
<ul>
<li>Criar uma VM Ubuntu Server em um servidor físico Ubuntu</li>
<li>Configurar VRDE (RDP) para acesso remoto</li>
<li>Documentar problemas comuns e soluções</li>
</ul>

<hr>

<h3>🧱 Pré-requisitos</h3>
<ul>
<li>Servidor físico rodando Ubuntu Server</li>
<li>VirtualBox instalado</li>
<li>ISO do Ubuntu Server (ex.: Ubuntu 24.04.3 LTS 64-bit)</li>
<li>Acesso root ou sudo</li>
<li>Acesso à rede local para testes de VRDE</li>
</ul>

<hr>

<h3>🧱 Organização de Diretórios</h3>
<pre><code>mkdir -p /vms/isos
mkdir -p /vms/disks
mkdir -p /vms/vm-ubuntu01
</code></pre>
<p><strong>Para que serve:</strong> Criar estrutura de diretórios para ISOs, discos e VMs.</p>

<hr>

<h3>🧱 Criar a VM</h3>
<pre><code>vboxmanage createvm --name "vm-ubuntu01" --ostype Ubuntu_64 --register
</code></pre>
<p><strong>Para que serve:</strong> Cria a máquina virtual e registra no VirtualBox.</p>

<hr>

<h3>🧱 Configurações da VM</h3>
<pre><code>vboxmanage modifyvm "vm-ubuntu01" \
--memory 3072 \        &lt;!-- Memória RAM: 3GB -->
--cpus 2 \             &lt;!-- Número de CPUs -->
--vram 8 \             &lt;!-- Memória de vídeo -->
--boot1 dvd \
--boot2 disk \
--boot3 none \
--boot4 none \
--chipset piix3 \
--firmware bios \
--nic1 nat \           &lt;!-- Rede NAT -->
--nictype1 82540EM \
--cableconnected1 on \
--audio enabled \
--audiocontroller ac97 \
--vrde on \
--vrdeport 5001 \
--vrdeauthtype null \
--pae on \
--ioapic on \
--nestedpaging on \
--largepages on
</code></pre>
<p><strong>Para que serve:</strong> Configura memória, CPU, VRAM, boot, NIC, áudio, VRDE e recursos de virtualização.</p>

<hr>

<h3>🧱 Criar Disco Virtual</h3>
<pre><code>vboxmanage createhd --filename /vms/disks/vm-ubuntu01.vdi --size 40000 --format VDI
</code></pre>
<p><strong>Para que serve:</strong> Cria o disco virtual de 40 GB para a VM.</p>

<hr>

<h3>🧱 Configurar Controladora SATA e Anexar Discos</h3>
<pre><code>vboxmanage storagectl "vm-ubuntu01" --name "SATA Controller" --add sata --controller IntelAhci --portcount 30
vboxmanage storageattach "vm-ubuntu01" --storagectl "SATA Controller" --port 0 --device 0 --type hdd --medium /vms/disks/vm-ubuntu01.vdi
vboxmanage storageattach "vm-ubuntu01" --storagectl "SATA Controller" --port 1 --device 0 --type dvddrive --medium /vms/isos/ubuntu-24.04.3-live-server-amd64.iso
</code></pre>
<p><strong>Para que serve:</strong> Configura a controladora SATA e anexa o disco e a ISO.</p>
<p><strong>Importante:</strong> Corrigir caminhos para evitar erro <code>VERR_FILE_NOT_FOUND</code>.</p>

<hr>

<h3>🧱 Ajustes Adicionais da VM</h3>
<ul>
<li>Chipset: piix3</li>
<li>Firmware: BIOS</li>
<li>Memória RAM: 3GB</li>
<li>VRAM: 8MB</li>
<li>CPU: 2 cores</li>
<li>Boot devices: DVD &gt; HD</li>
<li>NIC: NAT, tipo 82540EM</li>
<li>VRDE: habilitado na porta 5001, sem autenticação</li>
<li>Áudio: AC97 habilitado</li>
<li>2D/3D Acceleration: desativado</li>
<li>PAE: habilitado</li>
<li>IOAPIC: habilitado</li>
<li>Nested Paging: habilitado</li>
<li>Large Pages: habilitado</li>
</ul>

<hr>

<h3>🧱 Iniciar e Desligar VM</h3>
<pre><code>vboxmanage startvm "vm-ubuntu01" --type headless
vboxmanage controlvm "vm-ubuntu01" poweroff
</code></pre>
<p><strong>Para que serve:</strong> Inicia a VM sem GUI e permite desligar pelo terminal.</p>

<hr>

<h3>🧱 Acessando via VRDE</h3>
<ul>
<li>IP do servidor físico: exemplo 192.168.68.52</li>
<li>Porta VRDE: 5001</li>
<li>Cliente RDP: Windows Remote Desktop, Microsoft Remote Desktop (Mac) ou rdesktop</li>
</ul>
<p><strong>Observação:</strong> Ao tentar conectar via VRDE, a tela de login inicialmente solicitada é do <em>servidor físico</em>, pois a VM ainda não possui sistema instalado. Após acessar o servidor físico, é possível iniciar a VM e realizar a instalação do Ubuntu Server.</p>

<hr>

<h3>🧱 Problemas Comuns e Soluções</h3>
<table border="1" cellpadding="5">
<tr>
<th>Problema</th>
<th>Solução</th>
</tr>
<tr>
<td>VERR_FILE_NOT_FOUND ao anexar disco</td>
<td>Verifique o caminho completo do VDI/ISO</td>
</tr>
<tr>
<td>VRDE não conecta</td>
<td>Verifique firewall e se VirtualBox está escutando na porta correta <code>ss -tulnp | grep 5001</code></td>
</tr>
<tr>
<td>VRDE pede usuário e senha</td>
<td>É da VM (Ubuntu Server), não do servidor físico</td>
</tr>
<tr>
<td>Machine is locked for a session</td>
<td>Desligue a VM antes de alterar configurações sensíveis</td>
</tr>
</table>

<hr>

<h3>🧱 Próximos Passos</h3>
<ul>
<li>Instalar Ubuntu Server via ISO usando RDP/VRDE</li>
<li>Criar usuário e senha na instalação</li>
<li>Remover ISO do drive virtual após instalação:
<pre><code>vboxmanage storageattach "vm-ubuntu01" --storagectl "SATA Controller" --port 1 --device 0 --medium none
</code></pre>
</li>
<li>Testar boot pelo disco virtual</li>
</ul>

<hr>


</body>
</html>
