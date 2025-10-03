# Sistema de Cadastro - Pet Shop Amigo Fiel

Sistema completo de cadastro de donos e pets desenvolvido com HTML, CSS, JavaScript e Node.js.

## Descrição do Projeto

O Pet Shop Amigo Fiel necessitava modernizar seu sistema de registro de clientes, que anteriormente era feito em fichas de papel. Este sistema digital permite o cadastro simultâneo de donos e seus respectivos animais de estimação, com validação de dados e persistência em banco de dados.

## Tecnologias Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Node.js, Express
- **Banco de Dados**: SQLite (better-sqlite3)
- **Tema Visual**: Verde (#4CAF50)

## Estrutura do Projeto

```
amigo-fiel/
├── public/
│   ├── index.html       # Interface do usuário
│   ├── styles.css       # Estilos com tema verde
│   └── script.js        # Validações e integração
├── server.js            # Servidor backend Node.js
├── database.sql         # Script de criação do banco
├── diagrama-er.mmd      # Diagrama ER em Mermaid
├── diagrama-er.png      # Diagrama ER renderizado
├── package.json         # Dependências do projeto
└── README.md           # Este arquivo
```

## Funcionalidades

O sistema permite cadastrar donos com nome completo, CPF (com validação e formatação automática), e-mail (com validação), telefone (com formatação automática) e endereço. Para os pets, é possível registrar nome, espécie (Cão, Gato, Pássaro ou Outro), raça, data de nascimento e observações opcionais.

Todas as validações são implementadas tanto no frontend quanto no backend. O CPF é validado com algoritmo verificador oficial, o e-mail segue padrão RFC, e há verificação de CPF duplicado no banco de dados. A formatação de CPF e telefone ocorre automaticamente durante a digitação.

## Banco de Dados

O sistema possui duas tabelas principais: DONO (com id, nome_completo, cpf único, email, telefone e endereco) e ANIMAL (com id, id_dono como chave estrangeira, nome_pet, especie, raca, data_nascimento e observacoes). O relacionamento é de um para muitos, onde um dono pode ter vários animais.

## Instalação e Execução

Para instalar, execute `npm install` no diretório do projeto. Para iniciar o servidor, execute `node server.js`. O sistema estará disponível em `http://localhost:3000`.

## API Endpoints

**POST /api/cadastro** - Cadastra um novo dono e seu pet simultaneamente. Requer objeto JSON com propriedades "dono" e "pet" contendo todos os campos obrigatórios.

**GET /api/cadastros** - Lista todos os cadastros de donos e pets registrados no sistema.

## Características do Design

O sistema utiliza um tema verde moderno e profissional com cor principal RGB(76, 175, 80), verde claro RGB(232, 245, 233) e cinza escuro RGB(51, 51, 51) para textos. A interface é totalmente responsiva, com ícones SVG integrados, transições suaves, estados visuais de hover e focus, mensagens de feedback e validação em tempo real.

## Segurança

O sistema implementa validação de dados no frontend e backend, prevenção de SQL Injection através de prepared statements, validação de CPF com algoritmo oficial, campos obrigatórios para integridade dos dados e transações de banco de dados para garantir consistência.

## Autor

Sistema desenvolvido para atender aos requisitos do desafio TEC.206.006 - Desenvolvimento II.
