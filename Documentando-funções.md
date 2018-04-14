<div class="division sect2">
<div class="header"><h2 class="sect2 title"><span class="title"><span class="label"></span>Bloco de comentário de função</span></h2></div>
<p class="para block block-first">Por favor, lembre-se de: </p><div class="block list itemizedlist"><ul class="itemizedlist">
<li class="li-first">
              <span class="para">Documente se objetos, listas, strings, etc. retornados devem ser não usados/não referenciados/liberada.</span>
            </li>
<li>
              <span class="para">Documente se parâmetros pode ser NULL e o que acontece se eles o forem.</span>
            </li>
<li>
              <span class="para">Mencione pré-condições e pós-condições interessantes onde for apropriado.</span>
            </li>
</ul></div><p></p>
<p class="para block">Gtk-doc presume que todos os símbolos (macros, funções) começando com “_” são privadas. Elas são tratadas como funções estáticas.</p>
<div class=" block example block-indent">
<div class="block block-first title title-formal"><span class="title"><span class="label"><span style="font-style: italic; "></span> </span>Bloco de comentário de função</span></div>
<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * nome_da_função: SetLgr();
 * @end*:  Ponteiro para o Endereco que contem os dados
 * @xlgr:  Ponteiro de string do logradouro
 * @...: uma lista de bars terminada em %NULL
 *
 * A descrição da função vai aqui. Você pode usar @par1 para se referir a parâmetros
 * de forma que eles ficam em destaque na saída. Você também pode usar %constant
 * para constantes, nome_da_função2() para funções e #GtkWidget para links para
 * outras declarações (que pode ser documentada em outro lugar).
 *
 * Returns: Retorna 0 se tudo certo, do contrário retorna numero do erro (negativo).
 *
 * Since: 2.2
 * Deprecated: 2.18: Use outra_função() em seu lugar.
 */
</pre></div>
        </div>
</div>
<div class="block list variablelist">
<div class="block block-first title title-formal"><span class="title"><span class="label"></span>Tags de função</span></div>
<dl class="variablelist">
<dt class="term dt-first">Returns:</dt>
<dd>
              <p class="para block block-first">Parágrafo descrevendo o resultado retornado.</p>
            </dd>
<dt class="term">@...:</dt>
<dd>
              <p class="para block block-first">No caso da função possuir argumentos variados, você deveria usar esta tag (@Varargs: também funciona por motivos de histórico).</p>
            </dd>
</dl>
</div>
</div>