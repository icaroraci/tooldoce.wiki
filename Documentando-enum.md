<div class="division sect2">
<div class="header"><h2 class="sect2 title"><span class="title"><span class="label"></span>Bloco de comentário de enum</span></h2></div>
<div class=" block example block-first block-indent">
<div class="block block-first title title-formal"><span class="title"><span class="label"><span style="font-style: italic; ">Example 3-11</span> </span>Bloco de comentário de enum</span></div>
<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * Alguma coisa:
 * @ALGUMACOISA_FOO: alguma coisa foo
 * @ALGUMCAOISA_BAR: alguma coisa bar
 *
 * Valores de enum usados para a coisa, para especificar a coisa.
 */
typedef enum {
  ALGUMACOISA_FOO,
  ALGUMACOISA_BAR,
  /*&lt; private &gt;*/
  ALGUMACOISA_CONTAGEM
} Alguma coisa;
</pre></div>
        </div>
</div>
<p class="para block">Use <span class="code" dir="ltr">/*&lt; private &gt;*/</span> antes de valores privados de enum que você deseja ocultar. Use <span class="code" dir="ltr">/*&lt; public &gt;*/</span> para o comportamento inverso.</p>
</div>