# Havnevik Kontorskjerm

Infoskjermen på kjøkken-TV-en hos Havnevik. Skjermen viser klokke og vær, lysbilder, møter i møterommene, neste konsert med gullkort, nedtellinger, hvem som har lunsj og hva som spilles.

TV-en (Samsung, Tizen) kjører en TizenBrew-modul som laster `tv/index.html`. Den henter siste `tv/app.html` herfra og laster på nytt når `APP_VERSION` endres.

## Endre innhold selv

| Hva | Hvor | Merknad |
|---|---|---|
| Lysbilder | `tv/slides/` | jpg, png, webp eller mp4. Ikke AVIF. Vises innen ca. 15 min. |
| Nedtellinger | `tv/nedtelling.json` | `{ "tittel": "Julebord", "dato": "2026-12-11" }`. Bakgrunnsbilde i `tv/nedtelling/` med tittelen som filnavn (æ→ae, ø→o, å→a, mellomrom→bindestrek). |
| Lunsjrotasjon | `tv/lunsj.json` | Ett par per uke fra mandag `start`. Endres rekkefølgen eller antall par, settes `start` til mandagen da første par skal ha lunsj. |

`tv/manifest.json` lages automatisk av en GitHub Action og skal ikke redigeres for hånd.

Møter og konserter hentes fra en egen tjeneste (gullkort.vercel.app).
