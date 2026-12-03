<div align="center">

<a href="https://www.troven.com.br">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/marca/troven-horizontal-negativo.svg">
    <img src="docs/marca/troven-horizontal-positivo.svg" alt="Troven" height="34">
  </picture>
</a>

<br><br>

<img src="docs/marca/greta-simbolo.svg" alt="Símbolo Greta" width="64">

# Greta Studio

### Do código ao rolo. Precisão em cada etiqueta.

**Um produto Troven para preparar, personalizar e imprimir etiquetas no Windows.**

[![Release](https://img.shields.io/github/v/release/TrovenDev/greta-etiquetas-releases?label=release&color=075C4B&labelColor=102E28)](https://github.com/TrovenDev/greta-etiquetas-releases/releases/latest)
![Produto Troven](https://img.shields.io/badge/produto-Troven-2B35F0?labelColor=0F1020)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-075C4B?labelColor=102E28)
![.NET](https://img.shields.io/badge/.NET-10-075C4B?labelColor=102E28)

[**Baixar o aplicativo**](https://github.com/TrovenDev/greta-etiquetas-releases/releases/latest) · [Como usar](#do-excel-para-a-etiqueta) · [Sincronização](#um-ajuste-modelos-atualizados) · [Documentação](#documentação)

</div>

---

O **Greta Studio** transforma listas de produtos em etiquetas para a **Elgin L42 PRO FULL**. Cole os códigos e as quantidades, escolha a empresa, confira a prévia e imprima. Cada empresa mantém seu próprio modelo, com medidas em milímetros e fontes específicas por campo.

Desenvolvido pela **[Troven](https://www.troven.com.br)**, o aplicativo reúne preparação de lotes, edição visual e impressão em um espaço de trabalho com a identidade Greta.

![Interface do Greta Studio: produtos do lote, seleção da empresa e prévia da etiqueta](docs/imagens/greta-studio.png)

## Da preparação à impressão

| Recurso | Na prática |
| --- | --- |
| **Colagem de listas** | Códigos e quantidades entram na ordem copiada do Excel ou de outras fontes de texto. Zeros à esquerda são preservados. |
| **Modelos por empresa** | Neto, Karen/KPS, Greta e 2P têm configurações independentes. Os nomes exibidos podem ser editados. |
| **Editor de etiquetas** | Ajuste posição, caixa, fonte, peso, alinhamento, espaçamento, prefixos e sufixos. |
| **Prévia compartilhada com a impressão** | A imagem na interface é gerada pelo mesmo renderizador C# que desenha as etiquetas para o driver. |
| **Divisão por pacote** | Um produto com 10 peças e pacotes de 3 gera etiquetas com 3, 3, 3 e 1. |
| **Teste de uma linha** | Confira as posições no rolo antes de enviar o lote. |
| **Modelos pelas releases** | O administrador publica uma nova versão com os modelos salvos; os demais PCs recebem ao atualizar. |
| **Atualização do aplicativo** | Baixa novas versões em segundo plano e instala silenciosamente ao fechar o aplicativo. |

## Instalar ou atualizar

**Versão 2.6.6:** peso do Neto no topo, alinhamento vertical no editor e atualizações silenciosas. [Veja os ajustes](docs/RELEASE-2.6.6.md).

1. Acesse a [última release](https://github.com/TrovenDev/greta-etiquetas-releases/releases/latest).
2. Baixe e execute **`GretaStudio-win-Setup.exe`**.
3. Abra o Greta Studio pelo atalho criado na instalação.

O instalador verifica o **Microsoft Edge WebView2 Runtime**, usado pela interface. A distribuição inclui o runtime .NET necessário ao aplicativo. O instalador ainda não possui assinatura digital.

Já usa uma versão instalada? A partir da **2.6.6**, novas versões são baixadas ao abrir e verificadas a cada 30 minutos, sem confirmação. A instalação ocorre silenciosamente ao fechar; a próxima abertura usa a versão nova. Quem está na **2.6.5 ou anterior** precisa aceitar a atualização para a 2.6.6 uma vez, pois o aviso pertence ao código antigo.

Também há um **pacote portátil** na página de releases. Nesse modo, os dados ficam ao lado do executável e a atualização do aplicativo é manual.

## Do Excel para a etiqueta

1. Escolha a **empresa** e o **conteúdo da etiqueta**.
2. Copie os códigos, um por linha, e clique em **Colar códigos**.
3. Copie as quantidades na mesma ordem e clique em **Quantidades**.
4. Se necessário, informe as **peças por pacote**. Use zero para não dividir.
5. Confira a prévia; use o botão de edição ou o duplo clique na linha para ajustar um produto.
6. Clique em **Testar uma linha**, confira o papel e depois use **Imprimir lote**.

A quantidade é o conteúdo impresso no campo. Com a divisão por pacote desativada, cada produto gera uma etiqueta; a quantidade não multiplica o número de cópias.

## Um ajuste, modelos atualizados

Somente o computador administrador prepara os modelos. **Salvar modelo** altera apenas os dados locais; nada é publicado automaticamente ao salvar.

Quando os ajustes estiverem prontos, use **Modelos → Publicar atualização** e confirme. O processo captura os modelos salvos, incrementa a versão, executa os testes e publica a release no GitHub.

Nos demais PCs com a 2.6.6 ou posterior, a atualização é automática: basta fechar e abrir o aplicativo depois do download. **Não é necessário configurar token ou sincronização nos receptores.** Os modelos chegam junto com a nova versão, mantendo impressora, perfil físico e produtos locais. **Guia de uso → Buscar atualização** permite antecipar a verificação.

O botão é habilitado apenas no administrador, que possui o projeto e a autenticação de publicação configurados. As credenciais não são incluídas no instalador. Veja o [guia de publicação](docs/PUBLICACAO-LOCAL.md).

## Precisão no rolo

A interface oferece o rolo **25 × 11,9 mm**, com modelos de **código e quantidade** ou **peso para preenchimento à mão**.

| Medida | Configuração de referência |
| --- | --- |
| Etiqueta | 25 × 11,9 mm |
| Etiquetas por linha | 4 |
| Página | 105,2 × 11,9 mm |
| Origem horizontal | 3 mm |
| Passo horizontal | 25,55 mm |

Os campos usam coordenadas relativas ao canto superior esquerdo da etiqueta. O traço da GRETA pode ser movido independentemente. Na NETO, a quantidade anteriormente fora da área útil foi corrigida para **Y = 6,5 mm**.

A prévia confirma o desenho; o teste físico confirma o resultado na mídia e no driver. Confira material, sensor e calibração conforme o rolo utilizado. Os outros formatos do catálogo continuam preservados nos dados legados.

## Dados preservados

Na versão instalada, os dados ficam em:

```text
%LocalAppData%\GretaStudio\data
```

| Arquivo | Finalidade |
| --- | --- |
| `empresas.xml` | Empresas e layouts por modelo. |
| `configuracao-etiquetas.xml` | Impressora e perfis físicos de impressão. |
| `publicador-local.json` | Habilita a publicação apenas no computador administrador. |
| `modelos-release.sha256` | Recibo da revisão de modelos aplicada. |
| `historico-impressoes.txt` | Registro dos lotes enviados. |
| `ultima-impressao.txt` | Diagnóstico da última impressão. |

O aplicativo mantém cópias `.bak` dos arquivos de configuração. O computador administrador usa sua própria autenticação de publicação. Os receptores não precisam de credencial para receber os modelos pelas atualizações.

## Por dentro do produto

| Camada | Tecnologia |
| --- | --- |
| Aplicativo Windows | C# · .NET 10 · WinForms |
| Interface | HTML · CSS · JavaScript em WebView2 |
| Movimento | GSAP e Lottie, distribuídos localmente |
| Impressão | `System.Drawing` e driver do Windows |
| Modelos e persistência | XML, com configuração independente por empresa |
| Distribuição dos modelos | Pacote versionado na release, com recibo de aplicação por computador |
| Distribuição | Velopack e GitHub Releases |

A interface não depende de uma CDN para carregar fontes ou animações. A identidade visual usa esmeralda, floresta e marfim, com **Inter** nos controles e **Unbounded** nos títulos.

### Desenvolvimento

Requer Windows e o SDK do .NET 10. Os scripts usam o SDK local em `.tools/dotnet` quando disponível.

```powershell
# Compilar o aplicativo
powershell -ExecutionPolicy Bypass -File scripts/build.ps1

# Executar verificações sem enviar impressão
powershell -ExecutionPolicy Bypass -File scripts/check.ps1

# Gerar instalador e pacotes de atualização
powershell -ExecutionPolicy Bypass -File scripts/release.ps1

# Publicar a versão no GitHub Releases
powershell -ExecutionPolicy Bypass -File scripts/release.ps1 -Publish
```

O comando `GretaStudio.exe --web-self-test <pasta>` testa a interface com dados isolados. As verificações cobrem renderização, fontes, XML, migração, geometria, cadastro, edição, menus e sincronização simulada com falha de rede e conflito de publicação. Nenhuma etiqueta é enviada à impressora pelos testes.

```text
src/Greta.Etiquetas/
├── Brand/             Interface web e recursos visuais locais
├── Domain/            Layouts, campos, produtos e perfis
├── Infrastructure/    Persistência, impressão, sincronização e atualizações
├── Presentation/      Aplicativo Windows e integração com a interface
├── Diagnostics/       Verificações automatizadas
└── fonts/             Fontes distribuídas com o aplicativo

configuracao-compartilhada/  Modelos publicados e versionados
scripts/                    Compilação, testes e release
docs/                       Guias técnicos, identidade e operação
```

## Documentação

- [Publicar atualizações pelo computador administrador](docs/PUBLICACAO-LOCAL.md)
- [Identidade visual e interface](docs/IDENTIDADE-VISUAL.md)
- [Impressora e calibração](docs/IMPRESSORA.md)
- [Arquitetura e manutenção](docs/ARQUITETURA.md)
- [Novidades da versão 2.6.0](docs/RELEASE-2.6.0.md)
- [Ajustes da versão 2.6.1](docs/RELEASE-2.6.1.md)
- [Botão Limpar lote na versão 2.6.2](docs/RELEASE-2.6.2.md)
- [Correção de acentuação na versão 2.6.3](docs/RELEASE-2.6.3.md)
- [Correção do atualizador na versão 2.6.4](docs/RELEASE-2.6.4.md)
- [Publicação de modelos na versão 2.6.5](docs/RELEASE-2.6.5.md)
- [Peso no topo e atualização silenciosa na versão 2.6.6](docs/RELEASE-2.6.6.md)

---

<div align="center">

**Greta Studio é um produto Troven.**

Desenvolvimento de software para conectar os detalhes da operação ao trabalho de todos os dias.

[Conheça a Troven](https://www.troven.com.br) · [Baixe o Greta Studio](https://github.com/TrovenDev/greta-etiquetas-releases/releases/latest)

</div>
