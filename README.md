Aluno: NiloL

Sistema tem o propósito de cadastrar / atualizar e vincular a matrículos aluno, bem como cadastro e busca de professores.

Para testar o sistema (executar em ordem):
mvn clean compile
mvn spring-boot:run
abrir banco H2 e insomnia
testar as requisições abaixo, de baixo pra cima:
GET - http://localhost:8080/matriculas
GET - http://localhost:8080/matriculas
    json:
    {
  "alunoId": 1,
  "professorId": 1,
  "turno": "MANHA",
  "semestre": "2026.1",
  "observacao": "Primeira matrícula"
}
PUT - http://localhost:8080/alunos
    json:
    {
  "id": 1,
  "nome": "João Souza Atualizado",
  "telefone": "21977777777",
  "curso": "ADS"
}
GET - http://localhost:8080/professores/listar
GET - http://localhost:8080/alunos/listar
POST - http://localhost:8080/alunos
    json:
    {
  "nome": "João Souza",
  "email": "joao@email.com",
  "telefone": "21988888888",
  "ra": "RA001",
  "curso": "ADS",
  "endereco": {
    "logradouro": "Rua B",
    "bairro": "Copacabana",
    "cep": "22010000",
    "complemento": "101",
    "cidade": "Rio de Janeiro",
    "uf": "RJ"
  }
}
POST - http://localhost:8080/professores
    json:
    {
  "nome": "Carlos Silva",
  "email": "carlos@email.com",
  "telefone": "21999999999",
  "registro": "PROF001",
  "disciplina": "MATEMATICA",
  "endereco": {
    "logradouro": "Rua A",
    "bairro": "Centro",
    "cep": "22000000",
    "complemento": "Sala 1",
    "cidade": "Rio de Janeiro",
    "uf": "RJ"
  }
}

Erro 1: no pom.xmml. trocar "spring-boot-starter-webmvc" por spring-boot-starter-web. Linha 60
Erro 2: aluno.java. @table está com nome de professores, deve ser alunos. Linha 14 (tbm está marcado no arquivo).
Erro 3: no DadosListagemAluno.java. Falou arrumar a ordem do "aluno." antes de email e nome wque é o objeto de onde vem os dados e precisa replicar o padrão do record. (tbm está marcado no arquivo).
Erro 4: no AlunoController.java. Precisa trocar post pelo putmapping na atualização do aluno
Erro 5: AlunoRepository.java. O repository estava declarado como JpaRepository<Aluno, String>, mas o id da entidade Aluno é Integer. Atualizado para JpaRepository<Aluno, Integer>.
Erro 6: Matricullacontrolleer, ligado ao de cima, troqueiAluno aluno = alunoRepository.getReferenceById(dados.alunoId().toString()); para Aluno aluno = alunoRepository.getReferenceById(dados.alunoId()); pata manter o id como interger e a coisa funcionar
Erro 7: tbm no MatricullaController. Parece erro de digitação, só trocar public void excluir(@PathVariable Integer ids), onde esta ids por id nas linhas 59 e 60.
Erro 8: Professor.java, A linha 47 referencia "nome" quando o correto deve ser email. bastou fazer a trocar. Esse gabarito também aparece comentado.

Outras mudanças: no alunoRepository troquei "Aluno, String" por "Aluno, Interger" e no matriculaRepository removi o ".toString()." da linha 34 (ficou apenas Aluno aluno = alunoRepository.getReferenceById(dados.alunoId());)

## ANOTATIONS - ANOTAÇÕES
1. Anotações do Spring Web
`@RequestMapping("/medicos")`
=> Define que a classe está mapeada para a url[endpoint] /medicos.

`@RestController`
=> Define que a classe é uma classe controladora no Spring.

`@GetMapping` 
=> Define que o método será somente leitura.

`@PostMapping`
=> Define que o método irá receber dados.

`@PutMapping`
=> Atualiza alguma informação.

`@DeleteMapping`
=> Deleta dados.

`@ResquestBody`
=> é utilizada quando você irá receber dados pelo simulador de requisição [insomnia], e informa que os dados serão enviados no corpo da requisição.

`@Autowired`
=> é utilizado quando você está aplicando a injeção de depêndencia. Ou seja, o Springboot sabe o que a classe(interface) possui de métodos e atributos.

`@Transactional`
=> é utilizado para que o método consiga realizar algum tipo de modelagem(alteração) no BD.

## RELACIONAMENTO ENTRE TABELAS NO SPRINGBOOT
`@OneToOne` -> Um para um. (Uma consulta está ligada a um único médico).
`@OneToMany` -> Um para muitos. (Um médico tem várias consultas).
`@ManyToOne` -> Muitos para um. (Muitas consultas para um paciente).
`@ManyToMany` -> Muitos para Muitos. (Muitos pacientes para muitos médicos).

`Chave Primária (PK)` -> é o atributo(campo) que identifica a tabela(objeto) no BD.
`Chave Estrangeira (FK)` -> é o atributo PK que está mencionado em uma outra tabela, que por sua vez será uma chave estrangeira no BD.

OBS:
1. Sempre defina o lado "dono" da `relação(@JoinColumn)` o lado que tem a `FK(chave estrangeira).`

