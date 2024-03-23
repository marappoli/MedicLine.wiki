## Definição de Projeto

***

Nos dias de hoje, a eficiência no acesso aos serviços de saúde é uma preocupação central para instituições médicas e cidadãos, como é possível observar na seguinte [matéria da CNN](https://www.cnnbrasil.com.br/saude/fila-de-espera-e-a-principal-reclamacao-de-pacientes-do-sus-em-sp-diz-pesquisa/). Longas esperas em filas para consultas, exames e vacinas podem ser frustrantes e até mesmo prejudiciais para a saúde pública, como apresentado pela [Exame](https://exame.com/brasil/espera-de-mais-de-2-horas-atinge-75-dos-hospitais-privados-de-sp/). Para abordar esse desafio, propomos o desenvolvimento de um aplicativo móvel de gerenciamento de filas hospitalares. O objetivo principal deste projeto é fornecer aos usuários informações em tempo real sobre o status das filas de espera em hospitais próximos, permitindo que escolham o local com a menor espera para seus serviços de saúde.

## Produtos de Reuso

***

### Reusos de Componentes

* Framework de Interface de Usuário (UI): React Native
> Para construir interfaces de usuário consistentes e responsivas para dispositivos móveis.

* Banco de Dados: MySQL
> Para armazenar e gerenciar dados dos pacientes, médicos e agendamentos.

* APIs de Geolocalização: Google Maps API
> Para ajudar os usuários a encontrar facilmente hospitais, clínicas e postos de saúde próximos.

* Sistema de Autenticação e Autorização: Firebase Authentication
> Para proteger informações sensíveis dos pacientes e médicos.

* Componentes de Agendamento: FullCalendar 
> Para permitir que os usuários marquem consultas e gerenciem seus horários de forma eficiente.

* Notificações Push: Firebase Cloud Messaging
> Para enviar lembretes de consulta e atualizações importantes aos pacientes e médicos.

* Testes Automatizados: Jest
> Para garantir a qualidade e a robustez da aplicação, reduzindo a necessidade de teste manual repetitivo

* Logs e Monitoramento: ELK Stack (Elasticsearch, Logstash, Kibana)
> Para rastrear o desempenho da aplicação, identificar problemas rapidamente e melhorar a experiência do usuário.

### Reuso de Objetos e Funções

* Gestão de Filas e Tempo de Espera: Filas de prioridade
> Para otimizar o fluxo de pacientes e minimizar os tempos de espera.

## Técnicas

***

* Padrões de Projeto e Padrões de Arquitetura
> MVC, cliente-servidor

* Frameworks de Aplicação
> Conjuntos de classes

* Desenvolvimento Baseado em Componentes
> Diminui a complexidade e permite que cada componente empregado seja focado em apenas uma funcionalidade ou um conjunto de funcionalidades semelhantes.

* Orientação a Serviços
> Integra muitas tecnologias, ferramentas e usa serviços diversos.

***

## Backlog do Produto

| ID | Descrição | Funcionalidade |
| :-: | :-: | :-: |
| H1 | Como usuário, quero poder fazer login na aplicação para acessar informações personalizadas. | Realizar Login |
| H2 | Como usuário, quero poder me cadastrar na aplicação para obter acesso personalizado aos recursos. | Realizar Cadastro |
| H3 | Como usuário, quero poder consultar os hospitais próximos à minha localização. | Consultar hospitais próximos |
| H4 | Como usuário, quero poder consultar o tempo de espera para consultas médicas em hospitais específicos. | Consultar tempo de espera | 

## Backlog do Produto Inicial
| ID | Funcionalidade | Prioridades |
| :-: | :-: | :-: |
| 1 | Realizar Login | Média |
| 2 | Realizar Cadastro | Média |
| 3 | Consultar hospitais próximos | Muito Alta |
| 4 | Consultar tempo de espera | Muito Alta |

***

## Referências

[Reclamação Filas de Hospitais](https://www.cnnbrasil.com.br/saude/fila-de-espera-e-a-principal-reclamacao-de-pacientes-do-sus-em-sp-diz-pesquisa/)

[Alta espera em Filas Hospitalares](https://exame.com/brasil/espera-de-mais-de-2-horas-atinge-75-dos-hospitais-privados-de-sp/)

***
