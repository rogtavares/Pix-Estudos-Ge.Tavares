# HTTP Client - API Pix

Arquivos para testar a API Pix direto no IntelliJ  de Ge Tavare....(HTTP Client nativo).

## Estrutura

```
http-client/
├── http-client.env.json  → ambientes (homologacao/producao)
├── cob.http              → Cobranças Imediatas
├── cobv.http             → Cobranças com Vencimento
├── pix.http              → Pix recebidos + Devoluções
├── webhook.http          → Webhooks
├── loc-lotecobv.http     → Locations + Lote CobV
└── rec-cobr.http         → Recorrências + CobR + SolicRec
```

## Como usar Ge Tavares ? 

1. Abra qualquer `.http` no IntelliJ
2. Selecione o ambiente no dropdown superior direito (`homologacao` ou `producao`)
3. Clique no ▶ verde na margem esquerda para executar a requisição

## Ambientes

Edite o `http-client.env.json` com as URLs e tokens reais de cada ambiente.

Para não commitar tokens, crie um `http-client.private.env.json` (ignorado pelo IntelliJ):

```json
{
  "homologacao": {
    "token": "seu-token-de-homolog"
  },
  "producao": {
    "token": "seu-token-de-producao"
  }
}
```

## Endpoints cobertos

| Arquivo | Endpoints |
|---|---|
| `cob.http` | `PUT/POST/GET/PATCH /cob` |
| `cobv.http` | `PUT/GET/PATCH /cobv` |
| `pix.http` | `GET /pix`, `PUT/GET /pix/{e2eid}/devolucao/{id}` |
| `webhook.http` | `PUT/GET/DELETE /webhook/{chave}` |
| `loc-lotecobv.http` | `POST/GET/DELETE /loc`, `PUT/GET /lotecobv` |
| `rec-cobr.http` | `POST/GET/PATCH /rec`, `/solicrec`, `/cobr` |
