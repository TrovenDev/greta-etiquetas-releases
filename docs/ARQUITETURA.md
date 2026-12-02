# Organização e manutenção do Greta Studio

O projeto atual está em **`src/Greta.Etiquetas`**, usa **C#/.NET 10 LTS e WinForms** e gera `GretaStudio.exe`. A publicação **2.0.1** fica em `dist/GretaStudio-2.0.1`. O `.csproj` não declara pacotes externos. A impressão usa o driver instalado no Windows.

Os arquivos antigos na raiz preservam as etapas anteriores. Para evoluir o aplicativo atual, trabalhe em `src/Greta.Etiquetas` e compile com `scripts/build.ps1`.

## Onde alterar cada comportamento

| Pasta ou arquivo | Responsabilidade |
| --- | --- |
| `Program.cs` | Inicialização, pasta `data`, migração inicial e execução de `--self-test`. |
| `Domain/ProductItem.cs` | Produto e leitura de duas colunas TSV, incluindo células entre aspas e códigos com quebras de linha. |
| `Domain/PrintProfile.cs` | Geometria da impressão: página, colunas, passo, escala e deslocamentos. |
| `Domain/LayoutEtiqueta.cs` | Campos, medidas em mm, validação, centralização, XML e desenho compartilhado. |
| `Infrastructure/AppStore.cs` | Leitura, migração, gravação e recuperação dos XML. |
| `Infrastructure/WindowsPrintService.cs` | Driver, preferências da sessão, documento, diálogos de prévia e impressão, diagnóstico. |
| `Presentation/MainForm.cs` | Navegação, entrada de produtos, propostas de modelo e captura do lote. |
| `Presentation/EditorEtiqueta.cs` | Canvas, seleção, arraste, tamanho, propriedades e desfazer. |
| `Presentation/LabelPreview.cs` | Exibição do desenho no aplicativo. |
| `Presentation/Theme.cs` | Cores, tipografia e controles visuais compartilhados. |
| `Diagnostics` | Verificações executáveis de desenho, dados, persistência e contratos de impressão, sem hardware. |

As classes ainda estão no namespace global para manter compatibilidade com o código legado que foi separado em arquivos. O `RootNamespace` do projeto não adiciona automaticamente namespaces às classes existentes. Uma migração de namespaces deve ser uma alteração própria, acompanhada de compilação e verificações, sem misturá-la com ajustes de impressão.

O domínio de layout usa `System.Drawing` para desenho e metadados utilizados no editor. A separação atual organiza responsabilidades; ela não torna esse renderizador independente do Windows.

## Desenho e geometria do rolo são coisas diferentes

`LayoutEtiqueta` descreve uma etiqueta individual. Seus campos têm X/Y, largura/altura em milímetros, fonte, alinhamento, prefixo e origem do conteúdo. O modelo de peso mede **22 × 12 mm**, mesmo que a página da linha inteira meça **80 × 12 mm**.

`PrintProfile` descreve a linha enviada ao driver: dimensão da página, número de colunas, passo, escala e correções globais X/Y. O código posiciona as colunas sobre essa página e chama o mesmo `LayoutEtiqueta.Draw` usado pelas prévias.

Mantenha os padrões de deslocamento em **X=0 e Y=0**. O layout padrão centraliza os campos dentro da etiqueta; não acrescente +2 mm em X para compensar o desenho. Uma correção física aprovada pelo usuário pertence ao perfil de impressão.

Antes de alterar uma dimensão, identifique a origem do problema:

- Um campo cortado ou mal posicionado: layout do campo.
- Todas as colunas igualmente deslocadas: correção X/Y do perfil.
- Erro que cresce de uma coluna para a outra: passo entre colunas.
- Erro que cresce entre linhas: altura da página e detecção/avanço da mídia.

As medidas do relatório DevMaster são uma referência de trabalho. Não as transforme em limites gerais da impressora.

### Correção de geometria na versão 2.0.1

O novo arquivo local `relEtq0005.repx`, cujo nome interno é `relEtq0019`, descreve a etiqueta de 25 × 15 mm: página de **105,2 × 15 mm**, margem esquerda de **3 mm**, direita de **0 mm** e quatro colunas. O passo calculado é `(105,2 − 3 − 0) ÷ 4 = 25,55 mm`. Esse é o padrão do perfil 0. Desde a versão 2.4.3, o perfil de 25 × 12 mm usa 105,2 × 11,9 mm, com o mesmo passo de 25,55 mm.

