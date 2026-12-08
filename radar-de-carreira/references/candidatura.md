# Kit de candidatura (sob pedido)

1. Leia a descrição completa. Sem ela, peça para a pessoa colar.
2. Use os termos exatos da vaga somente onde forem verdade.
3. **CV:** uma coluna, texto selecionável (para os sistemas de triagem), título alinhado à vaga, resumo curto, competências e experiências com os pontos mais relevantes primeiro. Cargos, empresas e datas vêm da base, sem alteração.
4. **Carta:** 3 ou 4 parágrafos. A vaga e por que faz sentido; dois ou três resultados reais ligados aos requisitos centrais; disponibilidade para conversar.
5. Não chame atenção para o que falta na carta. Para a pessoa, diga a lacuna com clareza.
6. Escreva no tom de voz dela e no idioma da vaga. Sem clichê corporativo.
7. Perguntas de formulário e roteiros de vídeo seguem a mesma base de fatos.

## Antes de entregar, confira
- Telefone e e-mail no CV.
- Idioma igual ao da vaga.
- A carreira inteira aparece; nada de cortar os anos antigos.
- A carta cita a vaga e não repete a mesma empresa à toa.
- Situação atual correta (empregado ou disponível).
- Tudo aguenta uma pergunta numa entrevista.

Candidatura por e-mail: deixar como rascunho, com o CV anexado, para a pessoa enviar.

Entregue para revisão. Quem envia é a pessoa.

## Medidas que funcionam
- **Título do CV:** cargo-alvo e 2 a 4 áreas.
- **Resumo:** 60 a 95 palavras.
- **Competências:** 9 a 12 itens curtos.
- **Experiências:** 2 a 5 pontos cada, uma frase por ponto, começando por um verbo.
- **Carta:** 170 a 240 palavras.
- **Evitar:** "venho por meio desta", "potencializar", "impulsionar", "sinergia", "robusto", "excelência", "disruptivo", "apaixonado por".

## PDF da carta e do CV
Se for possível rodar código, gere o PDF com `scripts/kit-pdf.js` (texto real, uma coluna, carta na página 1).

Monte `dados.json`:

```json
{"nome":"","contato":{"cidade":"","telefone":"","email":"","linkedin":""},
 "carta":{"linha_titulo":"","para":"","saudacao":"","paragrafos":[""],"fecho":""},
 "cv":{"titulo":"","resumo":"","competencias":[""],
  "experiencias":[{"cargo":"","empresa":"","periodo":"","local":"","bullets":[""]}],
  "outras":[],"ferramentas":[],"formacao":[""],"cursos":[],"idiomas":""}}
```

Rode, na pasta da skill:

```bash
node -e "eval(require('fs').readFileSync('scripts/kit-pdf.js','utf8'));require('fs').writeFileSync('kit.pdf',kitPdf(require('./dados.json')))"
```

Para CV em outro idioma, passe os títulos das seções em `rotulos` (resumo, competencias, experiencia, outras, ferramentas, formacao, cursos, idiomas). Sem código, entregue o texto pronto para colar.
