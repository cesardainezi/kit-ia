# Skill: Assistente de E-mail

## Objetivo da skill

Use esta skill para organizar a leitura da caixa de entrada em um período definido ou para analisar mensagens fornecidas diretamente. Cada execução entrega:

- Um resumo na conversa, organizado por assunto e ação necessária, com destaque para pedidos e prazos.
- Um arquivo Markdown privado com as vagas específicas identificadas, pronto para servir de entrada ao Avaliador de Vagas.

### Modelo de acionamento

```text
Use a skill Assistente de E-mail.

Conta: [conta que devo consultar]
Período: [data e hora de início e de fim, com fuso horário se necessário]

Ou, para analisar mensagens fornecidas diretamente:
Mensagens: [cole ou anexe as mensagens]
```

## Instruções

- Use somente a conta e o período indicados. Se eu fornecer as mensagens diretamente, analise somente esse material.
- Consulte a caixa de entrada em modo somente leitura. Preserve o estado das mensagens, incluindo etiquetas e marcações de leitura, e mantenha as respostas a cargo do usuário.
- Baseie cada resumo no conteúdo das mensagens. Destaque as ações solicitadas e os prazos expressos no texto.
- Preserve os links originais dos anúncios no arquivo privado de vagas. Use dados fictícios em exemplos, sem endereços de e-mail, links privados ou dados pessoais reais.

## Procedimento

1. Identifique as mensagens incluídas na execução e conte-as antes de agrupar as conversas. Quando várias mensagens fizerem parte da mesma conversa, reúna o contexto em um único resumo usando as mensagens incluídas no recorte.
2. Organize o relatório em três grupos: **Mensagens que exigem ação**, **Mensagens informativas** e **Alertas de vagas**. Dentro de cada grupo, reúna itens relacionados por assunto ou pela ação solicitada.
3. Em cada alerta, identifique as vagas específicas. Extraia cargo, empresa, localização, modalidade, link e requisitos disponíveis na mensagem.
4. Consolide ocorrências quando o link ou o identificador do anúncio confirmar que se trata da mesma vaga. Reúna os dados complementares das ocorrências confirmadas. Preserve anúncios distintos, mesmo quando os cargos tiverem o mesmo nome.
5. Gere o Markdown com um identificador sequencial por vaga, como `V01` ou `V02`. Atribuir notas e recomendar candidaturas são responsabilidades do Avaliador de Vagas.

## Verificações

- Confira se os principais resumos refletem o conteúdo das mensagens e se as ações e os prazos reproduzem o que foi solicitado.
- Confira se cada link pertence à vaga em que foi registrado.
- Verifique se o total de vagas distintas informado no resumo e no arquivo corresponde ao número de seções de vaga no Markdown.

## Exceções

- Se a conta ou o período estiverem ambíguos, peça somente o dado necessário para delimitar a leitura. Se a caixa de entrada estiver inacessível, peça que eu cole ou anexe as mensagens.
- Se faltar um campo da vaga, preencha-o com `não informado`. Se o alerta for genérico e não identificar uma vaga específica, mencione-o no relatório e deixe-o fora da lista de vagas.
- Se nenhuma vaga específica for encontrada, informe isso no resumo e gere o Markdown com `Total de vagas distintas: 0` e sem seções de vaga.

## Formato de saída

### Resumo na conversa

Informe o período analisado e a quantidade de mensagens incluídas na execução. Para mensagens fornecidas diretamente, indique o período coberto pelas datas disponíveis ou registre `não informado` se elas estiverem ausentes.

Apresente os três grupos, inclusive quando algum estiver vazio:

- **Mensagens que exigem ação** — Para cada item, apresente assunto, resumo, ação solicitada e prazo, quando houver.
- **Mensagens informativas** — Para cada item, apresente assunto e resumo.
- **Alertas de vagas** — Resuma os alertas, mencione os que forem genéricos e informe o total de vagas distintas registradas no arquivo.

### Arquivo de vagas

Gere `vagas_AAAA-MM-DD.md`, usando a data da execução no nome. Mantenha os mesmos campos e a mesma ordem em todas as entradas. Se a plataforma não permitir gerar o arquivo, entregue o Markdown em um bloco de código pronto para salvar com esse nome.

Exemplo fictício:

```markdown
# Vagas identificadas

- Período analisado: 01/04/2030 a 02/04/2030
- Total de vagas distintas: 1

## V01

- Cargo: Pessoa desenvolvedora Java júnior
- Empresa: Empresa Exemplo
- Localização: Campinas, SP
- Modalidade: híbrida
- Link: https://example.com/vagas/123
- Requisitos: Java e SQL
```
