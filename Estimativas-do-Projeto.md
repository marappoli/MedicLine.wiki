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
**Custo do projeto:** 460 * 70 = 32.200,00