<h1>🧪 Minecraft Makro Sistemi (Vanilla Datapack)</h1>

<p>
Bu sayfa, Minecraft 1.20+ ile gelen
<b>resmî makro (macro) sistemini</b>
ve datapack mimarisindeki yerini açıklar.
</p>

<p>
Makro sistemi:
</p>

<blockquote>
<b>Plugin değildir.</b><br>
<b>Mod değildir.</b><br>
<b>Vanilla Minecraft’ın kendi sistemidir.</b>
</blockquote>

<hr>

<h2>🧠 Makro Sistemi Nedir?</h2>

<p>
Makro sistemi, bir komut çalıştırılmadan önce
<b>metin bazlı ön işleme</b> yapılmasını sağlar.
</p>

<p>
Yani:
</p>

<blockquote>
Komut <b>önce yazı olarak çözülür</b>,<br>
sonra Minecraft tarafından çalıştırılır.
</blockquote>

<p>
Bir komut <code>$</code> ile başlıyorsa:
</p>

<blockquote>
<b>Bu komut makro olarak değerlendirilir.</b>
</blockquote>

<p>
Bu sistem sayesinde:
</p>

<ul>
  <li>JSON gönderilebilir</li>
  <li>Dinamik veri taşınabilir</li>
  <li>Aynı function farklı davranışlar alabilir</li>
</ul>

<hr>

<h2>🔹 Temel Makro Kullanımı</h2>

<p>
Normal function çağrısı:
</p>

<pre><code>
function eventcore:trigger
</code></pre>

<p>
Makro ile function çağrısı:
</p>

<pre><code>
$function eventcore:trigger {args:{type:"broadcast",data:{msg:"Merhaba"}}}
</code></pre>

<p>
Burada:
</p>

<ul>
  <li><code>$</code> → Makro modunu başlatır</li>
  <li>JSON → Function’a veri taşır</li>
  <li>Makro çözümü → Komut çalışmadan önce olur</li>
</ul>

<hr>

<h2>🔸 $(Değişken) Mantığı</h2>

<p>
Makro içinde <code>$(...)</code> kullanımı,
bir değişkenin değerini
komut metnine yerleştirir.
</p>

<pre><code>
$function eventcore:trigger {args:{type:"$(event_type)",data:{value:$(amount)}}}
</code></pre>

<p>
Önemli noktalar:
</p>

<ul>
  <li>Değişkenler metin olarak eklenir</li>
  <li>JSON parse edilmeden önce çözülür</li>
  <li>Bu bir referans değil, kopyalamadır</li>
</ul>

<p>
<small>
Geçerli karakterler:
<code>a-z A-Z 0-9 . - _</code>
</small>
</p>

<hr>

<h2>📦 with storage Kullanımı</h2>

<p>
Makrolar, storage verileriyle
<b>doğrudan çalışabilir</b>.
</p>

<pre><code>
$function eventcore:trigger
with storage mypack:storage My.NBT[]
</code></pre>

<p>
Bu yapı:
</p>

<ul>
  <li>Storage içindeki verileri makroya taşır</li>
  <li><code>$(...)</code> ile erişilebilir hale getirir</li>
  <li>GUI → storage → macro zincirini mümkün kılar</li>
</ul>

<hr>

<h2>👤 with entity Kullanımı</h2>

<p>
Makro sistemi,
entity NBT’sini de okuyabilir.
</p>

<pre><code>
$function eventcore:trigger
with entity @s
</code></pre>

<p>
Bu sayede:
</p>

<ul>
  <li>Oyuncu verileri okunabilir</li>
  <li>Item, tag, skor bilgileri taşınabilir</li>
  <li>GUI tıklaması oyuncuya bağlanabilir</li>
</ul>

<hr>

<h2>🧱 with block Kullanımı</h2>

<p>
Makrolar,
dünya üzerindeki bir block’un NBT’sini
kaynak olarak alabilir.
</p>

<pre><code>
$function eventcore:trigger
with block 10 64 -5
</code></pre>

<p>
Bu yöntem:
</p>

<ul>
  <li>Block entity tabanlı sistemlerde</li>
  <li>Harita mekaniklerinde</li>
  <li>Redstone + datapack hibritlerinde</li>
</ul>

<p>
sıklıkla kullanılır.
</p>

<hr>

<h2>⚠️ Önemli Gerçek: Makrolar Her Komutta Geçerlidir</h2>

<p>
Makro sistemi:
</p>

<blockquote>
<b>Sadece function komutuna özel değildir.</b>
</blockquote>

<p>
Aşağıdaki tüm komutlar makro destekler:
</p>

<ul>
  <li><code>$execute</code></li>
  <li><code>$tellraw</code></li>
  <li><code>$data</code></li>
  <li><code>$scoreboard</code></li>
  <li><code>$playsound</code></li>
</ul>

<p>
Yani:
</p>

<blockquote>
Makro = komut türünden bağımsızdır.
</blockquote>

<hr>

<h2>🧠 EventCore Bağlamında Makro</h2>

<p>
EventCore makroyu:
</p>

<ul>
  <li>Event taşımak için kullanır</li>
  <li>GUI mantığı kurmak için kullanmaz</li>
  <li>Tek giriş noktası sağlar</li>
</ul>

<p>
Akış:
</p>

<blockquote>
GUI / Event → Storage / Entity / Block → Macro → Trigger → Tekil Function
</blockquote>

<hr>

<h2>🚫 Yaygın Yanlışlar</h2>

<ul>
  <li>Makroyu mantık sanmak</li>
  <li>Her function’da makro kullanmak</li>
  <li>Makroyu tag içinde kontrolsüz çağırmak</li>
  <li>GUI’yi makro ile çözmeye çalışmak</li>
</ul>

<p>
Makro:
</p>

<blockquote>
<b>Güçlüdür.</b><br>
<b>Ama mimari değildir.</b>
</blockquote>

<hr>

<h2>🧠 Sonuç</h2>

<p>
Makro sistemi:
</p>

<ul>
  <li>Vanilla’dır</li>
  <li>Resmîdir</li>
  <li>Datapack mimarisinin temelidir</li>
</ul>

<p align="center">
<b>Makro veri taşır.</b><br>
<b>EventCore düzenler.</b><br>
<b>Sistem kalıcı olur.</b>
</p>