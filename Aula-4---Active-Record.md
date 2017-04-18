O [ActiveRecord](http://guides.rubyonrails.org/active_record_basics.html) é um padrão de projeto em que os dados e seu comportamento são representados em uma única estrutura. Uma outra forma de pensar é como uma camada entre a base de dados e a aplicação, algo que alguns chamam de Object Relational Mapping ou ORM. Como já vimos, os modelos representam os dados, descrevem seus métodos e são responsáveis por mantê-los válidos na base e por representar associações.

Uma [associação](http://guides.rubyonrails.org/association_basics.html) entre dois modelos mapeia um relacionamento entre esses dados. Existem vários tipos possíveis de associação:
* __belongs_to__: indica que há uma correspondência unívoca entre o modelo atual e um outro modelo. Na base de dados este tipo de associação corresponde a um link partindo do modelo atual (uma chave estrangeira na tabela)
* __has_one__: também indica uma correspondência unívoca entre dois modelos, mas no sentido inverso: chegando no modelo atual
* __has_many__: indica que existem várias links que chegam a este modelo associando-o com vários outros.
* __has_and_belongs_to_many__: indica uma relação N para N entre dois modelos em uma situação em que não nos importamos com o conteúdo da tabela que liga os dois modelos. 
* __has_many :through__: como o anterior, mas em uma situação em que a tabela intermediária é relevante (este é o caso mais complicado e está indicado na figura abaixo).
* __has_one :through__: como o anterior, mas em um contexto em que o modelo se associa com um único outro modelo

![has_many_through](http://guides.rubyonrails.org/images/has_many_through.png)

No exemplo na sala de aula construímos uma nova tabela (__items__) que se relaciona com a tabela __feeds__ da seguinte forma:

```ruby
class Item < ApplicationRecord
  belongs_to :feed
end
```

```ruby
class Feed < ApplicationRecord
  has_many :items,  dependent: :destroy
  validates :url, :name, presence: true
  validate :persistency_of_url

  def persistency_of_url
    if url_changed? && self.persisted? # não permite mudar o URL de um registro
      errors.add(:url, "Mudar o URL não é permitido")
    end
  end
end
```

Ou seja, supomos que exista uma relação de N para 1 entre itens e feeds. Indicamos que essa relação é de dependência, pois queremos destruir os itens cujo feed for destruído.

Mas antes disso precisamos criar nossos testes de alto nível:
```ruby
require 'rails_helper'
RSpec.feature "ItemWorkflows", type: :feature do
  before :each do
    clean_db
    @feed = (build(:feed, url: "http://example.org")).save(validate: false)
    @item = create(:item, feed: @feed, name: "title")
  end

  scenario "list items" do
    visit items_path
    expect(page).to have_content("title")
  end

  scenario "list feed items" do
    visit items_path @feed.id
    expect(page).to have_content("title")
  end
end

```

Precisamos então criar uma tabela com essas características:

`rails g migration items name:string summary:string published_at:datetime guid:string feed:references`

E não se esqueça de aplicar as mudanças:

`rake db:migrate`

A última parte indica que devemos criar uma chave estrangeira para a tabela feeds.

Por fim vamos criar testes unitários para testar que podemos acessar os itens a partir de um feed e vice-versa e que os itens são destruídos quando destruímos o feed:
```ruby
require 'rails_helper'
RSpec.describe Item, type: :model do
  it "belongs to feed" do
    (feed = build(:feed)).save(validate: false)
    item = create(:item, feed: feed)
    expect(item.feed).to eq feed
  end
end
```
```ruby
RSpec.describe Feed, type: :model do
  it "has many items" do
    (feed = build(:feed)).save(validate: false)
    item = create(:item, feed: feed)
    expect(feed.items).to eq [item]
  end

  it "items depend on feed to exist" do
    (feed = build(:feed)).save(validate: false)
    item = create(:item, feed: feed)
    expect do
      feed.destroy
    end.to change{Item.count}.by -1
  end
end
```