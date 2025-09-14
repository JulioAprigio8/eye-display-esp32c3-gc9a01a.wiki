<html>
<body>
<!--StartFragment--><h1 data-start="503" data-end="590"> Projeto: Exibição de Olho Animado no Display GC9A01A com ESP32-C3 (Placa 2424S012)</h1>
<p data-start="592" data-end="928">Este projeto demonstra como configurar, testar e exibir uma imagem (um olho digital) de forma realista e centralizada em um display GC9A01A 240x240 utilizando a placa ESP32-C3-MINI-1U (modelo 2424S012), via SPI. O projeto foi criado com fins educacionais e experimentais, explorando o uso de imagens em arrays e animação gráfica básica.</p>
<hr data-start="930" data-end="933">
<h2 data-start="935" data-end="959">Hardware Utilizado</h2>
<ul data-start="961" data-end="1122">
<li data-start="961" data-end="995">
<p data-start="963" data-end="995"> <strong data-start="966" data-end="995">ESP32-C3 (placa 2424S012)</strong></p>
</li>
<li data-start="996" data-end="1039">
<p data-start="998" data-end="1039"> <strong data-start="1001" data-end="1039">Display GC9A01A circular (240x240)</strong></p>
</li>
<li data-start="1040" data-end="1086">
<p data-start="1042" data-end="1086"> <strong data-start="1045" data-end="1086">Backlight controlado pelo pino GPIO 3</strong></p>
</li>
<li data-start="1087" data-end="1122">
<p data-start="1089" data-end="1122"> Conexão via SPI (Software SPI)</p>
</li>
</ul>
<hr data-start="1124" data-end="1127">
<h2 data-start="1129" data-end="1155"> Estrutura do Projeto</h2>
<pre class="overflow-visible!" data-start="1157" data-end="1508"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>eye-display-esp32c3-gc9a01a/
├── eyeAnimation.ino       </span><span><span class="hljs-comment">--&gt; Código principal do projeto</span></span><span>
├── eye.h                  </span><span><span class="hljs-comment">--&gt; Bitmap do olho convertido para array RGB565</span></span><span>
├── README.md              </span><span><span class="hljs-comment">--&gt; Visão geral do projeto</span></span><span>
├── DoxygenConfig          </span><span><span class="hljs-comment">--&gt; Arquivo gerado com `doxygen -g`</span></span><span>
├── docs/                  </span><span><span class="hljs-comment">--&gt; Saída gerada pelo Doxygen (HTML)</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1510" data-end="1513">
<h2 data-start="1515" data-end="1563"> Configurações de Pinos (ESP32-C3 2424S012)</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group w-fit _tableWrapper_1rjym_13 flex flex-col-reverse">
Função | Pino GPIO
-- | --
TFT_MOSI | 7
TFT_SCLK | 6
TFT_CS | 10
TFT_DC | 2
TFT_RST | -1 (não usado)
TFT_BL (Backlight) | 3

