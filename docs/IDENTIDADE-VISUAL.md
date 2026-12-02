# Identidade visual Greta

A interface segue o manual de `D:\Identidade Visual\Identidade Greta\greta-manual-marca.html`, consultado em 02/12/2026. Os arquivos necessários foram copiados para o projeto; a instalação não depende dessa pasta.

| Papel | Valor |
| --- | --- |
| Esmeralda: ação principal | `#075C4B` |
| Verde de apoio: interação | `#24866D` |
| Floresta: navegação e texto | `#102E28` |
| Marfim: fundo | `#F5F2E9` |
| Aço: texto secundário | `#596F62` |
| Dourado: assinatura | `#D9BB80` |
| Títulos e indicadores | Unbounded |
| Controles e texto de apoio | Inter |

`Presentation/Theme.cs` centraliza o tema nativo. `Brand` contém o logotipo oficial, o símbolo, a animação original `greta-contorno.lottie.json` e o cabeçalho HTML. O ícone vem do favicon oficial. As fontes de interface não substituem as fontes configuradas nos campos das etiquetas.

O cabeçalho usa GSAP 3.14.2 para entrada dos textos e Lottie Web 5.13.0 para o símbolo oficial, compatível com o formato JSON usado pelo LottieFiles. A animação toca uma vez e pode ser repetida pelo botão do símbolo. A preferência `prefers-reduced-motion` mantém o estado final estático; animações pausam quando o documento fica oculto. JavaScript, JSON e fontes são distribuídos localmente, sem CDN em tempo de execução.

`BrandHeader` hospeda os arquivos locais no Microsoft Edge WebView2. A instalação do runtime Evergreen é necessária para as animações. Sem o runtime, títulos e descrições continuam disponíveis em controles nativos. Navegação externa, novas janelas, permissões, menus de contexto e ferramentas de desenvolvimento estão desabilitados nessa camada. O cache fica em `%LocalAppData%\GretaStudio\BrandWebView`.

Os binários JavaScript conservam seus avisos de autoria; a licença MIT do Lottie e uma cópia da página da licença padrão do GSAP acompanham `Brand/vendor`. As fontes incluem suas licenças OFL na pasta `fonts`.

Validação: `scripts/build.ps1`, `scripts/check.ps1` e inspeção da janela, incluindo navegação entre páginas e repetição do símbolo. A interface usa a mesma impressão nativa e os mesmos layouts salvos.


## Interface web do aplicativo

A ?rea principal agora usa HTML/CSS/JavaScript em WebView2 (`Brand/studio.*`). Inputs, menus de sele??o, tabela e modais seguem o mesmo desenho. Os menus oferecem setas, Home/End, Enter, Escape e busca pela primeira letra. GSAP anima a entrada das p?ginas e o Lottie oficial permanece local.

`WebWorkspace.cs` hospeda apenas a origem local `https://greta.invalid/studio.html`; `MainForm.Web.cs` valida comandos e usa os servi?os existentes. Pr?via em PNG e impress?o continuam no mesmo renderizador C#, com os layouts XML por empresa. O editor web trabalha sobre uma c?pia e s? grava ao confirmar. Sem WebView2, a interface nativa permanece como alternativa.

Verifica??o integrada: executar `GretaStudio.exe --web-self-test <pasta-de-relatorio>`. Usa uma pasta de dados isolada, testa os seletores por teclado e clique, cadastra c?digo com zeros e Unicode, salva/reabre um layout e verifica a quantidade da NETO em Y=7,4 mm. N?o envia impress?o. O relat?rio inclui capturas da tela, do dropdown e do editor.
