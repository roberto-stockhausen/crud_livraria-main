# crud_livraria

RF1: Cadastrar Livro: o sistema deve permitir cadastrar livros informando titulo, autor e ano de publicação;
RF2: Listar Livros: o sistema deve apresentar todos os livros cadastrados;
RF3: Editar Livros: o sistema deve permitir a alteração de informações de livros já cadastrados;
RF4: Excluir Livros: o sistema deve permitir a exclusão de informações de livros já cadastrados;

(1/2) RNF1: Validação dos Campos: O sistema não deve permitir o cadastro de livros com titulo, autor ou ano vazios.

Um dos problemas encontrados no código atual foi a falta dos prepared statements, cujo ser adicionados era a proposta da aula de 12/08. Já que o site não tem sistema de login ou qualquer outra forma de diferenciar um funcionário de um qualquer, não me parece necessário no momoento a adição das medidas de segurança tanto por que não há dados sensíveis, quanto por que qualquer um pode adicionar, editar e excluir qualquer coisa sem precisar invadir o banco. Mesmo assim, as medidas vão ser adicionadas prevendo a possível adição de login e outras expansões.
Outro problema é a falta de garantia dos campos não estarem vazios, mas isso havia sido explicado aula passada (10/08) sobre como o "require" é suficiente;

A proposta da aula de 12/08 é adicionar os prepared satements para proteger o banco de dados de SQL Injections. Esse método protege invasões vindas dos campos de input presentes no nosso site por meio de uma técnica usando códigos se SQL com placeholders e posterior inserção dos inputs no lugar deles. 

Como exemplo, podemos tentar aplicar isso à página de editar e função de atualizar, pois eles utilizam a função select com inputs do usuário. 