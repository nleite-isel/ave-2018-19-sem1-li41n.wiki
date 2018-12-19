Sumários

Semana 1 - Aulas 1 e 2 - 10/Set/2018
====================================
- Apresentação da disciplina
- Regras de Avaliação
- Bibliografia recomendada
- Página do Moodle

- Arquitetura da Common Language Infrastructure (CLI)
  . Código _managed_ vs. código _unmanaged_
  . Metadata
  . Ambiente virtual de execução
  . Representação intermédia
  . Sistema de tipos comum
- Requisitos das plataformas de desenvolvimento e execução modernas
  . Portabilidade
  . Interoperabilidade entre linguagens
  . Serviços (_Garbage collection_, Serialização, segurança)
  . Funcionalidade (bibliotecas)
- Evolução histórica e comparação com a plataforma Java
- _Assembly_ como unidade de distribuição; constituição dum _assembly_ e seu processamento 
- Metadata; namespace `System.Reflection`
- Constituição das tabelas de metadata; três tipos de tabelas: _definition_, _reference_, e _manifest tables_
- Exemplo: classes `Point` e `TestPoint`; ferramentas de compilação; visualização da metadata usando a ferramenta `ildasm`

Leitura:

Essential .NET: Cap. 4
CLR via C#: Caps. 1 e 2

Semana 1 - Aula 3 - 11/Set/2018
====================================

- Assemblies, manifestos e Módulos
- Processamento de CIL (Common Intermediate Language)
  - Arquitetura (concetual) baseada em stack
  - Estado de execução
    - argumentos (tabela Args) e variáveis locais (tabela Locs)
    - stack de avaliação
    Ex: efetuar as operações 10+20-5 em CIL
- Análise do CIL presente em assemblies e módulos usando a ferramenta ILDASM

Leitura:

Essential .NET: Cap. 4 (metadata)
CLR via C#: Caps. 1 e 2

**Exercícios**
- Resolver Exercícios 1 e 2 (ver Wiki)

Semana 2 - Aulas 4 e 5 - 17/Set/2018
====================================

- Estudo de construções básicas da linguagem IL (programas `Branches.il`, `Loops.il`, `Methods.il`)
- Interoperabilidade entre linguagens; exemplo envolvendo as linguagens C++/CLI, C# e VB.Net
  - importância da representação intermédia, metadata, CTS (Common Type System) e dos compiladores .Net
- _Safe code_, _Verifier_ e ferramenta `PEVerify.exe`
  - Alteração de código CIL de assembly adicionando um inteiro ao stack de modo a que o stack fique inválido; assemblagem de ficheiros CIL usando `ilasm`
- Loader (slide 37 de `ave-01-CLI.pdf`)
- Compilação _Just-In-Time_ (slide 32 de `ave-01-CLI.pdf`)

Leitura:
    
Essential .NET: Cap. 4 (metadata)
CLR via C#: Caps. 1 e 2

Semana 2 - Aula 6 - 18/Set/2018
====================================

- Modelos _unmanaged_ vs._managed_
  - Cenário 1: usando bibliotecas de ligação estáticas (lib) em C++
  - Cenário 2: usando bibliotecas de ligação dinâmica (dll) em C++
  - Cenário 3: modelo _managed_ em C#
  - Discussão dos problemas de compatibilidade binária existente nos Cenários 1 e 2
- Introdução ao estudo do _Common Type System_ (CTS)
  - Distinção entre tipos valor vs, tipos referência e valor vs. instância
- **T.P.C.** - Resolver exercícios 1 a 4 no Wiki **Exercícios**

Leitura:

Essential .NET: Cap. 4 (metadata), sec. 4.1 Programming with Type
CLR via C#: Caps. 1 e 2

Semana 3 - Aulas 7 e 8 - 24/Set/2018
====================================

