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
  . Arquitetura (concetual) baseada em stack
  . Estado de execução
    - argumentos (tabela Args) e variáveis locais (tabela Locs)
    - stack de avaliação
    Ex: efetuar as operações 10+20-5 em CIL
- Análise do CIL presente em assemblies e módulos usando a ferramenta ILDASM

Leitura:

Essential .NET: Cap. 4 (metadata)
CLR via C#: Caps. 1 e 2

**Exercícios**
- Resolver Exercícios 1 e 2 (ver Wiki)