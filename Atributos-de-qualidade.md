**Cenário:** Tratamento de erros (Eficiência)   
   
**Fonte de estímulo:** Input de informações de cadastro contendo tipos de dados aleatórios.  
**Estímulo:** Usuário entra com letras em campo de número.  
**Ambiente:** Sistema funcionando normalmente.  
**Artefatos:** Componente de tratamento de erros e exceções.  
**Resposta:** Mensagem de tipo de dado inválido para o campo.  
**Medição da resposta:** Não permissão da gravação do dado incorreto.  

**Cenário genérico de Disponibilidade:**  
  
**Fonte:** Externo ao sistema (Usuário)  
**Estímulo:** Omissão do usuário  
**Ambiente:** Sistema em operação normal  
**Artefato:** Processamento do sistema  
**Resposta:** Prevenção da falha  
**Medida de resposta:** Sistema não cair ou travar (Disponibilidade)  
  
**Tática utilizada:** Predictive Model  
A tática foi aplicada na validação do campo CPF, não permitindo que letras sejam gravadas, no campo data de entrega e nos botões Localizar em cada aba, não permitindo a busca quando não há dados inseridos.