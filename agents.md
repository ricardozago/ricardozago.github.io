# Instruções do Projeto (Blog Hugo)

## Atualização do tema `hugo-coder`

O tema fica em `themes/hugo-coder/` (baseado em `https://github.com/luizdepra/hugo-coder/`).
Sempre que o tema for atualizado, **reaplique a customização de alinhamento de imagens** abaixo para não perder a formatação dos posts:

1. Criar/manter o arquivo `themes/hugo-coder/assets/scss/css/custom.css` com o conteúdo:

```css
figure.right-aligned > img {
  float: right;
  width: 50%;
  height: 50%;
  margin: 0 0 2rem 2rem;
}

figure.centered {
    text-align: center;
}

@media only screen and (max-width: 768px) {
  figure.right-aligned > img {
    float: none;
    width: 100%;
    height: 100%;
    margin: 0;
  }
}
```

2. Garantir que `themes/hugo-coder/assets/scss/coder.scss` contenha o import no final do arquivo:

```scss
@import "css/custom";
```

## Build e Deploy

- **Build local:** `hugo --cleanDestinationDir` (requer Hugo Extended e `dart-sass` no `PATH`).
- **Deploy:** automático via GitHub Actions (`.github/workflows/hugo.yaml`) a cada `git push` na branch `main`.