</div></div>
<hr data-start="1833" data-end="1836">
<h2 data-start="1838" data-end="1869"> Etapas do Desenvolvimento</h2>
<ol data-start="1871" data-end="3138">
<li data-start="1871" data-end="2066">
<p data-start="1874" data-end="1923"><strong data-start="1874" data-end="1923">Teste Inicial com biblioteca Adafruit_GC9A01A</strong></p>
<ul data-start="1927" data-end="2066">
<li data-start="1927" data-end="1991">
<p data-start="1929" data-end="1991">Backlight foi ligado corretamente, mas sem exibição de imagem.</p>
</li>
<li data-start="1995" data-end="2066">
<p data-start="1997" data-end="2066">Solução: correção dos pinos SPI + delay adicional após <code data-start="2052" data-end="2065">tft.begin()</code>.</p>
</li>
</ul>
</li>
<li data-start="2068" data-end="2242">
<p data-start="2071" data-end="2124"><strong data-start="2071" data-end="2124">Validação do display com mensagens de diagnóstico</strong></p>
<ul data-start="2128" data-end="2242">
<li data-start="2128" data-end="2186">
<p data-start="2130" data-end="2186">“GC9A01A OK!” exibido → driver funcionando corretamente.</p>
</li>
<li data-start="2190" data-end="2242">
<p data-start="2192" data-end="2242">Adição de testes de cores e preenchimento da tela.</p>
</li>
</ul>
</li>
<li data-start="2244" data-end="2477">
<p data-start="2247" data-end="2281"><strong data-start="2247" data-end="2281">Conversão de imagem para array</strong></p>
<ul data-start="2285" data-end="2477">
<li data-start="2285" data-end="2366">
<p data-start="2287" data-end="2366">Ferramenta usada: <a data-start="2305" data-end="2366" rel="noopener" target="_new" class="decorated-link" href="https://javl.github.io/image2cpp/">javl.github.io/image2cpp<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="2370" data-end="2413">
<p data-start="2372" data-end="2413">Formato RGB565, imagem de 240x240 pixels.</p>
</li>
<li data-start="2417" data-end="2477">
<p data-start="2419" data-end="2477">A imagem do olho foi gerada com IA e convertida para <code data-start="2472" data-end="2476">.h</code>.</p>
</li>
</ul>
</li>
<li data-start="2479" data-end="2639">
<p data-start="2482" data-end="2524"><strong data-start="2482" data-end="2524">Problema: olho exibido 4 vezes na tela</strong></p>
<ul data-start="2528" data-end="2639">
<li data-start="2528" data-end="2577">
<p data-start="2530" data-end="2577">Causa: resolução da imagem incorreta (120x120).</p>
</li>
<li data-start="2581" data-end="2639">
<p data-start="2583" data-end="2639">Solução: gerar e converter imagem de <strong data-start="2620" data-end="2631">240x240</strong> pixels.</p>
</li>
</ul>
</li>
<li data-start="2641" data-end="2829">
<p data-start="2644" data-end="2689"><strong data-start="2644" data-end="2689">Problema: transição monocromática e lenta</strong></p>
<ul data-start="2693" data-end="2829">
<li data-start="2693" data-end="2748">
<p data-start="2695" data-end="2748">Causa: imagem em escala de cinza e sem animação real.</p>
</li>
<li data-start="2752" data-end="2829">
<p data-start="2754" data-end="2829">Solução: nova imagem colorida com detalhes + melhora do código de exibição.</p>
</li>
</ul>
</li>
<li data-start="2831" data-end="2974">
<p data-start="2834" data-end="2885"><strong data-start="2834" data-end="2885">Erro de compilação: <code data-start="2856" data-end="2867">pushImage</code> não reconhecido</strong></p>
<ul data-start="2889" data-end="2974">
<li data-start="2889" data-end="2974">
<p data-start="2891" data-end="2974">Solução: substituído por <code data-start="2916" data-end="2937">tft.drawRGBBitmap()</code> que é compatível com <code data-start="2959" data-end="2973">Adafruit_GFX</code>.</p>
</li>
</ul>
</li>
<li data-start="2976" data-end="3138">
<p data-start="2979" data-end="3016"><strong data-start="2979" data-end="3016">Imagem fora do centro ou truncada</strong></p>
<ul data-start="3020" data-end="3138">
<li data-start="3020" data-end="3070">
<p data-start="3022" data-end="3070">Causa: offsets incorretos na exibição e rotação.</p>
</li>
<li data-start="3074" data-end="3138">
<p data-start="3076" data-end="3138">Solução: <code data-start="3085" data-end="3101">setRotation(0)</code> e uso de <code data-start="3111" data-end="3137">drawRGBBitmap(0, 0, ...)</code>.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="3140" data-end="3143">
<h2 data-start="3145" data-end="3176"> Código Principal (Resumo)</h2>
<p data-start="3178" data-end="3245">/* Veja o conteúdo completo em <code data-start="3209" data-end="3227">eyeAnimation.ino</code> no repositório */</p>
<pre class="overflow-visible!" data-start="3247" data-end="3826"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cpp"><span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;Adafruit_GFX.h&gt;</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">&lt;Adafruit_GC9A01A.h&gt;</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">include</span></span></span><span> </span><span><span class="hljs-string">"eye.h"</span></span><span>

