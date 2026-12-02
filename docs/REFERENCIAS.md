# Referências técnicas e visuais

Consulta de fontes externas realizada em **4 de novembro de 2026**. Atualização local de **5 de novembro de 2026**, para a versão **2.0.1**. Este documento distingue documentos do fabricante, observações do computador e decisões do projeto.

## Elgin: fontes primárias

| Documento oficial | Uso no projeto |
| --- | --- |
| [Manual do Usuário — L42 PRO FULL](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/A388727F5960A61BDC8700B253016B79.pdf) | Calibração e sensores. Páginas impressas 7, 13–15; no PDF, índices 6 e 12–14. |
| [Guia rápido — L42 PRO FULL](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/eae45b64-3119-49b0-a5d3-794832dd862f.pdf) | Referência ilustrada de instalação do rolo e ribbon. |
| [FAQ — L42PRO, L42PRO FULL e L42DT](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/a8be0b40-22a7-4e26-adaf-00bc80c66e72.pdf) | Método de impressão e troca de modelo de etiqueta, páginas 2–3. |
| [Lâmina técnica — L42 PRO FULL](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/488a22de-173d-428d-8caf-672e77bd5759.pdf) | Limites declarados pelo fabricante, página 2. |
| [Manual L42 PRO — revisão 2.3](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/3bc6d07f-1b74-4ae4-a317-da25f6a65236.pdf) | Documento da família, complementar. O manual FULL acima tem prioridade para este equipamento. |

Os arquivos estão hospedados no domínio de conteúdo da Elgin. Os links foram localizados por um catálogo externo e verificados abrindo os PDFs oficiais. O conteúdo técnico adotado é o dos documentos da fabricante, não o resumo do catálogo.

