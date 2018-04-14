<div class="division sect1">
<a name="documenting_sections"><!--documenting_sections--></a><div class="header"><h1 class="sect1 title"><span class="title">Documentando seções</span></h1></div>

<p class="para block block-first">Cada seção da documentação contém informações sobre uma classe ou um módulo. Para introduzir o componente, pode-se escrever um bloco de seção. A descrição curta também é usada dentro da tabela de conteúdo (sumário). Todos os @fields são opcionais.</p>
<p class="para block">
        </p><div class=" block example block-first block-indent">
<div class="block block-first title title-formal"><span class="title"><span class="label"><span style="font-style: italic; ">Example 3-4</span> </span>Bloco de comentário de sessão</span></div>
<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * SECTION:meepapp
 * @short_description: A classe do aplicativo
 * @title: Aplicativo Meep
 * @section_id:
 * @see_also: #MeepSettings
 * @stability: Estável
 * @include: meep/app.h
 * @image: aplicativo.png
 *
 * A classe do aplicativo cuida de ...
 */
</pre></div>
        </div>
</div>
      <p></p>
<div class="block list variablelist"><dl class="variablelist">
<dt class="term dt-first">SECTION:&lt;nome&gt;</dt>
<dd>
            <p class="para block block-first">O nome vincula a documentação da seção à respectiva parte do arquivo <span class="filename" dir="ltr">&lt;pacote&gt;-sections.txt</span>. O nome informado aqui deve corresponder à tag &lt;FILE&gt; no arquivo <span class="filename" dir="ltr">&lt;pacote&gt;-sections.txt</span>.</p>
          </dd>
<dt class="term">@short_description</dt>
<dd>
            <p class="para block block-first">Uma descrição de uma linha da sessão,que mais tarde aparecerá após os links no TOC (sumário) no topo da página da sessão.</p>
          </dd>
<dt class="term">@title</dt>
<dd>
            <p class="para block block-first">O padrão para título de seção é &lt;nome&gt; da declaração da SECTION. Ele pode ser sobrescrito com o campo @title.</p>
          </dd>
<dt class="term">@section_id</dt>
<dd>
            <p class="para block block-first">Sobrescreve o uso do título como um identificador de seção. Para GObjects, o &lt;title&gt; é usado como um section_id e para outras seções ele é &lt;MÓDULO&gt;-&lt;title&gt;.</p>
          </dd>
<dt class="term">@see_also</dt>
<dd>
            <p class="para block block-first">Uma lista de símbolos que estão relacionados a esta sessão.</p>
          </dd>
<dt class="term">@stability</dt>
<dd>
            <p class="para block block-first">Uma descrição informal do nível de estabilidade que esta API tem. Nós recomendamos o uso de um desses termos: </p><div class="block list itemizedlist"><ul class="itemizedlist">
<li class="li-first">
                  <span class="para">Estável - A intenção de uma interface estável é permitir terceiros arbitrários desenvolverem aplicativos para essas interfaces, lançá-los e ter a confiança de que eles vão funcionar em todos os lançamentos menores do produto (após aquele no qual a interface foi introduzida e naquele mesmo lançamento maior). Atém mesmo em um lançamento maior, espera-se que alterações incompatíveis sejam raras e que tenham fortes justificativas.</span>
                </li>
<li>
                  <span class="para">Instável - Interfaces instáveis são experimentais ou transicionais. Elas são normalmente usadas para dar a desenvolvedores externos um acesso prévio a nova tecnologia ou em rápida alteração, ou para fornecer uma solução interina para um problema que uma solução mais genérica foi antecipada. Nenhuma responsabilidade é assumida pela compatbilidade dos binários ou dos fontes de uma versão menor para a próxima.</span>
                </li>
<li>
                  <span class="para">Privado - Uma interface que pode ser usada dentro da própria pilha do GNOME, mas que não está documentada para usuários finais. Tais funções deveriam ser usadas nas formas especificadas e documentadas.</span>
                </li>
<li>
                  <span class="para">Interna - Uma interface que é interna a um módulo e não requer documentação para o usuário final. Funções que não estão documentadas são presumidas como sendo “Interna”.</span>
                </li>
</ul></div><p></p>
          </dd>
<dt class="term">@include</dt>
<dd>
            <p class="para block block-first">Os arquivos <span class="literal" dir="ltr">#include</span> a ser mostrado na sinopse da seção (uma lista separada por vírgulas), sobrescrevendo o valor global do <a class="link" href="metafiles_sections.html.pt_BR" title="Editando o arquivo de seção">arquivo de seção</a> ou linha de comando. Este item é opcional.</p>
          </dd>
<dt class="term">@image</dt>
<dd>
            <p class="para block block-first">A imagem a ser exibida no topo da página de referência desta seção. Isso frequentemente será um tipo de diagrama para ilustrar a aparência visual de uma classe ou uma diagrama de suas relações a outras classes. Este item é opcional.</p>
          </dd>
</dl></div>
<div class="admonition block tip block-indent"><div class="tip-inner">
        <p class="para block block-first">Para evitar recompilação desnecessária após alterações de documentação inseridas nas documentações de seção no fonte em C onde possível.</p>
      </div></div>
</div>

