# Documentação do App<br><br>

## Imports <br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/646540da-cc4a-46cd-999e-d4cedbe78bd7)<br>
Aqui importamos todos os elementos necessários para a aplicação<br><br>

## Início da Aplicação<br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/256aebbe-888e-40dc-b7b1-4d3c7b2153ca)<br>
Inicia a aplicação Flutter com runApp.<br>
MaterialApp configura a aplicação com Material Design.<br>
title: "App" define o título da aplicação.<br>
home: MainApp() define o widget principal como MainApp.<br>
Define um widget sem estado (StatelessWidget) chamado MainApp.<br>
Construtor constante que passa a key para a classe base.<br><br>

## AppBar<br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/7f21b043-1a14-4b55-8875-684f3d7500f0)<br>
Aqui criamos uma AppBar que irá armazenar um IconButton, que será responsável por pesquisar a praia desejada pelo usuário(navegando para a outra página), além disso, dentro dela temos o elemento 'Text' que informa ao usuário que ele deverá selecionar uma praia.<br><br>

## Image<br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/c87b932f-aaff-412b-aec5-3912783bcf37)<br>
No body, colocamos um Scroll para ser possível rolar a tela. Além disso, colocamos também o alinhamento da página e logo depois adicionamos uma imagem representativa de um mapa das praias do litoral.<br><br>

## Buttons <br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/8a99714f-1639-4b69-9c93-18729e0613cf)<br>
Dentro de uma 'Row' colocamos um TextButton que a principal função seria navegar para atela desejada do usuário. Na aplicação a diversos como este, mas não é necessário falar de todos já que os códigos são iguais.<br><br>


# Segunda Página<br>

![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/40eb7e1f-195b-4349-a402-bbb6c6ca652f)<br>
Define uma nova classe chamada SegundaPag que herda de StatelessWidget.<br>
Um StatelessWidget é um widget que não mantém estado interno. Ele é imutável e sua interface não muda depois de ser construída.<br>
Declara um construtor constante para a classe SegundaPag.<br>
O construtor aceita um parâmetro opcional key e o passa para o construtor da classe base (StatelessWidget) usando super.key.<br><br>

## AppBar <br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/74cc9fe3-b29a-45e4-b7e7-063a35affd49)<br>
O início é parecido com a tela principal, porém irá mudar o 'Text', já que o usuário terá selecionado a praia desejada<br><br>

## Image<br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/b69586f5-518d-4e0b-bd52-143be9932334)<br>
Adicionamos uma imagem representativa da praia selecionada pelo usuário<br>

## Informações dos locais<br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/ef359069-e496-4a60-849d-589508f21241)<br>
Abaixo do mapa haverá as informações do local solicitado pelo usuário, incluindo horário de funcionamento, endereço, etc.

## Botão Voltar<br>
![image](https://github.com/gabiheckmann/projetoPAM/assets/151835091/91adeeb2-6a25-4d8a-af64-5cbb7794ab6a)<br>
Botão responsável por voltar a tela inicial, por isso utlizamos o comando 'pop'.








