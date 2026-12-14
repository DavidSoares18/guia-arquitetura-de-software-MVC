**Considere usar quando:**

- Vários componentes precisam reagir ao mesmo fato, e essa lista de interessados muda com o tempo
- A reação pode acontecer alguns instantes depois, sem que o usuário precise esperar por ela
- Uma falha em quem reage não deve impedir a operação principal
- O sistema enfrenta picos de acesso, e o broker segura a fila para absorver a carga sem sobrecarregar os assinantes
- Os serviços trabalham em ritmos diferentes, e cada assinante precisa processar os eventos na própria velocidade
- Sistemas de equipes diferentes precisam se integrar sem que uma equipe dependa do calendário da outra

**Evite quando:**

- Quem chama precisa da resposta para continuar, como conferir o estoque antes de confirmar a venda
- A regra exige que todos os dados estejam corretos no mesmo instante
- O sistema é pequeno, mantido por uma só equipe, e as reações são poucas e estáveis
- Ninguém vai operar o broker nem acompanhar a dead letter

**Sinais de que a escolha foi errada:**

- Eventos com nome de ordem, como `EnviarEmail`, em vez de fatos, como `PedidoCriado`
- Um serviço A publica um evento e fica travado esperando o evento de resposta de B antes de seguir (um vai e volta de *request/reply* disfarçado)
- Ninguém na equipe consegue explicar a cadeia completa de eventos de uma operação
- A dead letter acumula mensagens que ninguém olha
