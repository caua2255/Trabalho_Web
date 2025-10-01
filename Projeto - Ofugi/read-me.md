De acordo com o W3C e o WHATWG e correto as seguintes práticas em HTML5? 




🔄 3. Separação de Responsabilidades (HTML ≠ CSS ≠ JS)
💡 O que é?

É manter cada linguagem fazendo apenas o que é da sua responsabilidade:


   Linguagem	   Responsabilidade
HTML	        Estrutura e conteúdo
CSS	            Estilo e aparência
JS	            Comportamento e interatividade

### dicas
Facilita manutenção: você não precisa abrir o HTML para mudar comportamentos.
Evita acoplamento: mudanças de visual não quebram lógica, e vice-versa.
Melhor acessibilidade e SEO.
Segue o conceito de Clean Code e boas práticas da web moderna.

cntrl + shiftt + v

### Manual de boas práticas
1. cada um com sua função:
   - html, só estrutura e conteúdo.
   - CSS, só estilo.
   - JS, comportamento e interatividade. 

2. Não misturar outras linguagens dentro do HTML.

3. Se for criar outros files ou folders, colocar nomes fáceis de entender. 

4. Separar as partes do site com files e folders.

5. Copiar código da internet sem entender: leva a erros inprevisíveis. 

6. Falta de responsividade: Criar um site que só funcionam em desktop e ignoram dispositivos móveis.

7. Falta de comentários e semântica: Não usam tags semânticas (<header>, <main>, <section>). Além disso, Escrevem códigos que ninguém entende depois de 1 semana.

8. Modularização e reaproveitamento: Divida arquivos em pequenos módulos; Reutilize componentes e funções.

9. Validação e segurança: Valide inputs no front-end (com JS) e no back-end; Use type="email" e required nos formulários.

10. Minificação e otimização para produção: Minifique seus arquivos CSS e JS; Comprimir imagens antes de subir; Carregue scripts no final do <body> ou com defer.

11. Testar em múltiplos navegadores e dispositivos: Chrome, Firefox, Safari; disp. Android, iOS, Desktop. 

12. Controle de versão com Git.

13. Documentação e README: O que o projeto faz; Como rodar; Estrutura de pastas; Dependências.

14. Escreva como se outra pessoa fosse manter o seu código amanhã.
15. Prefira clareza à esperteza — código limpo é mais importante do que código “inteligente”.
16. Se algo parece gambiarra… provavelmente é. Refatore.

17. Não, Carregue arquivos desnecessários: Bibliotecas grandes como jQuery ou Bootstrap sem realmente usar; Imagens enormes sem compressão; Vídeos em alta resolução direto no site.

18. Falta de acessibilidade (A11Y): 

19. Fazer o JS, carregar só após: <script src="script.js" defer></script>; Melhora o tempo de carregamento; Evita que o JS bloqueie o carregamento do HTML.

