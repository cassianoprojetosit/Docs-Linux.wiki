<html>
<head>
<meta charset="UTF-8">
</head>

<body>

<h1>📘 Aprendendo Linux</h1>

<h2>📂 Menu</h2>
<ul>
<li><a href="#expansao-disco">Gerenciamento e Expansão de Disco com LVM no Ubuntu Server</a></li>
</ul>

<hr>

<h2 id="expansao-disco">💾 Gerenciamento e Expansão de Disco com LVM no Ubuntu Server</h2>

<h3>🎯 Objetivo</h3>
<ul>
<li>Expandir o volume do sistema</li>
<li>Criar volume dedicado para backup</li>
<li>Montar armazenamento persistente</li>
</ul>

<hr>

<h3>🧱 Identificação do Disco</h3>

<h4>lsblk</h4>
<pre><code>lsblk</code></pre>
<p><strong>Para que serve:</strong> Lista discos, partições e volumes LVM.</p>
<p><strong>Por que usamos:</strong> Identificar discos, volumes e pontos de montagem.</p>

<h4>df -h</h4>
<pre><code>df -h</code></pre>
<p><strong>Para que serve:</strong> Mostra espaço utilizado no filesystem.</p>
<p><strong>Por que usamos:</strong> Confirmar uso real do armazenamento.</p>

<h4>lsblk -f</h4>
<pre><code>lsblk -f</code></pre>
<p><strong>Para que serve:</strong> Mostra filesystem e UUID.</p>
<p><strong>Por que usamos:</strong> Identificar formato do volume e UUID.</p>

<hr>

<h3>🧱 Diagnóstico do LVM</h3>

<h4>pvs</h4>
<pre><code>pvs</code></pre>
<p><strong>Para que serve:</strong> Lista Physical Volumes.</p>
<p><strong>Por que usamos:</strong> Ver discos físicos dentro do LVM.</p>

<h4>vgs</h4>
<pre><code>vgs</code></pre>
<p><strong>Para que serve:</strong> Lista Volume Groups.</p>
<p><strong>Por que usamos:</strong> Ver espaço disponível no grupo.</p>

<h4>lvs</h4>
<pre><code>lvs</code></pre>
<p><strong>Para que serve:</strong> Lista Logical Volumes.</p>
<p><strong>Por que usamos:</strong> Ver volumes existentes e tamanhos.</p>

<hr>

<h3>🧱 Expansão do Volume do Sistema</h3>

<h4>lvextend</h4>
<pre><code>lvextend -L 300G /dev/ubuntu-vg/ubuntu-lv</code></pre>
<p><strong>Para que serve:</strong> Aumentar tamanho do volume lógico.</p>
<p><strong>Por que usamos:</strong> Expandir espaço disponível no sistema.</p>
<p><strong>Importante:</strong> Não expande o filesystem automaticamente.</p>

<h4>resize2fs</h4>
<pre><code>resize2fs /dev/ubuntu-vg/ubuntu-lv</code></pre>
<p><strong>Para que serve:</strong> Expandir filesystem ext4.</p>
<p><strong>Por que usamos:</strong> Fazer o sistema reconhecer o novo espaço.</p>

<hr>

<h3>🧱 Criação de Volume para Backup</h3>

<h4>lvcreate</h4>
<pre><code>lvcreate -L 500G -n backup-lv ubuntu-vg</code></pre>
<p><strong>Para que serve:</strong> Criar novo volume lógico.</p>
<p><strong>Por que usamos:</strong> Separar espaço dedicado para backup.</p>

<hr>

<h3>🧱 Formatação do Volume</h3>

<h4>mkfs.ext4</h4>
<pre><code>mkfs.ext4 /dev/ubuntu-vg/backup-lv</code></pre>
<p><strong>Para que serve:</strong> Criar filesystem ext4.</p>
<p><strong>Por que usamos:</strong> Volume lógico nasce vazio e precisa ser formatado.</p>

<hr>

<h3>🧱 Montagem do Volume</h3>

<h4>Criar diretório</h4>
<pre><code>mkdir /backup</code></pre>
<p><strong>Para que serve:</strong> Criar ponto de montagem.</p>

<h4>Montar manualmente</h4>
<pre><code>mount /dev/ubuntu-vg/backup-lv /backup</code></pre>
<p><strong>Para que serve:</strong> Conectar volume ao sistema.</p>
<p><strong>Importante:</strong> Montagem manual não é permanente.</p>

<hr>

<h3>🧱 Persistência no Boot</h3>

<h4>blkid</h4>
<pre><code>blkid</code></pre>
<p><strong>Para que serve:</strong> Mostrar UUID do disco.</p>
<p><strong>Por que usamos:</strong> Configurar montagem permanente.</p>

<h4>Editar fstab</h4>
<pre><code>nano /etc/fstab</code></pre>

<pre><code>UUID=XXXX /backup ext4 defaults 0 2</code></pre>

<p><strong>Para que serve:</strong> Montar automaticamente ao iniciar o sistema.</p>

<h4>Testar montagem</h4>
<pre><code>mount -a</code></pre>
<p><strong>Para que serve:</strong> Testar configuração sem reiniciar.</p>

<hr>

<h3>🧱 Diagnóstico de Problemas</h3>

<h4>dmesg</h4>
<pre><code>dmesg | tail</code></pre>
<p><strong>Para que serve:</strong> Ver logs do kernel.</p>
<p><strong>Por que usamos:</strong> Diagnosticar erros de montagem e filesystem.</p>

</body>
</html>
