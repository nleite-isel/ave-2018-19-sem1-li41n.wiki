# Exercício 01
Instalar o Visual Studio 2017 em INGLÊS

# Exercício 02
Escrever o código C# correspondente ao programa IL [ex1.il](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio%202/ex1.il)

# Exercício 03
Considere a definição da classe [Program](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio%203/Prog.il) em _Common Intermediate Language_ (CIL). Indique e justifique (descrevendo o que faz cada um dos métodos), o _output_ resultante da execução do programa. Para consultar o significado das operações IL siga este [link](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.bge?view=netframework-4.7.2).

# Exercício 04
Considere o código fonte em [Sum.cs](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio%204/Sum.cs). Compile para `.exe`.
  - Usando o `ildasm`, grave o código intermédio de `Sum.exe` em `Sum.il`
  - Abra o `Sum.il` num editor de texto e analise o código intermédio.
  - No método `SumTwo` presente em `Sum.il`, duplique a instrução `ldarg.0` de maneira a que o argumento no índice 0 seja carregado duas vezes para o _stack_ de avaliação.
  - Comente a linha com o código `.maxstack 2`
  - Recompile o _assemly_ usando a ferramenta `ilasm.exe`
    - `ilasm Sum.il /EXE /OUTPUT=Sum2.exe`
  - Execute a nova aplicação
  - Verifique a nova aplicação com o `peverify.exe` e analise o resultado


# Exercício 05
O método `GetAssembly(Type t)` de `Assembly` ([Assembly.GetAssembly(Type t)](https://msdn.microsoft.com/en-us/library/system.reflection.assembly.getassembly(v=vs.110).aspx)) retorna um representante do componente (`Assembly`) onde foi definido o tipo `t`. Usando este método e ainda o `GetTypes()` implemente a função utilitária `List<Type> GetDerivedTypesOf(Type t)` que retorna uma lista com todos os tipos que estendam direta ou indiretamente de `t`.

# Exercício 06
Considere a classe `Student` presente em [Exercicio6.cs](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio6/Exercicio6.cs). Implemente a classe `ValidatorAttribute` (presente em [ValidatorAttribute.cs](https://github.com/nleite-isel/ave-2018-19-sem1-li41n/blob/master/Exercicios/Exercicio6/ValidatorAttribute.cs)) que corresponde ao atributo aplicado à propriedade `Nr`. Além de escrever esta classe, complete também a classe `NumberValidator` de acordo com a sugestão de implementação presente nos comentários da classe.

# Exercício 07

> 1. class Sammy : Attribute { public int Nr { get; set; } }  
> 2. [Sammy(Nr = 71)] class Game { }  
> 3. [Sammy(Nr = App.Foo())] class Deal { }  
> 4. public class App {  
> 5. &nbsp;&nbsp;public static int Foo() { return 17; }  
> 6. &nbsp;&nbsp;static void Main() {  
> 7. &nbsp;&nbsp;&nbsp;&nbsp;typeof(Game).GetCustomAttribute<Sammy>().Nr = 19;  
> 8. &nbsp;&nbsp;&nbsp;&nbsp;Console.WriteLine(typeof(Game).GetCustomAttribute<Sammy>().Nr);  
> 9. &nbsp;&nbsp;}  
> 10. }

Para a definição dada de `Sammy`, `Game`, `Deal` e `App`:  
a) __ a instrução da linha 3 dá erro de compilação.  
b) __ a instrução da linha 8 retorna 71.  
c) __ a instrução da linha 7 lança uma excepção.  
d) __ a instrução `(new Sammy()).Nr = 15;` dá erro de compilação.

# Exercício 08

> interface IBean {  
> &nbsp;&nbsp;void Set(int v);  
> &nbsp;&nbsp;int Get();  
> }   
> struct S : IBean {   
> &nbsp;&nbsp;public int x;   
> &nbsp;&nbsp;public void Set(int v) { this.x = v; }  
> &nbsp;&nbsp;public int Get() { return this.x; }  
> }

Dadas as variáveis `s` e `i` definidas pelas expressões: `S s = new S(); IBean i = s;`  
a) __ A execução de `((IBean) s).Set(11); Console.WriteLine(s.x);` tem o _output_ 11.  
b) __ A execução de `((S) i).Set(11); Console.WriteLine(i.Get());`  tem o _output_ 11.  
c) __ A execução de `s.x = 11; Console.WriteLine(i.Get());` tem o _output_ 11.  
d) __ A execução de `s.Set(11); Console.WriteLine(i.Get());` tem o _output_ 11.
