# Modelos de Trabalhos Acadêmicos em LaTeX e Word

Este repositório disponibiliza **modelos oficiais e exemplos práticos**, em LaTeX e em Word (.docx), para a elaboração de trabalhos acadêmicos dos cursos de computação do **Instituto Federal Sul-rio-grandense (IFSul) - câmpus Sapucaia do Sul**, seguindo as normas da **ABNT** e diretrizes institucionais.

O objetivo é facilitar a escrita, padronização e formatação de documentos acadêmicos, oferecendo modelos prontos e arquivos auxiliares amplamente utilizados e mantidos ao longo dos anos.

---

## 📁 Estrutura do Repositório

### 📌 Arquivos principais

- **`texifsap.cls`**  
  Classe LaTeX. Responsável pela padronização de capa, margens, fontes, espaçamentos, elementos pré-textuais e estrutura geral do documento.

- **`abnt.bst`**  
  Estilo bibliográfico no padrão ABNT para uso com BibTeX.

- **`bibliografia.bib`**  
  Arquivo de exemplo para organização das referências bibliográficas.

- **`Makefile`**  
  Arquivo para automatizar o processo de compilação dos documentos LaTeX via linha de comando.

---

## 📄 Exemplos de documentos

Os arquivos abaixo são **modelos completos e funcionais**, prontos para adaptação conforme o tipo de trabalho acadêmico.

| Modelo | LaTeX | Word |
|---|---|---|
| TCC | `tcc/main.tex` | `tcc/template-tcc.docx` |
| Memorial descritivo | `memorial/memorial-aproveitamento.tex` | `memorial/memorial-aproveitamento.docx` |

Os dois modelos LaTeX usam a classe `texifsap.cls` e o estilo `abnt.bst`, na raiz do projeto. As referências ficam em `bibliografia.bib` (TCC) e `memorial/bibliografia-memorial.bib` (memorial).

### 🎓 Modelos de TCC

- **`main.tex`** – Trabalho de Conclusão de Curso em LaTeX (o documento principal, que o sistema LaTeX do Curso abre automaticamente)  
- **`template-tcc.docx`** – Trabalho de Conclusão de Curso em Microsoft Word  

### 📝 Memorial descritivo (aproveitamento do TCC)

Modelo do **Memorial Descritivo de Validação de Conhecimentos e Experiências Profissionais**, usado para solicitar o aproveitamento do TCC por meio da experiência profissional (Capítulo VII do Regulamento do TCC). Fica na pasta `memorial/`:

- **`memorial-aproveitamento.tex`** – memorial em LaTeX (classe `texifsap`, opção `memorial`)  
- **`memorial-aproveitamento.docx`** – memorial em Microsoft Word  
- **`bibliografia-memorial.bib`** – referências de exemplo para a fundamentação teórica  

As orientações do que um bom memorial deve conter estão nos comentários do modelo e em `instruções/como_elaborar_um_bom_memorial.txt`.

---

## ♿ Acessibilidade do documento

O TCC deve ser um **documento acessível**, que possa ser lido por pessoas com deficiência, inclusive por quem usa leitores de tela (Lei nº 13.146/2015 – Lei Brasileira de Inclusão; Política de Inclusão e Acessibilidade do IFSul). O memorial descritivo não precisa atender a essas exigências (o modelo dele gera o PDF marcado automaticamente, sem esforço extra). Os modelos já trazem exemplos e orientações:

