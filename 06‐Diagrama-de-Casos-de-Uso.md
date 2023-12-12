# [Diagrama de caso de uso](#Diagrama-de-caso-de-uso)

As funcionalidades que o usuário poderá executar no sistema serão descritas nesta seção. Na figura abaixo, será exibido um diagrama de casos de uso do sistema desenvolvido, mostrando todas as possibilidades de utilização que o usuário poderá exercer.<br><br>

![Diagrama de Casos de Uso](https://github.com/ChavesSWDev/LembraApp/blob/master/assets/Imagens/entregAgora.png)<br><br>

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
| Descrição| Inserção dos dados fornecidos pelo usuário de acordo com as especificações de cada campo do sistema. |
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
| Ação| Ao iniciar a ação o usuário pode fazer modificações em seu cadastro podendo modificar os campos nome(String), importação de atividades de outros ramos(String), porém podendo excluir somente os campos CNPJ e logotipo permanentemente. Para salvar as modificações pressionar o botão "SALVAR", após salvar, os dados do cadastro serão atualizados e mostrado pra o usuário. Após salvar os dados, deveram ser armazenados no banco de dados na tabela "Estabelecimentos". |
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
| Ação| Ao iniciar a ação pela primeira vez, deve-se ter já cadastrado no sistema uma empresa de algum ramo, como pode ver no RF02, a partir desse ponto ao clicar no botão "NOVO SERVIÇO" abrirá um campo de <txt> com limite de (50 caracteres) para inserir um nome(String), Ramo(String)com limite de (50 caracteres), Tipo de serviço(String)com limite de (50 caracteres). Após clicar no botão "Agendar", após salvo deve mostrar uma mensagem "Serviço salvo com sucesso!". Caso não seja a primeira vez que está sendo executado, o usuário pode visualizar em um <dropdown> com os serviços já criados. Sendo possível criar o serviço independente do ramo de atividade selecionado. Após salvar o serviço, os dados devem ser salvos no banco de dados, na tabela "Servicos". |
| Pré-Condição | O usuário deve ter ao menos uma empresa cadastrada.  | 
| Pós-Condição | Todos os dados devem ser salvos no banco de dados na tabela de "Servicos".|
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
| Função  | Permite que o usuário adicione os serviços nos favoritos.  |
| Descrição| Permite que o usuário adicione e salve serviços nos seu favoritos podendo consulta-los a qualquer momento.|
| Entradas | Nenhuma.|
| Origem| Tela de menu iniciar. |
| Destino  | Tela de favoritos. |
| Ação| Ao iniciar a ação  o usuário deve selecionar o tipo de serviço, que será adicionado aos favoritos, após o serviço ser selecionado ao clicar no botão "FAVORITO" o serviço especificado deve-se aparecer um mensagem "salvo em favoritos" após os dados serão salvos na tabela "Servicos".| 
| Pré-Condição | O usuário deve abrir a aplicação e ter ao menos um serviço já cadastrado no sistema.  | 
| Pós-Condição | O serviço selecionado já estará disponível na lista de favoritos.|
| Efeitos colaterais | Nenhum.  |

## Requisito RF08 - Excluir serviço
Condições | RF08 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a exclusão de um serviço.  |
| Descrição| Permite que o usuário faça a exclusão de um serviço cadastrado no sistema.|
| Entradas | Nenhuma.|
| Origem| Tela de menu inicial. |
| Destino  | Tela de Agendamentos. |
| Ação| Ao iniciar a ação o usuário pode selecionar qual serviço deseja excluir. Ao pressionar o botão "EXCLUIR" deve-se excluir permanentemente o serviço, do sistema não podendo ser recuperado caso não tenha feito um backup RF017. Posterior mente salvando as atualizações de exclusão no banco dados.| 
| Pré-Condição | O usuário deve ter ao menos um serviço cadastrado no sistema. | 
| Pós-Condição | O serviço será excluído permanentemente do sistema.|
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
| Pré-Condição | O usuário deve abrir a aplicação e ter seu cadastro já realizado.  | 
| Pós-Condição | Será armazenado no banco de dados na tabela "Estabelecimentos".|
| Efeitos colaterais | Nenhum. |

## Requisito RF010 - Editar Agendamento
Condições | RF010 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a edição do seu agendamento.  |
| Descrição| Permite que o usuário faça modificações em seu agendamento.|
| Entradas | Nome(String), Telefone(String), Data(String),Horário(String), Serviços(String).|
| Origem| Tela de menu inicial. |
| Destino  | Tela de Agendamentos. |
| Ação| Ao iniciar a ação o usuário pode fazer a modificação dos dados de um agendamento especifico selecionado, ao selecionar o agendamento desejado para edição. Posteriormente podendo modificar Nome(String), Telefone(String), Data(String),Horário(String), Serviços(String). Após os dados modificados serão salvos no banco de dados na tabela "Agendamentos".|
| Pré-Condição | O usuário deve ter ao menos um agendamento já realizado no sistema. | 
| Pós-Condição | Os dados serão salvos no banco de dados na tabela "Agendamentos". |
| Efeitos colaterais | Nenhum. |

## Requisito RF011 - Excluir Agendamento
Condições | RF011 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a exclusão de agendamentos.|
| Descrição| Permite que o usuário faça a exclusão permanentemente de um agendamento.|
| Entradas | Nenhuma.|
| Origem| Tela de agendamentos.|
| Destino| Tela de agendamentos. |
| Ação | Ao iniciar a ação o usuário, poderá escolher qual agendamento deseja excluir de sua lista de agendamentos. Posteriormente pressionando o botão "EXCLUIR AGENDAMENTO", deve-se excluir somente os dados do agendamento após é excluído da base de dados e o usuário não poderá recupera-lo, após os dados serão atualizados no banco de dados.|
| Pré-Condição | Será necessário que o usuário tenha um agendamento já cadastrado na base de dados. | 
| Pós-Condição | O agendamento selecionado será excluído permanentemente do sistema.|
| Efeitos colaterais | Nenhum.  |

## Requisito RF012 - Alterar tema
Condições | RF012 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a alteração do tema (claro/escuro) para ser utilizado, no sistema.  |
| Descrição| O usuário pode fazer a alteração do tema do sistema.|
| Entradas | Tema a ser Utilizado: importar do SO ou claro ou escuro.|
| Origem| Tela de Inicial. |
| Destino  | Tela de Inicial. |
| Ação | Ao iniciar o programa pela primeira vez, deve-se verificar qual o tema do SO e o utilizar. Essa informação será armazenada na chave "tema" do asyncStorage. Após na tela de menu opções será possível verificar os temas disponíveis "_Dark mode_" ou "_White mode_", assim que selecionar o um dos temas, deve-se alterar todo tema da aplicação deve modificar-se para o tema selecionado.   |
| Pré-Condição | O cadastro do usuário já deve ter sido realizado.  | 
| Pós-Condição | O tema utilizado em todas as telas do aplicativo deve ser de acordo com a última escolha do usuário.|
| Efeitos colaterais | Nenhum. |


## Requisito RF013 - Vincular Colaborador
Condições | RF013 |
| ------------- | ------------- |
| Função  |  será possível vincular colaborador a um serviços. |
| Descrição| Permite que o usuário Adicione um colaborador a algum determinado serviço. |
| Entradas |nome(strin)|
| Origem| Tela de menu inicial. |
| Destino  | Tela de opções. |
| Ação |Ao iniciar a ação o usuário, pode vincular um colaborador com um serviço já cadastrado no sistema, o usuário pode fazer a criação do colaborador Nome(string), ao pressionar o botão o usuário pode vincular um colaborador a um serviço. Ao pressionar no "TextBox" pode selecionar os colaboradores disponíveis para aquele determinado serviço. Após os dados deve-se ser salvo no banco de dados na tabela "Colaboradores" . |
| Pré-Condição | Deve-se ter no mínimo um serviço já cadastrado na base de dados.  | 
| Pós-Condição | O usuário poderá ver os colaboradores vinculados no seu agendamento.|
| Efeitos colaterais | Nenhum.  |

## Requisito RF014 - Copiar Texto de Agendamento  
Condições | RF014 |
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

## Requisito RF015 - Listar Clientes
Condições | RF015 |
| ------------- | ------------- |
| Função  | Permite que o usuário liste os clientes que tenham o agendamento dado como "Atendido".   |
| Descrição|  Permite que o usuário liste os clientes que tenham o agendamento dado como "Atendido", filtrando por Ano e Mês ou visualizando todos os dados cadastrados até o momento no aplicativo, sendo esses dados mostrados em ordem alfabética. |
| Entradas | Ano(int), Mês(int).|
| Origem| Tela Inicial . |
| Destino  | Tela de Opções |
| Ação | Ao iniciar a ação, o usuário irá escolher entre os botões "Picker" Ano e "Picker" Mês para selecionar o filtro de ano e mês que ele deseja recuperar os dados. Ao pressionar o botão "Pesquisar"  deve-se realizar a pesquisa de acordo com o filtro de ano e mês, retornando os dados ao usuário ano e mês, caso o mês ou ano não tenha agendamentos deve-se aparecer uma mensagem simples com  a data da pesquisa "Desculpe, não há dados para essa data". Posteriormente será redirecionado pra fazer uma nova pesquisa. |
| Pré-Condição | Ter ao menos um agendamento com o Status "Atendido" para retornar um dado positivo e ter um estabelecimento cadastrado para ser possível navegar até a página de Opções.  | 
| Pós-Condição | O usuário vai poder visualizar todos dados pesquisados, sendo eles positivos ou não. |
| Efeitos colaterais | Nenhum.  |

## Requisito RF016 - Restaurar 
Condições | RF016 |
| ------------- | ------------- |
| Função  | Permite que o usuário restaure o sistema para o estado padrão.  |
| Descrição| Permite que o usuário restaure o sistema para o estado padrão, resetando todos os dados de estabelecimento, agendamentos, serviços, colaboradores. |
| Entradas | Nenhuma. |
| Origem| Tela principal  |
| Destino  | Tela de Opções  |
| Ação | Ao iniciar a ação, o usuário pode pressionar o botão "Resetar", posteriormente irá mostrar uma mensagem explicando o que essa ação pode realizar, o quão perigosa ela é, pois essa ação irá EXCLUIR TODOS os dados cadastrados no sistema, de todas as tabelas do banco de dados, e se o usuário realmente deseja realizar a ação, clicando no Sim para confirmar ou no Cancelar para cancelar a ação. |
| Pré-Condição | Ter ao menos um estabelecimento cadastrado.  | 
| Pós-Condição | O usuário irá poder criar um novo estabelecimento, pois todos os dados terão sido apagados do sistema. |
| Efeitos colaterais | Nenhum. |

## Requisito RF017 - Fazer Backup
Condições | RF017 |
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


## Requisito RF018 - Restaurar Backup
Condições | RF018 |
| ------------- | ------------- |
| Função  | Permite que o usuário faça a restauração de um backup salvo em seus arquivos. |
| Descrição | Permite que o usuário faça a restauração de um backup salvo em seus arquivos. Podendo selecionar backups salvos em seu dispositivo.|
| Entradas | Nenhuma. |
| Origem| Tela de menu iniciar. |
| Destino| Tela de Restaurar Backup.|
| Ação| Ao iniciar a ação o usuário deve ter um backup salvo em seus arquivos no dispositivo, caso não tenha nenhum backup não será possível fazer a restauração. Posteriormente o usuário contendo um backup salvo em seus arquivos, na tela de "Restaurar Backup", ao pressionar o botão "Restaurar Backup" deve-se aparecer um pop-up com mensagem "Essa ação irá fazer com que todos os dados cadastrados no seu aparelho neste momento, sejam substituídos pelos dados que estão no backup", abaixo um botão "REALIZAR BACKUP", deve-se aparecer um pop-up com mensagem "Backup restaurado com sucesso!". Após todos os  dados serão substituídos para os dados do novo backup.|
| Pré-Condição | O usuário deve ter salvo em seu dispositivo ao menos um backup.| 
| Pós-Condição | Todos os dados do backup selecionado serão substituíram os antigos dados do sistema. |
| Efeitos colaterais | Nenhum. |


# [Requisitos Não Funcionais](#requisitos-não-funcionais-de-usuário)

RNF01 - Portabilidade
O sistema deve ser executado por qualquer plataforma que utiliza uma rede de dados, internet e/ou navegador com browser.

RNF02 - Segurança
As informações devem ser armazenadas de forma segura.

RNF03 - Usabilidade
A interface do usuário deve ser de fácil utilização, de modo que os usuários possam realizar as ações de apresentar funções, cadastrar empresas e editar cadastros sem dificuldades.

RNF04 - Compatibilidade
O sistema deve ser compatível com uma variedade de navegadores web e dispositivos móveis, garantindo uma experiência consistente para todos os usuários.

RNF05 - Disponibilidade
Deve estar disponível 24 horas por dia, 7 dias por semana, com um tempo de inatividade mínimo planejado para manutenção.

RNF06 - Escalabilidade 
Deve ser capaz de se adaptar ao crescimento futuro, tanto em termos de quantidade de usuários quanto de dados.
