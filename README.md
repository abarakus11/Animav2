# ANIMA Family Martial Arts Club, novo site

Site estático: um `index.html` e a pasta `assets` (fotos, brasões, memoriais em PDF e o visualizador de PDF). A Vercel monta a pasta dist automaticamente usando vercel.json.

## Publicar na Vercel pelo GitHub

1. Crie um repositório no GitHub e envie todo o conteúdo desta pasta (o `index.html` precisa ficar na raiz).
2. Na Vercel, clique em Add New, depois em Project, e importe o repositório.
3. Em Framework Preset, escolha Other. Mantenha os valores definidos em vercel.json.
4. Clique em Deploy. A Vercel gera um endereço provisório (algo como anima-site.vercel.app).

## Domínio

O site animafamily.com.br continua no ar sem alteração. Só depois da aprovação o responsável pelo domínio aponta animafamily.com.br para a Vercel (em Settings, depois Domains, no projeto).

## Observações

- O memorial de 750 m² tem 29 MB. Para preservar a qualidade, ele está em três partes na pasta memoriais. A Vercel reúne as partes no build. Para uso local no Windows, execute na raiz pelo Prompt de Comando (cmd) antes de abrir o site

```bat
copy /b memoriais\750.part00+memoriais\750.part01+memoriais\750.part02 assets\memorial-anima-750.pdf
```

- Os links de WhatsApp apontam para +55 11 94387-0655 (Carlos Eber, Agente ANIMA).