Na migração do perfil antigo reconhecido de 25 × 15 mm, corrija largura e passo sem deslocar a origem inicial de 3 mm nem acrescentar compensação global X. Comparado ao passo anterior de 24,6 mm, as origens das colunas mudam **0; +0,95; +1,90; +2,85 mm**. A primeira etiqueta conserva sua posição horizontal.

Para o desenho padrão reconhecido de dois campos e altura de 15 mm, a caixa do código passa de Y=3,25/altura=4,5 mm para **Y=2/altura=7 mm**, mantendo seu centro vertical em 5,5 mm. A quantidade passa de Y=7,75 para **Y=9 mm**, com altura de 4 mm. A atualização preserva fonte, X e largura existentes; desenhos personalizados fora dos critérios reconhecidos não devem ser reformatados automaticamente.

O REPX contém código de configuração serializado, fornecido como arquivo local. A análise lê essa configuração; não requer decompilar o executável do DevMaster. A altura do `Detail` registrada nesse arquivo é aproximadamente 59,889 mm e não deve substituir a altura de página de 15 mm. A caixa e a fonte do DevMaster servem como referência, sem impor fonte menor ao desenho atual.

## Caminho de dados até a impressão

1. `ProductParser` converte a colagem TSV em produtos. Código permanece texto; quantidade deve ser inteiro positivo. Uma linha de produto corresponde a uma etiqueta, e a quantidade é conteúdo impresso.
2. O formulário captura cópias do perfil, do layout e dos produtos em `LabelPrintJob` antes dos diálogos modais. O lote não compartilha os objetos editáveis da tela.
3. `WindowsPrintService.Validate` verifica o lote e se o desenho cabe na página.
4. O serviço cria um `PrintDocument` com papel personalizado por trabalho, orientação retrato e origem física da página.
5. `BeginPrint` reinicia o contador de páginas. Isso permite que prévia e impressão iniciem pelo primeiro produto.
6. Em `PrintPage`, o serviço usa milímetros, compensa a origem de `PrintableArea` com precisão fracionária e aplica os deslocamentos do perfil. Para cada coluna, aplica posição e escala, chama o renderizador e restaura o estado de `Graphics`.
7. `HasMorePages` mantém o avanço enquanto houver produtos. A última página pode ter posições vazias.

O código usa `PrintableArea.X/Y` em vez de truncar a origem para centésimos de polegada inteiros. A conversão da API continua sendo `valor × 25,4 ÷ 100` para milímetros. A página solicitada é convertida para os inteiros exigidos por `PaperSize`, com arredondamento.

Depois do diálogo de impressão, a página é reaplicada para evitar que uma seleção do driver substitua as medidas do modelo. No teste de uma linha, o número de cópias do documento é forçado a um.

As preferências avançadas abertas pelo aplicativo ficam na sessão de `WindowsPrintService`. O serviço não grava novos padrões globais na impressora. `data/ultima-impressao.txt` registra a página solicitada, a página Windows, a área imprimível, os deslocamentos e o envio ao spooler. Esse registro não comprova o alinhamento físico.

## Texto manual e quebra automática

`LayoutEtiqueta.PrepararTexto` normaliza CRLF e CR para LF em um único caminho compartilhado pelo editor e pela impressão.

| `TextoMultilinha` | `QuebrarLinha` | Resultado |
| --- | --- | --- |
| `false` | `false` | Enter é convertido em espaço; uma linha. |
| `true` | `false` | Preserva Enter; não quebra automaticamente pela largura. |
| `false` | `true` | Preserva Enter e permite quebra automática. |
| `true` | `true` | Preserva Enter e permite quebra automática. |

O XML grava os dois atributos. A ausência deles em arquivos antigos resulta em `false`, evitando ativar múltiplas linhas sem solicitação.

O renderizador recorta cada campo à sua caixa. Quando o ajuste automático de fonte está ativo, mede largura e altura do texto antes de reduzir a fonte; a medição de texto com quebra automática não deve esconder linhas excedentes limitando antecipadamente a altura à caixa.

O atalho **Usar código em duas linhas** cria uma proposta sobre um clone do modelo e abre o editor. Somente **Salvar modelo** confirma a alteração. Cancelar não deve modificar o estado salvo.

## Empresas e estilos (2.1.0)

