# Visão Geral

O projeto será construído em uma arquitetura cliente-servidor. A camada cliente (camada de apresentação) vai ser responsável por interagir com o servidor para obter e persistir os dados. Ainda na camada de aplicação, os padrões de projeto utilizados serão Factory e Decorator. A camada do cliente se comunicará com a camada do servidor do CookBook para realizar requisições e possíveis alterações no banco de dados. 
<br/><br/>A camada do servidor (camada de negócio) será responsável pelas regras de negócio do sistema, se comunicando com a API de busca de receitas e com o banco de dados para persistir os dados. Para finalizar, a camada de banco de dados (camada de dados) será onde a camada de negócio fará o armazenamento e recuperação de todos os dados do CookBook.

<p align="center">
 <img src="https://user-images.githubusercontent.com/55895943/158912813-74b15260-cf88-4c9f-9280-6101437942a1.png" />
</p>

# Detalhamento dos módulos
## Cliente
A camada de Visualização é subdivida em três módulos: Navegação, Receitas e Usuários.

<p align="center">
 <img width="60%" src="https://user-images.githubusercontent.com/55895943/158072291-0a46c314-ad00-43dc-aa0a-5676f761d3a9.png"/>
</p>

### Navegação
O módulo de Navegação é subdividido nas partes Página Inicial, Filtragem e busca e Perfil de usuário. Com o objetivo de trafegar entre essas partes de uma forma fácil e intuitiva.

#### Página inicial 
Responsável pela listagem de receitas em alta do aplicativo e sugestões direcionadas para cada cliente.

#### Filtragem e busca
Responsável pela busca inteligente de receitas a partir de filtros fornecidos pelo usuário.

#### Perfil de usuário
Responsável pela exibição do perfil de um usuário com informações de segurança, privacidade e configurações do sistema.

<br/><br/>
### Receitas
O módulo de Receitas é subdividido nas partes Cadastro, Comentários, Avaliações, e Favoritos. Com o objetivo de gerenciar uma receita.

#### Cadastro
Responsável pela criação de receitas dentro do aplicativo.

#### Comentários
Funcionalidade que permite um usuário deixar comentários em uma receita. Seja uma pergunta, um elogio ou uma crítica.

#### Avaliações
Funcionalidade que permite um usuário avaliar uma receita (Essa avaliação será posteriormente utilizada na sugestão outras de receitas para esse usuário).

#### Favoritos
Funcionalidade para salvar uma receita específica em um local de fácil acesso para o usuário.

<br/><br/>
### Usuários
O módulo de Usuário é subdividido nas partes Cadastro, Login e Seguir usuário. Com o objetivo gerenciar a conta de um usuário.

#### Cadastro
Responsável pela criação de um usuário no sistema.

#### Login
Responsável pela autenticação de um usuário no sistema.

#### Seguir usuário
Funcionalidade que permite seguir um usuário para ter futuras notificações sobre suas atividades.
<br/>
## Servidor
RestAPI responsável por lidar com toda a regra de negócio da aplicação e fazer o gerenciamento no banco de dados. Como por exemplo lidar com a busca direcionada para cada usuário (busca inteligente com sugestões baseadas nas avaliações do usuário).

## Banco de dados
Serviço para salvar todos os dados modelados pelo servidor em meio persistente e na nuvem, para a possibilidade de interação de qualquer lugar com acesso à internet. Será utilizado o MongoDB, um banco de dados não relacional que permite uma mobilidade maior no armazenamento e facilidade na integração, além disso, o seu provedor oficial entrega um serviço de nuvem de fácil uso e conexão com a linguagem Javascript.

# Diagrama de Implantação
<p align="center">
 <img width="60%" src="https://user-images.githubusercontent.com/52969347/158873080-2a9ae2e0-a86e-482e-bf11-bdf544496f25.png"/>
</p>

- O Cliente (Aplicação Mobile) se comunicará com o servidor (REST API) através de requisições HTTP. 
- O servidor irá comunicar-se com o banco de dados por meio de queries NoSQL, salvando e recuperando dados. 
- A camada de Inteligência Artificial do CookBook dará suporte ao servidor para proporcionar uma experiência personalizada para cada usuário do sistema.

# Definição Tecnológica
|        Escopo           |  Tecnologia  |    Linguagem    |
|        :---:            |    :---:     |      :---:      |
| Cliente                 | React Native | Typescript      |
| Servidor                | Express      | Typescript      |
| Banco de dados          | MongoDB      | NoSQL           |
| Inteligência Artificial | Brain.js     | Typescript      |

Ferramentas adicionais para desenvolvimento:
- Visual Studio Code: Editor de código fonte;
- Git/Github: Versionamento de código;
- Heroku: Hospedagem da aplicação na nuvem.