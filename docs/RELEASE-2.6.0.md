Greta Studio 2.6.0 traz a nova interface da marca e a sincronização automática dos modelos.

- Interface com paleta Greta, fontes Inter e Unbounded, campos e menus redesenhados e animações GSAP/Lottie.
- Editor de etiquetas integrado à interface web, com prévia real e traço independente.
- Quantidade da NETO corrigida para Y=7,4 mm, dentro da etiqueta. A migração preserva os demais ajustes.
- Sincronização dos modelos pelo GitHub: um computador publica os ajustes e os receptores os recebem sem nova release. Alterações ficam no histórico do repositório.
- Fila de envio para falhas de conexão, proteção da credencial pelo usuário Windows e pausa do recebimento enquanto o editor está aberto.
- Impressora, perfil físico e produtos do lote permanecem locais.

Após atualizar, abra **Modelos → Sincronização** nos computadores receptores e configure `TrovenDev/greta-etiquetas`, branch `main`, com publicação desativada. Como o repositório é privado, cada receptor precisa de uma credencial GitHub com acesso Contents: somente leitura. Não use a credencial de publicação nos receptores.

Esta atualização inicial instala o recurso de sincronização. Depois da configuração, mudanças nos modelos não exigem novas versões do aplicativo.

O instalador verifica o Microsoft Edge WebView2 Runtime e oferece a instalação quando necessário. A versão continua sendo o mesmo Greta Studio e preserva seus dados locais.

Validação: testes de layout, persistência, migração NETO, geometria de impressão, sincronização com falha de rede/conflito, credencial protegida e integração da interface web. Nenhuma etiqueta foi enviada à impressora pelos testes.
