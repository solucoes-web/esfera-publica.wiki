Na segunda aula vimos um exemplo de _Desenvolvimento Voltado para o Comportamento_ (BDD). A ideia é relativamente simples: primeiro escreva o teste e depois programe a aplicação para que os testes passem. Caso seja necessário escreva novos testes e reptia o processo.

Criamos uma aplicação rails usando um [template](http://bit.ly/2nAVbPi) que incluiu determinadas gems e as configurou para economizar tempo:
* O [RSpec](http://rspec.info/) é uma suite de testes inspirada no conceito de BDD
* O [Capybara](https://github.com/teamcapybara/capybara) oferece funções para simular um usuário interagindo com a aplicação web com intuito de facilitar testes de alto nível.
* O [Poltergeist](https://github.com/teampoltergeist/poltergeist) é um driver para o Capybara que permite testar javascript.
* O [Guard](https://github.com/guard/guard) monitora mudanças nos arquivos e dispara os testes adequados automaticamente.
* A [FactoryGirl](https://github.com/thoughtbot/factory_girl/wiki) é uma fábrica de objetos que permite simular a construção de objetos nos modelos para focar o teste na parte que interessa.
* Por fim, o [Bootstrap](http://getbootstrap.com/) é apenas um conjunto de arquivos CSS para tornar o visual da aplicação mais atraente desde o inicio.

![BDD](http://www.belatrixsf.com/wp-content/uploads/2015/02/graficobdd01.png)

## Exemplo

Começamos o desenvolvimento do projeto apresentado no começo usando o método BDD.

Primeiro criamos um teste de alto nível para a funcionalidade _Feed Workflow_:
```ruby
RSpec.feature "FeedWorkflows", type: :feature do
  scenario "Register new feed" do
    visit new_feed_path
    fill_in "Url", with: "http://example.org"
    expect do
      click_button "Register"
    end.to change{Feed.count}.by 1
  end
end
```

Quando o usuário visita a o url do novo feed e preenche o campo URL com `http://example.org` esperamos que a contagem de feeds aumente.

Como esperado, o teste não passa. Usamos então o gerador do rails para criar toda a estrutura de feeds

     $ rails g scaffold feed name:string url:string

Esse comando gera uma série de arquivo: rotas, modelos, controladores, views, migrações e testes para Criar, Ler, Atualizar e Remover (em inglês a sigla é CRUD) um feed.

Uma [migração](http://edgeguides.rubyonrails.org/active_record_migrations.html) é uma funcionalidade do rails que permite evoluir o esquema do banco de dados com o tempo. O arquivo de migração indica as tabelas, as colunas e os tipos que devem ser criados na base de dados. Para efetuar a mudança precisamos rodar:

    $ rake db:migrate

Nossos testes ainda não passam, pois o usuário fictício não consegue encontrar o botão "Register". Isso ocorre, pois o padrão gerado pelo scaffold faz com que os botões chamem-se "Submit". Podemos facilmente adaptar isso em `app/views/feed/_form.html.erb`:

```ruby
<%= f.submit "Register", class: "btn btn-primary" %>
```

Agora todos os testes estão passando!!!!

Podemos então passar para funcionalidades mais finas. Gostaria que o modelo impedisse que fosse gravado na base de dados um feed que não possuísse um url. Isso deve ser programado como um teste de modelo.

```ruby
it "does not allow a feed with no url" do
 feed = build(:feed, url: nil)
 expect(feed).to be_invalid
end
```

A primeira linha descreve o teste usando o padrão do RSpec. Na segunda usamos a factory_girl para construir um feed sem url. Na última verificamos se o feed é inválido como gostaríamos.

O teste não passa, pois não definimos uma fábrica para feeds. Isso deve ser feito em `spec/factories.rb`

```ruby
FactoryGirl.define do
  factory :feed do
    name "Feed Name"
    sequence :url do |n|
      "http://example.com/#{n}.rss"
    end
  end
end
```

Um feed produzido pela fábrica terá nome “Feed Name” e o url vai mudando incrementalmente conforme criamos novos feeds caso não seja dito contrário.

Agora precisamos impedir que seja criado um feed sem url. Para isso criamos uma validação no modelo:

```ruby
validates :url, presence: true
```
Novamente os testes estão todos passando. Poderíamos então passar para a próxima funcionalidade.
