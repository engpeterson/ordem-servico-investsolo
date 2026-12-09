# Ordens de Serviço — Manutenção (Investsolo)

App web para a equipe abrir ordens de serviço de manutenção, com:

- fotos da ferramenta (câmera ou galeria);
- itens para comprar ou consertar, com quantidade e valor;
- valor máximo de gasto por OS, com aviso quando passa do limite;
- lista geral de itens pendentes, que pode ser copiada para o WhatsApp.

## Onde ficam os dados

Usa o **mesmo Supabase do sistema InvestSolo** (`investsolo-app`):

- **Login:** os mesmos e-mails e senhas do sistema. Quem não está cadastrado em
  "Usuários" no sistema não consegue ler nem gravar nada (regras já existentes no banco).
- **OS:** uma linha da tabela `app_state`, com a chave `os_manutencao`. Quando duas
  pessoas salvam ao mesmo tempo, as listas são juntadas item a item.
- **Fotos:** bucket privado `anexos`, pasta `os-manutencao/`. São reduzidas no
  celular antes de enviar.

Não é preciso criar nada novo no Supabase.

## Arquivos

- `index.html` — o app.
- `js/config.js` — endereço e chave pública do Supabase (a mesma do sistema).
- `js/supabase.min.js` — biblioteca oficial do Supabase (cópia da usada no sistema).
