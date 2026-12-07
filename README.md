# MRF | Marcio Rancan Filho

Landing page premium do **Coach Marcio Rancan Filho** — treinador CrossFit Level 1 (CF-L1), personal trainer e treinador de HYROX em São Paulo/SP. A página apresenta o coach, as modalidades e o método de treino, e leva o visitante ao app **Prepare Seu Corpo**.

![Hero — tema escuro](docs/screenshots/desktop-hero-dark.jpg)

## Destaques

- **Hero com vídeo** — clipes de CrossFit em preto e branco, em loop com crossfade e parallax, começando pela corda naval. No celular os vídeos carregam em 360p.
- **Tema escuro e claro** — alternância com transição suave e preferência salva no navegador.
- **100% responsivo** — validado de 320px a 1440px+, com menu em tela cheia e CTA fixo no celular.
- **Iluminação de box** — luz laranja suave ao fundo, que respira devagar.
- **Mockup de iPhone** — prévia do app Prepare Seu Corpo, feita só com CSS.
- **SEO** — meta tags, Open Graph/Twitter, dados estruturados (JSON-LD: Person e ProfessionalService) e um modal com mais de 100 palavras-chave no rodapé.
- **Acessível** — link para pular ao conteúdo, foco visível, `aria-*` e suporte a `prefers-reduced-motion`.
- **Leve** — HTML, CSS e JavaScript puros, sem framework nem build. Imagens em WebP com `srcset`.

## Prints

### Desktop

| Tema escuro | Tema claro |
| --- | --- |
| ![Hero escuro](docs/screenshots/desktop-hero-dark.jpg) | ![Hero claro](docs/screenshots/desktop-hero-light.jpg) |

| Coach | Modalidades |
| --- | --- |
| ![Coach](docs/screenshots/desktop-coach.jpg) | ![Modalidades](docs/screenshots/desktop-modalidades.jpg) |

| App PSC | Contato |
| --- | --- |
| ![App](docs/screenshots/desktop-app.jpg) | ![Contato](docs/screenshots/desktop-contato.jpg) |

### Mobile

| Hero escuro | Hero claro | Coach | Menu |
| --- | --- | --- | --- |
| ![Mobile escuro](docs/screenshots/mobile-hero-dark.jpg) | ![Mobile claro](docs/screenshots/mobile-hero-light.jpg) | ![Mobile coach](docs/screenshots/mobile-coach.jpg) | ![Mobile menu](docs/screenshots/mobile-menu.jpg) |

## Estrutura

```
.
├── index.html          # página completa (HTML + CSS + JS)
├── site.webmanifest    # manifesto PWA (nome, ícones, cor)
├── assets/             # logos, foto do coach, favicons e ícones
└── docs/screenshots/   # prints usados neste README
```

## Rodando localmente

É um site estático: basta servir a pasta.

```bash
python -m http.server 5173
```

Depois abra <http://localhost:5173>.

Para publicar, envie a pasta para qualquer hospedagem estática (Netlify, Vercel, GitHub Pages).

## Seções

1. **Hero** — chamada principal, CTAs e números do coach
2. **Coach** — apresentação, formação e especialidades
3. **Modalidades** — CrossFit, HYROX, treino híbrido, musculação, corrida e fortalecimento
4. **Método** — como funciona o acompanhamento
5. **App** — o app Prepare Seu Corpo
6. **Começar** — CTA final
7. **Contato** — Instagram, YouTube, e-mail e Linktree

## Créditos

- Vídeos da hero: [Mixkit](https://mixkit.co) (licença gratuita)
- Fontes: Anton, Inter e Saira Stencil One ([Google Fonts](https://fonts.google.com))

---

Desenvolvido por [cassidori.dev](https://cassidori.dev)
