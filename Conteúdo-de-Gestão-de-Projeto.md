## Modelo Canvas

![MEDICLINE](https://github.com/marappoli/MedicLine/assets/88863957/fa6ccc44-75b5-4644-9602-ca2d7d4a16a9)

## Gestão de Configuração de Software

### Itens de Configuração (ICS)
- ### Código fonte

    **Autor:** Guilherme Vieira e Marcella Rappoli

    **Descrição:** Refere-se aos arquivos que contêm a implementação do software em Javascript. Estes arquivos são a base do software, contendo todas as instruções necessárias para para compilar e construir o software.

   **Responsável:** Guilherme Vieira
  
    **Versão: 1.0**
    
- ### Bibliotecas e Frameworks

    **Autor:** Kenzo Sugai e Guilherme Vieira

    **Descrição:** A integração de bibliotecas e frameworks em um projeto de software pode agilizar o processo de desenvolvimento, reduzir a necessidade de escrever código do zero e aprimorar a qualidade e a consistência do código resultante. Esse método também permite aproveitar soluções já testadas e otimizadas, contribuindo para um desenvolvimento mais eficiente e confiável do sistema. Utilizaremos o React que nos permite componentização e renderização eficientes, além de possuir abordagem declarativa e comunidade ativa.

    **Responsável:** Guilherme Vieira
    
   **Versão: 1.0**
    
- ### Casos de teste

    **Autor:** Amanda Pollo e Kenzo Sugai

    **Descrição:** São conjuntos de entradas, condições de execução e resultados esperados que são usados para testar o software. Os casos de teste ajudam a garantir que o software atenda aos requisitos especificados e funcione corretamente em diferentes situações. Realizaremos testes de integração com os hospitais, testes de sistema e testes de aceitação do usuário.

    **Responsável:** Amanda Pollo    
 
    **Versão: 1.0**
    
- ### Documentação do algoritmo

    **Autor:** Kenzo Sugai

    **Descrição:** É um documento que contextualiza todo o funcionamento do código fonte, tanto os conceitos estruturais como também suas dependência externas. Utilizaremos ele para documentar todo o processo de criação e desenvolvimento do projeto.

    **Responsável:** Kenzo Sugai 
    
    **Versão:**1.0
    
- ### Documentação do projeto

    **Autor:** Amanda Pollo e Marcella Rappoli

    **Descrição:** É a documentação que descreve a estrutura, funcionalidades, requisitos e outras informações relevantes sobre o projeto de software como um todo. Ela fornece uma visão geral do projeto e é útil para desenvolvedores, gerentes de projeto e outras partes interessadas entenderem o contexto e os objetivos do software. Estamos utilizando a Wiki do GitHub para documentar as informações elaboradas durante o projeto.

    **Responsável:** Marcella Rappoli
   
    **Versão:** 1.0

- ### Projeto de arquitetura
    
    **Autor:** Kenzo Sugai e Marcella Rappoli

    **Descrição:** Refere-se aos documentos que descrevem a arquitetura de software do projeto, incluindo a diagramação da estrutura de componentes, as relações entre eles, as decisões arquiteturais tomadas e outras informações relevantes. O projeto de arquitetura é fundamental para garantir a consistência, escalabilidade e manutenibilidade do software.

    **Responsável:** Kenzo Sugai
   
    **Versão:** 1.0
    

- ### Projeto de dados

    **Autor:** Amanda Pollo e Guilherme Vieira
    Refere-se ao design e à estrutura dos dados utilizados pelo software. Isso inclui a definição de bancos de dados, esquemas de banco de dados, modelos de dados, entre outros artefatos relacionados aos dados manipulados pelo sistema. O projeto de dados é crucial para garantir a integridade, segurança e eficiência na manipulação de dados pelo software. Utilizaremos o Oracle DB devido à sua alta performance, segurança robusta e recursos avançados de escalabilidade.

    **Responsável:** Amanda Pollo
   
    **Versão:** 1.0

### Controle de Alterações

No nosso projeto, usamos o GitHub para controlar a versão da wiki, onde armazenamos e gerenciamos toda a documentação, incluindo manuais, guias e especificações técnicas. O GitHub oferece vantagens como registro de alterações para rastreabilidade, colaboração eficiente entre membros da equipe, revisão de código para garantir qualidade, e controle de acesso para segurança dos dados. Essa abordagem promove transparência, agilidade e integridade na gestão da documentação do projeto.

### Controle de Versão


## Estimativa baseada em Pontos de UC

| UC | Tipo de interação | Regras de Negócio | Entidades | Tipos de Manipulação | Total de PNAs | Coeficiente | PA | DA | PUC |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| UC01: Realizar Login| 3 | 1 | 1 | 1 | 6 | 1 | 6 | 23 | 3.8 |
| UC02: Realizar Cadastro| 3 | 1 | 1 | 2 | 7 | 1 | 7 | 23 | 4.5 |
| UC03: Consultar hospitais próximos| 3 | 2 | 2 | 4 | 11 | 1 | 10 | 23 | 7.2 |
| UC04: Consultar tempo de espera | 3 | 2 | 2 | 4 | 11 | 1 | 10 | 23 | 7.2 |



**Total de PUC =** 22.7 (Arredondando 23)

### Descrições

**UC01: Realizar Login**:<br>
* **Tipo de Interação:** Humano - Interface Gráfica
* **Regras de Negocio:** Validação de credenciais, autenticação de usuário
* **Entidade:** Paciente
* **Tipo de Manipulação:** Leitura

**UC02: Realizar Cadastro**:<br>
* **Tipo de Interação:** Humano - Interface Gráfica
* **Regras de Negocio:** Validação de informações de cadastro, criação de conta
* **Entidade:** Paciente
* **Tipo de Manipulação:** Criação

**UC03: Consultar hospitais próximos**:<br>
* **Tipo de Interação:** Humano - Interface Gráfica
* **Regras de Negocio:** Geolocalização, busca de hospitais próximos
* **Entidade:** Hospital
* **Tipo de Manipulação:** Leitura 

**UC04: Consultar tempo de espera**:<br>
* **Tipo de Interação:** Humano - Interface Gráfica
* **Regras de Negocio:** Obtenção de informações em tempo real, apresentação de tempo de espera
* **Entidade:** Senha
* **Tipo de Manipulação:** Leitura


### Esforço, prazo e custo do projeto

Valor por hora trabalhada: R$ 70/hora
Jornada de trabalho: 8 horas/dia e 20h/PUC
Funcionários: 4

**Esforço:** 20 * 23 = 460 horas <br>
**Prazo:** 460 / (8 * 4) = 15 dias <br>
**Custo do projeto:** R$ 460 * 70 = 32.200,00