20. Evitar repetição de código (DRY – Don't Repeat Yourself): Se você repete muito o mesmo CSS ou função JS, refatore. Torne isso uma classe ou função reutilizável.

21. Pensar no SEO desde o início:Use <title>, <meta description>, <h1>, <h2>, <a href>, etc; Use URLs amigáveis: meusite.com/servicos em vez de page2.html?id=abc

22. Usar a lógica de tabulação, para navegar via Tab.






### Pergunte-se: 
1. como deixar um site mais rápido? 

2. Como deixar o site mais bonito? 

3. Como deixar o site mais divertido/interativo? 

4. Como modular o site para direfentes consoles? (google tv)

5. Como deixar o site mais útil? 

6. O que as pessoas gostariam que ele, ou opções parecidas tivessem mas eles(site) não tem?

7. Como melhorar a experiência do usuário? 

8. 

9. 

10. 

11. 
12. 
13. 
14. 
15. 
16. 
17. 
18. 
19. 
20. 
21. 
---

<main></main> onde fica o conteúdo principal da página.



Estrutura básica de todo site html:

<!DOCTYPE html>
<html lang="pt-br"> //para indicar a língua do site

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Descrição breve do site para mecanismos de busca."> // isso não vem pelo atalho '!'
    <title>Document</title> //título que aparece na aba do site.
    <link rel="stylesheet" href="css/style.css"> // conectar com o css.

</head>

<body> //Corpo, o site em si. 
   
   <header> // cabeçalho do site, que se repete
      <nav> // sessão de navegação padrão do site.
         <ul> // lista, com as sessões
            <li><a href="#">Início</a></li></li> // item 1
            <li><a href="#">Sobre</a></li> // item 2
            <li><a href="#">Contato</a></li> // item 3
         </ul>
      </nav>
   </header>

   <main> // parte principal do site, só 1 por site
      <section> // para criar uma sessão de conteúdo "genérica", no site.
         <h1>Título principal</h1> // título h1, somente 1 por site.
         <p>Texto introdutório do site.</p> // Tag para parágrafos.
      </section>  
   </main>
   
   <aside> //Para indicar conteúdos ao lado do conteúdo principal. Como publicidade/'ads' por exemplo.
      <p> ADS </p>
   </aside>
   
   <footer> // a roda pé do site, que se repete.
      <p>&copy; 2025 Nome do site. Todos os direitos reservados.</p> // mensagem padrão de direitos autorais. 
   </footer>

   <script src="js/script.js"></script> //Carregar todos os Javascript's necessários.

</body>

</html>



Para que serve uma boa estruturação HTML? 
- Acessibilidade
- SEO
- Manutenção
- Performance em navegadores e leitores de tela

Funções de tags block-level:
- <div>: tag usada só na falta de uma tag semântca mais adequada, apenas para criar containes para estilização nas "css".
   Use <div> para agrupar elementos relacionados que não têm um significado semântico específico, mas que precisam ser agrupados por estilo, script, ou organização.

- <footer>: Rodapé da página ou seção
- <header>: Cabeçalho de uma seção ou página
- <main>: Conteúdo principal da página (único por página)
- <anside>: Conteúdo lateral, como barras laterais ou informações adicionais
- <nav>: Área de navegação com links (menus)
- <ul>: 
- <ol>: 
- <li>: elementos de uma lista.
- <body>: Corpo do site.
- <meta>: 
- <head>: 
- <link>: 
- <br>: quebra de
- <article>
- <code>: Trechos de código
- <pre>: Texto pré-formatado
- <blockquote>: Citações em bloco
- <p>: Parágrafos
- <h1 - h6>: Títulos e subtítulos, com hierarquia
- <img>
- <video>
- <a> Cria um link de navegação (âncora).
- <>
- <>
- <>
- <>



tag's inline:
- <Span>: Usar só quando quiser aplicar um estilo em um elemento inline, geralmente texto. 
   Use <span> quando quiser destacar ou marcar partes específicas de um texto — geralmente para aplicar estilos, sem adicionar estrutura.
- <strong>: dar ênfase no texto "bold".
   Indica ênfase forte ou importância. Tipicamente renderizado em negrito.
- <em> Indica ênfase leve (ênfase verbal). Tipicamente renderizado em itálico.
- <abbr>: Marca uma abreviação ou sigla. Deve ter um atributo title com a forma expandida.
- <cite>: Usado para títulos de obras (livros, músicas, filmes, etc.).
- <code>: Representa um trecho de código de computador. Tipicamente em fonte monoespaçada. 
- <mark>: Destaca o texto com significado relevante para o contexto atual (geralmente fundo amarelo).
- <small>: Texto de menor importância (ex: aviso legal, rodapé de conteúdo).
- <sub>: Texto em subscrito (abaixo da linha base). Usado em fórmulas, expressões químicas etc.
- <sup>: Texto em sobrescrito (acima da linha). Ex: potências, notas de rodapé.
- <time>: Representa um valor temporal (data/hora), legível por humanos e por máquinas.
- <q>: Representa uma citação curta inline, geralmente renderizada com aspas.
- <del>: Indica texto removido (riscado). Útil em revisões ou comparações.
- <ins>: Indica texto inserido recentemente (sublinhado por padrão).
- <br>: Quebra de linha. Usado em textos poéticos, endereços, ou onde a quebra for significativa.
- <label>: Associa uma legenda a um campo de formulário (<input>, <textarea>, etc.).
- <input>: Campo interativo inline para entradas do usuário (texto, checkbox, radio, etc.).
- <select>: Menu suspenso de seleção; mas precisa do <option> dentro.
- <option>: Menu suspenso de seleção; mas precisa está dentro de um <select>.
- <textarea>: Campo de texto multiline.
- <button> Função: Botão clicável.
- <output> Função: Exibe o resultado de um cálculo (geralmente associado a JS).
- <data> Função: Associa um valor legível por máquina a um conteúdo visível.
- <var> Função: Representa uma variável, geralmente usada em contextos matemáticos ou de programação.
- <samp>
- <kbd>
- <object>
- <map>
- <script9> para scripts embutidos; inline no sentido de não forçar quebra de bloco, embora a semântica seja diferente.
- <dfn> define um termo (definição).
- <s> — texto riscado, para marcação de texto que não está mais correto ou está sendo removido; similar ao <del>.
- <base>
- <form>
- <legend>
- <fieldset>
- <audio>
- <video>
- <canvas>
- <source>
- <iframe>
- <embed>
- <picture>
- <svg>
- <hr>
- <details>
- <summary>
- <figure>
- <figcaption>
- <noscript>
- <template>
- <datalist>
- <track>
- <hgroup>
- <meter>
- <progress>
- <slot>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
- <>
