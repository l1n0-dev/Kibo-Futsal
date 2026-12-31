# Kibō Futsal

Futsal online visto de cima, no navegador, com servidor autoritativo. Versão 0.0.0. PROTOTIPO INICIAL

## O que funciona

- **Online:** partida casual (fila), salas privadas com código, competitivo com pontuação Elo, reconexão (30 s), abandono.
- **Offline:** contra o computador em 4 níveis (Fácil, Médio, Difícil, Lendário) e treinamento com goleiro opcional.
- **Jogo:** 1v1 a 5v5, com ou sem goleiro, com paredes ou tradicional (lateral, escanteio, arremesso de meta), 6 habilidades opcionais.
- **10 arenas** com a marca no centro, votação entre 3 sorteadas.
- **Replay de gols** com os estados reais da partida, narração pt-BR e legendas opcionais.
- **Contas** (senha com scrypt), histórico, ranking, exclusão de conta, consentimento de armazenamento e textos de privacidade.
- Teclado remapeável, controle padrão e botões de toque.

O que falta está em [docs/ROADMAP.md](docs/ROADMAP.md).

## Instalar e rodar

Precisa de Node.js 22.13 ou mais novo.

```bash
npm install
npm run dev        # cliente em http://localhost:5173 e servidor na porta 8080
```

Para testar o multiplayer, abra duas janelas (uma anônima), crie uma sala privada em uma e entre com o código na outra.

## Comandos

| Comando | Faz |
|---|---|
| `npm test` | testes de física, regras, bots, servidor e contas |
| `npm run typecheck` | verificação de tipos |
| `npm run build` | gera `dist/client` e `dist/server.js` |
| `npm start` | sobe o servidor (que também entrega o site) |
| `npm run build:preview` | gera `dist/preview.html`, um arquivo só, offline |

## Controles

WASD ou setas movem · J passa · Espaço ou K chuta (segure para carregar) · L habilidade · R repõe a bola no treino · Esc pausa.

## Configurar o servidor e publicar

Variáveis em [.env.example](.env.example). Passo a passo em [docs/DEPLOY.md](docs/DEPLOY.md).

## Trocar a marca

Substitua `client/src/assets/logo.svg` (SVG ou PNG transparente, ajustando o nome no `import`). Ela é aplicada nas 10 arenas e no menu.

## Documentação

- [Arquitetura](docs/ARQUITETURA.md)
- [Publicação](docs/DEPLOY.md)
- [Pendências](docs/ROADMAP.md)
