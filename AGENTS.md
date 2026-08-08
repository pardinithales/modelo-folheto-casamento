# Modelo de folheto para missa com casamento

Projeto reutilizável de folheto litúrgico editável e imprimível em A4, com três colunas, destinado a uma Missa com Casamento. Todo dado pessoal ou específico do evento deve permanecer como marcador genérico até ser preenchido pelo usuário.

## Arquivos

- `template/folheto.html` — fonte pública e editável do modelo.
- `template/missa-com-casamento.html` — versão pública standalone para abrir e imprimir localmente.
- `template/Missa-com-Casamento-Folheto.pdf` — PDF público legado, gerado pelo navegador.
- `template/output/docx/Missa-com-Casamento-Folheto-Word.docx` — versão pública preferencial em Word, com colunas nativas.
- `template/output/pdf/Missa-com-Casamento-Folheto-Word.pdf` — PDF público preferencial exportado pelo Word.
- Os arquivos equivalentes na raiz e em `output/` são locais, podem conter dados do evento real e ficam fora do Git por meio do `.gitignore`.

## Proteção de dados e publicação

- Antes de publicar, pesquisar em todos os arquivos por nomes, endereços, datas, locais, e-mails, telefones e metadados pessoais.
- Usar marcadores genéricos: `Noiva 1`, `Noivo 1`, `Noiva 2`, `Noivo 2`, `[NOME DO SACERDOTE]`, `[NOME DO PAPA]`, `[NOME DO BISPO]`, `[PARÓQUIA OU SANTUÁRIO]`, `[CIDADE-UF]` e `[DATA]`.
- Não enviar ao GitHub documentos de referência privados, áudios, fotografias, transcrições ou caminhos locais com dados pessoais.
- Não substituir arquivos originais ou mudar conteúdo litúrgico sem pedido explícito.

## Regras de conteúdo

- Título: `MISSA COM CASAMENTO`.
- O sacerdote assiste ao casamento e preside a Eucaristia. Usar `Assistido por Pe. [NOME DO SACERDOTE]` no cabeçalho, `presidente` nas rubricas e `PR.:` nas falas. Não usar `celebrante`.
- Quando houver dois casais, manter o plural nos trechos coletivos. Fórmulas individuais de consentimento e entrega das alianças permanecem no singular.
- Não pluralizar textos oficiais do missal, citações bíblicas ou letras de música.
- Preservar a ordem litúrgica e a numeração sequencial dos itens `.num`.
- Manter português rigoroso e ortografia atualizada.

## Regras de forma e edição

- A4, três colunas e texto justificado.
- Corpo em Arial Narrow; Arial Black apenas no título e nas faixas.
- Tudo dentro de `.pagina` permanece `contenteditable`.
- Não quebrar os IDs e classes usados pelo script: `n-noiva1`, `n-noivo1`, `n-noiva2`, `n-noivo2`, `#folheto`, `#scriptFolheto` e toolbar.
- A versão standalone pública deve continuar permitindo aplicar nomes, imprimir e baixar o arquivo.

## Problema crítico do PDF pelo navegador

- O HTML usa uma única caixa multicoluna que atravessa várias páginas.
- No Chromium/Chrome 150, `column-fill:balance` equilibra somente o último fragmento paginado. As páginas anteriores podem ter colunas terminando em alturas diferentes.
- O valor CSS `column-fill:balance-all` seria o apropriado, mas não era reconhecido pelo Chrome testado.
- Portanto, impressão direta pelo navegador não garante o requisito de que as três colunas terminem na mesma altura em todas as páginas.

### Tentativas rejeitadas

- Paginação e clonagem por JavaScript alteraram a distribuição, criaram espaço vazio excessivo e aumentaram o número de páginas. Não repetir sem autorização explícita.
- `wkhtmltopdf` ignorou CSS moderno, não preservou as três colunas e imprimiu a barra de edição. Não usar.
- Trocar apenas o navegador não oferece garantia suficiente de fidelidade e balanceamento.

## Preferência por Word em projetos futuros

Quando o alinhamento vertical das colunas for obrigatório, preferir Word (`.docx`) com colunas nativas desde o início.

Fluxo recomendado:

1. Preservar o HTML e o PDF locais; criar o Word público como cópia independente dentro de `template/`.
2. Usar A4 e uma primeira seção de uma coluna para o cabeçalho.
3. Inserir uma quebra de seção contínua e configurar o corpo com três colunas iguais e linha divisória.
4. Antes do rodapé, inserir outra quebra de seção contínua e retornar a uma coluna. Isso força o Word a balancear as colunas finais.
5. Confirmar que `PageSetup.SectionStart` das seções seguintes está definido como contínuo.
6. Aplicar Arial Narrow no corpo, Arial Black no título e nas faixas, títulos em laranja, faixas douradas, nomes em vermelho e `PR.:`/`COM.:` em laranja.
7. Ao importar HTML no Word, verificar os itens `.num`: o texto branco pode ser importado sem o fundo azul e ficar invisível. Recriar os marcadores `1–22` com fundo azul e texto branco.
8. Exportar o PDF pelo Microsoft Word, renderizar todas as páginas em imagens e conferir alinhamento, ordem, cortes, numeração, cabeçalho e rodapé.
9. Validar o `.docx` antes da entrega.

## Fluxo de trabalho

- Aplicar somente as mudanças pedidas pelo usuário.
- Após mudanças de conteúdo, revisar concordância, plural, grafia dos marcadores e sequência litúrgica.
- Após mudanças de layout, renderizar o PDF completo e inspecionar todas as páginas.
- Antes de cada publicação, executar nova busca por dados pessoais em arquivos de texto e extrair texto de PDFs e DOCX para uma segunda conferência.
