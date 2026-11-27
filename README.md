# Cabe no bolso - Planejador de despesas compartilhadas

Aplicação Java Swing para organizar um planejamento compartilhado, dividir despesas fixas ou por pessoa, conferir orçamentos e salvar os dados localmente.

Atividade final de Programação Orientada a Objetos (Unifor). Equipe: Ana Karla Alves Santos, Anderson Godoi Cordeiro, Arley de Sousa Neves, Davi Jefesson Barbosa Alencar, Fernanda Jaqueline Gonçalves de Albuquerque e Mateus Borges.

## Requisitos

- JDK 21 ou superior (testado com JDK 21)
- Nenhuma dependência externa

No Windows, o JDK pode ser instalado com `winget install EclipseAdoptium.Temurin.21.JDK`. Depois, abra um novo terminal e confira com `javac -version`.

## Organização das pastas

- `src/model`: entidades, validações, cálculos e simulador.
- `src/view`: interface Swing e conversão de valores monetários.
- `src/controller`: coordenação das ações entre interface e modelo.
- `src/persistence`: contrato e implementação de persistência por serialização.
- `src/tests`: testes executáveis sem bibliotecas externas.
- `docs`: diagramas de classes, arquivo de exemplo e evidências de validação.

## Compilar e executar

Na raiz do projeto.

**Windows (cmd ou PowerShell):**

```bat
mkdir bin
javac -encoding UTF-8 -d bin src\App.java src\model\*.java src\view\*.java src\controller\*.java src\persistence\*.java src\tests\*.java
java -cp bin App
```

**Linux ou macOS:**

```sh
mkdir -p bin
javac -encoding UTF-8 -d bin $(find src -name '*.java')
java -cp bin App
```

O arquivo `planejamento.dat` é criado na pasta de execução ao clicar em **Salvar**. Ao iniciar, a aplicação tenta recuperá-lo; se ele não existir, avisa e começa com um planejamento vazio. Se o arquivo estiver corrompido, a aplicação exibe uma mensagem e mantém o planejamento em uso.

## Testes

Depois de compilar (comandos acima):

```sh
java -ea -cp bin tests.PlanningTest
```

A execução termina com "Todos os testes passaram.". Os testes verificam o caso de referência (R$ 210,00), o rateio de centavos, as validações sem alteração de estado, a alteração de orçamento, a exclusão de despesa, salvar e recarregar, arquivo inválido ou ausente, os casos do simulador (com e sem solução) e o cenário da equipe.

A tabela de cenários, resultados e capturas está em [`docs/evidencias`](docs/evidencias/README.md).

## Dados de exemplo

**Caso de referência da proposta:** clique em **Carregar caso de referência**.

**Cenário da equipe** (confraternização com os seis integrantes): copie o arquivo de exemplo para a raiz com o nome esperado e clique em **Carregar**.

```bat
copy docs\exemplo-cenario-equipe.dat planejamento.dat
```

No Linux ou macOS: `cp docs/exemplo-cenario-equipe.dat planejamento.dat`.

## Como usar

1. **Participantes:** cadastre código único, nome e orçamento; selecione uma linha para atualizar ou excluir.
2. **Despesas:** informe descrição, valor, tipo (fixa ou por pessoa) e participantes (Ctrl+clique para vários). Na despesa fixa, os centavos restantes vão para os menores códigos.
3. **Resumo:** confira o custo total, o total de cada participante e a situação em relação ao orçamento.
4. **Salvar e Carregar:** gravam e recuperam o planejamento em `planejamento.dat`.
5. **Simulador opcional:** marque despesas como essenciais ou dê prioridade positiva às opcionais e clique em **Buscar melhor combinação**. O simulador mostra as despesas mantidas e retiradas e os novos totais, sem alterar o planejamento. Aceita até dez despesas opcionais.

## Modelagem e decisões

- `Planning` mantém os participantes em um `LinkedHashMap<Integer, Participant>` (código único, busca direta e ordem de cadastro) e as despesas em um `ArrayList<Expense>`. Participantes e despesas são compostos pelo planejamento.
- `Expense` é abstrata; `FixedExpense` e `PerPersonExpense` sobrescrevem `shareFor`, `getTotalCents` e `getType`. O planejamento usa referências do tipo abstrato (polimorfismo).
- Cada despesa guarda os **códigos** dos participantes, e não os objetos. Assim o vínculo se mantém após salvar e carregar, e a exclusão de participante vinculado é bloqueada.
- Os valores são guardados em centavos inteiros (`long`), com conversão por `BigDecimal`, para evitar erros de arredondamento.
- `PlanningRepository` define `save` e `load`; `FilePlanningRepository` implementa a serialização, com `serialVersionUID` e fluxos fechados por try-with-resources. O controlador depende apenas da interface.
- O simulador testa todas as combinações das despesas opcionais (2^n, até 1.024) mantendo as essenciais, e escolhe a de maior soma de prioridades que respeita todos os orçamentos.

Diagramas de classes: [`docs/diagrama-dominio.png`](docs/diagrama-dominio.png), [`docs/diagrama-mvc-persistencia.png`](docs/diagrama-mvc-persistencia.png) e o fonte PlantUML [`docs/classes.puml`](docs/classes.puml).
