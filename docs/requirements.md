# Requirements — Projeto Horizon

## 1. Identificação
- **Nome do sistema:** Projeto Horizon
- **Equipe:** Gabriel Ramos, Diego Reis, Pedro Horing e Felipe Castanheira
- **Público-alvo:** comunidade em geral, incluindo pessoas dentro e fora da instituição.

## 2. Problema e justificativa
O projeto busca responder à falta de prática de exercícios físicos e ao sedentarismo. A proposta é incentivar a comunidade a realizar caminhadas e corridas, oferecendo um aplicativo simples para acompanhar atividades e metas.

## 3. Objetivo
Incentivar a comunidade a praticar atividades físicas por meio de uma interface prática, intuitiva e acessível, evitando recursos desnecessários que possam dificultar o uso.

## 4. Persona inicial
- **Perfil:** pessoa da comunidade interessada em caminhar ou correr.
- **Objetivo:** acompanhar suas atividades físicas e sua evolução.
- **Necessidade:** utilizar o aplicativo de maneira simples e prática.
- **Dificuldade:** excesso de informações e funções desnecessárias em aplicativos de corrida.
- **Decisão de interface:** iniciar com um protótipo simples e realizar melhorias ao longo do desenvolvimento.

## 5. Funcionalidades principais
1. **Registrar corrida/caminhada:** registrar uma atividade, informando distância e duração.
2. **Metas pessoais:** definir e acompanhar uma meta de distância ou frequência.
3. **Histórico de atividades:** consultar atividades realizadas e acompanhar a evolução.
4. **Resumo semanal:** visualizar distância acumulada, quantidade de atividades e tempo em movimento.
5. **Orientações e feedback:** apresentar mensagens de confirmação e um pequeno guia de utilização.

## 6. Cenários de uso
### Cenário 1 — Registrar uma caminhada ou corrida
- **Situação:** a pessoa deseja caminhar ou correr e acompanhar o que realizou.
- **Objetivo:** registrar a atividade e visualizar distância e duração.
- **Ações:** abrir a área de atividades, informar os dados da caminhada/corrida e concluir o registro.
- **Resposta do sistema:** validar os dados, salvar a atividade no histórico e exibir uma confirmação.
- **Resultado esperado:** a pessoa consegue acompanhar a atividade registrada.

### Cenário 2 — Consultar o histórico e o resumo semanal
- **Situação:** a pessoa deseja saber quanto caminhou ou correu durante a semana.
- **Objetivo:** consultar atividades, distância acumulada e tempo em movimento.
- **Ações:** abrir a área de histórico/progresso e consultar o resumo.
- **Resposta do sistema:** apresentar os registros e os totais calculados.
- **Resultado esperado:** a pessoa entende sua evolução ao longo dos dias.

### Cenário 3 — Definir e acompanhar uma meta
- **Situação:** a pessoa deseja estabelecer um objetivo pessoal, como caminhar uma determinada distância na semana.
- **Objetivo:** acompanhar o progresso em relação à meta.
- **Ações:** informar a meta e registrar atividades.
- **Resposta do sistema:** atualizar o progresso e informar quando a meta for atingida.
- **Resultado esperado:** a pessoa recebe incentivo para manter a prática de exercícios.

## 7. Telas previstas
1. **Apresentação:** identificação do Projeto Horizon e acesso para continuar.
2. **Login:** tela visual de entrada no protótipo.
3. **Início:** resumo da semana, atividade recente e atalhos.
4. **Registrar atividade:** formulário simples para distância e duração.
5. **Metas:** definição e acompanhamento de uma meta pessoal.
6. **Histórico:** lista das atividades registradas.
7. **Ajuda:** orientações breves de utilização.

## 8. Requisitos funcionais
- **RF01:** o sistema deve permitir registrar uma corrida ou caminhada.
- **RF02:** o sistema deve solicitar distância e duração da atividade.
- **RF03:** o sistema deve permitir definir uma meta pessoal de distância semanal.
- **RF04:** o sistema deve apresentar o progresso da meta.
- **RF05:** o sistema deve listar o histórico de atividades.
- **RF06:** o sistema deve apresentar um resumo semanal.
- **RF07:** o sistema deve informar quando uma atividade for registrada com sucesso.
- **RF08:** o sistema deve disponibilizar orientações básicas de uso.

## 9. Requisitos não funcionais
- **RNF01 — Usabilidade:** navegação simples, com textos claros e poucas etapas.
- **RNF02 — Acessibilidade:** contraste adequado, botões identificáveis e campos com rótulos.
- **RNF03 — Responsividade:** interface adaptável a celulares e computadores.
- **RNF04 — Persistência local:** os registros do MVP devem permanecer no navegador por meio do armazenamento local.
- **RNF05 — Desempenho:** as telas devem funcionar sem bibliotecas pesadas ou serviços externos.

## 10. Reflexão sobre usabilidade
- **Possível dificuldade:** o usuário pode se perder se houver muitas opções; por isso, a navegação deve ser direta.
- **Confirmação:** ao concluir uma caminhada ou corrida, o sistema deve exibir uma notificação de sucesso.
- **Ajuda em caso de erro:** disponibilizar um mini manual e mensagens simples para orientar o usuário.
- **Validação com pessoas reais:** apresentar o protótipo à comunidade, observar o uso e coletar avaliações e sugestões.

## 11. Limites do MVP
Esta versão é um protótipo front-end feito com HTML, CSS e JavaScript. O registro de atividades é manual. Não há autenticação real, GPS, contador automático de passos, sincronização em nuvem ou integração com sensores. Esses recursos podem ser avaliados em versões futuras.