</span><span><span class="hljs-comment">// Definição dos pinos SPI</span></span><span>
</span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> TFT_MOSI 7
</span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> TFT_SCLK 6
</span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> TFT_CS   10
</span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> TFT_DC   2
</span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> TFT_RST  -1
</span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> TFT_BL   3

</span><span><span class="hljs-function">Adafruit_GC9A01A <span class="hljs-title">tft</span></span></span><span><span class="hljs-params">(TFT_CS, TFT_DC, TFT_MOSI, TFT_SCLK, TFT_RST)</span></span><span>;

</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">setup</span></span><span><span class="hljs-params">()</span></span><span> {
  </span><span><span class="hljs-built_in">pinMode</span></span><span>(TFT_BL, OUTPUT);
  </span><span><span class="hljs-built_in">digitalWrite</span></span><span>(TFT_BL, HIGH);  </span><span><span class="hljs-comment">// Liga o backlight</span></span><span>

  tft.</span><span><span class="hljs-built_in">begin</span></span><span>();
  tft.</span><span><span class="hljs-built_in">setRotation</span></span><span>(</span><span><span class="hljs-number">0</span></span><span>);
  tft.</span><span><span class="hljs-built_in">fillScreen</span></span><span>(GC9A01A_BLACK);

  tft.</span><span><span class="hljs-built_in">drawRGBBitmap</span></span><span>(</span><span><span class="hljs-number">0</span></span><span>, </span><span><span class="hljs-number">0</span></span><span>, eyeImage, </span><span><span class="hljs-number">240</span></span><span>, </span><span><span class="hljs-number">240</span></span><span>);
}

