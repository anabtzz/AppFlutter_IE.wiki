## Protótipo
> Focado em um aplicativo minimalista e simples, as telas visam serem mais limpas e intuitivas para o usuário sendo também mais fáceis na parte do desenvolvimento.

>Tendo escolhido a cor roxa **(#A3A4CD)** e tons mais claros e escuro da mesma e branco.

![Slide 16_9 - 1](https://github.com/anabtzz/AppFlutter_IE/assets/128055760/c0a0845b-08dd-4289-8f92-e22d02fc73b5)

> Link do vídeo do aplicativo: https://youtube.com/shorts/zD0YHcUr9Ek?feature=share

***

## Projeto 

### <h3 align=center> Tela de Cadastro e Login</h3>
> <h3>Para o desenvolvimento dessas telas foram utilizadas:</h3>


* **nome, email, senha:** Variáveis para armazenar os valores dos campos de entrada.
* **Scaffold:** Estrutura base de layout que fornece a estrutura visual da tela.
* **backgroundColor:** Define a cor de fundo da tela.
* **Center:** Centraliza o conteúdo child.
* **SingleChildScrollView:** Permite que o conteúdo role se for maior que a tela.
* **Column:** Organiza os widgets em uma coluna.
* **Icon:** Exibe um ícone de usuário.
* **SizedBox:** Cria espaços verticais entre os widgets.
* **Text:** Exibe o texto "SEJA BEM VINDO(A)".
* **Card:** Um cartão com sombras e bordas arredondadas.
* **Padding:** Adiciona preenchimento ao redor do formulário.
* **Form:** Contém e gerencia os campos de entrada.
* **TextFormField:** Campos de entrada de texto.
* **validator:** Função para validar a entrada.
* **onSaved:** Função chamada ao salvar o formulário.
* **GestureDetector:** Detecta toques para navegar para a página de login.
* **ElevatedButton:** Botão que valida e salva o formulário, e navega para a página inicial se os dados forem válidos.

***

### <h3 align=center> Tela Home </h3>
> <h3>Para o desenvolvimento dessa tela foi utilizadas:</h3>

* **Home:** Um widget que possui estado, ou seja, pode ser reconstruído quando o estado muda.
* **createState:** Método que cria a instância do estado associada ao widget.
* **_selectedIndex:** Armazena o índice da aba selecionada no BottomNavigationBar.
* selecionada: Lista de eventos selecionados pelo usuário.
* **_onItemTapped:** Atualiza o índice selecionado e navega para as páginas de favoritos ou login conforme o índice.
* **AppBar:** Barra superior com título centralizado.
* **backgroundColor:** Define a cor de fundo da barra de navegação.
* **title:** Título da aplicação com estilo personalizado.
* **ListView.separated:** Lista de eventos com separadores entre os itens.
* **ListTile:** Widget que exibe os eventos.
* **leading:** Exibe o ícone do evento ou um CircleAvatar com ícone de verificação se o evento estiver selecionado.
* **onLongPress:** Adiciona ou remove o evento da lista de selecionados ao pressionar e segurar.
* **onTap:** Navega para a página de detalhes do evento ao tocar no evento.
* **BottomNavigationBar:** Barra de navegação inferior com três itens (Home, Favorita, LogOut).
* **currentIndex:** Índice do item atualmente selecionado.
* **onTap:** Chama o método _onItemTapped ao tocar em um item da barra.

***

### <h3 align=center> Tela Detalhes </h3>
> <h3>Para o desenvolvimento dessa tela foi utilizadas:</h3>

* **SingleChildScrollView:** Permite rolagem do conteúdo caso ele exceda a altura da tela.
* **Column:** Organiza os widgets verticalmente.
* **Image.asset:** Exibe a imagem do evento.
* **Text:** Exibe o nome, data, descrição (descri) e observações (obs) do evento com diferentes estilos.
* **Padding:** Adiciona espaçamento ao redor do texto.
* **ElevatedButton:** Botão estilizado para realizar alguma ação (por exemplo, abrir um site).

### <h3 align=center> Tela Favoritos </h3>
> O desenvolvimento da tela Favoritos será realizado na próxima versão do App, dado ao fato do uso de _**Provider**_ que não foi solicitado


