# Atividade: Método SET (PHP)

Pequeno sistema em PHP que demonstra o uso de **atributos privados** com os métodos **GET** e **SET** (encapsulamento) em orientação a objetos.

## O que o projeto faz

- Cadastra nomes de usuários por meio de um formulário.
- Lista os usuários cadastrados.
- Exibe um alerta quando não há nenhum registro.

Os dados ficam guardados na **sessão** ($_SESSION), sem banco de dados. Ao fechar o navegador, a lista é perdida.

## Arquivos

- `Usuario.php`: classe Usuario com o atributo privado $nome, getNome(), setNome() e os métodos estáticos cadastrar() e listarTodos()
- `index.php`: página principal, lista os usuários cadastrados
- `form.php`: formulário para cadastrar um novo nome
- `salvar.php`: recebe o formulário (POST), salva o usuário e volta para a lista

## Conceitos aplicados

- Encapsulamento com atributo private
- Método GET (getNome) para ler o valor
- Método SET (setNome) para alterar o valor, com validação (trim e checagem de vazio)
- Métodos estáticos
-