</span><span><span class="hljs-function"><span class="hljs-type">void</span></span></span><span> </span><span><span class="hljs-title">loop</span></span><span><span class="hljs-params">()</span></span><span> {
  </span><span><span class="hljs-comment">// Animações futuras podem ser implementadas aqui</span></span><span>
}
</span></span></code></div></div></pre>
<hr data-start="3828" data-end="3831">
<h2 data-start="3833" data-end="3873"> Doxygen: Como Gerar a Documentação</h2>
<ol data-start="3875" data-end="3909">
<li data-start="3875" data-end="3909">
<p data-start="3878" data-end="3909">Gere o arquivo de configuração:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="3911" data-end="3933"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>doxygen -g
</span></span></code></div></div></pre>
<ol start="2" data-start="3935" data-end="3993">
<li data-start="3935" data-end="3993">
<p data-start="3938" data-end="3993">Edite o arquivo <code data-start="3954" data-end="3964">Doxyfile</code>, especialmente estas linhas:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="3995" data-end="4098"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-attr">INPUT</span></span><span> = eyeAnimation.i</span><span><span class="hljs-literal">no</span></span><span> eye.h
</span><span><span class="hljs-attr">OUTPUT_DIRECTORY</span></span><span> = docs
</span><span><span class="hljs-attr">GENERATE_LATEX</span></span><span> = </span><span><span class="hljs-literal">NO</span></span><span>
</span><span><span class="hljs-attr">EXTRACT_ALL</span></span><span> = </span><span><span class="hljs-literal">YES</span></span><span>
</span></span></code></div></div></pre>
<ol start="3" data-start="4100" data-end="4111">
<li data-start="4100" data-end="4111">
<p data-start="4103" data-end="4111">Execute:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="4113" data-end="4141"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>doxygen Doxyfile
</span></span></code></div></div></pre>
<ol start="4" data-start="4143" data-end="4190">
<li data-start="4143" data-end="4190">
<p data-start="4146" data-end="4190">Acesse o conteúdo em <code data-start="4167" data-end="4190">/docs/html/index.html</code></p>
</li>
</ol>
<hr data-start="4192" data-end="4195">
<h2 data-start="4197" data-end="4228"> Referências e Links Úteis</h2>
<ul data-start="4230" data-end="4830">
<li data-start="4230" data-end="4335">
<p data-start="4232" data-end="4335"><a data-start="4232" data-end="4335" rel="noopener" target="_new" class="decorated-link" href="https://www.reddit.com/r/esp32/comments/1fgsdmg/what_board_is_this/">Placa ESP32-C3 2424S012 – Reddit<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="4336" data-end="4501">
<p data-start="4338" data-end="4501"><a data-start="4338" data-end="4501" rel="noopener" target="_new" class="decorated-link" href="https://forum.lvgl.io/t/implement-squareline-lvgl-project-to-esp32-2424s012-module-ga9a01-cst816d-drivers/13150/10">Discussão sobre GC9A01 e CST816D – LVGL Forum<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="4502" data-end="4598">
<p data-start="4504" data-end="4598"><a data-start="4504" data-end="4598" rel="noopener" target="_new" class="decorated-link" href="https://ae01.alicdn.com/kf/S9b43fd9f43d846b7b1f23d677f28f1432.jpg">Pinagem da placa ESP32-C3<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="4599" data-end="4680">
<p data-start="4601" data-end="4680"><a data-start="4601" data-end="4680" rel="noopener" target="_new" class="decorated-link" href="https://javl.github.io/image2cpp/">image2cpp - conversor de imagem para array<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="4681" data-end="4755">
<p data-start="4683" data-end="4755"><a data-start="4683" data-end="4755" rel="noopener" target="_new" class="decorated-link" href="https://github.com/adafruit/Adafruit_GC9A01A">Adafruit GC9A01A Library<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="4756" data-end="4830">
<p data-start="4758" data-end="4830"><a data-start="4758" data-end="4830" rel="noopener" target="_new" class="decorated-link" href="https://github.com/adafruit/Adafruit-GFX-Library">Adafruit GFX Library<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<hr data-start="4832" data-end="4835">
<h2 data-start="4837" data-end="4870"> Possíveis Melhorias Futuras</h2>
<ul data-start="4872" data-end="5042">
<li data-start="4872" data-end="4899">
<p data-start="4874" data-end="4899">Animação de olho piscando</p>
</li>
<li data-start="4900" data-end="4935">
<p data-start="4902" data-end="4935">Movimento realista com suavização</p>
</li>
<li data-start="4936" data-end="4985">
<p data-start="4938" data-end="4985">Transições entre imagens via SPIFFS ou LittleFS</p>
</li>
<li data-start="4986" data-end="5042">
<p data-start="4988" data-end="5042">Criação de interface de controle por Wi-Fi (WebServer)</p></li></ul><!--EndFragment-->
</body>
</html> Projeto: Exibição de Olho Animado no Display GC9A01A com ESP32-C3 (Placa 2424S012)

Este projeto demonstra como configurar, testar e exibir uma imagem (um olho digital) de forma realista e centralizada em um display GC9A01A 240x240 utilizando a placa ESP32-C3-MINI-1U (modelo 2424S012), via SPI. O projeto foi criado com fins educacionais e experimentais, explorando o uso de imagens em arrays e animação gráfica básica.

 Hardware Utilizado

 ESP32-C3 (placa 2424S012)

 Display GC9A01A circular (240x240)

 Backlight controlado pelo pino GPIO 3

 Conexão via SPI (Software SPI)

Estrutura do Projeto
eye-display-esp32c3-gc9a01a/
├── eyeAnimation.ino       --> Código principal do projeto
├── eye.h                  --> Bitmap do olho convertido para array RGB565
├── README.md              --> Visão geral do projeto
├── DoxygenConfig          --> Arquivo gerado com `doxygen -g`
├── docs/                  --> Saída gerada pelo Doxygen (HTML)

 Configurações de Pinos (ESP32-C3 2424S012)
