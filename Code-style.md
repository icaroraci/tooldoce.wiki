EM CONSTRUÇÃO
***


Como escrever código para este projeto
================

## Índice
- [variáveis](#variáveis)
  - [variáveis locais](#variáveis-locais)
  - [variáveis globais](#variáveis-globais)
- [`#define`](#define)
  - [Como declarar](#define)
  - [define sentinelas](#define-sentinelas)
  - [define códigos erro](#define-código-erro)
- [`struct`](#struct)
  - [como declarar](#como-declarar-1)
  - [funções da struct](#funções-da-struct)
- [`union`](#union)
  - [Como declarar](#union)
  - [identificando tipo](#identificando-tipo)
- [`enum`](#enum)
- [functions](#functions)
  - [Gets e Sets](#gets-e-sets)
  - [News e Dels](#news-e-dels)
- [Estruturas de decisão](#estruturas-decisão)
  - [`if`](#if)
    - [`if-else`](#if-else)
  - [`switch case`](#switch-case)
  - [ternario `?`](#ternário)

- [Estruturas de repetição](#estruturas-repetição)
  - [for](#for)
  - [while](#while)
  - [do while](#do-while)
- [como documentar](#como-documentar)

***

## variáveis
### variáveis locais
* Como declarar variáveis:
  * Variáveis locais com nome em letras minúsculas;
  * Uma variável por linha;
    * Isso também se aplica para campos de `struct` e `enum`
  * Declarar a variável o mais próximo possível do seu uso.
* Cada declaração deve ter apenas uma variável declarada nela.

**Desejado:**
```c
int x;
int t;
```
**Indesejado:**
```c
int x, y;
```
### variáveis globais
* Como declarar variáveis globais:
  * Declare-a fora do escopo de qualquer função;
  * **Funções com variáveis locais com mesmo nome de variáveis globais, dará preferência a variáveis locais;**
  * Ao declarar uma função global, documente-a de forma adequada;
  * Use o sufixo _g.
* Evite ao máximo adicionar variáveis globais ao projeto.

**Desejado:**
```c
int global_g;
int main(){
...
}
```

**Indesejado:**

```c
int global;
int main(){
...
}
```

[&#8593; Índice](#Índice)

## `#define`
### Como declarar
**`#define` é uma diretiva de pré-processador que gera uma constante**
* Como declarar `#define`:
  * Use sempre letras maiúsculas;
  * Sua sintaxe é: `#define <CONSTANTE_NOME> <valor>`;
  * A declaração deve ser feita no início do programa;
  * `#define` não precisa de ponto e vírgula.
* `#define` para funções `inline` são bem vindas.

**Indesejado:**
```c
#define pi 3.14
#define PI 3.14;
```

**Desejado:**
```C
#define PI 3.14
```
### `#define` código erro
* Códigos de erro tem o prefixo `E_`:

**Exemplo códigos de erro:**

```C
#define E_ISNULL -1
#define E_MALLOC -101
#define E_REALLOC -102
#define E_CALLOC -103
#define E_FREE -104
```
### `#define` sentinelas
* Como declarar sentinelas no headers:
  * Nome em letras maiúsculas;
  * prefixo `INCLUIDO_` + NOME DO HEADER + sufixo `_H` .

**Exemplo de sentinela:**
```C
#ifndef INCLUIDO_ERROS_H
#define INCLUIDO_ERROS_H
```

[&#8593; Índice](#Índice)

## `struct`
### Este software da uma atenção especial as `struct` devido a sua importância.
### como declarar
* Como declarar uma `struct`:
  * Nome com letras minúsculas;
    * Campos com nomes de `<tag>` devem ficar idênticos ao do Manual do Contribuinte (Quando aplicável);
  * Nome com sufixo `_s`;
  * Declaração sem `typedef`;
  * Campos com nomes idênticos ao do Manual do Contribuinte (Quando aplicável);
  * A grande maioria são do `tipo opaco`;
  * Um campo para cada linha;
  * Quando se faz necessário o uso do `typedef`, perdesse o sufixo `_s` e a primeira letra do nome é maiúscula.

**Desejado:**
```C
struct endereco_s{
	const char *xLgr;
	const char* nro;
	const char *Cpl;
	const char *xBairro;
	uint32_t CEP;
	uint64_t fone;
	Municipio *municipio;
};
```

**Indesejado:**
```C
struct Endereco_s{
	const char *xLgr;
	const char* nro;
	const char *Cpl;
	const char *xBairro;
	uint32_t CEP;
	uint64_t fone;
	Municipio *municipio;
};
```
```C
struct endereco{
	const char *xLgr;
	const char* nro;
	const char *Cpl;
	const char *xBairro;
	uint32_t CEP;
	uint64_t fone;
	Municipio *municipio;
};
```

### funções da `struct`
* Funções são sempre `UpperCamelCase`;
* Funções com o modificador de escopo`static` são prefixada com `_lowUpperCas`.

**Desejado:**
```c
Endereco * NewEndereco();
static void _delPais(Pais* t);
```

[&#8593; Índice](#Índice)

## `union`
### Como declarar
* Como declarar um `union`:
  * Nome com letras minúsculas;
    * Campos com nomes de `<tag>` devem ficar idênticos ao do Manual do Contribuinte (Quando aplicável);
  * Nome com sufixo `_u`;
  * Declaração sem `typedef`;
  * A grande maioria são do `tipo opaco`;
  * Um campo para cada linha;
  * Quando se faz necessário o uso do `typedef`, perdesse o sufixo `_u` e a primeira letra do nome é maiúscula.
* Campos com nomes de <tag> idênticos ao do Manual do Contribuinte (Quando aplicável);

**Desejado:**
```C
union NFref_u{
	struct refNFe_s refNFe;
	struct refNF_s refNF;
	struct refNFP_s refNFP;
	struct refCTe_s refCTe;
	struct refECF_s refECF;
};
```
## identificando tipo
### usamos [enum](#enum) para identificar os tipos

**Exemplo**
```C
union NFref_u{
	struct refNFe_s refNFe;
	struct refNF_s refNF;
	struct refNFP_s refNFP;
	struct refCTe_s refCTe;
	struct refECF_s refECF;
};

enum TIPO_NOTA_E {
    NOTA_NFE = 0,
    NOTA_NF  = 2,
    NOTA_NFP = 3,
    NOTA_CTE = 4,
    NOTA_ECF = 9
};
struct nota_s{
    union NFref_u nota;
    enum TIPO_NOTA_E tipo;
};    

```
[&#8593; Índice](#Índice)

## `enum`
[&#8593; Índice](#Índice)

## functions
### Gets e Sets
### News e Dels
[&#8593; Índice](#Índice)

## estruturas decisão

### `if`
### `if-else`
### `switch case`
### ternário `?`
[&#8593; Índice](#Índice)

## estruturas repetição

### `for`
### `while`
### `do while`

[&#8593; Índice](#Índice)

## como documentar
[&#8593; Índice](#Índice)
