Greta Studio é um produto Troven. Esta atualização corrige a busca de novas versões do aplicativo.

- A busca passa a consultar diretamente o feed público da última release, em vez do conector da API GitHub que não encontrou atualizações em uma instalação 2.6.1.
- Botão **Buscar atualização** em **Guia de uso** para checar manualmente.
- A busca manual informa quando o aplicativo já está atualizado ou quando ocorre uma falha.
- Mantém os modelos, credenciais, perfis e dados locais.

Para instalações que ainda não oferecem a atualização, execute o `GretaStudio-win-Setup.exe` desta release uma vez. Depois, o aplicativo volta a consultar as novas versões ao abrir. Cópias portáteis continuam exigindo atualização manual ou instalação pelo Setup.

Diagnóstico: com os metadados reais de uma instalação 2.6.1, o conector anterior retornou nenhuma atualização, enquanto o feed direto encontrou a versão publicada. A correção usa o caminho validado.
