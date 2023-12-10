# [Diagrama de caso de uso](#Diagrama-de-caso-de-uso)

As funcionalidades que o usuário poderá executar no sistema serão descritas nesta seção. Na figura abaixo, será exibido um diagrama de casos de uso do sistema desenvolvido, mostrando todas as possibilidades de utilização que o usuário poderá exercer.<br><br>

![Diagrama de Casos de Uso](https://github.com/ChavesSWDev/LembraApp2/blob/main/assets/Imagens/ultima.png)<br><br>

# Requisitos Funcionais

## Requisito RF01 - Apresentar funções
Condições | RF01 |
| ------------- | ------------- |
| Função  | Apresentar funções do sistema.  |
| Descrição| Apresentação das funcionalidades do sistema em geral, de maneira interativa.|
| Entradas | Nenhuma |
| Origem| Tela inicial de Boas-vindas. |
| Destino  | Será redirecionado para a tela de cadastro requisito RF02. |
| Ação| Ao iniciar a ação após a abertura da aplicação será exibido a apresentação de primeiro acesso a aplicação, contendo a opção de assistir o tutorial ou cadastrar-se no sistema, caso o usuário opte por assistir o tutorial contendo a prévia da aplicação brevemente. Caso o usuário opte por pular o tutorial e selecionar a opção de cadastro ele será redirecionado para  tela de cadastro requisito RF02. |
| Pré-Condição | O usuário deve abrir a aplicação.  | 
| Pós-Condição | Será reservado no banco de dados na tabela "Estabelecimentos", evitando a repetição do tela de apresentação.   |
| Efeitos colaterais | Nenhum.|

<br>

## Requisito RF02 - Cadastrar Empresa
Condições | RF02 |
| ------------- | ------------- |
| Função  | Cadastrar uma empresa no sistema.  |
| Descrição| Inserção dos dados fornecidos pelo usuário de acordo com as especificações de cada campo do sistema|
| Entradas |Nome do estabelecimento variável: String(obrigatório); CNPJ:String(opcional); Logotipo: img(opcional); Ramo de atividade: String(obrigatório).  |
| Origem| Tela de cadastro inicial de cadastro.|
| Destino  | Tela inicial da aplicação contendo interface inicial da aplicação.  |
| Ação| Ao iniciar a ação será feita a definição de cadastro onde o usuário consegue adicionar o nome do estabelecimento (String 50 caracteres), CNPJ (int com 14 caracteres), adição de logotipo (formatos PNG e JPG) que ficará armazenado no (async storage), ramo de atividade (String com 255 caracteres), após pressionar botão “CADASTRAR” será redirecionado para a tela de menu inicial da aplicação. Após salvar o cadastro, os dados devem ser salvos no do banco de dados na tabela “Cadastrar”.|
| Pré-Condição | Não estar cadastrado no banco de dados.  |
| Pós-Condição | O sistema deverá exibir uma mensagem se o cadastro obteve êxito ou falha, caso a empresa não tenha cadastro será redirecionado para tela de cadastro.   |
| Efeitos colaterais | Nenhum.  |

<br>

## Requisito RF03 - Editar Cadastro
Condições | RF03 |
| ------------- | ------------- |
| Função  | Editar os campos de dados da empresa já preenchido pelo usuário.  |
| Descrição| Edição do cadastro da empresa preenchido pelo usuário.|
| Entradas | Nome(String), CNPJ(String), Texto(String) Logotipo(img), Importar atividades comuns de outros ramos de atividade.(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao iniciar a ação o usuário pode fazer modificações em seu cadastro podendo modificar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente. Para salvar as modificações clicar no botão em caixa alta na cor azul "SALVAR", após salvar, os dados do cadastro serão atualizados e mostrado pra o usuário. Após salvar os dados, deveram ser armazenados no banco de dados na tabela "Estabelecimentos". |
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais |  Nenhum. |

## Requisito RF04 - Criar serviço
Condições | RF04 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a criação de serviços.  |
| Descrição| Após efetuado o cadastro o usuário pode fazer a criação do serviço desejado.|
| Entradas | Nome(String),Ramo(string), tipo de serviço(String).|
| Origem| Após entrar no menu inicial, contendo um botão para criar o cadastro de serviço. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao iniciar a ação pela primeira vez, deve-se ter já cadastrado no sistema uma empresa de algum ramo, como pode ver no RF02, a partir desse ponto ao clicar no botão "NOVO SERVIÇO" abrirá um campo de <txt> com limite de (50 caracteres) para inserir um nome(String), Ramo(String)com limite de (50 caracteres), Tipo de serviço(String)com limite de (50 caracteres). Após clicar no botão "Agendar", após salvo deve mostrar uma mensagem "Serviço salvo com sucesso!". Caso não seja a primeira vez que está sendo executado, o usuário pode visualizar em um <dropdonw> com os serviços já criados. Sendo possível criar o serviço independente do ramo de atividade selecionado. Após salvar o serviço, os dados devem ser salvos no banco de dados, na tabela "Servicos". |
| Pré-Condição | O usuário deve ter ao menos uma empresa cadastrada.  | 
| Pós-Condição | Todos os dados devem ser salvos no banco de dados na tabela de "TBServicos".|
| Efeitos colaterais | Nenhum. |

## Requisito RF05 - Importar serviço
Condições | RF05 |
| ------------- | ------------- |
| Função  | Permite que o usuário importe serviços de qualquer ramo de atividade pretendido.  |
| Descrição| Possibilita o usuário importar, serviços de qualquer ramo de atividade desejado.|
| Entradas | Serviço já cadastrado no base de dados. |
| Origem| Feita a escolha do serviço selecionado no menu iniciar. |
| Destino  | Será redirecionado para a tela do menu iniciar. |
| Ação| Ao iniciar a ação o usuário deve selecionar a criação do serviço no requisito RF04 pode ser feita a importação de serviço para uma ramo distinto, clicando na botão importar serviços os dados do serviço importado será salvo no banco de dados, na tabela "Serviços". |
| Pré-Condição | O usuário deve abrir a aplicação e ter o cadastro do serviço já cadastrado no sistema.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Servicos".|
| Efeitos colaterais | Nenhum. |

## Requisito RF06 - Editar serviço
Condições | RF06 |
| ------------- | ------------- |
| Função  | Editar os campos de dados de serviços já preenchido pelo usuário.  |
| Descrição| Edição de serviços preenchido pelo usuário.|
| Entradas | Nome(String), Ramo(String), Tipo de serviço(String).|
| Origem| Após entrar no menu inicial, contendo um botão para fazer a edição do cadastro. |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao clicar neste botão, o usuário terá a capacidade de modificar e atualizar informações relacionadas a um determinado serviço. Isso inclui a possibilidade de modificar o Nome(String), Ramo(String), Tipo de serviço(String). Ao utilizar essa funcionalidade, certifique-se de revisar cuidadosamente as alterações antes de confirmar, pois as modificações feitas serão aplicadas imediatamente. O recurso de edição de serviço é uma ferramenta poderosa para manter suas informações atualizadas e precisas, garantindo que os clientes obtenham as informações mais recentes e precisas sobre os serviços que você oferece. Certifique-se de salvar as alterações feitas antes de sair da página para garantir que as atualizações sejam aplicadas corretamente.|
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | Nenhum.  |

## Requisito RF07 - Favoritar serviço
Condições | RF07 |
| ------------- | ------------- |
| Função  |.  |
| Descrição| .|
| Entradas | .|
| Origem| . |
| Destino  |. |
| Ação| .  | 
| Pós-Condição | .|
| Efeitos colaterais | Nenhum.  |

## Requisito RF08 - Excluir serviço
Condições | RF08 |
| ------------- | ------------- |
| Função  | .  |
| Descrição| .|
| Entradas | .|
| Origem| . |
| Destino  | . |
| Ação| .  | 
| Pós-Condição |.|
| Efeitos colaterais | Nenhum.  |

## Requisito RF09 - Criar agendamento
Condições | RF09 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a criação de agendamentos |
| Descrição| O usuário pode fazer a criação de agendamento.|
| Entradas | Nome(String), Telefone(String), Data(String),Horário(String), Serviços(String). |
| Origem| Após o menu iniciar  |
| Destino  | Será redirecionado para a tela do menu inicial. |
| Ação| Ao iniciar a ação, o usuário na tela de criação de agendamento, o mesmo deve preencher os campos necessários para criar Nome(string), telefone(string),Data(String),Horário(String), Serviços(String), ao clicar no botão em cor azul "Realizar agendamento" esses dados deverão ser armazenados no banco de dados na tabela (Agendamento) após o usuário criar o agendamento, será redirecionado para a aba de menu iniciar. |
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já feito.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | Nenhum. |

## Requisito RF10 - Editar agendamento
Condições | RF10 |
| ------------- | ------------- |
| Função  | .  |
| Descrição| .|
| Entradas | .|
| Origem| . |
| Destino  | . |
| Ação| .|
| Pré-Condição | | 
| Pós-Condição | |
| Efeitos colaterais | Nenhum. |

## Requisito RF11 - Excluir agendamento
Condições | RF11 |
| ------------- | ------------- |
| Função  |   |
| Descrição| |
| Entradas | |
| Origem| |
| Destino  |  |
| Ação | |
| Pré-Condição |  | 
| Pós-Condição | |
| Efeitos colaterais | Nenhum.  |

## Requisito RF12 - Alterar tema
Condições | RF12 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a alteração do tema (claro/escuro) para ser utilizado, no sistema.  |
| Descrição| O usuário pode fazer a alteração do tema do sistema.|
| Entradas | Tema a ser Utilizado: importar do SO ou claro ou escuro.|
| Origem| Tela de inicio. |
| Destino  | Tela de inicio |
| Ação | Ao iniciar o programa pela primeira vez, deve-se verificar qual o tema do SO e o utilizar. Essa informação será armazenada na chave "tema" do asyncStorage. Após na tela de menu opções será possível verificar os temas disponíveis "Dark mode","White mode" e "system default", assim que selecionar o um dos temas, deve-se alterar toda a aplicação deve se  modificar    |
| Pré-Condição | O cadastro do usuário já deve ter sido realizado.  | 
| Pós-Condição | O tema utilizado em todas as telas do aplicativo deve ser de acordo com a última escolha do usuário.|
| Efeitos colaterais | Nenhum. |


## Requisito RF13 - Criar Atendimentos
Condições | RF13 |
| ------------- | ------------- |
| Função  |   |
| Descrição| |
| Entradas | |
| Origem|  |
| Destino  | |
| Ação | |
| Pré-Condição |  | 
| Pós-Condição | |
| Efeitos colaterais | -  |

## Requisito RF14 - Copiar Texto de Atendimentos  
Condições | RF14 |
| ------------- | ------------- |
| Função  | Permite o usuário copiar textos genéricos de dados de algum atendimento.  |
| Descrição| O usuário pode fazer copiar textos genéricos de dados de algum atendimento para colar em outros aplicativos.|
| Entradas | O texto a ser inserido no novo campo .|
| Origem| Tela de agendamentos. |
| Destino  | Tela de menu Agendamentos. |
| Ação | Ao iniciar o a ação, deve-se verificar qual agendamento será feita a copia do texto, após a escolha o usuário poderá fazer a copia selecionado área a ser copiada utilizando o botão copiar do agendamento especificado, também podendo fazer a alteração do texto, sem modificar o código fonte. Após uma mensagem em pop-up "copiado com sucesso", após poderá ser colado em outras aplicações como chat de conversas.  |
| Pré-Condição | O usuário já deve ter feito um agendamento.  | 
| Pós-Condição | O usuário será redirecionado para tela de agendamentos .|
| Efeitos colaterais | Nenhum. |

## Requisito RF15 - Listar Clientes
Condições | RF15 |
| ------------- | ------------- |
| Função  | Permite que o usuário liste os clientes que tenham o agendamento dado como "Atendido".   |
| Descrição|  Permite que o usuário liste os clientes que tenham o agendamento dado como "Atendido", filtrando por Ano e Mes ou visualizando TODOS os dados cadastrados até o momento no aplicativo, sendo esses dados mostrados em ordem alfabética. |
| Entradas | Ano(int) Mes(int).|
| Origem| Tela Principal. |
| Destino  | Tela de Opções |
| Ação | Ao iniciar a ação, o usuário irá escolher entre os botões Picker Ano e Picker Mês para selecionar o filtro de ano e mês que ele deseja recuperar os dados, e por fim clicar no botão "Pesquisar" que irá realizar a pesquisa de acordo com o filtro de ano e mês, retornando os dados ao usuário. |
| Pré-Condição | Ter ao menos um agendamento com o Status "Atendido" para retornar um dado positivo e ter um estabelecimento cadastrado para ser possível navegar até a página de Opções.  | 
| Pós-Condição | O usuário vai poder visualizar todos dados pesquisados, sendo eles positivos ou não. |
| Efeitos colaterais | Nenhum.  |

## Requisito RF16 - Restaurar 
Condições | RF16 |
| ------------- | ------------- |
| Função  | Permite que o usuário restaure o sistema para o estado padrão.  |
| Descrição| Permite que o usuário restaure o sistema para o estado padrão, resetando todos os dados de estabelecimento, agendamentos, serviços, colaboradores, etc |
| Entradas | onPress() |
| Origem| Tela principal  |
| Destino  | Tela de Opções  |
| Ação | Ao iniciar a ação, o usuário pode pressionar o botão "Resetar", posteriormente irá mostrar uma mensagem explicando o que essa ação pode realizar, o quão perigosa ela é, pois essa ação irá EXCLUIR TODOS os dados cadastrados no sistema, de todas as tabelas do banco de dados, e se o usuário realmente deseja realizar a ação, clicando no Sim para confirmar ou no Cancelar para cancelar a ação. |
| Pré-Condição | Ter ao menos um estabelecimento cadastrado.  | 
| Pós-Condição | O usuário irá poder criar um novo estabelecimento, pois todos os dados terão sido apagados do sistema. |
| Efeitos colaterais | Nenhum. |

## Requisito RF17 - Fazer Backup
Condições | RF17 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça um backup do estado atual do aplicativo no dispositivo e também possa recuperá-lo posteriormente.  |
| Descrição| Permite que o usuário grave um backup do estado atual do aplicativo no dispositivo, sendo ele todos os dados cadastrados do estabelecimento, incluindo os agendamentos cadastrados e colaboradores e posteriormente ele pode também recuperar todos esses dados. |
| Entradas | Selecionar a pasta do dispositivo para salvar os dados da aplicação. |
| Origem| Tela de menu iniciar. |
| Destino  | Tela de Realizar backup. |
| Ação | Ao iniciar a ação, o usuário pode pressionar o botão "Fazer Backup" o usuário poderá escolher a pasta que deseja gravar os dados da aplicação, após o backup, deve conter uma função que coleta todos os dados de todas as tabelas do banco de dados, salva os dados com a biblioteca "FileSystem" do "expo file system", salvando o arquivo em formato "json" no próprio aparelho.  |
| Pré-Condição | O usuário deve ter o estabelecimento já cadastrado no sistema. | 
| Pós-Condição | Após, o usuário pode continuar usando o sistema normalmente, pois o backup estará feito e o usuário é livre para continuar exercendo as atividades normalmente, podendo restaurar o backup a qualquer momento desejado. |
| Efeitos colaterais | Nenhum.  |



# [Requisitos Não Funcionais de Usuário](#requisitos-não-funcionais-de-usuário)