`Domain/CompanyVariant.cs` guarda id fixo (`neto`, `empresa2`, `empresa3`, `empresa4`), nome editável e os três layouts. `Infrastructure/CompanyStore.cs` cria as empresas a partir dos layouts atuais de `AppStore` (cópias independentes), lê/grava `data/empresas.xml` de forma atômica com `.bak` e registra avisos sem apagar empresas válidas. `LayoutEtiqueta.Estilo` (`EstiloEtiqueta`: Normal, PilulaQuantidade, MolduraArredondada, Separador) e os atributos `EspessuraDecoracao`, `RaioCantos` e `MargemMoldura` são serializados no XML do layout; XML antigo sem esses atributos carrega como Normal. A decoração é desenhada em `DesenharDecoracao`, antes do texto, só com contorno e dentro do recorte da etiqueta. `Diagnostics/CompanyChecks.cs` e `Diagnostics/DecorationChecks.cs` cobrem persistência, fallback, estilos nos três modelos, folga entre contorno e texto e a imagem `estilos-validacao.png`.

## Persistência e compatibilidade

`AppStore` mantém os três perfis e layouts. Os arquivos vigentes ficam em `data`, junto ao executável:

- `configuracao-etiquetas.xml`: impressora e seis ajustes numéricos por modelo, com identificação, nome e colunas.
- `layouts-etiquetas.xml`: dimensões e campos de cada desenho.
- `.bak`: versão anterior gerada ao substituir um arquivo existente.

Os números são persistidos com cultura invariável. A gravação primeiro prepara arquivos temporários; a substituição mantém backup. Se a segunda gravação falhar, o armazenamento tenta restaurar a primeira para não deixar ajustes e layouts de gerações diferentes. Falhas de leitura são apresentadas como avisos; um backup XML válido é tentado quando o arquivo principal não pode ser lido.

Na primeira abertura sem os dois XML em `data`, `Program` procura `relEtq0008.repx` em uma pasta ancestral para localizar o kit legado. `ImportLegacy` lê somente os XML conhecidos daquela pasta e salva a migração no novo diretório. Os originais permanecem intactos. A primeira inicialização zera `OffsetX`. Ao carregar a versão 2.0.1, a correção direcionada do perfil antigo reconhecido de 25 × 15 mm atualiza largura e passo; a migração do desenho também exige reconhecer o padrão antigo. As demais personalizações permanecem como dados do usuário.

Não acrescente lógica de banco, impressora ou migração ao editor. Novos atributos devem ter valor padrão explícito para arquivos antigos e passar por salvar/carregar/clone nas verificações.

## Compilação e distribuição

`scripts/build.ps1` publica Release para **Windows x64**, usa o SDK local de `.tools/dotnet` quando disponível e copia os guias para a distribuição. O executável é publicado em arquivo único. A saída padrão é `dist/GretaStudio`; `-OutputDirectory` permite escolher outro destino, como `dist/GretaStudio-2.0.1`.

| Comando | Destino |
| --- | --- |
| `scripts/build.ps1` | Depende do .NET Desktop Runtime 10 x64 instalado. |
| `scripts/build.ps1 -Portable` | Inclui o runtime; pode executar offline depois da publicação. |
| `scripts/build.ps1 -Portable -OutputDirectory .\dist\GretaStudio-2.0.1` | Publicação portátil desta revisão em pasta própria. |
| `scripts/check.ps1` | Executa `--self-test` no binário publicado e lê `.build/checks/resultado.txt`. |

`check.ps1` aponta para a saída padrão. Para uma pasta escolhida por `-OutputDirectory`, execute o respectivo `GretaStudio.exe --self-test "pasta-do-relatorio"` e confira o arquivo de resultado e o código de saída.

Não confunda distribuição portátil com ausência de driver: a Elgin precisa estar instalada no Windows. Preserve a pasta `data` nas atualizações e copie-a junto ao aplicativo ao transportar a instalação.

A publicação self-contained inclui seu próprio runtime. Para receber correções desse runtime, publique novamente com SDK/runtime atualizados; atualizar somente o runtime global do Windows não atualiza o que foi incluído na distribuição. A escolha de .NET 10 LTS segue a [política de suporte da Microsoft](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

## Verificações antes de entregar

Compile e execute `scripts/check.ps1` depois de mudanças em domínio, XML, renderização ou impressão. O modo `--self-test` cobre o comportamento em memória e arquivos de diagnóstico sem abrir o driver nem enviar papel. Os testes incluem texto em várias linhas, recorte, validação, XML antigo, clone, migração, produtos e geometria.

Se a mudança afetar aparência impressa, tamanho de página ou avanço, registre separadamente o resultado de uma linha física na Elgin. Um teste automatizado aprovado não substitui essa evidência.
