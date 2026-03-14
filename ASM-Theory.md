<html>
<body>
<!--StartFragment--><h1 data-section-id="16cldgd" data-start="218" data-end="267">What is ASM (Automatic Storage Management)?</h1>
<p data-start="269" data-end="366"><strong data-start="269" data-end="276">ASM</strong> is Oracle’s volume manager and file system used to manage database storage automatically.</p>
<p data-start="368" data-end="490">Instead of managing files on normal file systems, ASM manages <strong data-start="430" data-end="445">disk groups</strong> and distributes database files across disks.</p>
<h3 data-section-id="1a0trnc" data-start="492" data-end="504">Key idea</h3>
<p data-start="505" data-end="599">ASM simplifies storage management and improves performance through <strong data-start="572" data-end="598">striping and mirroring</strong>.</p>
<hr data-start="601" data-end="604">
<h1 data-section-id="8mcvcs" data-start="606" data-end="627">2️⃣ Why ASM is Used</h1>
<p data-start="629" data-end="645">Benefits of ASM:</p>
<ul data-start="647" data-end="849">
<li data-section-id="oswnou" data-start="647" data-end="678">
<p data-start="649" data-end="678">Simplified storage management</p>
</li>
<li data-section-id="1hu933k" data-start="679" data-end="721">
<p data-start="681" data-end="721">Automatic file distribution across disks</p>
</li>
<li data-section-id="149wjc7" data-start="722" data-end="748">
<p data-start="724" data-end="748">Improved I/O performance</p>
</li>
<li data-section-id="a3ng11" data-start="749" data-end="782">
<p data-start="751" data-end="782">Built-in redundancy (mirroring)</p>
</li>
<li data-section-id="17tz12y" data-start="783" data-end="807">
<p data-start="785" data-end="807">Online disk add/remove</p>
</li>
<li data-section-id="1qj66ls" data-start="808" data-end="849">
<p data-start="810" data-end="849">No need for third-party volume managers</p>
</li>
</ul>
<hr data-start="851" data-end="854">
<h1 data-section-id="7w0kcz" data-start="856" data-end="878">3️⃣ ASM Architecture</h1>
<p data-start="880" data-end="896">Main components:</p>
<h3 data-section-id="s7tylr" data-start="898" data-end="917">1. ASM Instance</h3>
<p data-start="918" data-end="961">Special Oracle instance that manages disks.</p>
<p data-start="963" data-end="981">Example processes:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Process | Description
-- | --
RBAL | Rebalancing disks
ARBn | ASM rebalance worker
GMON | Disk group monitoring
PMON | Process monitor

</div></div><!--EndFragment-->
</body>
</html>