- Esclarecimento de dúvidas relativas à diretiva IL `.maxstack`
  - URL: [why-is-the-maxstack-directive-optional-in-msil-code](https://stackoverflow.com/questions/9846022/why-is-the-maxstack-directive-optional-in-msil-code)
- Continuação do estudo do _Common Type System_ (CTS)
  - manipulação de tipos referência e tipos valor
  - _Layout_ de um objecto, detalhe do cabeçalho e estrutura com informação do tipo (RTTI - _Runtime Type Information_) - ver slides 10 e 11 de `sessao_-_CTS1.pdf`
  - Coerção de tipos dinâmica, _down-casting_ e _side-casting_
  - Operadores `isinst` e `castclass`

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type

Semana 3 - Aula 9 - 25/Set/2018
====================================

- Continuação do estudo do _Common Type System_ (CTS)
  - `Object::GetType`, `typeof`, `System.Type` e `RuntimeTypeHandle`
  - Métodos `Assembly::LoadFrom`, `Assembly::Load` e `GetTypes`; _probing_; _Global Assembly Cache_
  - Métodos `IsSubclassOf` e `IsAssignableFrom`
  - Classe `Activator`
  - **T.P.C.** - Resolver exercício 5 no Wiki **Exercícios**

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods
- CLR Via C#, Ch. 23 - _Assembly Loading_
- [Best Practices for Assembly Loading](https://docs.microsoft.com/en-us/dotnet/framework/deployment/best-practices-for-assembly-loading) 

Semana 4 - Aulas 10 e 11 - 1/Out/2018
====================================

- Propriedades _parameter less_, automáticas (C# 3.0) e _indexers_ (_parameter full_); análise do CIL gerado
- _Reflection Object Model_
- `Type::GetMembers`, `MemberInfo` e `BindingFlags`
- `PropertyInfo`, `FieldInfo`, `MethodInfo` e `ConstructorInfo`
- Definição de evento e _delegate_; registo de métodos em eventos; reflexão sobre eventos usando o tipo `EventInfo`
- _Custom Attributes_; 
  - Papel dos _custom attributes_ como forma de expressão de intenções
  - Definição de novos atributos:
    - Parâmetros de atributos com e sem nome
    - Persistência dos _custom attributes_ na metadata
  - `AttributeUsageAttribute` => restrição sobre o `target` e `AllowMultiple`
  - Comparação entre _custom attibutes_ e anotações Java
  - Inspeção de _custom attributes_ em tempo de execução
  - `IsDefined()`, `GetCustomAttribute()` e `GetCustomAttributes()`

Leitura:

- Essential .NET: Sec. 4.1 Programming with Type, 4.2 Programming Metadata, 4.3 Special Methods, 4.4 Metadata Extensibility


Semana 4 - Aula 12 - 2/Out/2018
====================================

- Conclusão do estudo de _Custom Attributes_
- Campos `readonly` e `const`
- `struct` `enum`
- **T.P.C.** - Resolver exercício 6 no Wiki **Exercícios**

Leitura:

- Essential .NET: Secs. 3.1 Type Fundamentals, 4.4 Metadata Extensibility, 5.1 Objects and Values, 5.2 Vars, Args and Fields

Semana 5 - Aulas 13 e 14 - 8/Out/2018
====================================

- `struct` `enum` (conclusão)
- `initobj` e `newobj`
- Passagem de parâmetros por referência `ref` e `out`
  - Exemplo de método que realiza a troca de duas _strings_
  - Detalhe das operações `ldind.ref` e `stind.ref`
- _box_ e _unbox_ (introdução)

Leitura:

- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.4 Boxing


Semana 5 - Aula 15 - 9/Out/2018
====================================

- _box_ e _unbox_
  - Exemplo com tipo valor implementando métodos de instância
  - Inexistência de compatibilidade binária entre dois tipos valor definidos pelo utilizador (`struct`)
  - Detalhe das operações `box` e `unbox.any`
  - Exemplo de como afetar versão _boxed_ localizada no _heap_ usando método de interface
- **T.P.C.** - Resolver exercício 7 no Wiki **Exercícios**

Leitura:

- Essential .NET: Secs. 3.1 Type Fundamentals, 5.1 Objects and Values, 5.2 Vars, Args and Fields, 5.4 Boxing

Semana 6 - Aulas 16 e 17 - 15/Out/2018
====================================

- Aula Prática: Esclarecimento de dúvidas do 1.º Trabalho

Semana 6 - Aula 18 - 16/Out/2018
====================================

- `Equals` vs `ReferenceEquals`
  Análise de diferentes formas de implementar o método `Equals` e seus problemas na presença de classes derivadas.
- **T.P.C.** - Resolver exercício 8 no Wiki **Exercícios**

Leitura:

- Essential .NET: Secs. 5.2 Vars, Args and Fields, 5.3 Equivalence vs Identity, 5.4 Boxing

Semana 7 - Aulas 19 e 20 - 22/Out/2018
====================================

- Aula Prática: Esclarecimento de dúvidas do 1.º Trabalho

Semana 7 - Aula 21 - 23/Out/2018
====================================

- Implementação de igualdade em objetos e valores
  - Método `Equals` em `System.ValueType`
  - Cuidados a ter na redefinição do método `Equals`
- Cuidados a ter na redefinição do método `GetHashCode`
- Modelo de objectos de `System.Reflection.Emit`: `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` e `ILGenerator`

Leitura:
- Ligações sobre os métodos `Equals` e `GetHashCode`:
  - [https://stackoverflow.com/questions/5443136/are-two-java-objects-with-same-hashcodes-not-necessarily-equal](https://stackoverflow.com/questions/5443136/are-two-java-objects-with-same-hashcodes-not-necessarily-equal)
  - [https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
  - [https://stackoverflow.com/questions/7425142/what-is-hashcode-used-for-is-it-unique](https://stackoverflow.com/questions/7425142/what-is-hashcode-used-for-is-it-unique)
  - [https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-an-overridden-system-object-gethashcode](https://stackoverflow.com/questions/263400/what-is-the-best-algorithm-for-an-overridden-system-object-gethashcode)
  - [https://stackoverflow.com/questions/9009760/implementing-gethashcode-correctly](https://stackoverflow.com/questions/9009760/implementing-gethashcode-correctly)
  - [https://stackoverflow.com/questions/720177/default-implementation-for-object-gethashcode](https://stackoverflow.com/questions/720177/default-implementation-for-object-gethashcode)
  - [https://stackoverflow.com/questions/2975612/what-happens-when-hash-collision-happens-in-dictionary-key](https://stackoverflow.com/questions/2975612/what-happens-when-hash-collision-happens-in-dictionary-key)
- MSDN (`System.Reflection.Emit`)

Semana 8 - Aula 22-23 - 29/Out/2018
======================================

- Avaliação do Primeiro Trabalho

Semana 8 - Aula 24 - 30/Out/2018
======================================

- Implementação de um logger usando emissão de código IL

Leitura:

- MSDN (`System.Reflection.Emit`)

Semana 9 - Aula 25-26 - 5/Nov/2018
======================================

- Conclusão da aula anterior
  - Implementação de um logger usando emissão de código IL
- Realização de testes de desempenho: classe `NBench`
- Considerações a ter nos testes de desempenho
- Compilação JIT, tabela de métodos e _stubs_
  - Tipo `System.Object` - métodos de instância virtuais (`ToString`, `Equals`, `GetHashCode` e `Finalize`) e não virtuais (`GetType`)
  - Tabela de métodos e `CORINFO_CLASS_STRUCT`
  - Convenções de chamada e formas de passagem de parâmetros numa arquitectura IA32: em registos ou no _stack_
  - Evidenciar o `this` como o 1.º argumento passado a um método de instância
  - Detalhe do código _assembly_ gerado para despacho estático (endereço do método) e despacho dinâmico (baseado em _offset_ do método)
  - Métodos de instância requerem uma referência para a instância chamada - _target_;
- Instruções `call` (despacho estático) e `callvirt` (despacho dinâmico); 

Leitura:

- MSDN (`System.Reflection.Emit`)
- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilation

Semana 9 - Aula 27 - 6/Nov/2018
======================================

- Instruções `call` (despacho estático) e `callvirt` (despacho dinâmico); exemplos
- Demonstração da chamada a um método da base virtual com a instrução `callvirt`, resultando num ciclo infinito.
- Exercícios: 
  - Escrever código IL de criação de instância e invocação de método (`new C().M();` e `C c = new C(); c.M();`)
  - Escrever código IL de invocação de construtor de classe base

Leitura:

- Compilação JIT, tabela de métodos e stubs - D. Box Sec. 6.1 JIT Compilation
- Despacho estático vs Dinâmico (`call` e `callvirt` (validação do target)) - D. Box Sec. 6.2 Method Invocation

Semana 10 - Aula 28 e 29 - 12/Nov/2018
======================================

- Aula Prática: Esclarecimento de dúvidas do 2.º Trabalho

Semana 10 - Aula 30 - 13/Nov/2018
======================================

- Recapitulação da aula anterior: 
  - Instruções `call` (despacho estático) e `callvirt` (despacho dinâmico);
- Demonstração da verificação feita por `callvirt`; exemplos
- Atributos de métodos: `virtual`, `new` e `override`
- Exemplos do resultado do _layout_ da tabela de métodos com a utilização dos atributos anteriores
- Estudo de casos de _redefinição_ (`override`) ou "_esconder_" (`new`) de métodos => efeitos no _layout_ da tabela de métodos e resultado na chamada a esses métodos.

Leitura:

- Compilação JIT, tabela de métodos e _stubs_ - D. Box Sec. 6.1 JIT Compilation
- Despacho estático vs Dinâmico (`call` e `callvirt` (validação do _target_)) - D. Box Sec. 6.2 Method Invocation

Semana 11 - Aula 31 e 32 - 19/Nov/2018
======================================

- Aula Prática: Esclarecimento de dúvidas do 2.º Trabalho

Semana 11 - Aula 33 - 20/Nov/2018
======================================

- Conclusão da aula anterior (análise de um exemplo em C#)
- Interfaces

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 13 Interfaces

Semana 12 - Aula 34 e 35 - 26/Nov/2018
======================================

- Aula Prática: Esclarecimento de dúvidas do 2.º Trabalho

Semana 12 - Aula 36 - 27/Nov/2018
======================================

- _Explicit Interface Method Implementation_ (EIMI)
- Exemplos

Leitura:
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 13 Interfaces

Semana 13 - Aula 37 e 38 - 3/Dez/2018
======================================

- Introdução ao _delegates_
  - Ponteiros para função em C/C++
  - Objetos-função em C++
  - _Delegates_ em C#
- Associação de métodos a delegates
  - Métodos estáticos e de instância
- Cadeia de _delegates_ (_delegate chain_); operadores `+`, `+=` e `-=`
  - Métodos `public static Delegate Combine(Delegate a, Delegate b)` e `public static Delegate Remove(Delegate a, Delegate b)`
  - Processamento da cadeia de _delegates_ usando `GetInvocationList()`
- Análise do código IL gerado quando se associa um método estático/instância e se invoca o respetivo _delegate_
- Representação de _delegates_ em memória; resultado da operação `Combine`
  - Processamento da cadeia de _delegates_ usando `GetInvocationList()`
- _Delegates_ anónimos e _lambda functions_
  - análise informal do código gerado quando se usa um _delegate_ anónimo dentro dum método estático

Leitura:
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates

Semana 13 - Aula 39 - 4/Dez/2018
======================================

- Continuação do estudo dos delegates
  - _Delegates_ anónimos e _lambda functions_
    - análise do código gerado quando se usa um _delegate_ anónimo dentro dum método estático
    - análise do código gerado quando se usa um _delegate_ anónimo dentro de métodos estáticos e de instância; captura de contexto
  - Co-variância e contra-variância de _delegates_
- Introdução ao estudo dos Genéricos
  - tipos e métodos genéricos
  - constrangimentos usando cláusula `where`

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 17 Delegates
- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics

Semana 14 - Aulas 40 e 41 - 10/Dez/2018
=======================================

- Continuação do estudo dos Genéricos:
  - _Open_ e _closed types_
  - Tipos e métodos genéricos
  - _Delegates_ genéricos
  - Constrangimentos usando cláusula `where`
  - Implementação de genéricos na CIL
  - Tipos anuláveis (_nullable value types_); exemplos
  - Exercícios com genéricos: `PrintValuesUnder10`, `PrintValuesUnderLimit`; exercícios com _delegates_ genéricos `(TOut Converter<TIn, TOut>(TIn i, TOut, o)`, `void Predicate<T>(T t)`)

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- [http://mattwarren.org/2017/05/08/Arrays-and-the-CLR-a-Very-Special-Relationship/](http://mattwarren.org/2017/05/08/Arrays-and-the-CLR-a-Very-Special-Relationship/) 
- [https://stackoverflow.com/questions/5968708/why-array-implements-ilist#](https://stackoverflow.com/questions/5968708/why-array-implements-ilist#) 
- [https://stackoverflow.com/questions/4482557/what-interfaces-do-all-arrays-implement-in-c](https://stackoverflow.com/questions/4482557/what-interfaces-do-all-arrays-implement-in-c) 

Semana 14 - Aula 42 - 11/Dez/2018
=======================================

- Conclusão do estudo dos Genéricos:
  - Comparação de implementação de genéricos C# vs. Genéricos Java vs. _templates_ C++
- Implementação de objeto enumerável genérico; implementação das interfaces `IEnumerable<T>` e `IEnumerator<T>`; Tradução para IL do código `foreach` sobre um enumerável
- Interface `IDisposable`; libertação de recursos nativos (_unmanaged_), como _file handles_ e _BD handles_ usando `IDisposable.Dispose()`, e libertação de recursos _managed_, como memória dos objetos pelo _Garbage Collector_
- Primitiva `using`;
- Iteradores _eager_ e _lazy_; keyword `yield`

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 12 Generics
- Jeffrey Richter's "CLR via C# 4th edition", Secções 21.1 e 2 Managed Heap; Secção 21.3 Special Cleanup
- [The reason why IEnumerator extends IDisposable](https://blogs.msdn.microsoft.com/kcwalina/2005/01/07/the-reason-why-ienumerator-extens-idisposable/)

Semana 15 - Aulas 43 e 44 - 17/Dez/2018
=======================================

- Aula Prática: Apoio ao desenvolvimento do 3.º Trabalho

Semana 15 - Aula 45 - 18/Dez/2018
=======================================

- Iteradores _eager_ e _lazy_; _keyword_ `yield`; aspetos de implementação de iteradores que usam construção `yield`
- Exemplos com iteradores
- Expressões _lambda_. Métodos de extensão. Tipos anónimos. Tipificação implícita de variáveis locais (_keyword_ `var`). Expressões de interrogação usando LINQ (_Language Integrated Query_) e sua representação usando métodos de extensão.
- Introdução ao estudo do _Garbage Collector_; o _Heap_; organização em gerações; _root references_; Finalização de objetos; Finalização implícita (método `Finalize`)
- Aspetos de desempenho de `Finalize`; Finalização explícita (método `Dispose`); Padrão _disposable_; método `GC.SuppressFinalize`

Leitura:

- Jeffrey Richter's "CLR via C# 4th edition", Cap. 10 Properties
- MSDN
- [SelectMany example](https://msdn.microsoft.com/en-us/library/bb534336(v=vs.110).aspx)
- Jeffrey Richter's "CLR via C# 4th edition", Secções 21.1 e 2 Managed Heap; Secção 21.3 Special Cleanup
