## Métricas de Funcionamento do Serviço Obter Dados do Hospital:

###  **SLA: Integrabilidade: Capacidade de integração com sistemas hospitalares e bases de dados externas**:
   - **Métrica**: Proporção de solicitações de dados bem-sucedidas em relação ao total de solicitações.
   - **Alerta**: Se a taxa de sucesso cair abaixo de 98% durante um período de 1 hora.
   - **Possível incidência**: Problemas de conectividade com os sistemas hospitalares ou bases de dados externas.
   - **Ações corretivas**: Investigar problemas de conectividade, ajustar a integração com os sistemas hospitalares ou verificar a qualidade dos dados externos.

### **SLA: Tempo de resposta: Máximo de 800ms para obter os dados do hospital**:
   - **Métrica**: Tempo médio que o serviço leva para responder às solicitações de dados.
   - **Alerta**: Se o tempo médio de resposta exceder 800ms durante um período de 15 minutos.
   - **Possível incidência**: Sobrecarga nos servidores, problemas de rede ou ineficiências no código do serviço.
   - **Ações corretivas**: Otimizar consultas, ajustar recursos do servidor, ou revisar o código para melhorar a eficiência.

###  **SLA: Disponibilidade: 98% de durante um período de 24 horas**:
   - **Métrica**: Percentual de tempo em que o serviço está disponível e funcional.
   - **Alerta**: Se a disponibilidade do serviço cair abaixo de 98% durante um período de 24 horas.
   - **Possível incidência**: Problemas nos servidores, falhas de rede ou interrupções no fornecimento de energia.
   - **Ações corretivas**: Implementar redundância de servidor, atualizar a infraestrutura de rede, ou melhorar os protocolos de recuperação de falhas.

### Métricas de Negócio:

- **Número de usuários ativos**: Esta métrica conta o número de usuários únicos que utilizam o aplicativo.
  
- **Taxa de satisfação do usuário**: Esta métrica avalia a satisfação dos usuários pelo informativo de tempo de espera e recomendações de hospitais próximos.
  
- **Taxa de satisfação do hospital**: Esta métrica avalia a satisfação dos hospitais pelo desafogamento das filas de espera e pacientes
  
- **Taxa de conversão de usuários em utilizadores dos serviços sugeridos pelo aplicativo**: Esta métrica avalia quantos usuários do aplicativo realmente utilizam os serviços (Inclusão de plano de saúde, utilização do serviço de geolocalização, consulta do tempo de espera nas filas dos hospitais) recomendados pelo aplicativo.

