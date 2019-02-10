
# Introdução

Esta página apresenta o planejamento do desenvolvimento do projeto SW Films, que visa desenvolver uma aplicação para dispositivos móveis que permita que o usuário acesse informações a respeito de todos os filmes já lançados do Star Wars.

# Escopo do Projeto
O escopo do projeto delimita o trabalho que deve ser feito ao longo do projeto. Desta forma, a presente seção descreve o escopo do produto, que contém a lista de funcionalidades a serem implementadas no projeto, observáveis na tabela abaixo.

|Funcionalidade                          |Observações                         |
|-------------------------------|-----------------------------|
|Mostrar filmes           |Como um geek gostaria de ver todos os filmes já lançados do StarWars, com detalhes do filme, como poster, nome, ano de lançamento, diretor e a sinopse           |
|Ver detalhes do filme            |Como um geek gostaria de ver informações privilegiadas do filme, como lista de personagens, planetas que o filme acontece, as espécies apresentadas no filmes e as naves espaciais.            |

# Recursos
Para desenvolvimento deste projeto serão necessários algumas tecnologias tais como:
 - [x] Notebook
 - [x] Celular com Android
 - [x] Android Studio 
 - [x] Java
 - [x] [Retrofit](https://square.github.io/retrofit/)
 - [x] [Gson](https://github.com/google/gson)
 - [x] [OkHTTP](https://square.github.io/okhttp/)
 - [x] [SWAPI](swapi.co)

# Cronograma do Projeto

O cronograma do projeto pode ser acompanhado através do quadro disponível na aba de projetos ou acessando [este link](https://github.com/rhebecaabreu/sw-films/projects/1).  
O projeto conta com uma única Sprint, que começou no dia 06/02/2018 e será finalizada no dia 09/02/2018. 

# Decisões de implementação

O desenvolvimento do projeto deve seguir a Arquitetura de Componentes do Android definido pela [Google](https://developer.android.com/topic/libraries/architecture/). A Arquitetura de Componentes define três principais Camadas: Model, View e ViewModel.

A View é responsável por informar a ViewModel sobre as ações do usuário, bem como os dados fornecidos por ele. A ViewModel deve fornecer os dados atualizados para a View e responder a certas ações do usuário. A Model é onde está contida as regras de negócio da aplicação, bem como os serviços de cache e consultas ao(s) serviço(s).

