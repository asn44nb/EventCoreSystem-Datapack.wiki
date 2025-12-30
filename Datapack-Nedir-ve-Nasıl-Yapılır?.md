<h1>📦 Nasıl Datapack Yapılır?</h1>

<p>
Bu sayfa, Minecraft için
<b>vanilla datapack</b> oluşturmanın
temelinden ileri yapısına kadar
rehber niteliğindedir.
</p>

<p>
Datapack:
</p>

<blockquote>
<b>Mini mod değildir.</b><br>
<b>Plugin değildir.</b><br>
<b>Vanilla Minecraft’ın resmi genişletme sistemidir.</b>
</blockquote>

<hr>

<h2>🧠 Datapack Nedir?</h2>

<p>
Datapack, Minecraft dünyasına:
</p>

<ul>
  <li>Yeni mekanikler</li>
  <li>Event sistemleri</li>
  <li>Oyun kuralları</li>
  <li>GUI arkası mantık</li>
</ul>

<p>
eklemeni sağlar.
</p>

<p>
Komut bloğundan farkı:
</p>

<blockquote>
Komut bloğu = anlık çözüm<br>
Datapack = kalıcı sistem
</blockquote>

<hr>

<h2>📁 Klasör Yapısı</h2>

<p>
Bir datapack her zaman şu yapıyla başlar:
</p>

<pre><code>
MyDatapack/
├── pack.mcmeta
└── data/
    └── mypack/
        └── function/
            └── example.mcfunction
</code></pre>

<p>
<b>Önemli:</b> Klasör isimleri <b>tekil</b> ve <b>küçük harf</b> olmalıdır.
</p>

<hr>

<h2>📄 pack.mcmeta Dosyası</h2>

<p>
Datapack’in kimliğidir.
Olmazsa datapack yüklenmez.
</p>

<pre><code>
{
  "pack": {
    "pack_format": 48,
    "description": "My First Datapack"
  }
}
</code></pre>

<ul>
  <li><code>pack_format</code> → Minecraft sürümüne bağlıdır</li>
  <li>1.21+ için 48 ve üzeri kullanılır</li>
</ul>

<hr>

<h2>⚙️ İlk Function</h2>

<p>
<code>data/mypack/function/example.mcfunction</code>
</p>

<pre><code>
say Merhaba Datapack!
</code></pre>

<p>
Oyunda çalıştırmak için:
</p>

<pre><code>
/function mypack:example
</code></pre>

<hr>

<h2>🔁 Load & Tick Sistemi</h2>

<p>
Datapack’ler genelde
<b>load</b> ve <b>tick</b> entry noktaları kullanır.
</p>

<pre><code>
data/minecraft/tags/function/load.json
</code></pre>

<pre><code>
{
  "values": ["mypack:load"]
}
</code></pre>

<p>
Aynısı <code>tick.json</code> için de geçerlidir.
</p>

<p>
<b>Not:</b> Tag’ler sadece bu tür global işler içindir.
</p>

<hr>

<h2>🧪 Deneysel Özellikler</h2>

<p>
Bazı modern datapack özellikleri
<b>deneysel</b> olarak işaretlenir:
</p>

<ul>
  <li>Makro sistemi</li>
  <li>Item component’leri (1.21+)</li>
  <li>Interaction entity sistemleri</li>
</ul>

<p>
Bu özellikler:
</p>

<ul>
  <li>Vanilla’dır</li>
  <li>Realms’te çalışır</li>
  <li>Dünya ayarlarından açılır</li>
</ul>

<hr>

<h2>🧪 Makro Kısa Özet</h2>

<p>
Makro, komutu çalışmadan önce
<b>metin olarak çözer</b>.
</p>

<pre><code>
$function mypack:test {value:5}
</code></pre>

<p>
Makrolar:
</p>

<ul>
  <li>Her komutta geçerlidir</li>
  <li>Plugin değildir</li>
  <li>Vanilla özelliktir</li>
</ul>

<hr>

<h2>🎮 Datapack ile Yapılabilecek GUI Türleri</h2>

<p>
Datapack gerçek ekran GUI’si sunmaz.
Ama şu sistemler yapılabilir:
</p>

<ul>
  <li>Item click tabanlı menüler</li>
  <li>Scoreboard arayüzleri</li>
  <li>Bossbar & title UI</li>
  <li>Interaction entity sistemleri</li>
</ul>

<p>
Chest GUI:
</p>

<blockquote>
Bilerek kullanılmaz.<br>
Gelecekte eklenebilir.
</blockquote>

<hr>

<h2>🌍 Realms Uyumluluğu</h2>

<p>
Minecraft Realms:
</p>

<ul>
  <li>Plugin desteklemez</li>
  <li>Mod desteklemez</li>
</ul>

<p>
Ama:
</p>

<ul>
  <li>✔ Datapack destekler</li>
  <li>✔ Deneysel datapack özelliklerini destekler</li>
</ul>

<p>
Bu yüzden datapack:
</p>

<blockquote>
<b>Realms için tek gerçek genişletme yoludur.</b>
</blockquote>

<hr>

<h2>🧠 Özet</h2>

<ul>
  <li>Datapack = sistem</li>
  <li>Komut bloğu = geçici çözüm</li>
  <li>Makro = veri taşıyıcı</li>
  <li>GUI = sonuç, altyapı değil</li>
</ul>

<p align="center">
<b>Datapack yazmak,</b><br>
<b>Minecraft’a saygılı kod yazmaktır.</b>
</p>