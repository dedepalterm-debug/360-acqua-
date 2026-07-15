# Acqua 360° — Acqua Imobi

Site do plano de produto da **Plataforma Acqua 360°** (marca **Acqua Imobi**): a jornada completa do corretor de imóveis e da imobiliária em um único sistema, com gestão em visão 360°.

Este repositório é um site estático, sem build e sem dependências externas:

- `index.html` — o site completo (fontes e logos embutidos, tema claro e escuro)
- `PLANO.md` — versão em markdown do plano de produto

## Deploy no Vercel

1. Acesse [vercel.com/new](https://vercel.com/new) e importe o repositório `360-acqua`.
2. Em **Framework Preset**, selecione **Other**.
3. Não configure build command nem output directory — o `index.html` da raiz é servido diretamente.
4. Clique em **Deploy**.

Cada push na branch principal gera um deploy de produção automático.