A página comercial histórica de [L42PROFULL](https://www.elgin.com.br/Produtos/Automacao/impressoras-de-etiquetas/L42PROFULL) não estava acessível na consulta. O endereço genérico `download.elgin.com.br` também não pôde ser aberto. Esses erros não foram tratados como evidência de descontinuação do produto.

O procedimento de calibração documentado está em [IMPRESSORA.md](IMPRESSORA.md). Não foi executado reset, atualização de firmware ou alteração de rede durante esta pesquisa.

### Limite do fabricante e medida de trabalho

A lâmina declara **largura máxima de impressão de 108 mm**, resolução de **203 dpi**, com opção de 300 dpi. Esses limites do modelo não são a medição da área imprimível da instalação atual. [Fonte: lâmina oficial, página 2](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/488a22de-173d-428d-8caf-672e77bd5759.pdf).

Os **104,4 mm** encontrados em `relEtq0008.repx` são a largura da página do relatório para 25 × 12 mm. O novo `relEtq0005.repx` define **105,2 mm** para a página de 25 × 15 mm. Nenhuma dessas medidas constitui uma especificação de fábrica ou comprova, por si, a largura física do rolo instalado.

## Nova referência local: etiqueta de 25 × 15 mm

O usuário forneceu `relEtq0005.repx`; a classe interna se chama `relEtq0019`. Trata-se de configuração serializada do relatório, legível no arquivo, sem necessidade de decompilar o executável do DevMaster.

| Propriedade no arquivo | Conversão ou interpretação |
| --- | --- |
| `PageWidth = 1052` | 105,2 mm, pois a unidade do relatório é décimo de milímetro. |
| `PageHeight = 150` | 15 mm. |
| `Margins(30, 0, 0, 0)` | 3 mm à esquerda, sem margem direita, superior ou inferior. |
| `ColumnCount = 4` | Passo calculado de `(105,2 − 3) ÷ 4 = 25,55 mm`. |
| Código em Tahoma 6 pt, caixa de aproximadamente 22,42 × 3,65 mm | Referência do desenho DevMaster; não impõe reduzir a fonte do layout atual. |
| `Detail.HeightF = 598.8922` | Aproximadamente 59,889 mm; não é a altura da página e não deve ser copiado como avanço. |

**Decisão da versão 2.0.1:** corrigir o perfil antigo reconhecido de 25 × 15 mm de 104,4/24,6 para 105,2/25,55 mm, manter a primeira origem de coluna e não aplicar compensação global X. O desenho padrão reconhecido ganha altura para duas linhas, preservando fonte e largura; layouts personalizados fora desse padrão são mantidos. O modelo de 25 × 12 mm não recebe essa alteração de geometria.

## Windows e .NET: fontes primárias

- [PaperSize.Width — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing.papersize.width?view=windowsdesktop-10.0): a unidade da API é centésimo de polegada. A conversão a partir de milímetros é `mm × 100 ÷ 25,4`; o valor inteiro introduz arredondamento.
- [PageSettings.PrintableArea — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing.pagesettings.printablearea?view=windowsdesktop-10.0): a área que a impressora consegue alcançar é informada separadamente, também em centésimos de polegada.
- [Política oficial de suporte do .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core): na consulta, .NET 10 é LTS com suporte até 14/11/2028; .NET 8 chega ao fim do suporte em 10/11/2026. A escolha do projeto é **C#/.NET 10 com WinForms nativo**. Manter o runtime atualizado continua necessário.

O nome cadastrado de um papel não substitui sua dimensão retornada pelo driver. Essa é uma conclusão operacional baseada nas leituras locais e na distinção entre página e área imprimível da API.

## Observações locais — não são dados de catálogo

| Observação desta sessão | Interpretação limitada |
| --- | --- |
| Impressora `ELGIN L42PRO FULL`, porta `192.168.15.35`, 203 dpi | Configuração desta instalação. |
| Preferências: transferência térmica, etiquetas com intervalos, intervalo de 3,1 mm, ação Separar | Valores existentes, preservados. O gap físico não foi medido. |
| Papel `USER`: aproximadamente 72,4 × 39,9 mm no .NET | Página padrão informada pelo driver; não é medida do rolo atual. |
| Papel chamado `100x15`: aproximadamente 105,9 × 15 mm no .NET | O nome não coincide com a largura retornada. |
| DevMaster 25 × 12: página 104,4 × 11,9 mm, margens laterais de 3 mm e quatro colunas | Medidas lidas de `relEtq0008.repx`. |
| DevMaster 25 × 15: página 105,2 × 15 mm, margem esquerda de 3 mm, direita de 0 mm e quatro colunas | Medidas lidas de `relEtq0005.repx`; passo calculado de 25,55 mm. |
| Rolo atual: 25 × 15 mm, quatro por linha | Informação fornecida pelo usuário. |

**Inferência do projeto:** enviar a página explicitamente por trabalho e registrar a área imprimível torna a impressão mais verificável. Isso não dispensa a conferência física de uma linha, nem autoriza alterar os padrões que já funcionam no DevMaster.

## Referências de interface — páginas dos autores no Dribbble

### Print Geek Dashboard

[BeDesigns Studio — Print Geek Dashboard](https://dribbble.com/shots/25516914-Print-Geek-Dashboard). Imagem inspecionada em [referencias/print-geek-dribbble.png](referencias/print-geek-dribbble.png).

Observações visuais: navegação lateral branca; fundo cinza claro; conteúdo agrupado em superfícies brancas; títulos escuros; rosa intenso usado como destaque; tabela com espaçamento generoso. A referência ajuda a organizar níveis de informação e reservar a cor principal para a ação de maior importância.

Adaptação proposta: navegação curta para imprimir, editar e configurar; entrada de produtos e prévia com áreas distintas; identificação visível da impressora e do modelo; botão de impressão destacado. Gráficos financeiros, mapas, fotos e a marca do exemplo não têm função neste aplicativo.

### Print on Demand Platform Dashboard UI

[Hamza — Print on Demand Platform Dashboard UI](https://dribbble.com/shots/25546727-Print-on-Demand-Platform-Dashboard-UI). Imagem inspecionada em [referencias/dribbble-print-dashboard.png](referencias/dribbble-print-dashboard.png).

Observações visuais: contraste entre navegação e área de trabalho; cards de resumo; fundo azul muito claro; destaque violeta; títulos mais fortes que os textos auxiliares. A aplicação útil é separar configuração, dados e resultado sem expor todos os ajustes simultaneamente.

### Offset Print Dashboard Panel

[Rustam Kakar — Offset Print Dashboard Panel](https://dribbble.com/shots/19922046-Offset-Print-Dashboard-Panel). A página descreve um conceito de painel para uma gráfica. Seu texto foi consultado, mas a imagem principal não pôde ser recuperada de modo verificável nesta pesquisa; por isso não atribuímos a ela características visuais específicas.

As imagens são material de referência dos respectivos autores. Não são recursos da interface distribuída e não foram usadas como licença para reproduzir logotipos, fotos ou ilustrações. O aplicativo cria seus próprios controles, hierarquia e composição.
