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
A tática foi aplicada na validação do campo CPF, não permitindo que letras sejam gravadas ou CPF'S com menos de 11 dígitos.No campo data de entrega onde não é permitida colocar uma data inválida, e nos botões Localizar Funcionários, Localizar Livros, Localizar Editoras, Localizar Alunos e Localizar empréstimo, não permitindo a busca quando não há dados inseridos. Deste modo estas ações previnem o erro se enquadrando na tática.