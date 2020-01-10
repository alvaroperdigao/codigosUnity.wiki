## Objeto animado filho de TARGET

Quando um Gameobject possui animação e ele é filho de um Target, ele costuma **não respeitar o critério de visibilidade do Target.**

É necessário adicionar um slot no script principal do Vuforia, que manipula a visibilidade do Target, para alterar a visibilidade do Gameobject filho da mesma forma que altera a do Target.




## Erro em Manifesto quando feito UPLOAD para as lojas

Para as compilações de APP AR que irão para as Lojas Oficiais (PlayStore / Apple Store), que usam o plugin do Vuforia, precisamos ter um arquivo de configuração ArCore dentro do projeto, por que senão teremos um erro no Manifesto da Aplicação.

É necessário criar uma pasta chamada Plugins no diretório raiz:

**Assets>Plugins>Android** e colocar o arquivo **core-1.4.0.aar** dentro da pasta.

Nas opções de configuração do arquivo, devemos selecionar as opções **Android** e **iOS**

## Ferramentas de RV e RA fora do Unity

**A-Frame** do Firefox usando JavaScript

**AR Baseada em Geolocalização sem intalação de APP** de graça baseado em JavaScript

https://medium.com/chialab-open-source/location-based-gps-augmented-reality-on-the-web-7a540c515b3c


