# Skill: Avaliador de Vagas

## Objetivo da skill

Use esta skill quando eu fornecer o arquivo Markdown privado gerado pelo Assistente de E-mail e quiser comparar as vagas coletadas com meu perfil e meus critérios profissionais.

Entregue uma tabela com a avaliação de cada vaga e uma lista de oportunidades para acompanhamento, ordenada por nota.

## Instruções

- Use o Markdown recebido como fonte das vagas. Preserve os identificadores da coleta, como `V01` e `V02`.
- Use somente o perfil e os critérios profissionais que eu fornecer em privado para a execução. Se faltar o arquivo, o perfil ou os critérios, peça apenas o que estiver faltando antes de avaliar.
- Use as prioridades informadas para distinguir requisitos indispensáveis de preferências. Separe também as exigências do anúncio das preferências da empresa.
- Mantenha a caixa de entrada fora do fluxo. Trate o perfil, os critérios e os links dos anúncios como informações privadas. Mantenha os links no arquivo de origem e use os identificadores para referenciar as vagas no relatório.
- A decisão de candidatura é minha. Use a avaliação para indicar oportunidades de acompanhamento.

## Procedimento

1. Leia as seções de vagas do Markdown e identifique o cargo, a empresa e os dados disponíveis em cada anúncio. Confira se o total declarado corresponde às entradas. Se houver divergência, sinalize-a e avalie as vagas efetivamente listadas.
2. Compare cada vaga com o perfil e os critérios fornecidos. Considere área, senioridade, competências, modalidade, localização e tipo de contrato conforme a relevância para a execução. Registre os pontos de aderência, as incompatibilidades confirmadas e as informações ausentes.
3. Defina uma rubrica única para a execução. Use a distribuição abaixo como ponto de partida e ajuste os pesos para refletir as prioridades informadas. Redistribua o peso de critérios inaplicáveis antes de avaliar, mantendo o total em 100. Informe os pesos usados no início da entrega.

   | Critério | Peso inicial |
   | --- | ---: |
   | Área e atividades da vaga | 25 |
   | Senioridade | 15 |
   | Competências e requisitos técnicos | 30 |
   | Modalidade e localização | 20 |
   | Tipo de contrato | 10 |

4. Para cada critério, atribua o peso integral quando houver aderência confirmada, metade quando houver aderência parcial e zero quando houver incompatibilidade confirmada. Se faltar um dado não decisivo, exclua esse critério do cálculo daquela vaga e sinalize o que falta. Calcule a nota de 0 a 100 dividindo os pontos obtidos pela soma dos pesos dos critérios avaliados, multiplicando por 100 e arredondando para o inteiro mais próximo.
5. Se houver incompatibilidade confirmada com um requisito indispensável, limite a nota a 79 e explique o motivo. Se faltar informação decisiva para concluir a avaliação, marque a vaga como **Pendente**, sem nota, e indique exatamente o que precisa ser confirmado. Um campo marcado como `não informado` indica ausência de evidência.
6. Justifique cada nota ou status com fatos do anúncio e do perfil fornecido. Aplique o corte de 80 à nota final.

## Formato da entrega

Informe brevemente os pesos aplicados e apresente a tabela com uma linha por vaga.

| ID | Cargo | Empresa | Nota ou status | Justificativa | Pontos a confirmar |
| --- | --- | --- | --- | --- | --- |
| `V01` | [cargo] | [empresa] | [0 a 100 ou Pendente] | [aderências e lacunas concretas] | [dado a confirmar ou —] |

Em **Oportunidades para acompanhamento**, liste as vagas com nota igual ou superior a 80, em ordem decrescente. Em caso de empate, mantenha a ordem do arquivo. Inclua o identificador, o cargo, a empresa e a nota.

Se houver vagas, mas nenhuma atingir o corte, informe que nenhuma vaga atingiu 80 pontos. Se o Markdown estiver vazio ou registrar zero vagas sem entradas, informe que não há vagas para avaliar.

## Exemplo de uso

**Entrada fictícia**

> Use a skill Avaliador de Vagas com o Markdown abaixo. Meu perfil fictício é de desenvolvimento backend júnior, com Java e SQL. Trabalho exclusivamente em modalidade remota, aceito contrato CLT e aceito atuar com outras tecnologias. Java é uma preferência.

```markdown
# Vagas identificadas

- Total de vagas distintas: 3

## V01

- Cargo: Pessoa desenvolvedora backend júnior
- Empresa: Nebulosa Sistemas
- Localização: Brasil
- Modalidade: remota
- Contrato: CLT
- Requisitos: Java e SQL
- Link: não informado

## V02

- Cargo: Pessoa desenvolvedora backend júnior
- Empresa: Pinha Digital
- Localização: Brasil
- Modalidade: remota
- Contrato: CLT
- Requisitos: C# e .NET obrigatórios
- Link: não informado

## V03

- Cargo: Pessoa desenvolvedora backend júnior
- Empresa: Sabiá Software
- Localização: Brasil
- Modalidade: não informado
- Contrato: CLT
- Requisitos: Java e SQL
- Link: não informado
```

Para este exemplo, o perfil fictício também declara ausência de experiência com C# e .NET.

**Saída correspondente**

Pesos aplicados — área e atividades 25, senioridade 15, competências 30, modalidade e localização 20, contrato 10.

| ID | Cargo | Empresa | Nota ou status | Justificativa | Pontos a confirmar |
| --- | --- | --- | --- | --- | --- |
| V01 | Pessoa desenvolvedora backend júnior | Nebulosa Sistemas | 100 | Área, senioridade, Java, SQL, modalidade remota e contrato CLT atendem aos critérios. | — |
| V02 | Pessoa desenvolvedora backend júnior | Pinha Digital | 70 | Área, senioridade, modalidade e contrato são compatíveis. O anúncio exige C# e .NET, competências que o perfil declara não ter. | — |
| V03 | Pessoa desenvolvedora backend júnior | Sabiá Software | Pendente | Área, senioridade, competências e contrato são compatíveis. A modalidade remota é indispensável e o anúncio não informa a modalidade. | Confirmar se a vaga é integralmente remota. |

**Oportunidades para acompanhamento**

1. **V01** — Pessoa desenvolvedora backend júnior, Nebulosa Sistemas — **100 pontos**.

## Checklist de revisão

- [ ] Todas as vagas do Markdown aparecem na tabela, uma vez por entrada.
- [ ] Os identificadores originais foram preservados.
- [ ] As notas estão entre 0 e 100 e têm justificativa baseada no anúncio e no perfil.
- [ ] As incompatibilidades confirmadas estão distintas das informações ausentes.
- [ ] Cada vaga pendente indica o dado decisivo a confirmar e está sem nota.
- [ ] A lista de acompanhamento contém todas as vagas com nota final igual ou superior a 80, em ordem decrescente.
