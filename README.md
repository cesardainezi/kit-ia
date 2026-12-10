# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

Quero organizar e resumir os e-mails que recebo e transformar os alertas de vagas em uma lista que eu possa avaliar. Para isso, vou criar dois assistentes a partir dos modelos do kit de IA.

O primeiro vai organizar meus e-mails, resumir as mensagens e reunir as vagas identificadas e seus links em um arquivo Markdown. O segundo vai ler esse arquivo, comparar cada vaga com meu perfil profissional e atribuir uma nota de 0 a 100 com justificativa. Vou acompanhar as vagas com nota igual ou superior a 80 e decidir em quais quero me candidatar.

Escolhi essa tarefa porque ela faz parte da minha rotina e me ajuda a dedicar mais tempo à análise das oportunidades.

### Meus Atalhos

Adaptei o modelo de bom pedido para o Assistente de E-mail, o de pesquisa e decisão para o Avaliador de Vagas e o de delegação com checkpoints para executar os dois em sequência.

Ficaram fixos a leitura dos e-mails, o resumo por assunto ou ação, o Markdown com vagas distintas e a avaliação de 0 a 100 com justificativa e corte de 80. Também aprovo o plano antes da coleta e confiro o Markdown antes da avaliação.

A cada uso, mudam as mensagens fornecidas ou a conta e o período autorizados, além do perfil e dos critérios usados na avaliação.

```text
Use a skill Assistente de E-mail para processar as mensagens da caixa de entrada da conta de email indicada de [DD/MM/AAAA às HH:MM] até [DD/MM/AAAA às HH:MM], no fuso America/Sao_Paulo.

Use a caixa de entrada apenas para leitura. Entregue um resumo por assunto ou ação necessária, com os prazos em destaque, e um Markdown privado com as vagas distintas. Preserve os links dos anúncios e atribua um identificador a cada vaga, como V01 ou V02, para uso pelo Avaliador de Vagas.
```

```text
Use a skill Avaliador de Vagas para analisar [Markdown gerado pelo Assistente de E-mail], com base em [perfil e critérios profissionais fornecidos em privado].

Preserve os identificadores da coleta. Entregue uma tabela com a nota de 0 a 100 e a justificativa de cada vaga. Se faltar um dado decisivo, marque a vaga como “Pendente” e indique o que precisa ser confirmado. Liste as vagas com nota igual ou superior a 80 em ordem decrescente para acompanhamento. A decisão de candidatura fica comigo.
```

### Minha Delegação

```text
OBJETIVO

Organize meus e-mails, reúna os anúncios de emprego em um arquivo Markdown e avalie quais vagas merecem acompanhamento com base no meu perfil.

CONTEXTO E RECURSOS

Use os dois atalhos em sequência: primeiro o Assistente de E-mail, depois o Avaliador de Vagas. Use o Markdown gerado na primeira etapa como entrada da segunda.

Fonte: [mensagens anexadas OU conta autorizada e período, com data, horário e fuso].
Critérios de avaliação: [perfil e critérios profissionais fornecidos em privado].

LIMITES

Consulte somente as mensagens autorizadas e use a caixa de entrada apenas para leitura. Mantenha privados os dados dos e-mails, os links dos anúncios e meu perfil. A decisão de candidatura fica comigo.

EXECUÇÃO E SUPERVISÃO

1. Apresente um plano breve com o escopo da leitura, as etapas e as entregas. Aguarde minha aprovação para começar.
2. Rode o Assistente de E-mail. Entregue um resumo por assunto ou ação necessária, com os prazos em destaque, e um Markdown privado com uma entrada por vaga distinta. Preserve os links e atribua identificadores como V01 e V02. Aguarde minha conferência do arquivo antes de seguir. Se a coleta terminar sem vagas, registre a contagem zero e encerre a rodada.
3. Rode o Avaliador de Vagas usando o Markdown conferido. Preserve os identificadores e atribua a cada vaga uma nota de 0 a 100, com justificativa baseada no anúncio e nos meus critérios. Se faltar um dado decisivo, marque a vaga como “Pendente” e indique o que precisa ser confirmado.

SUCESSO

Ao final, devo ter o resumo dos e-mails, o Markdown privado e uma tabela com identificador, cargo, nota ou status e justificativa. Liste as vagas com nota igual ou superior a 80 em ordem decrescente para acompanhamento. Informe se nenhuma atingir o corte e apresente o resultado para minha validação.
```

### O Plano da IA

<img width="777" height="336" alt="image" src="https://github.com/user-attachments/assets/278c2e6e-4078-4375-93c2-1eca9cfeca57" />

### O Resultado

<img width="757" height="647" alt="image" src="https://github.com/user-attachments/assets/d752ef40-d356-4f1e-8469-3de1700d0e42" />
<img width="761" height="517" alt="image" src="https://github.com/user-attachments/assets/ea4a5c62-7d36-4842-a45b-868c6bbb5765" />
<img width="853" height="682" alt="image" src="https://github.com/user-attachments/assets/a2041cc8-f863-4cf8-a25f-e414d2ab8232" />
<img width="923" height="236" alt="image" src="https://github.com/user-attachments/assets/224e9a1c-62e6-4aa6-ab3e-dcd1bc92937b" />

Antes de usar o resultado, comparei algumas vagas do Markdown com os e-mails originais para conferir o cargo, a empresa e o link. Depois, verifiquei se as justificativas das notas faziam sentido com os requisitos das vagas e com meu perfil. Por fim, conferi se a lista de acompanhamento incluía as vagas com nota igual ou superior a 80.

### Como Foi para Você

Automatizar esse processo com IA agilizou a leitura dos emails e a avaliação das vagas. Isso também me permitiu criar um “adaptador de currículo” que usa meu perfil profissional para gerar automaticamente um currículo alinhado aos requisitos de cada vaga bem avaliada. Vejo oportunidade para automatizar outras tarefas do meu dia-a-dia.
