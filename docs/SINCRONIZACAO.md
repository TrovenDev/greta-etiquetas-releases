# Modelos compartilhados entre computadores

A sincronização usa um arquivo XML versionado no GitHub: `configuracao-compartilhada/etiquetas.xml`. Publicar um modelo cria um commit nesse arquivo. Os valores compartilhados passam a ser a referência das instalações conectadas; o código C# não precisa ser recompilado para cada ajuste.

## Configurar uma vez

1. Instale a versão do aplicativo que contém a sincronização em cada computador. Versões anteriores não têm esse recurso.
2. Em **Modelos → Sincronização**, informe o mesmo repositório e a mesma branch em todas as instalações.
3. No computador administrador, ative **Este computador pode publicar modelos**. Informe na interface um token GitHub restrito ao repositório escolhido, com permissão **Contents: leitura e gravação**.
4. Nos demais computadores, deixe a publicação desativada. Em repositório privado, configure um token com acesso **Contents: somente leitura**. Em repositório público, a leitura funciona sem token.
5. No administrador, use **Publicar todos os modelos** uma vez para estabelecer a configuração inicial.

O token nunca é enviado para o Git nem incluído no executável. Ele fica protegido com DPAPI em `data/sync-token.bin`, vinculado ao usuário Windows. A configuração de conexão fica em `data/sincronizacao.json`. Não copie a credencial para outros computadores; configure a credencial de cada instalação na interface.

## Funcionamento

- Salvar um modelo no publicador grava os dados locais e tenta publicar a alteração automaticamente.
- Os receptores consultam os modelos ao abrir o app e periodicamente: a cada minuto com token ou dois minutos sem token, para respeitar o limite público do GitHub.
- Enquanto um editor está aberto, o download não substitui o modelo em edição.
- Falhas de conexão mantêm os dados locais e uma fila persistente (`sync-pendente.xml`); uma nova tentativa ocorre no próximo ciclo ou na próxima abertura.
- Cada envio atualiza apenas a empresa/modelo alterado. Conflitos de SHA provocam nova leitura e tentativa, sem sobrescrever os demais modelos.
- Modelos inválidos não substituem os modelos locais. Receptores não podem salvar ajustes enquanto o modo de sincronização estiver ativo; a edição deve ser feita no publicador.
- Impressora, perfis físicos do driver, deslocamentos, seleção da empresa e produtos do lote não são enviados.
- Os nomes das empresas permanecem locais. Os identificadores estáveis conectam o modelo compartilhado à empresa correspondente.

Alterações ficam no histórico do arquivo XML do repositório, não como substituições automáticas dos métodos de padrão no código C#. Instalações novas recebem a referência ao conectar e sincronizar. Para desfazer um ajuste, publique novamente o modelo desejado pelo administrador.

`SharedLayoutChecks` verifica envio, persistência após falha de rede, conflito de SHA, recebimento, pausa durante edição e rejeição de dados inválidos com um servidor simulado, sem acessar o GitHub. A proteção DPAPI requer acesso às chaves do usuário Windows; o teste deve rodar fora de um sandbox que bloqueie essas chaves.
