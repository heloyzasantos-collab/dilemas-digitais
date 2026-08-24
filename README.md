# dilemas-digitai
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Manipulação Digital | Blog Tech</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #0b1020;
            color: #ffffff;
        }

        header {
            background: linear-gradient(135deg, #111b3a, #183c63);
            text-align: center;
            padding: 40px 20px;
            border-bottom: 3px solid #00e5ff;
        }

        header h1 {
            margin: 0 0 10px;
            font-size: 40px;
            color: #00e5ff;
        }

        header p {
            font-size: 18px;
            color: #dbeafe;
        }

        .aviso {
            max-width: 900px;
            margin: 20px auto;
            padding: 15px;
            background-color: #241b4b;
            border-left: 5px solid #a855f7;
            border-radius: 8px;
        }

        main {
            max-width: 1000px;
            margin: 30px auto;
            padding: 0 20px;
        }

        article {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 30px;
            background-color: #151d35;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 15px;
            border: 1px solid #293858;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
        }

        article:hover {
            transform: translateY(-3px);
            transition: 0.3s;
            border-color: #00e5ff;
        }

        article div:first-child {
            flex: 1;
        }

        article h2 {
            color: #00e5ff;
        }

        article p {
            line-height: 1.6;
            color: #dbeafe;
        }

        .artigo-autor {
            color: #a855f7 !important;
            font-weight: bold;
        }

        .imagem {
            width: 220px;
            height: 220px;
            object-fit: cover;
            border-radius: 12px;
            border: 2px solid #00e5ff;
        }

        button {
            background-color: #243452;
            color: white;
            border: none;
            padding: 8px 12px;
            margin-right: 8px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #00e5ff;
            color: #0b1020;
        }

        .conceito {
            background-color: #111827;
            padding: 25px;
            border-radius: 15px;
            border: 1px solid #293858;
            margin-bottom: 25px;
        }

        .conceito h2 {
            color: #a855f7;
        }

        .alerta {
            background-color: #3b1d1d;
            border-left: 5px solid #ef4444;
        }

        .alerta h2 {
            color: #ef4444;
        }

        .protecao {
            background-color: #102d2b;
            border-left: 5px solid #22c55e;
        }

        .protecao h2 {
            color: #22c55e;
        }

        footer {
            background-color: #111827;
            color: #94a3b8;
            text-align: center;
            padding: 25px;
            margin-top: 40px;
            border-top: 2px solid #183c63;
        }

        @media (max-width: 700px) {
            article {
                flex-direction: column;
                text-align: center;
            }

            .imagem {
                width: 180px;
                height: 180px;
            }

            header h1 {
                font-size: 30px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>🧠 Manipulação Digital</h1>

        <p>
            Como imagens, vídeos e informações podem ser manipulados na internet
        </p>

        <button>
            ❤️ <span>0</span>
        </button>

        <button>
            👍 <span>0</span>
        </button>
    </header>

    <main>

        <div class="aviso">
            ⚠️ <strong>Atenção:</strong>
            Nem tudo que vemos na internet é verdadeiro.
            Aprenda a identificar sinais de manipulação digital.
        </div>

        <section class="conceito">

            <h2>🔍 O que é manipulação digital?</h2>

            <p>
                Manipulação digital é o processo de alterar, editar ou modificar
                conteúdos digitais, como imagens, vídeos, áudios e textos.
            </p>

            <p>
                Algumas manipulações são utilizadas para entretenimento ou
                edição artística. Porém, também podem ser utilizadas para
                espalhar informações falsas e enganar pessoas.
            </p>

        </section>

        <article>

            <div>

                <h2>🖼️ Imagens manipuladas</h2>

                <p class="artigo-autor">
                    Por: Heloya
                </p>

                <p>
                    Uma fotografia pode ser alterada utilizando programas de
                    edição. Pessoas podem ser removidas ou adicionadas,
                    objetos podem ser modificados e cores podem ser alteradas.
                </p>

                <p>
                    Por isso, antes de acreditar em uma imagem encontrada
                    nas redes sociais, é importante verificar sua origem.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Exemplo de imagem relacionada à tecnologia"
                    class="imagem">
            </div>

        </article>


        <article>

            <div>

                <h2>🤖 Deepfake e inteligência artificial</h2>

                <p class="artigo-autor">
                    Por: Alexandra
                </p>

                <p>
                    Deepfakes são conteúdos digitais criados ou modificados
                    com técnicas de inteligência artificial para fazer uma
                    pessoa parecer dizer ou fazer algo que nunca aconteceu.
                </p>

                <p>
                    Esse tipo de tecnologia pode ser utilizado de forma
                    criativa, mas também pode ser usado para criar
                    desinformação.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="anupam-raisim-kerketta-2RUSOSHt7wQ-unsplash.svg"
                    alt="Tecnologia e inteligência artificial"
                    class="imagem">
            </div>

        </article>


        <article class="alerta">

            <div>

                <h2>🚨 Como identificar uma possível manipulação?</h2>

                <p>
                    Alguns sinais podem ajudar a perceber que um conteúdo
                    foi manipulado.
                </p>

                <p>
                    🔎 Procure a fonte original.
                </p>

                <p>
                    🔎 Compare a informação com outras fontes confiáveis.
                </p>

                <p>
                    🔎 Observe detalhes estranhos em imagens e vídeos.
                </p>

                <p>
                    🔎 Desconfie de títulos muito sensacionalistas.
                </p>

                <p>
                    🔎 Verifique a data e o contexto da publicação.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Pessoa analisando informação digital"
                    class="imagem">
            </div>

        </article>


        <article class="protecao">

            <div>

                <h2>🛡️ Como se proteger?</h2>

                <p>
                    Antes de compartilhar uma informação, pare e analise.
                    Uma simples verificação pode impedir que uma informação
                    falsa alcance muitas outras pessoas.
                </p>

                <p>
                    A melhor defesa contra a manipulação digital é desenvolver
                    pensamento crítico e verificar as informações antes de
                    acreditar ou compartilhar.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Segurança digital"
                    class="imagem">
            </div>

        </article>

    </main>

    <footer>
        <p>
            © 2026 Meu Blog Tech | Desenvolvido por Alexandra
        </p>

        <p>
            Projeto Maratona Tech — Manipulação Digital
        </p>
    </footer>


    <script>

        const botoes = document.querySelectorAll("button");

        botoes.forEach(function (botao) {

            let curtiu = false;

            botao.addEventListener("click", function () {

                const texto = botao.querySelector("span");

                if (curtiu === false) {

                    texto.textContent =
                        Number(texto.textContent) + 1;

                    curtiu = true;

                } else {

                    texto.textContent =
                        Number(texto.textContent) - 1;

                    curtiu = false;
                }

            });

        });

    </script>

</body>

</html># dilemas-digitai
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Manipulação Digital | Blog Tech</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #0b1020;
            color: #ffffff;
        }

        header {
            background: linear-gradient(135deg, #111b3a, #183c63);
            text-align: center;
            padding: 40px 20px;
            border-bottom: 3px solid #00e5ff;
        }

        header h1 {
            margin: 0 0 10px;
            font-size: 40px;
            color: #00e5ff;
        }

        header p {
            font-size: 18px;
            color: #dbeafe;
        }

        .aviso {
            max-width: 900px;
            margin: 20px auto;
            padding: 15px;
            background-color: #241b4b;
            border-left: 5px solid #a855f7;
            border-radius: 8px;
        }

        main {
            max-width: 1000px;
            margin: 30px auto;
            padding: 0 20px;
        }

        article {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 30px;
            background-color: #151d35;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 15px;
            border: 1px solid #293858;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
        }

        article:hover {
            transform: translateY(-3px);
            transition: 0.3s;
            border-color: #00e5ff;
        }

        article div:first-child {
            flex: 1;
        }

        article h2 {
            color: #00e5ff;
        }

        article p {
            line-height: 1.6;
            color: #dbeafe;
        }

        .artigo-autor {
            color: #a855f7 !important;
            font-weight: bold;
        }

        .imagem {
            width: 220px;
            height: 220px;
            object-fit: cover;
            border-radius: 12px;
            border: 2px solid #00e5ff;
        }

        button {
            background-color: #243452;
            color: white;
            border: none;
            padding: 8px 12px;
            margin-right: 8px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #00e5ff;
            color: #0b1020;
        }

        .conceito {
            background-color: #111827;
            padding: 25px;
            border-radius: 15px;
            border: 1px solid #293858;
            margin-bottom: 25px;
        }

        .conceito h2 {
            color: #a855f7;
        }

        .alerta {
            background-color: #3b1d1d;
            border-left: 5px solid #ef4444;
        }

        .alerta h2 {
            color: #ef4444;
        }

        .protecao {
            background-color: #102d2b;
            border-left: 5px solid #22c55e;
        }

        .protecao h2 {
            color: #22c55e;
        }

        footer {
            background-color: #111827;
            color: #94a3b8;
            text-align: center;
            padding: 25px;
            margin-top: 40px;
            border-top: 2px solid #183c63;
        }

        @media (max-width: 700px) {
            article {
                flex-direction: column;
                text-align: center;
            }

            .imagem {
                width: 180px;
                height: 180px;
            }

            header h1 {
                font-size: 30px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>🧠 Manipulação Digital</h1>

        <p>
            Como imagens, vídeos e informações podem ser manipulados na internet
        </p>

        <button>
            ❤️ <span>0</span>
        </button>

        <button>
            👍 <span>0</span>
        </button>
    </header>

    <main>

        <div class="aviso">
            ⚠️ <strong>Atenção:</strong>
            Nem tudo que vemos na internet é verdadeiro.
            Aprenda a identificar sinais de manipulação digital.
        </div>

        <section class="conceito">

            <h2>🔍 O que é manipulação digital?</h2>

            <p>
                Manipulação digital é o processo de alterar, editar ou modificar
                conteúdos digitais, como imagens, vídeos, áudios e textos.
            </p>

            <p>
                Algumas manipulações são utilizadas para entretenimento ou
                edição artística. Porém, também podem ser utilizadas para
                espalhar informações falsas e enganar pessoas.
            </p>

        </section>

        <article>

            <div>

                <h2>🖼️ Imagens manipuladas</h2>

                <p class="artigo-autor">
                    Por: Heloya
                </p>

                <p>
                    Uma fotografia pode ser alterada utilizando programas de
                    edição. Pessoas podem ser removidas ou adicionadas,
                    objetos podem ser modificados e cores podem ser alteradas.
                </p>

                <p>
                    Por isso, antes de acreditar em uma imagem encontrada
                    nas redes sociais, é importante verificar sua origem.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Exemplo de imagem relacionada à tecnologia"
                    class="imagem">
            </div>

        </article>


        <article>

            <div>

                <h2>🤖 Deepfake e inteligência artificial</h2>

                <p class="artigo-autor">
                    Por: Alexandra
                </p>

                <p>
                    Deepfakes são conteúdos digitais criados ou modificados
                    com técnicas de inteligência artificial para fazer uma
                    pessoa parecer dizer ou fazer algo que nunca aconteceu.
                </p>

                <p>
                    Esse tipo de tecnologia pode ser utilizado de forma
                    criativa, mas também pode ser usado para criar
                    desinformação.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="anupam-raisim-kerketta-2RUSOSHt7wQ-unsplash.svg"
                    alt="Tecnologia e inteligência artificial"
                    class="imagem">
            </div>

        </article>


        <article class="alerta">

            <div>

                <h2>🚨 Como identificar uma possível manipulação?</h2>

                <p>
                    Alguns sinais podem ajudar a perceber que um conteúdo
                    foi manipulado.
                </p>

                <p>
                    🔎 Procure a fonte original.
                </p>

                <p>
                    🔎 Compare a informação com outras fontes confiáveis.
                </p>

                <p>
                    🔎 Observe detalhes estranhos em imagens e vídeos.
                </p>

                <p>
                    🔎 Desconfie de títulos muito sensacionalistas.
                </p>

                <p>
                    🔎 Verifique a data e o contexto da publicação.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Pessoa analisando informação digital"
                    class="imagem">
            </div>

        </article>


        <article class="protecao">

            <div>

                <h2>🛡️ Como se proteger?</h2>

                <p>
                    Antes de compartilhar uma informação, pare e analise.
                    Uma simples verificação pode impedir que uma informação
                    falsa alcance muitas outras pessoas.
                </p>

                <p>
                    A melhor defesa contra a manipulação digital é desenvolver
                    pensamento crítico e verificar as informações antes de
                    acreditar ou compartilhar.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Segurança digital"
                    class="imagem">
            </div>

        </article>

    </main>

    <footer>
        <p>
            © 2026 Meu Blog Tech | Desenvolvido por Alexandra
        </p>

        <p>
            Projeto Maratona Tech — Manipulação Digital
        </p>
    </footer>


    <script>

        const botoes = document.querySelectorAll("button");

        botoes.forEach(function (botao) {

            let curtiu = false;

            botao.addEventListener("click", function () {

                const texto = botao.querySelector("span");

                if (curtiu === false) {

                    texto.textContent =
                        Number(texto.textContent) + 1;

                    curtiu = true;

                } else {

                    texto.textContent =
                        Number(texto.textContent) - 1;

                    curtiu = false;
                }

            });

        });

    </script>

</body>

</html># dilemas-digitai
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Manipulação Digital | Blog Tech</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #0b1020;
            color: #ffffff;
        }

        header {
            background: linear-gradient(135deg, #111b3a, #183c63);
            text-align: center;
            padding: 40px 20px;
            border-bottom: 3px solid #00e5ff;
        }

        header h1 {
            margin: 0 0 10px;
            font-size: 40px;
            color: #00e5ff;
        }

        header p {
            font-size: 18px;
            color: #dbeafe;
        }

        .aviso {
            max-width: 900px;
            margin: 20px auto;
            padding: 15px;
            background-color: #241b4b;
            border-left: 5px solid #a855f7;
            border-radius: 8px;
        }

        main {
            max-width: 1000px;
            margin: 30px auto;
            padding: 0 20px;
        }

        article {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 30px;
            background-color: #151d35;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 15px;
            border: 1px solid #293858;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
        }

        article:hover {
            transform: translateY(-3px);
            transition: 0.3s;
            border-color: #00e5ff;
        }

        article div:first-child {
            flex: 1;
        }

        article h2 {
            color: #00e5ff;
        }

        article p {
            line-height: 1.6;
            color: #dbeafe;
        }

        .artigo-autor {
            color: #a855f7 !important;
            font-weight: bold;
        }

        .imagem {
            width: 220px;
            height: 220px;
            object-fit: cover;
            border-radius: 12px;
            border: 2px solid #00e5ff;
        }

        button {
            background-color: #243452;
            color: white;
            border: none;
            padding: 8px 12px;
            margin-right: 8px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #00e5ff;
            color: #0b1020;
        }

        .conceito {
            background-color: #111827;
            padding: 25px;
            border-radius: 15px;
            border: 1px solid #293858;
            margin-bottom: 25px;
        }

        .conceito h2 {
            color: #a855f7;
        }

        .alerta {
            background-color: #3b1d1d;
            border-left: 5px solid #ef4444;
        }

        .alerta h2 {
            color: #ef4444;
        }

        .protecao {
            background-color: #102d2b;
            border-left: 5px solid #22c55e;
        }

        .protecao h2 {
            color: #22c55e;
        }

        footer {
            background-color: #111827;
            color: #94a3b8;
            text-align: center;
            padding: 25px;
            margin-top: 40px;
            border-top: 2px solid #183c63;
        }

        @media (max-width: 700px) {
            article {
                flex-direction: column;
                text-align: center;
            }

            .imagem {
                width: 180px;
                height: 180px;
            }

            header h1 {
                font-size: 30px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>🧠 Manipulação Digital</h1>

        <p>
            Como imagens, vídeos e informações podem ser manipulados na internet
        </p>

        <button>
            ❤️ <span>0</span>
        </button>

        <button>
            👍 <span>0</span>
        </button>
    </header>

    <main>

        <div class="aviso">
            ⚠️ <strong>Atenção:</strong>
            Nem tudo que vemos na internet é verdadeiro.
            Aprenda a identificar sinais de manipulação digital.
        </div>

        <section class="conceito">

            <h2>🔍 O que é manipulação digital?</h2>

            <p>
                Manipulação digital é o processo de alterar, editar ou modificar
                conteúdos digitais, como imagens, vídeos, áudios e textos.
            </p>

            <p>
                Algumas manipulações são utilizadas para entretenimento ou
                edição artística. Porém, também podem ser utilizadas para
                espalhar informações falsas e enganar pessoas.
            </p>

        </section>

        <article>

            <div>

                <h2>🖼️ Imagens manipuladas</h2>

                <p class="artigo-autor">
                    Por: Heloya
                </p>

                <p>
                    Uma fotografia pode ser alterada utilizando programas de
                    edição. Pessoas podem ser removidas ou adicionadas,
                    objetos podem ser modificados e cores podem ser alteradas.
                </p>

                <p>
                    Por isso, antes de acreditar em uma imagem encontrada
                    nas redes sociais, é importante verificar sua origem.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Exemplo de imagem relacionada à tecnologia"
                    class="imagem">
            </div>

        </article>


        <article>

            <div>

                <h2>🤖 Deepfake e inteligência artificial</h2>

                <p class="artigo-autor">
                    Por: Alexandra
                </p>

                <p>
                    Deepfakes são conteúdos digitais criados ou modificados
                    com técnicas de inteligência artificial para fazer uma
                    pessoa parecer dizer ou fazer algo que nunca aconteceu.
                </p>

                <p>
                    Esse tipo de tecnologia pode ser utilizado de forma
                    criativa, mas também pode ser usado para criar
                    desinformação.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="anupam-raisim-kerketta-2RUSOSHt7wQ-unsplash.svg"
                    alt="Tecnologia e inteligência artificial"
                    class="imagem">
            </div>

        </article>


        <article class="alerta">

            <div>

                <h2>🚨 Como identificar uma possível manipulação?</h2>

                <p>
                    Alguns sinais podem ajudar a perceber que um conteúdo
                    foi manipulado.
                </p>

                <p>
                    🔎 Procure a fonte original.
                </p>

                <p>
                    🔎 Compare a informação com outras fontes confiáveis.
                </p>

                <p>
                    🔎 Observe detalhes estranhos em imagens e vídeos.
                </p>

                <p>
                    🔎 Desconfie de títulos muito sensacionalistas.
                </p>

                <p>
                    🔎 Verifique a data e o contexto da publicação.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Pessoa analisando informação digital"
                    class="imagem">
            </div>

        </article>


        <article class="protecao">

            <div>

                <h2>🛡️ Como se proteger?</h2>

                <p>
                    Antes de compartilhar uma informação, pare e analise.
                    Uma simples verificação pode impedir que uma informação
                    falsa alcance muitas outras pessoas.
                </p>

                <p>
                    A melhor defesa contra a manipulação digital é desenvolver
                    pensameindex.htmlnto crítico e verificar as informações antes de
                    acreditar ou compartilhar.
                </p>

                <button>
                    ❤️ <span>0</span>
                </button>

                <button>
                    👎 <span>0</span>
                </button>

            </div>

            <div>
                <img
                    src="imagem-blog.png"
                    alt="Segurança digital"
                    class="imagem">
            </div>

        </article>

    </main>

    <footer>
        <p>
            © 2026 Meu Blog Tech | Desenvolvido por Alexandra
        </p>

        <p>
            Projeto Maratona Tech — Manipulação Digital
        </p>
    </footer>


    <script>

        const botoes = document.querySelectorAll("button");

        botoes.forEach(function (botao) {

            let curtiu = false;

            botao.addEventListener("click", function () {

                const texto = botao.querySelector("span");

                if (curtiu === false) {

                    texto.textContent =
                        Number(texto.textContent) + 1;

                    curtiu = true;

                } else {

                    texto.textContent =
                        Number(texto.textContent) - 1;

                    curtiu = false;
                }

            });

        });

    </script>

</body>

</html>