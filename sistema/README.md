# Sistema do negócio

Markdowns para gerar um sistema (academia, vendas ou o próximo). API, site e app são deste negócio. A senha fica no autenticador global.

| Arquivo | Quando ler |
|---|---|
| `promptmds-backend.md` | API. Empresa (CNPJ) é o tenant. Vínculo da pessoa com a empresa |
| `promptmds-frontend.md` | Site. Troca de empresa dentro deste sistema |
| `promptmds-mobile.md` | App exclusivo. Login com CPF e senha, pela API deste sistema |
| `promptmds-commits.md` | Antes de commit, tag ou bump |
| `promptmds-git.md` | Antes de branch, pull request ou release |
| `../promptmds-fluxo.md` | Passo a passo: alteração, verificação, teste, liberação |

Pedido só de API: `promptmds-backend.md`. Pedido com site ou app: ler também o markdown daquela parte.

O repositório gerado tem `backend/`, `frontend/` e `mobile/` na raiz. As três pastas nascem juntas.
