<div class="division sect2">
<div class="header"><h2 class="sect2 title"><span class="title"><span class="label"></span>Bloco de comentário de struct</span></h2></div>
<div class=" block example block-first block-indent">
<div class="block block-first title title-formal"><span class="title"><span class="label"><span style="font-style: italic; "></span> </span>Bloco de comentário de struct</span></div>
<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * Endereco:
 * @xLgr: Rua do endereço
 * @nro: Número do endereço na rua
 * @Cpl: Complemento do endereço
 * @xBairro: Bairro do endereço
 * @municipio: Município do endereço
 * @CEP: CEP do endereço
 * @fone: O telefone é usado em algumas tags, juntamente com o endereço
 * @Municipio: ponteiro para struct #municipio_s
 *
 * Endereço
 */
struct endereco_s{
	const char *xLgr;
	const char* nro;
	const char *Cpl;
	const char *xBairro;
	uint32_t CEP;
	uint64_t fone;
	Municipio *municipio;
} ;
</pre></div>
        </div>
</div>
<p class="para block">Use <span class="code" dir="ltr">/*&lt; private &gt;*/</span> antes dos campos da struct privada que você deseja esconder. Use <span class="code" dir="ltr">/*&lt; public &gt;*/</span> para o comportamento inverso.</p>
<p class="para block">Se o primeiro campo for “g_iface”, “parent_instance” ou “parent_class”, ele será automaticamente considerado como privado e não precisará ser mencionado no bloco de comentário.</p>
<p class="para block">Blocos de comentário de struct também podem ser usados para GObjects e GObjectClasses. É normalmente uma boa ideia adicionar um bloco de comentário para uma classe, se ela possui vmethods (pois assim é como elas podem ser documentadas). Para o próprio GOBject pode-se usar os documentos de seção relacionados, tendo um bloco separado para a instância do struct seria útil se a instância possui campos públicos. Uma desvantagem aqui é que isso cria duas entradas no índice do mesmo nome (a estrutura e a seção).</p>
</div>