## Que ferramenta usaremos:
GTK-Doc é usado para documentar código C. Ele é tipicamente usado para documentar a API pública das bibliotecas, como as bibliotecas do GTK+ e do GNOME. Mas ele também pode ser usado para documentar código de aplicativos.

## Como ela funciona:
O GTK-Doc funciona usando a documentação de funções colocadas dentro dos arquivos fonte em blocos de comentários especialmente formatados.

## Onde escrever:
 O autor preenche os arquivos fonte com a documentação para cada função, macro, union, struct etc. 

## Como preencher o fonte:
Um comentário multilinha que começa com um “*” adicional marca um bloco de documentação que será processado pelas ferramentas do GTK-Doc. 

<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * identificador:
 * documentação ...
 */
</pre></div>
        </div>

O “identificador” é uma linha com o nome do item ao qual o comentário está relacionado. A sintaxe difere um pouco dependendo do item.

O bloco “documentação” também é diferente para cada tipo de símbolo. Tipos de símbolos que levam parâmetros, como funções e macros, têm a descrição de parâmetro começando com uma linha vazia (apenas com um “*”). Posteriormente, segue com a descrição detalhada. Todas as linhas (fora das listagens do programa e seções CDATA) contendo apenas um “ *” (espaço em branco e asterisco) são convertidas para quebras de parágrafos. Se você não quiser uma quebra de parágrafo, altere isso para “ * “ (espaço, asterisco, espaço e espaço). Isso é útil em textos pré-formatados (listagens de código).


### Ao documentar um código, descreva dois aspectos: 
* O que é: 
  * O nome de uma classe ou função pode, em alguns casos, levar a um entendimento equivocado pessoas com experiências diferentes.
* O que isso faz: 
  * Fale sobre usos comuns. Coloque em relação com a outra API.


<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">
* Use function() para referir às funções ou macros que levam argumentos.
* Use @param para se referir a parâmetros. Também, use isso ao se referir a parâmetros de outras funções,relacionadas àquele sendo descrito.
* Use %constant para se referir a uma constante, ex.: %G_TRAVERSE_LEAFS.
* Use #symbol para se referir a outros tipos de símbolos, ex.: structs, enums e macros que não levam argumentos.
* Use #Struct.field para se referir a um campo dentro de uma estrutura.
</pre></div>
        </div>        


## Estilo MarkDown:
<div class="example-inner">
          <div dir="ltr" class=" block programlisting block-indent block-first"><pre class="programlisting">/**
 * identificador:
 *
 * parágrafo de documentação ...
 *
 * # Subtítulo #
 *
 * ## Segundo subtítulo
 *
 * # Subtítulo com um link âncora # {#titulo-dois}
 *
 * mais documentação:
 *
 * - item 1 da lista
 *
 *   Parágrafo dentro de um item de lista.
 *
 * - item 2 da lista
 *
 * 1. item numerado da lista
 *
 * 2. outro item numerado da lista
 *
 * Outro parágrafo. [Um link para o site do GNOME](http://www.gnome.org/)
 *
 * ![uma imagem embutida](plot-result.png)
 *
 * [Um link para um título acima][titulo-dois]
 *
 * Um exemplo em linguagem C:
 * |[&lt;!-- language="C" --&gt;
 * GtkWidget *label = gtk_label_new ("Esplêndido!");
 * ]|
 */
</pre></div>
        </div>



