# [Diagrama de Classes do Projeto](#diagrama-de-classes-do-projeto)

Empresa
| ------------- |
|  id: int          |
|  nome: string     |
|  cnpj: string     |
|  logotipo: string |
|  alterarNome(novoNome: string): void|
|  alterarCNPJ(novoCNPJ: string): void|
|  removerCNPJ(): void                |
|  alterarLogotipo(novoLogotipo: string): void |
|  removerLogotipo(): void            |
|  importarAtividades(atividades: List<Atividade>): void |


 Atividade  
| ------ |
|  id: int               |
|  nome: string          |
|  ramoAtividade: string |


<br><br>



### Classe Agendamentos

A classe Agendamentos será responsável por cadastrar os agendamentos no sistema para diversos tipos de empresas diferentes, cada empresa tem sua lista de agendamentos específica, podendo adicionar, excluir e editar os agendamentos cadastrados.
<br><br>

### Classe Empresas

A classe Empresas é responsável por cadastrar as empresas para posteriormente ser possível cadastrar agendamentos relacionados às empresas cadastradas, sendo possível adicionar ou remover as empresas.