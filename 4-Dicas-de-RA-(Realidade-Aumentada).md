## Erro em Manifesto quando feito UPLOAD para as lojas

Para as compilações de APP AR que irão para as Lojas Oficiais (PlayStore / Apple Store), que usam o plugin do Vuforia, precisamos ter um arquivo de configuração ArCore dentro do projeto, por que senão teremos um erro no Manifesto da Aplicação.

É necessário criar uma pasta chamada Plugins no diretório raiz:

**Assets>Plugins>Android** e colocar o arquivo **core-1.4.0.aar** dentro da pasta.

Nas opções de configuração do arquivo, devemos selecionar as opções **Android** e **iOS**

