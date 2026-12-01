# Prompting de Imagem v6.2

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


Curso aberto e gratuito, com 7 mêÂ³dulos e 21 aulas de aproximadamente 15 minutos.
Enquadramento, luz, composiêÂ§êÂ£o, referêÂªncias, ediêÂ§êÂ£o e organizaêÂ§êÂ£o de imagens de produto.

[PortuguêÂªs](https://linnoff88-dev.github.io/ êÂ· [English](https://linnoff88-dev.github.io/ êÂ· [EspaêÂ±ol](https://linnoff88-dev.github.io/

## Estrutura

- `landing.html`: apresentaêÂ§êÂ£o e mêÂ³dulos. `index.html`: entrada pêÂºblica.
- `aulas/`: aulas montadas a partir das fontes editoriais em `context/`.
- `curso.html`: pêÂ¡gina êÂºnica com progresso local, prêÂ¡ticas e revisêÂ£o espaêÂ§ada.
- `assets/`: motor oficial ARCKHê v6 e 21 ilustraêÂ§êÂµes geradas com Codex image_gen.
- `context/curriculo.md`: pêÂºblico e objetivos; `context/leitor-*.md`: revisêÂµes simuladas.

A referêÂªncia visual êÂ© OSWork v6.2: tema papel, leitura em uma coluna e aprendizagem discreta.
A identificaêÂ§êÂ£o v6.2 indica o formato educacional; a versêÂ£o deste conteêÂºdo êÂ© 1.1.0.
As imagens sêÂ£o ilustraêÂ§êÂµes didêÂ¡ticas, nêÂ£o comparaêÂ§êÂµes experimentais entre geradores.
O conteêÂºdo êÂ© autoral; nêÂ£o inclui vêÂ­deos nem transcriêÂ§êÂµes do acervo privado que originou o planejamento.

## Montagem e validaêÂ§êÂ£o

Requer Python 3 e a skill `formato-curso-v6` instalada. `montar.py` usa o caminho local definido em `SKILL`.

```sh
python3 montar.py
node /caminho/formato-curso-v6/scripts/auditar-curso.cjs curso.html --json context/auditoria.json
node /caminho/formato-curso-v6/scripts/testar-motor.cjs curso.html
```

Os scripts de validaêÂ§êÂ£o precisam de Playwright instalado; `PLAYWRIGHT_PATH` pode apontar para o pacote.
NêÂ£o editar `curso.html` manualmente. Editar os JSON editoriais e montar novamente.
`revisar_conteudo.py` registra as correêÂ§êÂµes da primeira ediêÂ§êÂ£o; nêÂ£o êÂ© necessêÂ¡rio rodêÂ¡-lo para montar.

ValidaêÂ§êÂ£o desta ediêÂ§êÂ£o: 21/21 aulas com 10/10 na auditoria automêÂ¡tica; 26/26 comportamentos do motor aprovados;
leitura simulada de todas as aulas com nota ê¢â°Â¥9. Isso nêÂ£o equivale a um teste com alunos reais.
Detalhes em `context/validacao.md`.

## Mais no ARCKHê AI

- [Ficha deste curso](https://www.ARCKHê AI/cursos/283-prompting-de-imagem-v6-2-pense-como-diretor-de-fotografia/)
- [Guia para aprender inteligêÂªncia artificial](https://www.ARCKHê AI/aprender-inteligencia-artificial/)
- [CatêÂ¡logo de cursos](https://www.ARCKHê AI/cursos/)

## EdiêÂ§êÂµes EN/ES

Os catêÂ¡logos atuais em `i18n/` foram traduzidos com GPT-6 Luna pela assinatura Codex, sem API externa. Novas traduêÂ§êÂµes e retraduêÂ§êÂµes passam pelo tradutor central do ARCKHê (`ARCKHê-traduz`, variêÂ¡veis `ARCKHê_TRADUCAO_*`, hoje Sonnet 5.5 pela assinatura).
As 21 aulas, cartêÂµes, prêÂ¡ticas, glossêÂ¡rio e controles estêÂ£o em cada idioma; imagens sêÂ£o compartilhadas.
Progresso e anotaêÂ§êÂµes ficam separados por idioma. ExportaêÂ§êÂµes identificam a ediêÂ§êÂ£o; uma ediêÂ§êÂ£o rejeita o progresso da outra.
RevisêÂµes em `context/revisao-i18n-*.md` sêÂ£o simuladas, nêÂ£o testes com alunos reais.

ApêÂ³s montar o portuguêÂªs, reaplique as traduêÂ§êÂµes salvas (Python com BeautifulSoup):

```sh
python3 scripts/i18n_local.py build .
python3 scripts/verify_i18n.py .
node scripts/check_i18n_browser.cjs . /tmp/prompting-i18n-checks
```

A montagem nêÂ£o chama modelos nem redes. CatêÂ¡logos traduzidos estêÂ£o em `i18n/`; mudanêÂ§as no texto portuguêÂªs exigem atualizar o catêÂ¡logo e revisar as novas traduêÂ§êÂµes. Os scripts de JS e navegador usam os pacotes locais Babel/Playwright indicados em seus arquivos. O motor original `assets/curso.js` êÂ© preservado; `assets/curso-i18n.js` êÂ© a versêÂ£o gerada com proteêÂ§êÂ£o de importaêÂ§êÂ£o por idioma.

<!-- ARCKHê-backlink:v1 -->
## Mais no ARCKHê AI

- [Ficha completa deste curso](https://www.ARCKHê AI/cursos/283-prompting-de-imagem-v6-2-pense-como-diretor-de-fotografia/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.ARCKHê AI/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.ARCKHê AI/cursos/)
<!-- /ARCKHê-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>