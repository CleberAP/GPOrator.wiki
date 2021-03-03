# Orator - um exemplo de seu uso com comandos básicos

Para este tutorial você pode fazer o download da pasta **Tutorial_001_ORM Básica**, localizada neste repositório.  

O arquivo "orator_main_001.py" é um script de algoritmo simples, escrito de forma estrutural.  
Nele vamos testar, de forma básica, a conexão com um banco de dados sqlite3 denominado 'person.db' previamente criado (_disponibilizado no arquivo "Create_database_person.py" é um script simples e direto para criação de um banco de dados com SQLite3_).  

O banco de dados utilizado pode estar, ou não, vazio.  

O banco de dados possui uma única tabela 'person' que, como a tradução significa, está relacionado ao registro de pessoa.  
Esta entidade possui os campos:
- id INTEGER (autoincrement)
- name VARCHAR(20)
- last_name VARCHAR(30)
- sex CHAR
- birth_date DATE

Logo abaixo apresentaremos as etapas desenvolvidas no algoritmo.  

As funções do script foram criadas para que você manuseie com maior facilidade, interagindo de forma dinâmica e que, caso seja um iniciante, consiga relacioná-los às técnicas ensinadas na escola ou faculdade:  
**1º.** importamos a biblioteca que realiza o gerenciamento;  
**2º.** criamos a descrição da configuração de conexão do nosso banco de dados;  
**3º.** instanciamos a classe do Orator responsável pelo gerenciamento do banco de dados;  
**4º.** declarando as funções que rodam as queries tipo;  
>- SELECT query
>- INSERT query
>- UPDATE query
>>- atualiza pelo id (Esta função apresenta um tratamento para identificar quais campos serão atualizados.
>- DELETE query
>>- deleta o registro do id informado

**5º.** declarando uma função menu para auxiliar na iteração e teste das outras funções;  
**6º.** uma função que executa um tipo 'formulário', ou simplesmente, que apresenta os campos para inserção dos valores;  
**7º.** exibe cada registro separadamente, como se fosse uma tabela;  
**8º.** função tipo 'formulário' para atualização do registro;  
**9º.** função para deletar registro pelo id;  

**FINAL.** bloco de repetição para iteração neste script

O bloco **Final** (repetição com _while_) utiliza uma _flag_ nomeada como "executar_script".  
Esta variável recebe um valor booleano True que é utilizado como sinalizador, como uma "bandeirada" (tradução de *flag*, do inglês para o português, é bandeira), indicando que este bloco será executado até que o usuário informe o valor de finalização exibido no bloco **MENU**.  
Para exibir o _MENU_, em cada iteração do laço _while, foi criada uma variável que instância a função do bloco **MENU**.  

_____
> **Se você está no início da programação e nunca viu funções e objetos instanciados, vamos tentar explicar.**  
> _Uma função é um conjunto de comandos que realiza uma tarefa desejada._  
> _No caso do bloco **MENU** as instruções exibem as opções na tela e, ao final, retornam o valor informado pelo usuário através da função input() inserida dentro da função int(). Esta última converte o valor do tipo string, texto, para um valor do tipo inteiro._  

_____

Conforme o valor informado pelo usuário, nosso bloco **MENU** identifica a opção através de um bloco de estrutura condicional alinhada, no caso **if-elif** e chama a função específica.  

Cada um destas funções específicas cria um _script_ simulando um formulário para que o usuário visualize, insira, atualize ou delete registros na tabela "person" do banco de dados.  
Ao final do script de cada função é executada outra função que possui o método ORM implementado de forma básica para que você entenda sua construção e finalidade.  

Nos próximos tutoriais apresentaremos outras formas de utilizar o Orator.  

-------  
Espero que este material seja útil.

 

_____
> _Provavelmente outras dúvidas irão surgir, mas serão sanadas com pesquisa e dedicação._  
> _A comunidade é ativa, realize pesquisas pela Internet ou procure alguém com um pouco mais de esperiência._  
_____

Até o próximo tutorial.