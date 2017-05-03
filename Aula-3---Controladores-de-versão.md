Na terceira aula falamos um pouco sobre o controlador de versões git. A abordagem típica dos controladores de versão é gravar a diferença (o delta) entre duas versões subjacentes. No git, porém, cada versão guarda toda a árvore de arquivos (_snapshot_) no caso dos arquivos que não foram alterados, é criado um link para a versão anterior. Isso permite com que a grande maioria das ações seja feita localmente.

![snapshots](https://git-scm.com/book/en/v2/images/snapshots.png)

Cada objeto no repositório local é marcado com uma etiqueta formada por 40 caracteres. Essa string chama-se _checksum_ e possui duas funções: identificar unicamente o objeto e garantir sua integridade.

Quando estamos usando um controlador de versão, nossos arquivos podem estar em um dos quatro seguintes estados:
* _untracked_: O controlador de versão desconhece a existência desse arquivo
* _unmodified_: O arquivo está sincronizado com o repositório
* _modified_:O arquivo é diferente do que sua versão no repositório
* _staged_: Um arquivo modificado a serem enviados para o repositório

Um fluxo de trabalho típico consiste em três passos:
* modifica o arquivo no diretório de trabalho
* adiciona para a área stage
* faz o commit para mandá-lo para o repositório

![workflow](https://git-scm.com/book/en/v2/images/lifecycle.png)

Toda vez que executamos entregamos novos arquivos para o repositório (_commit_), um objeto é criado e identificado por um checksum. Esse objeto possui:

Uma referência para uma árvore que possui referências para cada arquivo na área stage.
* O autor do commit
* Um número de referências para os "pais”" do commit (zero se for o commit inicial e mais de uma se estivermos fazendo um merge)
* Um _ramo_ (branch) nada mais é do que um ponteiro para um desses objetos. O ramo principal é chamado master por padrão e podemos criar quantos ramos desejarmos. O ramo em uso é indicado por um ponteiro chamado _HEAD_.

![branch](https://git-scm.com/book/en/v2/images/advance-master.png)

Um _merge_ é a operação de colapsar dos ramos distintos. A situação mais simples ocorre quando os dois ponteiros estão no mesmo ramo. Neste caso a operação apenas atualiza o ponteiro traseiro para a posição do dianteiro. Em muitos casos, porém, a situação é como a ilustrada acima. Neste caso é criado um novo commit chamado merge com mais de um pai.

![merge](https://git-scm.com/book/en/v2/images/basic-merging-2.png)

É possível que haja conflitos ao fazer o merge. Neste caso eles precisam ser resolvidos. Algumas ferramentas como o [meld](http://meldmerge.org/) auxiliam neste processo.

Existem diversas estratégias para usar o git como controlador de versão. Usaremos no curso uma das mais simples chamada [github flow](https://guides.github.com/introduction/flow/):
* Para cada nova funcionalidade ou bug criaremos uma issue no github.
* Quem for lidar com essa issue criará um novo ramo (branch)
* Essa pessoa localmente fará suas modificações e seus commits indicando o que foi feito em cada passo
* Quando estiver seguro ele ou ela criarão um pull request
* No github podemos discutir se a mudança deve ser incluída ou se há mais trabalho a ser feito
* O código é testado (podemos inclusive usar uma ferramenta para testar automática como o travis)
* Finalmente fazemos o merge mantendo o ramo master sempre íntegro e fechamos a issue

## Exemplo

No exemplo da aula criamos uma [issue para uma nova funcionalidade](https://github.com/solucoes-web/esfera-publica/issues/1), a saber, extrair informações básicas dos feeds. Criamos então um novo ramo chamado [basic-info](https://github.com/solucoes-web/esfera-publica/tree/basic-info) e começamos a escrever o código:

Criamos dois testes de funcionalidade. Uma testa o caso em que o usuário passou um endereço de uma página que aponta para um RSS e no segundo passou um endereço de um RSS. O VCR serve para gravarmos o resultado da requisição para obter resultados consistentes e mais rápidos nas consultas futuras:

```ruby
scenario "Get basic info from host" do
  VCR.use_cassette "propublica" do
    visit new_feed_path
    fill_in "Url", with: "http://www.propublica.org"
    click_button "Register"
    feed = Feed.first
    expect(feed.name).not_to be_blank
    expect(feed.favicon).not_to be_blank
  end
end

scenario "Get basic info from rss" do
  VCR.use_cassette "folha" do
    visit new_feed_path
    fill_in "Url", with: "http://feeds.folha.uol.com.br/folha/emcimadahora/rss091.xml"
    click_button "Register"
    feed = Feed.first
    expect(feed.name).not_to be_blank
    expect(feed.favicon).not_to be_blank
  end
end
```

Alteramos então a função create do controlador para lidar com esses casos. Note que estamos contando que a função pode disparar uma exceção:

```ruby
begin
  @feed.get_basic_info
rescue ArgumentError => e
  # caso haja algum erro voltamos para a pagina new e imprimimos o erro
  flash[:error] = e.message
  render :new
  return
end
```

Resta programar a função get_basic_info no modelo:

```ruby
def get_basic_info
  begin
    # tento fazer o parse da pagina como um RSS
    f = Feedjira::Feed.fetch_and_parse url
    self.name = f.title if name.blank?
    self.favicon ||= Pismo[f.url].favicon
  rescue
    # caso uma exceção seja disparada
    get_host_info
  end
end

private
def get_host_info
  # vejo se a pagina aponta para um RSS
  pismo = Pismo[url]
  self.favicon = pismo.favicon
  # se não aponta disparo uma exceção para o controlador
  self.url = pismo.feed || raise(ArgumentError.new('RSS inválido'))
  get_basic_info
end
```

Com todos os testes passando é hora de fazer um pull request e um [merge](https://github.com/solucoes-web/esfera-publica/commit/8c5177819b2ee8b2456bff47a5c2270d6104f554).

## Links
* [Tutorial de GIT](http://gitimmersion.com/lab_01.html)