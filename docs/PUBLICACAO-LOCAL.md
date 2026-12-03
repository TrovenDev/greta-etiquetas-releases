# Publicar uma atualização pelo computador administrador

O fluxo atual distribui os modelos junto com uma release do aplicativo. Os receptores não precisam de token GitHub.

## Uso

1. No computador administrador, edite as etiquetas e clique em **Salvar modelo**. Isso salva apenas os dados locais.
2. Quando os ajustes estiverem prontos, abra **Modelos → Publicar atualização** e confirme.
3. O status informa preparação, geração do instalador, envio e conclusão. O processo pode levar alguns minutos; mantenha o computador ligado e conectado.
4. Nos demais PCs com a 2.6.6 ou posterior, o download ocorre em segundo plano e a instalação é silenciosa ao fechar. Abra novamente para usar a versão nova. **Guia de uso → Buscar atualização** antecipa a verificação. Versões anteriores precisam aceitar a atualização para a 2.6.6 uma vez.

Somente os modelos salvos até a captura inicial da publicação são incluídos. Se editar novamente durante o processo, publique outra atualização depois de concluí-lo.

## Configuração deste computador

O arquivo local `data/publicador-local.json` habilita o botão e aponta para a pasta do projeto e o arquivo de status. Ele não é incluído no instalador. Apenas este computador é configurado como administrador.

O processo usa `scripts/publish-local-models.ps1`, os modelos de `data/empresas.xml` e a autenticação do GitHub CLI deste usuário Windows. O token é usado somente no processo de envio e nunca faz parte do pacote dos receptores.

O script captura os 20 modelos, atualiza `configuracao-compartilhada/etiquetas.xml`, incrementa a versão de correção, gera as notas da versão e chama o pipeline existente de compilação e testes. Depois faz commit e push dos modelos/versionamento e publica os pacotes no repositório de releases.

Publicações simultâneas são impedidas. Código pendente de commit bloqueia a publicação para não misturar alterações de desenvolvimento. Uma falha de envio preserva o pacote e permite tentar novamente pelo mesmo botão. Os registros ficam em `.build/local-publisher/`.

## Recebimento

O arquivo `modelos-distribuidos.xml` acompanha o aplicativo. O recibo `data/modelos-release.sha256` registra qual revisão foi aplicada. Ao abrir uma versão com uma nova revisão, o receptor aplica os modelos e salva uma cópia de segurança pelos mecanismos existentes.

Impressora, perfil físico, deslocamentos do driver, produtos do lote, seleção e nomes locais não são compartilhados. O administrador não aplica o pacote sobre seus modelos locais. A sincronização direta antiga fica inativa quando o pacote contém os modelos distribuídos.
