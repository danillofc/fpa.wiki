# CALÇA JEANS
O app Calça Jeans é um aplicativo simples educativo com informações básicas a respeito de confecção de calça jeans, apresentando um breve Tutorial e um Quiz contendo 10 perguntas.

## Gráfico de navegação
![gráfico_navegação](https://user-images.githubusercontent.com/70111888/96193334-5423cd00-0f1e-11eb-87f7-68a22e201b06.jpg)

## Widget Tree - _Aplicativo_
![Widget tree - app](https://user-images.githubusercontent.com/70111888/96081189-2e031c00-0e8f-11eb-943b-43b6c7339517.jpg)

## Widget Tree - _Telas_
### Tela flash
Essa é a tela inicial do aplicativo, que permanece ativa por 2500ms e de forma automática navega para a próxima tela. 
A área disponível da tela(_scaffold_) é preenchida na sua área central(_center_) pelo texto(_text_).

![flash](https://user-images.githubusercontent.com/70111888/96083657-ff3b7480-0e93-11eb-83f3-7f285ca5733e.jpg)

### Tela home
Essa tela apresenta o menu inicial, onde o usuário escolhe se quer ver o Tutorial ou o Quiz.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_).
A área restante é preenchida(_container_) com 2 elementos(_container_) dispostos em uma lista(_listView_) com uma margem em relação a tela(_padding_). 
Cada elemento da _listView_ é um _container_ cuja toda sua região ao ser clicada(_inkwell_) faz navegar para outra tela. Nesse _container_ a imagem(_image_), o texto(_text_) e um retângulo para espaçamento(_sizedBox_) são implementados em uma coluna (_column_). Existe margem entre os elementos(_padding_).

![home](https://user-images.githubusercontent.com/70111888/96085055-97d2f400-0e96-11eb-9f63-7bf53e9e887a.jpg)

### Tela tutorial
Nessa tela o usuário escolhe qual o tipo de assunto deseja ver no Tutorial.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_) e um ícone(_icon_) que ao ser clicado permite retornar à tela 'home'.
A área restante é preenchida(_container_) com 2 elementos(_container_) dispostos em uma lista(_listView_) de rolagem vertical com uma margem em relação a tela(_padding_). 
Cada elemento da _listView_ é um _container_ cuja toda sua região ao ser clicada(_inkwell_) faz navegar para outra tela. Nesse _container_ a imagem(_image_), o texto(_text_) e retângulo para espaçamento(_sizedBox_) são implementados em uma coluna (_column_). Existe margem entre os elementos(_padding_).

![tutorial](https://user-images.githubusercontent.com/70111888/96086031-0795ae80-0e98-11eb-9c0c-87df3c99666e.jpg)

### Tela maquinas
Nessa tela o usuário escolhe qual o tipo de máquina deseja saber informações.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_), um ícone(_icon_) que ao ser clicado permite retornar à tela 'tutorial', e um um ícone(_icon_) que ao ser clicado permite retornar à tela 'home'.
A área restante é preenchida(_container_) com 4 elementos(_container_) dispostos em uma lista(_listView_) de rolagem vertical com uma margem em relação a tela(_padding_). 
Cada elemento da _listView_ é um _container_ cuja toda sua região ao ser clicada(_inkwell_) faz navegar para a tela 'maqdescricao'. Nesse _container_ a imagem(_image_), o texto(_text_) e retângulo para espaçamento(_sizedBox_) são implementados em uma coluna (_column_). Existe margem entre os elementos(_padding_).

![maquinas](https://user-images.githubusercontent.com/70111888/96087035-9c4cdc00-0e99-11eb-8619-d9d4152a1ae4.jpg)

### Tela maqdescricao
Nessa tela são apresentadas informações a respeito do tipo de máquina escolhido pelo usuário.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_), um ícone(_icon_) que ao ser clicado permite retornar à tela 'maquinas', e um um ícone(_icon_) que ao ser clicado permite retornar à tela 'home'.
A área restante é preenchida(_container_) por uma lista(_listView_) de rolagem vertical com 3 elementos: texto(_text_), _container_ com imagem (_image_) e retângulo para espaçamento(_sizedBox_).

![maqdescricao](https://user-images.githubusercontent.com/70111888/96086937-70315b00-0e99-11eb-8aa1-b87637703e87.jpg)

### Tela confeccao
Nessa tela o usuário escolhe qual o tipo de item de confecção deseja saber informações.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_), um ícone(_icon_) que ao ser clicado permite retornar à tela 'tutorial', e um um ícone(_icon_) que ao ser clicado permite retornar à tela 'home'.
A área restante é preenchida(_container_) com 3 elementos(_container_) dispostos em uma lista(_listView_) de rolagem vertical com uma margem em relação a tela(_padding_). 
Cada elemento da _listView_ é um _container_ cuja toda sua região ao ser clicada(_inkwell_) faz navegar para a tela 'confeccaodescricao'. Nesse _container_ a imagem(_image_), o texto(_text_) e retângulo para espaçamento(_sizedBox_) são implementados em uma coluna (_column_). Existe margem entre os elementos(_padding_).

![confeccao](https://user-images.githubusercontent.com/70111888/96088190-71638780-0e9b-11eb-9773-6ee87712c0fb.jpg)

### Tela confeccaodescricao
Nessa tela são apresentadas informações a respeito do tipo item de confecção escolhido pelo usuário.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_), um ícone(_icon_) que ao ser clicado permite retornar à tela 'confeccao', e um um ícone(_icon_) que ao ser clicado permite retornar à tela 'home'.
A área restante é preenchida(_container_) por uma lista(_listView_) de rolagem vertical com 3 elementos: texto(_text_), _container_ com imagem (_image_) e retângulo para espaçamento(_sizedBox_).

![confeccaodescricao](https://user-images.githubusercontent.com/70111888/96088806-59403800-0e9c-11eb-93d6-0775ef5eaab6.jpg)

### Tela quizpage
Nessa tela é apresentado o Quiz com 10 perguntas e 4 alternativas, em que ao clicar em cada alternativa a cor do botão muda conforme a resposta(verde/vermelho) e atualiza para a próxima pergunta. Na parte inferior da tela é possível acompanhar a numeração atual da pergunta.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_) e para a bottomNavigationbar(_container_), que contém um texto(_text_). 
A área restante é preenchida por uma coluna(_column_) contendo 4 elementos: a imagem, a pergunta, as alternativas e um retangulo para espaçameto(_sizedBox_). A imagem(_image_) está implementada em uma região(_container_) com margem(_padding_)em relação a um _container_. A pergunta está sendo implementada por um texto(_text_) com margem(_padding_)em relação a um _container_. As alternativas estão sendo implementadas como uma coluna(_column_) de 4 botões(_materialButton_) contendo um texto(_text_).

![quizpage](https://user-images.githubusercontent.com/70111888/96089665-8fca8280-0e9d-11eb-9cd4-376a83e5c049.jpg)

### Tela resultpage
Nessa tela é apresentado o resultado de acertos obtidos no Quiz.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_) e um um ícone(_icon_) que ao ser clicado permite retornar à tela 'home'.
A área restante é preenchida por uma coluna(_column_) contendo 5: região(_container_) com texto(_text_) informando o resultado obtido, retangulo para espaçameto(_sizedBox_), região(_container_) com texto(_text_), retangulo para espaçameto(_sizedBox_) e uma região(_container_) contendo um texto(_text_) para servir de botão(_materialButton_). Esse botão ao ser clicado permite seguir para à tela 'login(1)', onde é feito o registro do usuário.

![result](https://user-images.githubusercontent.com/70111888/96091652-3e6fc280-0ea0-11eb-8f6c-3be478b95b80.jpg)

###Tela login(1)
Nessa tela é apresentado o formulário para o registro do usuário. Através de comunicação com o Firebase os dados de email e senha do usuário são armazenados.
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_).
A área restante é preenchida(_container_) contendo uma coluna(_column_) formada por 4 elementos: formulário de email(_textFormField_), formulário de senha(_textFormField_), retangulo para espaçameto(_sizedBox_) e botão(_raisedButton_) com texto(_text_).
Quando o botão é pressionado, inicia-se a comunicação com o Firebase, surgindo um circulo(_CircularProgressoIndicator_) na região central da tela(_Center_), permanecendo até que o registro no Firebase seja realizado com sucesso. Após isso automaticamente segue para a tela 'login(2).

![telalogin1](https://user-images.githubusercontent.com/70111888/96094009-349b8e80-0ea3-11eb-9c28-62ca297f5d34.jpg)

###Tela login(2)
Nessa tela é apresentada uma mensagem de agradecimento ao usuário pelo registro. 
Parte da área disponível da tela(_scaffold_) é utilizada para a Appbar, que contém um texto(_text_).
A área restante é preenchida por um box de mensagem(_AlertDialog_) contendo uma coluna(_column_) com texto(_text_).
Essa tela permanece ativa por 3000ms, e após esse tempo automaticamente navega para a tela 'flash'.

![telalogin2](https://user-images.githubusercontent.com/70111888/96094651-fd79ad00-0ea3-11eb-9cc6-09ac1ae32c29.jpg)

## Vídeo de funcionamento
[Vídeo de funcionamento](https://youtu.be/i1brS9CvpmI)