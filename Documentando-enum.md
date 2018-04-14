<div class="division sect2">
<div class="header"><h2 class="sect2 title"><span class="title"><span class="label"></span>Bloco de comentário de enum</span></h2></div>
<div class=" block example block-first block-indent">
<div class="block block-first title title-formal"><span class="title"><span class="label"><span style="font-style: italic; ">Example 3-11</span> </span>Bloco de comentário de enum</span></div>
<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * DOCUMENTO_MODELO_E:
 * @MODELO_NFE: NF-e emitida em substituição ao modelo 1 ou 1A;
 * @MODELO_NFCE: NFC-e, utilizada nas operações de venda no varejo
 *
 * Código do Modelo do Documento Fiscal.
 */
enum DOCUMENTO_MODELO_E {
	MODELO_NFE = 55,
	MODELO_NFCE = 65
};
</pre></div>
        </div>
</div>
<p class="para block">Use <span class="code" dir="ltr">/*&lt; private &gt;*/</span> antes de valores privados de enum que você deseja ocultar. Use <span class="code" dir="ltr">/*&lt; public &gt;*/</span> para o comportamento inverso.</p>
</div>