Função	Pino GPIO
TFT_MOSI	7
TFT_SCLK	6
TFT_CS	10
TFT_DC	2
TFT_RST	-1 (não usado)
TFT_BL (Backlight)	3
 Etapas do Desenvolvimento

Teste Inicial com biblioteca Adafruit_GC9A01A

Backlight foi ligado corretamente, mas sem exibição de imagem.

Solução: correção dos pinos SPI + delay adicional após tft.begin().

Validação do display com mensagens de diagnóstico

“GC9A01A OK!” exibido → driver funcionando corretamente.

Adição de testes de cores e preenchimento da tela.

Conversão de imagem para array

Ferramenta usada: [javl.github.io/image2cpp](https://javl.github.io/image2cpp/)

Formato RGB565, imagem de 240x240 pixels.

A imagem do olho foi gerada com IA e convertida para .h.

Problema: olho exibido 4 vezes na tela

Causa: resolução da imagem incorreta (120x120).

Solução: gerar e converter imagem de 240x240 pixels.

Problema: transição monocromática e lenta

Causa: imagem em escala de cinza e sem animação real.

Solução: nova imagem colorida com detalhes + melhora do código de exibição.

Erro de compilação: pushImage não reconhecido

Solução: substituído por tft.drawRGBBitmap() que é compatível com Adafruit_GFX.

Imagem fora do centro ou truncada

Causa: offsets incorretos na exibição e rotação.

Solução: setRotation(0) e uso de drawRGBBitmap(0, 0, ...).

Código Principal (Resumo)

/* Veja o conteúdo completo em eyeAnimation.ino no repositório */

#include <Adafruit_GFX.h>
#include <Adafruit_GC9A01A.h>
#include "eye.h"

// Definição dos pinos SPI
#define TFT_MOSI 7
#define TFT_SCLK 6
#define TFT_CS   10
#define TFT_DC   2
#define TFT_RST  -1
#define TFT_BL   3

Adafruit_GC9A01A tft(TFT_CS, TFT_DC, TFT_MOSI, TFT_SCLK, TFT_RST);

void setup() {
  pinMode(TFT_BL, OUTPUT);
  digitalWrite(TFT_BL, HIGH);  // Liga o backlight

  tft.begin();
  tft.setRotation(0);
  tft.fillScreen(GC9A01A_BLACK);

  tft.drawRGBBitmap(0, 0, eyeImage, 240, 240);
}

void loop() {
  // Animações futuras podem ser implementadas aqui
}

 Doxygen: Como Gerar a Documentação

Gere o arquivo de configuração:

doxygen -g


Edite o arquivo Doxyfile, especialmente estas linhas:

INPUT = eyeAnimation.ino eye.h
OUTPUT_DIRECTORY = docs
GENERATE_LATEX = NO
EXTRACT_ALL = YES


Execute:

doxygen Doxyfile


Acesse o conteúdo em /docs/html/index.html

 Referências e Links Úteis

[Placa ESP32-C3 2424S012 – Reddit](https://www.reddit.com/r/esp32/comments/1fgsdmg/what_board_is_this/)

[Discussão sobre GC9A01 e CST816D – LVGL Forum](https://forum.lvgl.io/t/implement-squareline-lvgl-project-to-esp32-2424s012-module-ga9a01-cst816d-drivers/13150/10)

[Pinagem da placa ESP32-C3](https://ae01.alicdn.com/kf/S9b43fd9f43d846b7b1f23d677f28f1432.jpg)

[image2cpp - conversor de imagem para array](https://javl.github.io/image2cpp/)

[Adafruit GC9A01A Library](https://github.com/adafruit/Adafruit_GC9A01A)

[Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)

 Possíveis Melhorias Futuras

Animação de olho piscando

Movimento realista com suavização

Transições entre imagens via SPIFFS ou LittleFS

Criação de interface de controle por Wi-Fi (WebServer)