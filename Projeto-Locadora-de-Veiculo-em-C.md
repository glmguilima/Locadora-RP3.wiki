Welcome to the Locadora-RP3 wiki!


O programa inicia com um arquivo de entrada de dados, o qual é o banco de dados de carros disponíveis na locadora. Este arquivo contém em sua primeira linha a quantidade de carros na locadora. Na sequência, em cada linha, são descritas as informações sobre cada carro. Cada carro deve ser transformado em um registro no programa, contendo as seguintes informações:

placa;
marca;
modelo;
ano;
quilometragem;
categoria;

As seguintes funcionalidades devem ser implementadas após o carregamento dos veículos disponíveis:

Locação de veículo: registrar a retirada de um carro por um cliente informando: Nome e CNH do cliente, Categoria do Veículo, Placa do Veículo, Quilometragem do Veículo e Data da Retirada.
Entrega de veículo: recolocar o veículo na lista de disponíveis. Calcular o valor da locação somando as diárias (número de dias * valor da diária da categoria) com a quilometragem (Quilometragem excedente * valor do quilômetro da categoria). Incrementar a pontuação do cliente no programa de fidelidade na proporção de 1 ponto para cada 1 quilômetro rodado.
Busca de um veículo: verificar os carros disponíveis para aluguel por categoria, de acordo com os pontos do programa de fidelidade de um Cliente.
Impressão: relatório com informações atualizadas sobre os veículos, informando veículos disponíveis e veículos alugados.
Obs: O programa deve iniciar e apresentar um menu de opções, o qual informa ao usuário as operações permitidas no programa. O programa fica rodando até que a opção do menu de SAIR seja selecionada.