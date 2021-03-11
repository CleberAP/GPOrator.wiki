# Orator - um exemplo de seu uso com comandos do Query Builder

Para acompanhar este tutorial você pode fazer o download da pasta **Tutorial_002_Orator Query Builder**, localizada neste repositório.  

Para melhorar o entendimento alteramos nossa tabela anterior.  
>Antes que você pense que terá que criar outra, já te dizemos: “_Pode ficar tranquilo!_”  

No arquivo “Create_database_person.py” inserimos mais uma instrução.  
Nela fazemos a atualização da tabela ‘person’ adicionando uma coluna para idade que irá receber um número do tipo inteiro com valor padrão igual a 0 (zero):

- age INTEGER DEFAULT 0


Claro que esta e outras alterações acarretaram em mudanças nas nossas funções de **“formulários”**. 

>_Sugiro dar uma olhada agora antes de continuar..._  


O arquivo "orator_main_002.py" é um script de algoritmo simples, escrito de forma estrutural, semelhante ao script do arquivo "orator_main_001.py" disponibilizado no **Tutorial_001_ORM Básica**.  

Como no script anterior, após importar a classe **DatabaseManager** da biblioteca **orator** e configurar a conexão, instanciamos a classe do Orator responsável pelo gerenciamento do banco de dados.  

Para demonstrar um pouco sobre o uso do **Query Builder**  modificamos as funções do código anterior com destaque:   

**Função select_person()_:**  

- utilizamos o método Query Builder _.table()_ para identificar de qual tabela do banco de dados desejamos selecionar os dados;
- o método _.table()_ recebe o nome da tabela ‘person’ como argumento:  
>              db.table(‘person’)  
- para obter todos os registros (linhas) da tabela o Query Builder dispõe do método _.get()_:  
- Caso desejássemos selecionar apenas as colunas ‘name’ e ‘birth_date’ poderíamos utilizar outro método, **.select(‘name’, ‘birth_date’)**. Seu uso deve ser antes do método **.get()**;  
>              db.table(‘person’).select(‘name’, ‘birth_date’).get()  
- como boa prática retiramos a variável **results** do código anterior, de modo a retornar diretamente a chamada do método Query Builder;  
>              return db.table('person').get()

**Função delete_person_byId()_:**  

- utilizamos o método _.table()_, do Query Builder, e demonstramos o uso de operadores com cláusula **WHERE**:
>              db.table(‘person’).where(‘id’, ’>’, person_id).get()

**Função insert_person()**

- nesta função utilizamos o método _.insert()_ do Query Builder.  
> Com ele podemos enviar um dicionário* contendo os campos e valores que desejamos inserir.  
> Isto faz com que toda a construção e tratamento seja tratado pelo bloco de inserção dos dados, no caso, nosso “formulário” de inserção.  
> Basta que o bloco receba as informações e as organize nesta estrutura, onde cada chave deverá corresponder ao campo da entidade do banco de dados.  


\* Caso você não conheça o tipo _dicionário_ saiba que ele é uma entre as estruturas de dados disponíveis em **Python**. Pesquise um pouco mais a respeito em [Python.org](https://docs.python.org/3/tutorial/datastructures.html).  

**Explicação Rápida**  
> Basicamente o dicionário é uma ‘variável’ que possui uma estrutura de dados organizada entre chaves “{}” e cada item deve estar separado por vírgula, da seguinte maneira:  
>         dict_var = {‘chaveA’: ‘Jonh Doe’, ‘chave2’: 10, ‘chave3’: ‘tirou nota máxima’}  
> No exemplo acima *dict_var* é o nome da ‘variável’ dicionário, cada chave* identifica o valor que está sendo armazenado, assim o valor pode ser acessado ao identificar a chave:  
>         nome = dict_var[‘chaveA’]  
> \* Neste caso, a palavra chave está se referindo ao nome que recebe e referencia o valor. Em inglês _key_ e _value_, ou chave e valor.  
>                  dict_var = {key**1**:value, key**2**:value,…, key**n**: value}  

> Neste exemplo, a variável nome está recebendo o valor que a ‘chaveA’ referencia.  
> A função **insert_person()** recebe um dicionário onde cada chave deve ser o nome dos campos com os respectivos valores para inserção.  

**Função update_person_byId()**

- Agora sim!
- Aqui começamos a perceber grandes diferenças e como economizamos em linhas de código;
- Note que, ao utilizarmos o Query Builder reduzimos todo o tratamento anterior (**Tutorial_001_ORM Básica**) a uma única linha de instrução.
- Para informar os novos valores foi necessário atualizar nosso “formulário” de  atualização. Nele declaramos um dicionário com o nome “dicionario_de_campos” com nenhum valor inicial. O **Python** reconhece que ele é um dicionário pelas chaves de abertura e fechamento sem nenhum valor entre elas “{}”

- _Claro que foi preciso passar o id escolhido, mas num código mais prático bastaria passar um objeto com todas os valores._
- Não se preocupe se você ainda não estudou sobre **objetos de instância de classes**.
- Se quiser entender um pouco mais sobre este tema clique aqui [Instância (ciência da computação)
](https://pt.wikipedia.org/wiki/Inst%C3%A2ncia_(ci%C3%AAncia_da_computa%C3%A7%C3%A3o)) ou pesquise na internet, livros ou pergunte para um desenvolvedor mais experiente.

**Explicação Rápida**  
> De forma simples e direta:  
> **classe** é a planta-baixa de uma casa (desenho) com todos os seus cômodos e outras características.  
> **objeto** desta classe seria a casa já construída.  


Também criamos outras funções Query Builder e do tipo **“formulário”**:  

**Função increment_age()**  

- chamada pela função **increment_age_formById()**;  
- usuário identifica o id da pessoa que deseja alterar a idade e depois informa quantos anos deseja aumentar;  
- se nenhum valor for informado para aumentar, ou seja, se usuário pressionar tecla ENTER, então será setado valor nulo, None, e a função **increment_age()** incrementará valor _default_ igual a 1;  

**Função decrement_age()**  

- chamada pela função **decrement_age_formById()**;  
- mesmo tratamento que o **increment_age()**, porém diminui valor do campo **age**;  
-------  
# Um breve resumo  

- **.table()** é o método do Query Builder que utilizamos para facilitar a iteração com registros das entidades (tabelas) do banco de dados;
- **.get()** é o método para obter, selecionar registros por linhas ou colunas;
- **.delete()** é o método utilizado para deletar um registro específico ou todos os registros de uma entidade do BD;
- **.increment()**: método utilizado para incrementar (adicionar) valor de uma coluna:
> - se nenhum valor for informado ele incrementa 1;
>>       db.table(‘person’).increment(‘age’)
> - se informar, o valor será incrementado;
>>       db.table(‘person’).increment(‘age’, 3)
> - os exemplos acima atualizarão todos os registros;
> - para atualizar um único registro você precisa usar o método **.where()**;
>>       db.table(‘person’).where(‘id’,’=’, 1).increment(‘age’)
- **.decrement()**: apresenta as mesmas características de **.increment()**, porém reduz o valor informado, ou reduz valor 1 se não informado, na coluna selecionada;

-------

Nos próximos tutoriais apresentaremos outras formas de utilizar o Orator.  

-------  
Espero que este material seja útil.

 

_____
> _Provavelmente outras dúvidas irão surgir, mas serão sanadas com pesquisa e dedicação._  
> _A comunidade é ativa, realize pesquisas pela Internet ou procure alguém com um pouco mais de esperiência._  

_Boa Sorte!_
_____

Até o próximo tutorial.