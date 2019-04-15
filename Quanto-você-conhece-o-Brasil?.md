## 1. Objetivo

O programa contido neste git tem como objetivo demonstrar uma aplicação prática para os algoritmos de busca sequencial aprendidos no primeiro módulo da disciplina Estrutura de Dados II.

## 2. Algoritmos
Foram usados:
* **Move to Front ou Mover para frente**: Esse algoritmo "joga" para o inicio da estrutura de dados o elemento pesquisado, assumindo que este é pesquisado com frequência.
* **Busca Sequencial com Sentinela**: Consiste em precorrer sequencialmente a estrutura de dados comparando os elementos até que encontre o elemento que se deseja buscar ou a sentinela. A sentinela é um elemento inserido po final da estrutura de dados a ser feita a busca.

## 3. Dicionário
* Variáveis

| Nome |       Função de Origem      | Tipo |
|:----:|:--------------------:|:----:|
| counter | global |  int(global)    |
| guessing | global | list<pair<int,string>> |
| entries | playGame | list<string>(Global) |
| municipios | main/loadMunicipios | vector<string> |
| data | loadMunicipios | json(local) |
| entry | doWhatChildDo/loadEntries | string(local) |
| c | putFile | const char * |
| fp | putFile | FILE * |
| time | countTime | int(local)|
| guessing | saveGuessing | string(local) |
| i | sequencialSearch | unsigned int(local) |
| positon | countScore/showReport | int(local)|
| aux | moveToforward | string |
| top_guessed | showReport/getTopGuessed | vector<pair<int,string>>|
| rusage | showReport | struct|
| time_search | showReport | double |
| bigger | getTopGuessed | pair<int,string> |
| remove_element | getTopGuessed | ::iterador |

<sub>_***as variaveis que tiverem mais de uma função na coluna de função de origem são criadas em mais de uma função.**_<sub></br>


* Funções

| Assinatura |       Descrição      | Return |
|:----:|:--------------------:|:------:|
| calcTime(const struct &, const struct &)|  | double |
| cleanData(string s) |  | json |
| countScore(vector<string> v, string s)|  | void |
| countTime() |  | int |
| doWhatChildDo(pid_t d) |  | void |
| doWhatDadDo(pid_t c) |  | void |
| exitGame() |  | void |
| getData() |  | string |
| getEntries() |  | void |
| getTopGuessed(list<pair<int, string>> l) |  | vector<pair<int,string>> |
| loadEntries() |  | void |
| loadMunicipios() |  | vector <string> |
| moveToforward(vector<string> m, int p) |  | void |
| playGame(vector <string> m) |  | void |
| printMenu() | | void |
| putFile(string e) |  | void |
| reportGame(vector<string> m) |  | void |
| saveGuessing(list<pair<int,string>> g) |  | void |
| sequencialSearch(vector<string> m, string g) |  | int |
| showReport(vector<string> m, list<pair<int, string>> g) |  | void |
| stringPattern(string s) | | string |



## 4. Funcionamento
O código descreve um jogo simples que testa os conhecimentos do usuário a cerca dos municípios do Brasil. O usuário terá 1 minuto para acertar o máximo de municípios que conseguir, recebendo no fim seu score(quantidade de acertos) e a possibilidade de visualizar um relatório sobre o tempo de execução das operações de busca.