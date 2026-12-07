# Sistema de Gerenciamento de Acervo Bibliotecário

Projeto Integrador IV — Tecnologia em Análise e Desenvolvimento de Sistemas  
SENAC | EAD | 2026

## 1. Sobre o projeto

Este projeto propõe o desenvolvimento de um sistema web responsivo para organizar e gerenciar o acervo de uma biblioteca comunitária de pequeno porte. A aplicação será utilizada por gestores e colaboradores responsáveis pelo cadastro, consulta e atualização das informações dos livros.

A proposta busca substituir controles feitos em fichas, cadernos ou planilhas isoladas, oferecendo maior padronização no cadastro, agilidade na busca e visibilidade da situação e da localização de cada exemplar.

## 2. Objetivo

Desenvolver uma aplicação acessível pelo navegador, em computadores e dispositivos móveis, que permita:

- Cadastrar livros com título, autor, ISBN, editora, ano, categoria e localização na estante.
- Listar e consultar os livros cadastrados.
- Pesquisar por título, autor, categoria ou situação.
- Consultar os detalhes de um livro.
- Editar os dados de um livro.
- Atualizar a situação do exemplar para disponível, emprestado, em reparo ou baixado.
- Preservar o registro dos livros baixados, sem excluir fisicamente o cadastro.

## 3. Escopo desta etapa

Esta etapa contempla o planejamento da solução, seus requisitos, tecnologias, arquitetura, rotas previstas, ciclos de desenvolvimento e organização da equipe.

**Não fazem parte do escopo desta fase:** autenticação de usuários, cadastro de leitores, controle de empréstimos ou registro de datas de devolução. A situação “emprestado” será utilizada somente como indicação do estado do exemplar.

## 4. Requisitos

### Requisitos funcionais

| Código | Descrição |
|---|---|
| RF01 | Cadastrar livros com título, autor, ISBN, editora, ano, categoria e localização na estante. |
| RF02 | Exibir a lista de livros cadastrados. |
| RF03 | Buscar livros por título, autor, categoria ou situação. |
| RF04 | Consultar os detalhes de um livro. |
| RF05 | Editar as informações de um livro. |
| RF06 | Atualizar a situação do livro: disponível, emprestado, em reparo ou baixado. |

### Requisitos não funcionais

| Código | Descrição |
|---|---|
| RNF01 | Interface responsiva, adequada a computadores e dispositivos móveis. |
| RNF02 | Comunicação entre interface e servidor seguindo o padrão REST, com troca de dados em JSON. |
| RNF03 | Armazenamento dos dados em banco de dados relacional, sem exclusão física dos livros. |
| RNF04 | Código-fonte versionado no GitHub, com contribuições individuais registradas. |

## 5. Tecnologias previstas

- **Front-end:** React, Vite e Tailwind CSS.
- **Back-end:** Node.js e Express.
- **Banco de dados:** SQLite.
- **Versionamento:** Git e GitHub.
- **Apoio ao desenvolvimento e testes:** Visual Studio Code e Postman.

## 6. Arquitetura da aplicação

A aplicação seguirá o modelo cliente-servidor, organizado em três camadas:

1. **Front-end:** interface responsiva desenvolvida com React, Vite e Tailwind CSS. Será responsável pela interação com os usuários e pelo consumo da API.
2. **Servidor:** serviço REST desenvolvido com Node.js e Express. Será responsável por receber as requisições, validar os dados e aplicar as regras do acervo.
3. **Dados:** banco relacional SQLite, responsável pelo armazenamento dos registros dos livros.

A comunicação entre o front-end e o servidor ocorrerá por requisições HTTP, com dados no formato JSON.

## 7. Rotas REST previstas

| Método | Rota | Finalidade |
|---|---|---|
| GET | `/api/livros` | Listar os livros do acervo. |
| GET | `/api/livros?titulo=&autor=&categoria=&situacao=` | Buscar livros utilizando filtros. |
| GET | `/api/livros/:id` | Consultar um livro específico. |
| POST | `/api/livros` | Cadastrar um novo livro. |
| PUT | `/api/livros/:id` | Atualizar as informações de um livro. |
| PATCH | `/api/livros/:id/situacao` | Alterar a situação de um livro. |

Não está prevista uma rota DELETE. A retirada do acervo será registrada pela alteração da situação do livro para **baixado**, preservando seu histórico cadastral.

## 8. Planejamento de desenvolvimento

O desenvolvimento foi planejado em uma etapa de preparação e quatro ciclos incrementais:

| Ciclo | Atividades principais |
|---|---|
| Ciclo 0 — Preparação | Criar o repositório, definir a estrutura de pastas, configurar Node.js, Vite e Tailwind CSS, planejar a tabela de livros e estabelecer as rotas REST. |
| Ciclo 1 — Cadastro e listagem | Implementar POST e GET `/api/livros`, além das telas de cadastro e listagem. |
| Ciclo 2 — Busca e detalhes | Implementar filtros de busca e consulta individual, além das respectivas telas. |
| Ciclo 3 — Edição e situação | Implementar PUT e PATCH, tela de edição e controle da situação dos livros. |
| Ciclo 4 — Consolidação | Ajustar a responsividade, revisar os testes, documentar e preparar a publicação em serviço de nuvem e o vídeo de demonstração. |

## 9. Organização da equipe

| Integrante | Responsabilidade |
|---|---|
| Alain Pierre de Oliveira Lebargy | Justificativa do uso de computação em nuvem e gestão do repositório GitHub. |
| Gabriel Pires de Oliveira | Requisitos, rotas REST e apoio à infraestrutura (nuvem e GitHub). |
| Guilherme Marques de Souza | Tecnologias selecionadas e arquitetura em três camadas. |
| Jorge Henrique Melo Teixeira Netto | Especificação dos requisitos (RF01 a RF06) e das rotas da API. |
| Pedro Lucas Pires Dias | Contextualização do problema e definição dos objetivos. |
| Raphael Coutinho Theodoro | Padronização visual e consolidação do documento final. |
| Ricardo Araujo Mass | Definição das ferramentas (SQLite, Vite) e do modelo de dados. |
| Stefani Caroline de Souza | Revisão gramatical conforme as normas do Senac e envio no Blackboard. |

## 10. Justificativa para uso de computação em nuvem

A hospedagem em nuvem poderá disponibilizar a aplicação pela internet, permitindo o acesso por diferentes dispositivos sem depender de um único computador local. Também poderá facilitar a disponibilização do front-end e do serviço de API, além de oferecer uma infraestrutura centralizada para a aplicação e seus dados. A escolha do provedor e a configuração efetiva da hospedagem serão definidas na etapa de implementação.

## 11. Versionamento e colaboração

O Git será utilizado para registrar as alterações realizadas no código-fonte, enquanto o GitHub permitirá armazenar o projeto remotamente e acompanhar a participação dos integrantes por meio do histórico de commits.

Cada integrante deverá registrar suas contribuições no repositório, utilizando mensagens de commit claras e relacionadas às alterações realizadas.

---

**Observação:** este repositório corresponde inicialmente à etapa de planejamento. A estrutura e os arquivos de implementação serão acrescentados durante os ciclos de desenvolvimento.
