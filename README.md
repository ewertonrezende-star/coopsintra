# Mapa Stock — COOPSINTRA

Aplicação web/PWA para preparação e preenchimento de mapas de stock e encomendas das lojas da Cooperativa Agrícola de Sintra.

- **Aplicação:** https://ewertonrezende-star.github.io/coopsintra/
- **Repositório:** https://github.com/ewertonrezende-star/coopsintra
- **Branch:** `main`
- **Módulo no Portal Coop:** Mapa Cereais e Rações / Mapa Stock, conforme a configuração do portal.

## Objetivo

A Central/Compras publica os dados de referência e as lojas registam o stock real e as necessidades de encomenda. Os dados são sincronizados online para permitir o acompanhamento centralizado.

## Funcionalidades

### Central / Compras

- Criar e publicar um mapa com código/link próprio.
- Carregar ficheiros de stock geral e dados de vendas por loja.
- Disponibilizar o mapa às lojas.
- Consultar os preenchimentos guardados.

### Lojas

- Aceder com o código do mapa e a credencial da loja.
- Consultar artigos, fornecedores, stock e vendas.
- Registar stock real, alterações e observações.
- Consultar a previsão/necessidade de encomenda.
- Guardar os dados online.
- Exportar para Excel/CSV, imprimir e enviar por email, conforme as opções existentes.

## Lojas

| Código | Loja |
| --- | --- |
| AL | Albarraque |
| AM | Arneiro Marinheiro |
| CO | Colares |
| MM | Mem Martins |
| LC | Sintra |
| SA | Sabugo |

## Tecnologia e armazenamento

- HTML, CSS e JavaScript numa aplicação estática.
- Supabase para persistência e sincronização dos mapas.
- SheetJS para leitura e exportação de folhas de cálculo.
- Manifest e service worker para instalação PWA e cache básico.

## Estrutura do repositório

- `index.html` — aplicação principal.
- `manifest.webmanifest` — configuração PWA.
- `sw.js` — cache e suporte PWA.
- `logo-coopsintra.png` e `icons/` — identidade visual e ícones.
- `Mapa_Ribeiros teste.html` — ficheiro de teste; validar a sua finalidade antes de o utilizar em produção.

## Desenvolvimento local

```bash
python3 -m http.server 8080
```

Abrir `http://localhost:8080`.

## Segurança e manutenção

- Não publicar ficheiros de stock, credenciais, passwords ou dados comerciais internos.
- A chave pública utilizada no browser não deve ser confundida com uma chave privada; as permissões devem estar protegidas por RLS.
- Preservar os dados guardados e os identificadores dos mapas.
- Testar importação, gravação, exportação e acesso das lojas antes de publicar.
