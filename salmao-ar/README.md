# Salmon AR Printer

Protótipo de realidade aumentada com A-Frame + AR.js. A câmara reconhece o marcador Hiro e apresenta uma impressora futurista. O filete provisório cresce durante a animação de impressão. Quando exportares o modelo do Blender, podes substituir o protótipo por `assets/models/salmao.glb`.

## Requisitos

- Navegador compatível com WebAR (Chrome Android é uma boa opção para testar).
- Câmara e permissão de acesso.
- Servir o projeto por **HTTPS** ou `localhost`. Abrir `index.html` diretamente (`file://`) normalmente não permite usar a câmara.
- Ligação à Internet para carregar A-Frame e AR.js a partir de CDN.

## Executar localmente

Na pasta do projeto, executa:

```bash
python -m http.server 8000
```

Abre `http://localhost:8000` no computador. Para testar no telemóvel, publica num serviço com HTTPS, por exemplo GitHub Pages, ou usa um túnel HTTPS.

## Marcador de teste

Esta versão usa o marcador Hiro predefinido do AR.js:

- Abre a página oficial de marcadores do AR.js: https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/generator.html
- Para começar, também podes procurar/imprimir o marcador Hiro oficial: https://ar-js-org.github.io/AR.js/three.js/examples/marker-training/examples/hiro.html
- Imprime em papel com bom contraste e mantém o marcador plano.
- Aponta a câmara para o marcador inteiro, com boa iluminação.

O marcador Hiro é para testar. Mais tarde podemos trocar para um marcador personalizado gerado a partir da arte da embalagem. Um QR Code comum não é automaticamente um marcador AR.js tipo pattern.

## Adicionar o modelo criado no Blender

1. No Blender, seleciona o filete de salmão.
2. Confirma que a escala e a orientação estão corretas e aplica as transformações com `Ctrl + A` > Rotation & Scale.
3. Usa `File > Export > glTF 2.0`.
4. Escolhe o formato **glTF Binary (.glb)**.
5. Guarda como `assets/models/salmao.glb`.
6. Mantém o nome exato `salmao.glb`. A aplicação deteta o carregamento e usa o modelo GLB em vez da geometria provisória.

Sugestões para WebAR:
- Origem do modelo próxima do centro do filete.
- Dimensões reais em metros; começa com um filete com cerca de 0,25–0,35 m de comprimento.
- Aplicar/limitar modificadores antes da exportação.
- Reduzir polígonos e tamanho das texturas para carregar rapidamente no telemóvel.
- Preferir texturas 1K ou 2K e materiais Principled BSDF.

## Estrutura

```text
salmao-ar/
├── index.html
├── README.md
├── .gitignore
├── src/
│   ├── app.js
│   └── style.css
└── assets/
    ├── markers/
    │   └── README.md
    └── models/
        └── README.md
```

## Publicar no GitHub

Cria um repositório vazio no GitHub. Depois, dentro desta pasta:

```bash
git init
git add .
git commit -m "Initial Salmon AR Printer prototype"
git branch -M main
git remote add origin https://github.com/TEU_UTILIZADOR/TEU_REPOSITORIO.git
git push -u origin main
```

Substitui o endereço de exemplo pelo URL do teu repositório.

## Nota sobre o protótipo

A animação atual faz o modelo aparecer progressivamente e move o cabeçote. Ainda não é uma simulação física de impressão por fatias. A próxima etapa será animar a construção do filete por camadas e melhorar o modelo/material do Blender.
