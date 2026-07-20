# Análise dos Riscos

## 1. Atraso Crítico na Integração com o Prontuário Externo
* **Análise e Impactos:** **Impacto Crítico**. Como esta integração é vital para o funcionamento e proposta de valor do aplicativo (ter acesso aos dados do paciente), a falha técnica ou atraso nesta etapa impede o *Go-Live* do sistema ou gera uma experiência inutilizável no lançamento.
* **Fatores Condicionantes:** Baixa qualidade da API externa fornecida, tempo de resposta do suporte técnico do sistema de terceiros, e o nível de senioridade da equipe interna para realizar engenharia reversa no código alheio não documentado.

## 2. Estouro de Cronograma e Escopo (*Scope Creep*)
* **Análise e Impactos:** **Impacto Alto**. Aceitar novos requisitos sem contrapartidas compromete diretamente a *baseline* de tempo e custo do projeto. Isso gera desgaste na confiança entre gerência de TI e diretoria, além de forçar o uso de reservas de contingência.
* **Fatores Condicionantes:** Ausência ou ineficácia de um processo formal de controle de mudanças, pressão hierárquica por parte dos *stakeholders*, e a capacidade de negociação do líder do projeto.

## 3. Sobrecarga e Gargalo de Qualidade
* **Análise e Impactos:** **Impacto Médio a Alto**. O esgotamento físico e mental reduz a *velocity* real do time. O gargalo óbvio nos testes (proporção 4:1) com requisitos em mutação fará com que o *tester* seja atropelado pelas entregas, deixando passar falhas graves para o ambiente de produção, gerando muito retrabalho futuro (*technical debt*).
* **Fatores Condicionantes:** Rigidez dos prazos impostos, ausência de ferramentas de automação de testes nas novas *features* de negócios, e a priorização diária das tarefas.
