Na última aula incluímos dois filtros: um de palavras-chaves nos sumários dos itens e nos nomes dos feeds e um de datas dos itens. Ambos são implementados como um formulário com um botão que submete uma requisição que envia parâmetros para a função index do controlador.

Vamos agora melhorar a experiência do usuário com um pouco de javascript. Vamos tentar seguir a filosofia do ["javascript discreto"](https://www.w3.org/wiki/The_principles_of_unobtrusive_JavaScript), ou seja, o javascript será usado não como algo necessário, mas como um "plus", ele ficará todo em um arquivo separado e será compatível com uma grande gama de navegadores. O efeito final que queremos é o seguinte:
* quando o usuário clica no campo de filtro por data, um calendário é exposto
* ele escolhe uma data neste dicionário
* a data é inserida no formato correto no campo

[Javascript](https://www.javascript.com/) é uma linguagem de programação capaz de ser interpretada na maioria dos navegadores modernos. Como são os navegadores que a interpreta, o código é rodado do lado do cliente que visita a página. Para auxiliar em nossa tarefa usaremos uma biblioteca chamada [JQuery](http://jquery.com/), mais especificamente a função [date-picker](https://jqueryui.com/datepicker/) do [jquery-ui](https://jqueryui.com/).

Vamos começar com os testes de alto nível:

```ruby
# spec/features/calendar_spec.rb
  scenario "Javascript calendar", js: :true do
    visit items_path
    first('#calendar-picker').click

    expect(page).to have_content DateTime.now.month
    # se tudo funcionar, quando clico no campo deve aparecer um calendário começando pelo mês atual
  end
```

Note que estamos testando o Javascript. Para isso usamos o [Poltergeist](https://github.com/teampoltergeist/poltergeist) e instalamos o [PhantomJS](http://phantomjs.org/).

Para instalar o jquery-ui utilizaremos a gem [jquery-ui-rails](https://github.com/jquery-ui-rails/jquery-ui-rails) (para isso basta inseri-la no arquivo Gemfile e rondar o bundle install). Em seguida precisamos escrever o código, mas isso é realmente simples:

```js
// app/assets/javascripts/application.js
//= require jquery
//= require jquery_ujs
//= require jquery-ui/widgets/datepicker
//= require turbolinks
//= require bootstrap
//= require_tree .

$(function (){
        $('#calendar-picker').datepicker({
          dateFormat: 'dd/mm/yy'
        });
});
```

Primeiro carregamos as bibliotecas (o mais importante aqui é que carregamos apenas o datepicker do jquery-ui que é uma biblioteca bem grande). Em seguida esperamos a página carregar, então identificamos o elemento que queremos alterar (no caso está ele contém o id ```calendar-picker```) e por fim executamos a função ``datepicker``` passando a string ```dd/mm/yy``` para a opção ```dateFormat``` indicando o formato da data a ser inserida no campo.

Todos os testes passando :-)