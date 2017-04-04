[Ruby](https://www.ruby-lang.org/en/) é uma linguagem de programação script, orientada a objetos e introspectiva.

* Tudo em ruby são objetos. O número 1 é um objeto do tipo Fixnum e possui métodos.
* Todo objeto possui o método methods que retorna uma lista dos seus métodos.
* Os métodos podem receber parâmetros e nesse caso o parênteses é opcional
* Os métodos em ruby podem receber um bloco como parâmetro e.g. `5.times{ Dictionary.sample }`

[Rails](http://rubyonrails.org/) é um framework em ruby para escrever programas na web.

* A estrutura dos programas em rails respeita o paradigma Model View Controller (MVC)
    * As [rotas](http://guides.rubyonrails.org/routing.html) são instruções sobre para que função de que controlador enviar as requisições recebidas pelo servidor
    * O [controlador](http://guides.rubyonrails.org/action_controller_overview.html) indica o que fazer quando recebe uma requisição (possivelmente com parâmetros)
    * O [modelo](http://guides.rubyonrails.org/active_record_basics.html) contém as classes específicas da aplicação e tipicamente se comunica com a base de dados
    * O [view](http://guides.rubyonrails.org/action_view_overview.html) renderiza um arquivo e entrega para o cliente
* Podemos incluir bibliotecas (gems) externas no arquivo Gemfile
* Para testar o sistema podemos interagir com ele usando um console
![MVC](https://wiki.cercomp.ufg.br/@api/deki/files/204/=mvc-rails.png)