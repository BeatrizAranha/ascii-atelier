# ASCII Atelier

Gerador de desenhos e cartões com emoticons para comentários da Steam. Um arquivo HTML e o banner (`hero.webp`), sem servidor, bibliotecas ou login. A prévia carrega as imagens dos emoticons da Steam; sem internet, mostra quadrados.

**English:** a free generator of emote art and Unicode text for Steam comments. Open it with [`?lang=en`](https://beatrizaranha.github.io/ascii-atelier/?lang=en).

## Usar

Abra `index.html` no navegador, carregue seus emoticons, escolha uma ideia ou um molde e copie o comentário.

A aba **Só texto e símbolos** (`#texto`) dispensa emoticons: letras Unicode, enfeites, bichinhos e desenhos em braille.

A aba **Prontos pra copiar** (`#prontos`) traz modelos separados por estilo, para copiar ou editar. A aba **Memes** (`#memes`) funciona igual e guarda no navegador os memes que você colar.

## Personalizar

No `index.html`:

- `TEMPLATES`: moldes em matrizes de `1` (preenchido) e `0` (vazio).
- `IDEAS`: mensagens prontas. `{1}` e `{2}` são emoticons; `{arte}` é o desenho.
- `LETTERS`, `FRAMES`, `CRITTERS`: letras, enfeites e bichinhos da aba de texto.
- `PRESETS`, `MEMES` e `ART`: modelos prontos, memes e suas ilustrações. `{t}` marca a frase.
- `ENGLISH`: traduções para o inglês, com o texto em português como chave.
- `SUPPORT`: dados de apoio, vazio por padrão. Tudo nele fica público.

Novidades em [CHANGELOG.md](CHANGELOG.md).

## Créditos

Fonte Courier Prime, sob a licença SIL OFL 1.1 (`OFL-CourierPrime.txt`).

Projeto independente, sem vínculo com a Valve. Steam é marca da Valve Corporation.
