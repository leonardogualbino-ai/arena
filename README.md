# ARENA – Futebol & Futsal

Aplicativo pessoal em formato PWA, para futebol e futsal. Prioridade especial ao Palmeiras (profissional masculino, feminino e base).

## Publicação gratuita

1. Ative **Settings → Pages → Build and deployment → Deploy from a branch**.
2. Selecione **main** e **/(root)**; clique em **Save**.
3. Visite `https://leonardogualbino-ai.github.io/arena/` após o GitHub concluir a publicação.

## Informações esportivas

Os dados vêm de `data/games.json`. Inicialmente a lista está vazia de propósito: a integração automática ainda será implementada. O aplicativo nunca mostra jogos fictícios como reais.

Exemplo de formato de partida em `games`:

```json
{"date":"2027-01-01","time":"19:00","sport":"Futebol","competition":"Campeonato","home":"Mandante","away":"Visitante","tv":["Canal oficial"],"free":true,"source":"https://exemplo.org"}
```

O horário deve sempre ser o horário de Brasília. As chaves de API jamais devem ser inseridas diretamente em arquivos públicos do repositório.

## Gratuidade

Hospedagem em GitHub Pages sem custos dentro dos limites aplicáveis. Futuras integrações esportivas dependem da disponibilidade e dos termos das fontes externas.
