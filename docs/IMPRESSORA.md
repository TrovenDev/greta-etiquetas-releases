# Elgin L42 PRO FULL: conferir e alinhar a impressão

Este guia separa três ajustes: **desenho dentro da etiqueta**, **página enviada ao driver** e **detecção física do rolo**. Faça uma linha de teste antes de um lote.

Revisão **2.0.1**: use `dist\GretaStudio-2.0.1\GretaStudio.exe`. As medidas do modelo de 25 × 15 mm foram corrigidas a partir do novo relatório local fornecido pelo usuário.

## Configuração encontrada

Nesta instalação, a impressora é `ELGIN L42PRO FULL`, na porta `192.168.15.35`, a 203 dpi. As preferências existentes estavam em **transferência térmica**, **etiquetas com intervalos**, intervalo de **3,1 mm** e ação pós-impressão **Separar**. Esses valores foram preservados; 3,1 mm não é uma medição física feita nesta sessão.

O usuário informou que o DevMaster já imprime corretamente. Preserve esse funcionamento ao testar o novo aplicativo. Alterações de página do aplicativo devem ser aplicadas ao trabalho enviado, sem substituir desnecessariamente o padrão da impressora.

## Rolo, ribbon e método

Com ribbon, o método é **transferência térmica**. Sem ribbon, **térmica direta** exige etiqueta térmica. Confirme o insumo antes de mudar o método; não selecione térmica direta apenas para eliminar um aviso de ribbon. [FAQ oficial Elgin, página 2](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/a8be0b40-22a7-4e26-adaf-00bc80c66e72.pdf).

## Calibração física: sequência confirmada para a FULL

O manual solicita calibração no primeiro uso da etiqueta ou ao mudar sua altura:

1. Instale etiquetas e ribbon, quando usado. Encoste o guia direito na borda, sem folga.
2. Ligue e espere somente o LED verde ficar aceso.
3. Segure **FEED** e solte após **duas piscadas do LED verde**.
4. Aguarde o avanço automático. Ao parar, os LEDs RIBBON e ETIQUETA devem piscar rapidamente.
5. Aperte e solte FEED: deve avançar uma etiqueta e parar corretamente.

Se falhar, o equipamento pode mudar para Contínuo. Confira a configuração antes de repetir. O sensor totalmente à esquerda usa Gap/transmissivo; movido à direita, o manual exige modo reflexivo/Tarja Preta e driver compatível. Não mova o sensor nem troque o modo sem conferir sua posição. **Não prossiga até quatro piscadas: essa função é reset de fábrica.** [Manual oficial FULL, páginas 7 e 13–15](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/A388727F5960A61BDC8700B253016B79.pdf).

Trocar o rolo mantendo o mesmo modelo não exige recalibrar; trocar o modelo exige. Não confunda esta sequência com a da L42DT, que é outro equipamento. [FAQ oficial, página 3](https://content.elgin.com.br/assets/arquivos/portal-apoio-novo/a8be0b40-22a7-4e26-adaf-00bc80c66e72.pdf).

## Página do aplicativo e estoque do driver

O papel chamado `100x15` retorna aproximadamente **105,9 × 15 mm** ao Windows. O padrão `USER` retorna aproximadamente **72,4 × 39,9 mm**. Esses valores descrevem a configuração lida; não comprovam a largura do rolo.

Os relatórios fornecidos do DevMaster têm geometrias diferentes:

| Rolo | Arquivo local | Página | Margens laterais | Passo de quatro colunas |
| --- | --- | --- | --- | --- |
| 25 × 15 mm | `relEtq0005.repx`, nome interno `relEtq0019` | 105,2 × 15 mm | 3 mm à esquerda; 0 mm à direita | 25,55 mm |
| 25 × 12 mm | `relEtq0008.repx` | 104,4 × 11,9 mm | 3 mm de cada lado | 24,6 mm |

São medidas desses relatórios, não limites declarados pela fabricante. Desde a versão 2.4.3, o aplicativo usa 105,2 mm e passo de 25,55 mm também no 25 × 12 mm, porque 24,6 mm fazia as colunas invadirem a etiqueta anterior. O perfil antigo de 25 × 15 mm que usava 104,4/24,6 mm precisa da correção da versão 2.0.1. A primeira coluna mantém a posição; as seguintes ficam respectivamente **0,95; 1,90 e 2,85 mm** mais à direita, pela correção do passo. Comece com X=0, sem aplicar +2 mm de compensação global.

Não acrescente 3,1 mm à altura da página por conta própria: o intervalo já existe na configuração do driver e precisa ser conferido em conjunto com ela.

A página solicitada pode ser maior que a área efetivamente imprimível. Use o diagnóstico do aplicativo para comparar ambas. A prévia confirma o desenho calculado, mas não confirma o avanço mecânico nem o posicionamento físico do rolo. [API PrintableArea da Microsoft](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing.pagesettings.printablearea?view=windowsdesktop-10.0).

## Teste de alinhamento

1. Confira o modelo e a impressora selecionados.
2. Comece com escala de 100% e sem correções globais X/Y.
3. Visualize a linha completa e faça **uma linha de teste**.
4. Confira cada coluna e anote se o erro é fixo ou aumenta ao longo da linha.
5. Corrija um parâmetro por vez. Depois, teste poucas linhas para conferir o avanço.

| Resultado | Conferir primeiro |
| --- | --- |
| Todas as colunas igualmente à esquerda/direita | Deslocamento global X. |
| Todas igualmente acima/abaixo | Deslocamento global Y. |
| Erro cresce da primeira até a quarta coluna | Passo entre colunas e largura física. |
| Um texto sai da área, mas os demais ficam corretos | Posição, caixa, fonte e quebra de linha desse campo no editor. |
| Primeira linha certa e as seguintes desviam | Altura da página, detecção do rolo e avanço. |
| Linhas em branco entre as impressas | Página solicitada e mídia configurada, antes de compensar o desenho. |

O texto de código pode ocupar várias linhas se o campo estiver configurado para quebra. Reserve altura suficiente e confira o resultado com o maior código esperado; aumentar a caixa não aumenta a etiqueta física.

Na revisão 2.0.1, o desenho padrão reconhecido de 25 × 15 mm ganha uma caixa de código de **7 mm de altura em Y=2 mm**, mantendo o centro do código na mesma posição. A quantidade fica em **Y=9 mm**, com 4 mm de altura. Fonte, X e largura existentes são preservados; layouts personalizados fora do padrão reconhecido não são alterados por essa atualização. Confira novamente uma linha física após a correção.

Os ajustes do layout devem permanecer separados das medidas do rolo e da página. Centralizar os campos no editor não corrige um passo errado; deslocar Y não corrige um erro acumulado entre linhas.

## Quando considerar concluído

Valide quando todas as colunas estiverem dentro das etiquetas e um pequeno lote mantiver o alinhamento vertical. Um trabalho aceito pelo spooler é evidência de envio, não de impressão física correta. Não houve nova calibração, reset ou nova impressão física durante esta pesquisa documental.

As fontes e as observações que sustentam este guia estão em [REFERENCIAS.md](REFERENCIAS.md).
