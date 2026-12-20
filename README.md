# API de clínica em Spring Boot

API REST para cadastro de médicos de uma clínica, feita para estudar Spring Boot: validação, paginação, migrações de banco e exclusão lógica.

## Rotas

| Método | Rota | O que faz |
|---|---|---|
| POST | `/medicos` | Cadastra um médico |
| GET | `/medicos` | Lista os médicos ativos, 10 por página, em ordem de nome |
| PUT | `/medicos` | Atualiza nome, telefone ou endereço |
| DELETE | `/medicos/{id}` | Desativa o médico (exclusão lógica, o registro continua no banco) |
| GET | `/hello` | Rota de teste |

A listagem aceita os parâmetros do Spring Data, por exemplo `/medicos?page=1&size=5&sort=crm`.

Exemplo de cadastro:

```json
{
  "nome": "Ana Souza",
  "email": "ana@clinica.com",
  "telefone": "11999999999",
  "crm": "123456",
  "especialidade": "CARDIOLOGIA",
  "endereco": {
    "logradouro": "Rua A",
    "bairro": "Centro",
    "cep": "13000000",
    "cidade": "Campinas",
    "uf": "SP",
    "numero": "10",
    "complemento": "Sala 2"
  }
}
```

Especialidades aceitas: `ORTOPEDIA`, `CARDIOLOGIA`, `GINECOLOGIA` e `DERMATOLOGIA`. O CRM precisa ter de 4 a 6 dígitos e o CEP, 8 dígitos.

## Como funciona

- **Validação** com Bean Validation (`@NotBlank`, `@Email`, `@Pattern`) nos records de entrada.
- **DTOs com records** (`DadosCadastroMedico`, `DadosListagemMedico`, `DadosAtualizacaoMedico`), separando o que entra e o que sai da entidade JPA.
- **Endereço embutido** na entidade `Medico` como `@Embeddable`.
- **Migrações com Flyway** em `src/main/resources/db/migration`: criação da tabela, coluna de telefone e coluna `ativo` para a exclusão lógica.

## Como rodar

Precisa de Java 17 e um MySQL.

1. Crie um banco vazio.
2. Defina as credenciais por variável de ambiente e rode:

```bash
export DB_URL=jdbc:mysql://localhost:3306/clinica   # opcional, esse já é o padrão
export DB_USERNAME=seu_usuario
export DB_PASSWORD=sua_senha

cd api
./mvnw spring-boot:run
```

O Flyway cria a tabela na primeira execução. A API sobe em `http://localhost:8080`.

## Tecnologias

Java 17 · Spring Boot 3.4 · Spring Web · Spring Data JPA · Bean Validation · Flyway · MySQL · Lombok · Maven