- **Texto alternativo em todas as figuras**: descrição do que a imagem mostra e do que ela significa, lida pelo leitor de tela no lugar da imagem. No LaTeX, use a chave `alt` do `\includegraphics` (exemplo na Metodologia do `main.tex`); se faltar, a compilação avisa "FIGURA SEM TEXTO ALTERNATIVO"; no Word, clique com o botão direito na imagem > *Exibir Texto Alt*.
- **Texto é texto**: nada de código, tabelas, quadros, fórmulas ou textos inseridos como imagem. Fórmulas com `equation` (LaTeX) ou *Inserir > Equação* (Word); código com o ambiente `Verbatim` do pacote `fancyvrb` (os pacotes `listings` e `minted` ainda não funcionam com o PDF acessível). Há exemplos de fórmula e de código na Metodologia do modelo.
- **Tabelas e quadros com linha de cabeçalho**, sem mesclagens desnecessárias. No LaTeX, a classe marca a primeira linha como cabeçalho no PDF; para outro caso, use `\linhasdecabecalho{...}`.
- **Figuras em PDF feitas em outros programas sem fontes "quebradas"**: veja [abaixo](#figuras-em-pdf-feitas-em-outros-programas) como verificar e corrigir.
- **Trechos longos em outro idioma** em `otherlanguage`; o Abstract já é marcado como inglês.
- **Informação que não depende só de cor**, bom contraste e **links descritivos**.
- **Títulos, legendas, idioma e metadados**: use os títulos e as legendas do modelo. No LaTeX, a classe preenche automaticamente o título, a autoria e o idioma do PDF; no Word, preencha o título em *Arquivo > Informações > Propriedades* e gere o PDF marcando, em *Opções*, *Marcas de estrutura do documento para acessibilidade*, *Criar indicadores usando: Títulos* e *Compatível com ISO 19005-1 (PDF/A)*.
- **PDF acessível (marcado)**: os modelos LaTeX começam com a linha `\DocumentMetadata{...}`, que gera um PDF marcado (PDF/UA-2), legível por leitores de tela, com a mesma formatação do PDF comum. Não remova essa linha. O sistema LaTeX do Curso já tem suporte; no seu computador, é preciso um LaTeX atualizado (veja `instruções/como_compilar_latex_localmente.txt`).

### Figuras em PDF feitas em outros programas

**O problema.** Quando um programa (draw.io, LibreOffice, Word, matplotlib, um Inkscape antigo) exporta uma figura em PDF, ele embute as fontes dos textos da figura: rótulos, legendas dos eixos, nomes das caixas. Cada fonte embutida deveria levar uma tabela que diz qual letra cada desenho de caractere representa, chamada mapeamento Unicode (*ToUnicode*). Alguns programas omitem essa tabela. O PDF continua com a aparência certa, mas:

- o leitor de tela não sabe que texto está ali;
- copiar ou pesquisar o texto da figura dá lixo;
- o PDF/UA exige que todo texto tenha esse mapeamento, então a validação reprova o trabalho inteiro por causa da figura.

**A solução.** *Converter os textos em curvas* transforma cada letra num desenho vetorial comum: deixa de haver fonte e, portanto, o problema. A qualidade visual é a mesma, porque continua vetorial. O texto da figura deixa de ser texto, mas isso não prejudica a acessibilidade: quem descreve a figura para o leitor de tela é o texto alternativo (`alt`), e não os rótulos internos.

**Na dúvida, converta.** Nem todo PDF tem o problema, pois muitos programas já incluem o mapeamento, mas não dá para perceber olhando nem copiando o texto: o leitor de PDF costuma "adivinhar" as letras e colar o texto certo mesmo quando o mapeamento falta. Como a conversão não tem prejuízo, a regra mais simples é **converter sempre** as figuras em PDF feitas em outros programas. Para conferir de fato: no Linux, `pdffonts figura.pdf` mostra `no` na coluna `uni` quando falta o mapeamento; ou valide o PDF final do trabalho com o veraPDF ou o PAC.

**Como converter, com o Inkscape** (gratuito, para Windows, Linux e macOS):

1. Abra o PDF da figura no Inkscape (*Arquivo > Abrir*) e confirme a importação com as opções padrão.
2. Use *Arquivo > Salvar como...* e escolha o tipo *PDF do Inkscape (\*.pdf)*.
3. Na janela de opções do PDF, marque *Converter texto em caminhos* (*Convert text to paths*).
4. Salve com outro nome (ex.: `figura-curvas.pdf`) e use esse arquivo no `\includegraphics`, com o texto alternativo.

Figuras do draw.io, do LibreOffice Draw ou do matplotlib também podem ser exportadas em **SVG**: abra o SVG no Inkscape e siga os passos 2 a 4. Quem tem o Ghostscript instalado converte direto pelo terminal:

```bash
gs -o figura-curvas.pdf -sDEVICE=pdfwrite -dNoOutputFonts figura.pdf
```

Figuras feitas com textos LaTeX (`instruções/como_inserir_figura_vetorizada_com_textos_latex.txt`) não têm esse problema, pois os textos são do próprio documento.

**Validação:** os PDFs de exemplo do TCC e do memorial passam, sem nenhuma falha, na validação **PDF/UA-2** do [veraPDF](https://verapdf.org) (validador de referência da PDF Association) e têm o mesmo layout da versão sem marcação. Para validar o seu PDF, use `make validar` (veraPDF instalado ou Docker), o PAC (*PDF Accessibility Checker*) ou o Adobe Acrobat. Os validadores conferem a estrutura; a qualidade dos textos alternativos depende do autor.

O passo a passo e um checklist estão em `instruções/como_tornar_o_tcc_acessivel.txt`; orientadores e bancas têm um checklist próprio em `instruções/checklist_acessibilidade_orientador_banca.txt`.

### Declaração de acessibilidade

**Padrões adotados:** PDF/UA-2 (ISO 14289-2:2024) para o PDF gerado pelos modelos LaTeX e, como referência para o conteúdo, os critérios da WCAG 2.2 aplicáveis a documentos (texto alternativo, estrutura, idioma, contraste, links).

**Situação (dezembro de 2026):** os PDFs de exemplo do TCC e do memorial, compilados no sistema LaTeX do Curso, **estão em conformidade com o PDF/UA-2**, verificada com o veraPDF 1.30.4 (0 falhas), e passam nos testes automáticos mantidos pelo Curso, que conferem também as normas ABNT (NBR 14724, 6023, 6024, 6027, 6028 e 10520).

**O que os modelos garantem:** PDF marcado com a mesma formatação ABNT do PDF comum; títulos e hierarquia de seções; legendas ligadas às figuras, quadros e tabelas; primeira linha de tabelas e quadros como cabeçalho; linhas das tabelas e travessões das legendas ignorados pelo leitor de tela; idioma do documento (pt-BR) e do Abstract (en-US); título, autoria e palavras-chave nas propriedades do PDF; fórmulas marcadas como fórmula; código marcado como código; aviso na compilação para figura sem texto alternativo.

**O que depende do autor:** a qualidade dos textos alternativos e das descrições de figuras e gráficos; não inserir texto, tabela, fórmula ou código como imagem; informação que não dependa só de cor; links descritivos; manter a linha `\DocumentMetadata`; no Word, gerar o PDF com as marcas de acessibilidade.

**Limitações conhecidas:**
- os pacotes `listings` e `minted` ainda não são compatíveis com o PDF marcado (use `Verbatim`, do `fancyvrb`);
- no pdfLaTeX, as fórmulas são marcadas como fórmula, mas sem MathML: o leitor de tela lê os símbolos em sequência (numerador e denominador de uma fração saem emendados), por isso explique cada fórmula em palavras no texto;
- figuras em PDF exportadas de outros programas podem conter fontes sem mapeamento de caracteres, o que reprova o PDF na validação; nesse caso, converta os textos em curvas (veja [Figuras em PDF feitas em outros programas](#figuras-em-pdf-feitas-em-outros-programas));
- o modelo Word do TCC foi verificado com o Verificador de Acessibilidade do Word 2013, do Word na Web (Microsoft 365) e do LibreOffice 24.2, sem erros nem avisos (restam as dicas genéricas de ordem de leitura das tabelas no Word e, no LibreOffice, a descrição de cada equação, que o estudante preenche). O PDF exportado pelo Word não atinge o PDF/UA por limitações da exportação (no Word na Web, que dá o melhor resultado entre as versões do Word, faltam a descrição dos links e o escopo dos cabeçalhos de tabela). Já o PDF exportado do mesmo `.docx` pelo **LibreOffice** (opção *PDF/UA*), com a descrição das equações preenchida, passa na validação PDF/UA-1 do veraPDF. Para o PDF com a melhor acessibilidade, use o modelo LaTeX (PDF/UA-2).

**Contato:** problemas de acessibilidade nos modelos podem ser relatados nas *issues* deste repositório.

---

## 🛠️ Arquivos auxiliares e tutoriais

Documentos explicativos com orientações sobre funcionalidades específicas e formatações recorrentes em trabalhos acadêmicos.

- **`como_fazer_apud_footcite.txt`**  
  Orientações para utilização de *apud* e citações em notas de rodapé.

- **`como_incluir_ficha_catalografica.txt`**  
  Ficha catalográfica: no momento não é exigida pelo Curso (desativada nos modelos); instruções para uso futuro.

- **`como_incluir_lista_de_quadros.txt`**  
  Procedimentos para criação e inclusão da lista de quadros.

- **`como_incluir_tooltip_abreviacoes.txt`**  
  Uso de tooltips para exibição de abreviações e siglas.

- **`como_elaborar_um_bom_memorial.txt`**  
  O que os memoriais descritivos bem avaliados têm em comum, com exemplos e checklist.

- **`como_solicitar_aproveitamento_do_tcc.txt`**  
  Requisitos, documentos e etapas da solicitação de aproveitamento do TCC.

- **`como_tornar_o_tcc_acessivel.txt`**  
  Como tornar o TCC acessível (texto alternativo, tabelas, metadados), com checklist.

- **`checklist_acessibilidade_orientador_banca.txt`**  
  Conferência rápida da acessibilidade do trabalho, para orientadores e bancas.

- **`como_declarar_uso_de_ia.txt`**  
  Modelo de declaração do uso de ferramentas de inteligência artificial.

- **`como_compilar_latex_localmente.txt`**  
  Instalação e compilação do LaTeX no próprio computador (Windows e Linux).

- **`como_inserir_figura_vetorizada_com_textos_latex.txt`**  
  Figuras vetorizadas com os textos na mesma fonte do documento.

---

## 🖼️ Arquivos de apoio

- **`figura.pdf`**  
  Arquivo de exemplo para inserção e formatação de figuras.
  
---

## 🚀 Como utilizar em LaTeX

### 🖥️ Sistema de escrita em LaTeX do Curso (recomendado)

O Curso disponibiliza um sistema de escrita em LaTeX no navegador, sem necessidade de instalar nada:
**https://latex.projetos.sapucaia.ifsul.edu.br/**

**Primeiro acesso**

1. Clique em **Cadastre-se**.
2. Informe o seu **e-mail acadêmico**.
3. Uma **senha temporária** será enviada para esse e-mail; use-a para entrar no sistema.

**Importando o modelo**

1. Baixe o arquivo `.zip` deste repositório: no GitHub, clique em **Code → Download ZIP** (ou use o link direto [master.zip](https://github.com/ss-cstads/tcc/archive/refs/heads/master.zip)).
2. Já logado no sistema, clique em **Novo projeto → Projeto existente (.zip)**.
3. Selecione o arquivo `.zip` baixado para importá-lo como projeto.
4. O sistema abre o TCC (`tcc/main.tex`) como documento principal. Para trabalhar no memorial descritivo, abra o *Menu* do projeto e, em *Documento principal*, escolha `memorial/memorial-aproveitamento.tex`. Comece a editar.

### Outras formas de compilar

1. Edite o arquivo `.tex` com o conteúdo do seu trabalho.
2. Compile o documento utilizando uma das opções abaixo:
   - **Overleaf**
   - **TeXstudio**
   - **VS Code com LaTeX Workshop**
   - **Linha de comando**:
     ```bash
     make            # TCC e memorial
     make tcc        # só o TCC
     make memorial   # só o memorial
     ```
     ou
     ```bash
     pdflatex arquivo.tex
     ```

---

## 🤝 Contribuições

Contribuições são bem-vindas e incentivadas.

- Correções e ajustes  
- Atualizações conforme normas vigentes  
- Inclusão de novos exemplos  
- Melhorias na classe LaTeX  

### Utilize **issues** ou envie **pull requests**.
---

## 📜 Agradecimentos e licença
- Estes documentos foram adaptados dos modelos desenvolvidos e disponibilizados pela UFPel, no repositório https://github.com/notcc/texufpel.
- A classe `texifsap.cls` é uma obra derivada da classe `texufpel` e, como ela, é distribuída sob a LaTeX Project Public License (LPPL) 1.3c — veja [`LICENSE.md`](LICENSE.md).
- Diferentemente do original, que segue o *Manual de normas UFPel*, esta classe segue diretamente as normas ABNT e o Regulamento do TCC do IFSul. As atualizações da UFPel são incorporadas quando compatíveis com essas regras.

Uso livre para fins acadêmicos e educacionais.

