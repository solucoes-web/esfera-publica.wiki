Na última aula vimos que o ActiveRecord é um padrão de projeto que cria uma camada de abstração entre a linguagem e a base de dados. Cada classe que estende o ActiveRecord corresponde a uma tabela na base de dados, cada objeto corresponde a uma instância nessa tabela e cada atributo uma coluna. Por fim vimos que podemos inclusive representar associações.

Outra funcionalidade oferecida pelo ActiveRecord é a chamada [Interface de Consulta](http://guides.rubyonrails.org/active_record_querying.html). Por meio dessa interface podemos selecionar e buscar objetos específicos na base de dados:

```ruby
Item.find(42) # devolve o item cuja chave-primária (id) é 1
# SELECT * FROM items WHERE (items.id = 42) LIMIT 1
Feed.find_by(name: "BBC") # devolve o primeiro feed cujo nome é a string "BBC"
# SELECT * FROM feeds WHERE (feeds.name = "BBC") LIMIT 1
```

Podemos complexificar o tipo de consulta incluindo o operador filtrando, ordenando ou limitar o número de resultados:

```ruby
Item.where("items.name LIKE %teste%")
# SELECT * FROM items WHERE (name LIKE "%teste%")
Item.order(published_at: :desc).limit(20)
# SELECT * FROM items ORDER BY published_at DESC LIMIT 20
```

Escopos (["scoping"](http://guides.rubyonrails.org/active_record_querying.html#scopes)) permitem que criemos métodos com consultas usadas recorrentemente em nossos modelos:

```ruby
# app/models/item.rb
class Item < ApplicationRecord
  belongs_to :feed
  
  scope :latest, ->(number) {
    order(published_at: :desc).limit(number)
  }
  scope :search, ->(keyword) {
    where("items.name LIKE ? OR items.summary LIKE ?", "%#{keyword}%", "%#{keyword}%")
  }
  scope :feed, ->(feed) {
    where(feed: feed)
  }
  scope :date_published, ->(date) {
    where("published_at <= ?", date)
  }
  scope :cumulative_filters, -> (params) {
    search = params[:search] ? search(params[:search]) : Item
    unless params[:calendar].blank?
      date = strip_date(params[:calendar])
      search = search.date_published(date)
    end
    search
  }

 private
  # se a data não estiver em um formato específico, dispara uma exceção
  def self.strip_date(date)
    begin
      return Date.strptime(date, "%d/%m/%Y")
    rescue
      raise ArgumentError, 'Data inválida'
     end
  end
end

# app/models/feed.rb
...
  scope :search, ->(keyword) {
   where("name LIKE ?", "%#{keyword}%")
  }
...
```

Note que os escopos geram consultas SQL que podem ser compostas antes de gerar uma lista de objetos (e.g. ```Item.search("teste").latest(10).all``` devolve os dez itens mais recentes com a palavra "teste"). Vamos escrever alguns testes unitários para testar o código acima: 

```ruby
# spec/models/item_spec
...
 it "filter most recent" do
    first = create(:item, published_at: Time.now)
    (1..10).each do
      create(:item, published_at: 2.days.ago)
    end

    expect(Item.latest(1)).to include(first)
    expect(Item.latest(1).count).to eq 1
  end

  it "search keyword" do
    should_find1 = create(:item, name: "First test")
    should_find2 = create(:item, summary: "Second test")
    should_not_find = create(:item, name: "Different thing")

    expect(Item.search('test')).to include should_find1
    expect(Item.search('test')).to include should_find2
    expect(Item.search('test')).not_to include should_not_find
  end

  it "filters by feed" do
    feed1 = create(:feed, name: "Primeiro feed")
    feed2 = create(:feed, name: "Segundo feed")

    should_find1 = create(:item, feed: feed1, name: "First test")
    should_find2 = create(:item, feed: feed1, summary: "Second test")
    should_not_find1 = create(:item, feed: feed2, name: "Different thing")
    should_not_find2 = create(:item, feed: feed2, name: "Another thing")

    expect(Item.feed(feed1)).to include should_find1
    expect(Item.feed(feed1)).to include should_find2
    expect(Item.feed(feed1)).not_to include should_not_find1
    expect(Item.feed(feed1)).not_to include should_not_find2
  end

  it "filters by date published" do
    should_find1 = create(:item, published_at: 4.days.ago, name: "Primeiro")
    should_find2 = create(:item, published_at: 5.days.ago, name: "Segundo")
    should_not_find1 = build(:item, published_at: 1.days.ago, name: "Terceiro")
    should_not_find2 = build(:item, published_at: 2.days.ago, name: "Quarto")

    expect(Item.date_published(3.days.ago)).to include should_find1
    expect(Item.date_published(3.days.ago)).to include should_find2
    expect(Item.date_published(3.days.ago)).not_to include should_not_find1
    expect(Item.date_published(3.days.ago)).not_to include should_not_find2
  end
...

# spec/models/feed_spec.rb
...
 it "search keyword" do
    should_find1 = create(:feed, name: "First test")
    should_find2 = create(:feed, name: "Second test")
    should_not_find = create(:feed, name: "Different thing")

    expect(Feed.search('test')).to include should_find1
    expect(Feed.search('test')).to include should_find2
    expect(Feed.search('test')).not_to include should_not_find
  end
...
```

## Exemplo

Vamos agora usar esses escopos para gerar duas novas funcionalidades: a capacidade de filtrar os itens por palavras-chaves e por data de publicação. Para tanto, vamos primeiro gerar os testes de alto nível:

```ruby
# spec/features/search_spec.rb
require 'rails_helper'
RSpec.feature "Search", type: :feature do
  scenario "search items" do
    feed = create(:feed)
    should_find1 = create(:item, feed: feed, name: "First test")
    should_find2 = create(:item, feed: feed, summary: "Second test")
    should_not_find1 = create(:item, feed: feed, name: "Diferent thing")
    should_not_find2 = create(:item, feed: feed, summary: "Another thing")

    visit items_path
    fill_in "search", with: "test"
    first('#search :has(.glyphicon-search)').click

    expect(page).to have_content should_find1.name
    expect(page).to have_content should_find2.summary
    expect(page).not_to have_content should_not_find1.name
    expect(page).not_to have_content should_not_find2.summary
  end

  scenario "search feeds" do
    should_find = create(:feed, name: "First test")
    should_not_find = create(:feed, name: "Different thing")

    visit feeds_path
    fill_in "search", with: "test"
    first('#search :has(.glyphicon-search)').click

    expect(page).to have_content should_find.name
    expect(page).not_to have_content should_not_find.name
  end
end

# spec/features/calendar_spec.rb
require 'rails_helper'
RSpec.feature "Calendar", type: :feature do
  scenario "Filter items by date" do
     feed = create(:feed)
     should_find1 = create(:item, feed: feed, published_at: 4.days.ago, name: "Primeiro")
     should_find2 = create(:item, feed: feed, published_at: 5.days.ago, name: "Segundo")
     should_not_find1 = create(:item, feed: feed, published_at: 1.days.ago, name: "Terceiro")
     should_not_find2 = create(:item, feed: feed, published_at: 2.days.ago, name: "Quarto")

     visit items_path
     date = 3.days.ago.strftime("%d/%m/%Y")
     fill_in "calendar", with: date
     first('#calendar :has(.glyphicon-calendar)').click

     expect(page).to have_content should_find1.name
     expect(page).to have_content should_find2.name
     expect(page).not_to have_content should_not_find1.name
     expect(page).not_to have_content should_not_find2.name
  end
end
```

Criaremos um formulário que envia uma requisição GET com os atributos necessários para fazer uma busca e para filtrar o resultado pela data. Os __hidden fields__ do formulário guardam parâmetros que gostaríamos de acumular na consulta (e.g. quero poder filtrar por data uma busca específica):

```erb
<!-- app/views/application/_search.html.erb -->
<%= form_tag send(locals[:path]), method: 'get', id: "search", class: "navbar-form navbar-left", role: "search" do %>
  <div class="form-group">
    <% [:calendar, :feed].each do |f| %>
      <%= hidden_field_tag f, params[f] if params[f] %>
    <% end %>
    <%= text_field_tag :search, params[:search], class: "form-control", placeholder: "Procurar" %>
  </div>
  <span>
    <button class="btn btn-default" type="submit">
      <span class="glyphicon glyphicon-search"></span>
    </button>
  </span>
<% end %>

<!-- app/views/application/_calendar.html.erb -->
<%= form_tag items_path, method: 'get', id: "calendar", class: "navbar-form navbar-left", role: "calendar" do %>
  <div class="form-group">
    <% [:serch, :feed].each do |f| %>
      <%= hidden_field_tag f, params[f] if params[f] %>
    <% end %>
    <%= text_field_tag :calendar, params[:calendar], class: "form-control", disabled: locals[:disabled?] %>
  </div>
  <span>
    <button class="btn btn-default <%= "disabled" if locals[:disabled?]%>" type="submit">
      <span class="glyphicon glyphicon-calendar"></span>
    </button>
  </span>
<% end %>
```
Cada formulário foi criado em um pedaço de uma view chamado [partial](http://guides.rubyonrails.org/layouts_and_rendering.html#using-partials). Vamos incluir estes partials em uma barra de navegação:
```erb
<!-- app/views/application/_navbar.html.erb -->
<nav class="navbar navbar-default navbar-fixed-top" role="navigation">
  <div class="container">
    <div class="navbar-header">
      <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar"  aria-controls="navbar" aria-expanded="false">
        <span class="sr-only">Toggle navigation</span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
      </button>
      <%= link_to "Esfera Pública", items_path, class: "navbar-brand" %>
    </div>
    <div class="collapse navbar-collapse" id="navbar">
      <%= yield :navbar_filters %>
    </div> <!-- navbar-collapse -->
  </div>
</nav>
```

Tanto o índice de feeds quanto de itens deve gerar uma barra de navegação, mas com parâmetros um pouco distintos. Para resolver isso usaremos a função [content_for](http://guides.rubyonrails.org/layouts_and_rendering.html#using-the-content-for-method):
```erb
<!-- app/views/items/index.html.erb -->
<%= content_for :navbar_filters do %>
  <%= render 'application/search', locals: {path: 'items_path'} %>
  <%= render 'application/calendar', locals: {disabled?: false} %>
<% end %>
...

<!-- app/views/feeds/index.html.erb -->
<%= content_for :navbar_filters do %>
  <%= render 'application/search', locals: {path: 'feeds_path'} %>
  <%= render 'application/calendar', locals: {disabled?: true} %>
<% end %>
```

Por fim vamos incluir a barra de navegação no [layout](guides.rubyonrails.org/layouts_and_rendering.html) da aplicação:

```erb
<!-- app/views/layouts/application.html.erb -->
...
<body>
  <%= render 'navbar' %>
...
```

Agora resta apenas programar os controladores para responder às requisições:

```ruby
# app/controller/items_controller.rb
 def index
   begin
     @search = Item.cumulative_filters(params)
   rescue Exception => e
     # caso alguma exceção seja disparada, redireciona para index e imprime os erros na tela
     redirect_to items_path, error: e.message
     return
   end
   @items = @search.latest(20)
 end

# app/controller/feeds_controller.rb
  def index
    if params[:search]
      @search = Feed.search(params[:search])
    else
      @search = Feed
    end
    @feeds = @search.all
  end
```
Todos os testes passando :-)