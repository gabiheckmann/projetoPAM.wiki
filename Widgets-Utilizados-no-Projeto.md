<h2>Widgets Utilizados no Projeto</h2>
<h3><b>1.TextButton</b></h3>
<p> Será usado para exibir o texto na interface, porém ao clicar no widget, redireciona para outro lugar.</p>
<b>Parâmetros: </b><br>
- onPressed: Função chamada quando o botão é acionado.<br>
- style: define o estilo do texto(fonte,cor,tamanha)<br>
- Data: texto exibido
<br><br>

<h3><b>2.Icon</b></h3>
<p> Serve para exibir ícones gráficos na inteface do usuário</p>
<b>Parâmetros: </b><br>
- Side: tamanho do ícone
<br><br>

<h3><b>3.MapWidget</b></h3>
<p> Serve para exibir um mapa de uma determinada Região</p>
<br>

<h3><b>4.AppBar</b></h3>
<p> Serve para exibir uma barra de aplicativo, onde mais widgets estão armazenados dentro</p>
<b>Parâmetros: </b><br>
- title: titulo da appBar<br>
- actions: lista de widgets exibidos a direita, como imagens<br>
- leading : lista de widgets exibidos á esquerda, como ícones e botões
<br><br>

<h3><b>5.Container</b></h3>
<p> É um container retangular utilizado para criar layouts personalizados e combinar outros widgets dentro dele</p>
<b>Parâmetros: </b><br>
- Cor: cor do container<br>
- width: largura do container<br>
- padding : espaçamento interno<br>
- margem:espaçamento externo<br>
-child: widget filho que o container terá

<br><br>

<h3><b>6.IconButton</b></h3>
<p> Serve para criar um botão que exibe um ícone em primeiro plano, no app ele é muito utilizado</p>
<b>Parâmetros: </b><br>
- icon:Widget do ícono exibido no botão<br>
- onPressed: Função chamada quando o botão é pressionado
<br><br>


<h3><b>7.Image</b></h3>
<p> Define a imagem a ser exibida na interface, sendo muito importante nos elementos visuais do app</p>
<b>Parâmetros: </b><br>
- Image: objeto do tipo ImageProvider que define a imagem a ser exibida<br>
- fit: Define a adaptação da imagem dentro da aplicação
<br><br>


<h3><b>8.ListView</b></h3>
<p> Serve para criar uma lista de widgets scrolláveis, que vai ser usado para a lista das praias</p>
<b>Parâmetros: </b><br>
- Children: lista de widgets filhos a serem exibidos<br>
- itemCount: quantidade de itens na lista<br>
- scrollDirecton: onde irá ficar o scroll
<br><br>


<h3><b>9.Text</b></h3>
<p> Serve para exibir texto na interface do app, geralmente estáticos</p>
<b>Parâmetros: </b><br>
- Data: texto a ser exibido<br>
- Style: Define o estilo do texto
<br><br>

<h3><b>10.LinkWidget</b></h3>
<p> Serve para exibir um link na interface, sendo redirecionado para outra aplicação</p>
