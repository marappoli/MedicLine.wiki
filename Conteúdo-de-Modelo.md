##  Modelo Processo Negócio As Is 
![diagrama-as-is-foto](https://github.com/marappoli/MedicLine/assets/105222261/9e2ad312-17f4-489b-aaf5-cc62c383e896)
***
##  Modelo Processo Negócio To Be 
![futuro-diagrama-tobe drawio](https://github.com/marappoli/MedicLine/assets/105222261/dd28609e-9298-4923-bb49-3059b1025797)

## Detalhamentos das Tarefas

### Realizar o login
* **Dados de entrada:** Nome de Usuário e Senha
* **Detalhamento:** Caso o usuário possua um cadastro, realiza o login
* **Dados de saída:** Informações do usuário

### Realizar cadastro
* **Dados de entrada:** Informações requeridas do Sistema
* **Detalhamento:** Caso o usuário não possuir um cadastro, realizar o cadastro
* **Dados de saída:** Informações do usuário

### Consultar hospitais próximos
* **Dados de entrada:** Localização fornecida pelo Sistema
* **Detalhamento:** Através do aplicativo, o usuário poderá localizar hospitais próximos a ele
* **Dados de saída:** Localização do hospital

### Consultar tempo de espera nas filas do hospital desejado
* **Dados de entrada:** Tempo de espera fornecido pelo Sistema
* **Detalhamento:** O Sistema MedicLine irá fornecer para o usuário o tempo de espera nas filas
* **Dados de saída:** Tempo de espera do hospital

### Obter informações do usuário
* **Dados de entrada:** Informações fornecidas pelo usuário
* **Detalhamento:** Através do aplicativo, o usuário poderá verificar o tempo de espera nas filas do hospital
* **Dados de saída:** Informações do usuário

### Inserir usuário
* **Dados de entrada:** Informações fornecidas através do cadastro
* **Detalhamento:** Após o envio dos dados solicitados, realiza o cadastro do usuário
* **Dados de saída:** Informações do cadastro

### Obter hospitais próximos:
* **Dados de entrada:** Localização fornecida pelo sistema do hospital
* **Detalhamento:** O Sistema MedicLine irá receber as informações de localização fornecido pelo Sistema do Hospital
* **Dados de saída:** Localização do hospital

### Obter tempo de espera
* **Dados de entrada:** Tempo de espera das filas fornecido pelo Sistema do Hospital
* **Detalhemento:** O Sistema MedicLine irá receber as informações de tempo de espera fornecido pelo Sistema do Hospital
* **Dados de saída:** Tempo de espera das filas

### Obter localização do hospital 
* **Dados de entrada:** Localização do hospital 
* **Detalhamento:** O Sistema do Hospital fornece as informações de localização e manda para o Sistema MedicLine
* **Dados de saída:** Localização do hospital

### Obter tempo de espera nas filas
* **Dados de entrada:** Tempo de espera nas filas
* **Detalhamento:** O Sistema do Hospital fornece as informações de tempo de espera na fila e manda para o Sistema MedicLine
* **Dados de saída:** Tempo de espera nas filas
***

##  Diagrama de Casos de Uso

![WhatsApp Image 2024-03-14 at 20 33 16](https://github.com/marappoli/MedicLine/assets/105222261/084a77c8-dc6e-4334-bc85-ed6b4afbd5a1)
***
## Especificações de Casos de Uso

### UC - 01 | Realizar Login 🔖

**Ator Principal:** Usuário

**Pré-condições:** O usuário ter cadastro no MedicLine

**Pós-condições:** Se as credenciais forem válidas, o usuário estará autenticado e poderá acessar as funcionalidades do aplicativo. Se as credenciais forem inválidas, o usuário terá a oportunidade de tentar fazer login novamente.

**Fluxo Principal:**
1. O usuário abre o aplicativo MedicLine.
2. O sistema exibe a tela de login.
3. O usuário insere seu nome de usuário e senha nos campos apropriados.
4. O usuário seleciona a opção "Entrar" ou pressiona o botão de login.
5. O sistema verifica as credenciais do usuário.
6. Se as credenciais estiverem corretas, o sistema autentica o usuário e o redireciona para a tela principal do aplicativo.

**Fluxo Secundário:**
- 6a. Se o usuário inserir credenciais inválidas:
- O MedicLine exibe uma mensagem de erro informando ao usuário que as credenciais fornecidas estão incorretas.
- O usuário tem a opção de tentar novamente ou redefinir a senha.
- Se o usuário optar por tentar novamente: O fluxo de login é reiniciado a partir do passo 3.

### UC - 02 | Realizar Cadastro 🔖

**Ator Principal:** Usuário

**Pré-condições:** O aplicativo MedicLine está instalado no dispositivo do usuário.

**Pós-condições:** Se o cadastro for bem-sucedido, o usuário terá uma conta criada no MedicLine e poderá fazer login no aplicativo. Se ocorrerem erros durante o cadastro, o usuário terá a oportunidade de corrigi-los e tentar novamente.

**Fluxo Principal:**
1. O usuário abre o aplicativo MedicLine.
2. O sistema exibe a tela de cadastro.
3. O usuário preenche os campos obrigatórios do formulário de cadastro, incluindo nome completo, endereço de e-mail, número de telefone, data de nascimento e senha desejada.
4. O usuário seleciona a opção "Enviar" ou pressiona o botão de cadastro.
5. O sistema verifica se todas as informações fornecidas estão corretas e válidas.
6. Se os dados estiverem corretos, o sistema cria uma conta para o usuário e o redireciona para a tela de confirmação de cadastro.

**Fluxo Secundário:**
- 6a. Se o usuário inserir informações inválidas:
- O MedicLine exibe uma mensagem de erro informando ao usuário que algumas informações fornecidas são inválidas ou estão em um formato incorreto.
- O usuário é solicitado a corrigir as informações incorretas.
- O fluxo de cadastro é interrompido até que todas as informações sejam corrigidas.
- Após a correção das informações, o fluxo de cadastro é retomado a partir do passo 4 do fluxo principal.

### UC - 03 | Consultar Hospitais Próximos 🔖

**Ator Principal:** Usuário

**Pré-condições:** O usuário está autenticado no aplicativo MedicLine.

**Pós-condições:** O usuário pode visualizar os hospitais próximos à sua localização atual no aplicativo MedicLine. O usuário pode acessar informações adicionais sobre cada hospital, conforme necessário.

**Fluxo Principal:** 
1. O usuário abre o aplicativo MedicLine.
2. O sistema exibe a tela principal do aplicativo.
3. O usuário seleciona a opção de consulta de hospitais próximos.
4. O sistema obtém a localização atual do usuário usando os recursos de geolocalização do dispositivo.
5. O sistema busca e lista os hospitais próximos à localização do usuário.
6. O usuário visualiza a lista de hospitais exibidos na tela.
7. O usuário pode selecionar um hospital específico para ver mais detalhes, como endereço, informações de contato e serviços oferecidos.

**Fluxo Secundário:**
- 5a. Se não houver hospitais próximos encontrados:
- O MedicLine exibe uma mensagem informando ao usuário que não foram encontrados hospitais próximos na região.
- O caso de uso é encerrado.

### UC - 04 | Consultar Tempo de Espera 🔖

**Ator Principal:** Usuário

**Pré-condições:** O usuário está autenticado no aplicativo MedicLine e visualizou a lista de hospitais próximos.

**Pós-condições:** O usuário pode acessar o tempo de espera estimado para pronto atendimento em um hospital específico no aplicativo MedicLine. O usuário pode usar essas informações para tomar uma decisão informada sobre onde buscar atendimento médico.

**Fluxo Principal:**
1. O usuário abre o aplicativo MedicLine.
2. O sistema exibe a tela principal do aplicativo.
3. O usuário seleciona a opção de consulta de hospitais próximos e visualiza a lista de hospitais.
4. O usuário seleciona um hospital específico da lista para ver mais detalhes.
5. O sistema exibe informações adicionais sobre o hospital, incluindo os serviços oferecidos e o tempo de espera atual.


**Fluxo Secundário:**
- 5a. Se não houver informações disponíveis:
- O MedicLine exibe uma mensagem informando ao usuário que não foram encontrados informações sobre o tempo do espera do hospital selecionado.
- O caso de uso é encerrado.

***

## História do Usuário

### H1: Como usuário, quero poder fazer login na aplicação para acessar informações personalizadas.
**Critérios de aceite:**
- Como usuário, devo ser capaz de inserir meu nome de usuário e senha na tela de login.
- Deve haver uma opção para recuperar a senha, que me permita redefinir minha senha por e-mail, se necessário.
- Se as credenciais de login estiverem corretas, devo ser autenticado e redirecionado para a tela principal do aplicativo.
- Se as credenciais de login estiverem incorretas, devo receber uma mensagem de erro indicando que as credenciais são inválidas.

### H2: Como usuário, quero poder me cadastrar na aplicação para obter acesso personalizado aos recursos.
**Critérios de aceite:**
- Deve haver um formulário de cadastro que solicite informações como nome completo, e-mail, número de telefone, data de nascimento e senha desejada.
- Todos os campos obrigatórios do formulário de cadastro devem ser claramente indicados.
- Ao enviar o formulário de cadastro, os dados fornecidos devem ser validados para garantir que estejam corretos e completos.
- Após o cadastro bem-sucedido, devo receber uma confirmação de que minha conta foi criada com sucesso e ser redirecionado para a tela de login.

### H3: Como usuário, quero poder consultar os hospitais próximos à minha localização.
**Critérios de aceite:**
- Ao selecionar a opção de consulta de hospitais próximos, devo ser capaz de visualizar uma lista de hospitais próximos à minha localização atual.
- Os hospitais listados devem incluir informações básicas, como nome, endereço e distância.
- Devo ter a opção de selecionar um hospital específico para ver mais detalhes sobre ele.
- Se a localização estiver desativada, devo receber uma mensagem informando que preciso ativá-la para usar esse recurso.

### H4: Como usuário, quero poder consultar o tempo de espera para consultas médicas em hospitais específicos.
**Critérios de aceite:**
- Ao selecionar um hospital específico, devo ser capaz de visualizar o tempo de espera estimado para consultas médicas oferecidos nesse hospital.
- As informações de tempo de espera devem ser atualizadas regularmente para refletir a situação atual.
- Se o tempo de espera para um serviço específico não estiver disponível no momento, devo receber uma mensagem informando que as informações não estão disponíveis.



## Requisitos Não Funcionais

***1. Segurança***
   - Apenas a MedicLine tera acesso a informações de login dos usuários;
   - Apenas os hospitais terão acesso a informações sensiveis dos pacientes.

***2. Desempenho***
   - Tempo de resposta máximo de 2 segundos para consultas de informações de fila e hospitais;
   - Capacidade de suportar picos de tráfego, como durante emergências de saúde pública, mantendo o tempo de resposta aceitável.

***3. Escalabilidade***
   - O sistema deve ser capaz de aumentar sua capacidade para lidar com um aumento repentino no número de usuários sem diminuição significativa do desempenho.

***4. Disponibilidade***
   - Disponibilidade de serviço 100% do tempo.

***5. Confiabilidade***
   - Mínimo de 99% de precisão nas informações sobre filas de espera e disponibilidade de hospitais;
   - Implementação de mecanismos de monitoramento de sistema para identificar e corrigir rapidamente quaisquer falhas ou problemas.

***6. Compatibilidade***
   - Compatibilidade com uma variedade de sistemas operacionais móveis, incluindo iOS e Android, em várias versões;
   - Suporte para diferentes tamanhos de tela e resoluções em dispositivos móveis.

***7. Usabilidade***
   - Interface intuitiva e de fácil navegação, com recursos de busca e filtragem claros para os usuários.

***8. Interoperabilidade***
   - Capacidade de integração com os sistemas dos hospitais para obter informações em tempo real sobre as filas de espera.

***9. Banco de Dados***
   - Banco de dados robusto e escalável para armazenar informações sobre hospitais, filas de espera, usuários e outras informações relevantes;
   - Uso de técnicas de otimização de banco de dados para garantir recuperação rápida de informações e consultas eficientes.

***10. Reusabilidade***
   - Capacidade de reutilização do serviço em qualquer situação necessária para o usuário.
