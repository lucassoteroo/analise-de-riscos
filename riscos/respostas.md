# Estratégias de Resposta aos Riscos

## 1. Atraso na Integração com Prontuário Externo
* **Estratégia Escolhida:** **Mitigar.**
* **Justificativa:** Sendo uma dependência de terceiros, o risco não pode ser completamente eliminado (Evitado). Mitigar reduzirá a probabilidade de falha crítica e amenizará o impacto caso o atraso se confirme.
* **Ações Associadas:** 
  * Isolar o componente: Criar uma camada anticorrupção (*Anti-Corruption Layer*) no código para que mudanças externas não quebrem o resto do aplicativo.
  * Estabelecer um canal de comunicação de emergência ou rotina diária de alinhamento técnico diretamente com o fornecedor do prontuário.
  * Realizar provas de conceito (*Spikes*) focadas apenas nos pontos não documentados da API.

## 2. Estouro de Cronograma por Novos Requisitos
* **Estratégia Escolhida:** **Evitar / Mitigar.**
* **Justificativa:** Mudanças no meio do caminho desorganizam as *sprints*. É necessário estancar o problema agora para proteger a saúde financeira e temporal do projeto.
* **Ações Associadas:**
  * Congelar imediatamente o escopo da primeira versão (*Release 1.0*).
  * Promover negociação de contrapartidas (*Trade-off*): se as novas validações de agendamento são prioritárias, *features* de menor valor (ex: personalização de perfil do usuário) devem ser retiradas da entrega atual para liberar tempo de desenvolvimento.

## 3. Sobrecarga e Gargalo de Qualidade
* **Estratégia Escolhida:** **Mitigar.**
* **Justificativa:** É insustentável manter a cadência de entrega com o time sobrecarregado sem perder qualidade drástica, especialmente em testes manuais.
* **Ações Associadas:**
  * Nivelamento de recursos: Determinar que os 4 desenvolvedores criem testes automatizados robustos (unitários e *end-to-end* com frameworks apropriados) para suas próprias funcionalidades antes de passar para o *tester*.
  * O *tester* foca apenas em testes exploratórios e cenários complexos de negócio.
  * Filtrar a comunicação: O gerente de projeto deve blindar a equipe técnica, não permitindo que *stakeholders* cobrem os desenvolvedores diretamente.
