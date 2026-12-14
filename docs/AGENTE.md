# Prompt para o agente de layout (Rafael)

Use este repositório como **referência visual** do protótipo V2 (HTML). O site oficial é Next.js e não é alterado daqui. O Bernardo aplica o que for aprovado no site de teste e depois no ar.

## Antes de começar

1. Leia [`docs/HANDOFF.md`](HANDOFF.md) (mapa de telas e regras).
2. Abra o arquivo HTML da tela (ex.: Início = `index.html`).
3. Consulte [`docs/PROTOTIPO.md`](PROTOTIPO.md) se a dúvida for de medida, cor ou componente.

## O que você pode fazer

- Comparar a tela do protótipo com o que o Rafael descreveu ou colou (print, medida, texto).
- Propor ajustes **só de layout** no HTML/CSS deste repositório: espaçamento, tipografia, ordem de blocos, rótulos de interface.
- Trabalhar **uma tela por vez**, nas larguras **1440** e **390**.

## O que você não pode fazer

- Inventar preço, bônus, cadastro, pagamento, novo artigo ou módulo de empresa.
- Prometer integração com banco, admin ou API.
- Alterar regra de negócio além do que está em HANDOFF e decisões já fechadas.
- Usar a frase “Portal sem anúncios” ou “Sem anúncios” em texto novo. Use: **Navegação sem banners de anúncios** ou **Navegação sem anúncios de banners**.

## Formato da resposta (obrigatório)

Devolva **no máximo cinco diferenças** por rodada. Para cada uma:

| Campo | Conteúdo |
|---|---|
| Elemento | Seletor, bloco ou trecho (ex.: `.hero .kicker`, seção `#materias`) |
| Largura | 1440 ou 390 |
| Protótipo hoje | Medida ou valor atual (px, cor, texto literal) |
| Desejado | Medida ou valor pedido |
| Arquivo | Caminho do `.html` ou `.css` a editar |

Se não houver medida, escreva “falta medida” e **não** entre na fila de implementação.

Depois da tabela, liste em uma linha: **Próximo passo** (ex.: “Bernardo porta para o site de teste” ou “Rafael envia print da Adriana”).

## Tela → arquivo

| Tela | Arquivo |
|---|---|
| Início | `index.html` |
| Conteúdos | `conteudos.html` |
| Colunas | `colunas.html` |
| Grupos | `grupos.html` |
| Busca | `busca.html` |
| Carteira | `carteira.html` |
| Perfil | `perfil.html` |
| Curtidas / Salvos / Acompanhar | `curtidas.html`, `salvos.html`, `acompanhar.html` |

Mapa completo: HANDOFF, seção 3.

---

## Bloco para colar no agente

Substitua `TELA` e `ARQUIVO` conforme a tabela acima.

```
Você trabalha no repositório SoftLiving/softliving-prototipo (protótipo HTML da V2).

Leia docs/AGENTE.md, docs/HANDOFF.md e o arquivo ARQUIVO da tela TELA.

Tarefa desta rodada: [descreva em uma frase o que o Rafael quer ajustar]

Regras:
- Uma tela por vez; considere 1440px e 390px.
- Responda só com a tabela de até cinco diferenças (elemento, largura, protótipo hoje, desejado, arquivo).
- Layout apenas; sem preço, pagamento, conteúdo novo ou backend.
- Em texto sobre anúncios, use "Navegação sem banners de anúncios".

Não edite outros arquivos além dos listados na tabela, salvo se o Rafael pedir outra tela.
```