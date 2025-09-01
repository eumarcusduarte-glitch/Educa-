<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Direitos Reais Interativo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Paleta Jurídica Sóbria -->
    <!-- Application Structure Plan: A estrutura da aplicação foi desenhada como uma jornada de aprendizado, em vez de um simples documento. Começa com uma introdução geral, seguida por seções temáticas interativas que permitem ao usuário explorar os conceitos de forma não linear. A navegação fixa no topo ancora o usuário, enquanto os cartões clicáveis, diagramas de processo e comparações visuais foram escolhidos para desmembrar a complexidade do tema, facilitando a absorção e a retenção da informação. A intenção é transformar a leitura passiva em uma exploração ativa. -->
    <!-- Visualization & Content Choices: 1. Características: Texto -> Objetivo: Organizar -> Apresentação: Cartões interativos em grid -> Interação: Clique para expandir e ver detalhes -> Justificativa: Evita um bloco de texto massivo e promove o foco em um conceito por vez (HTML/JS). 2. Propriedade vs. Posse: Texto -> Objetivo: Comparar -> Apresentação: Layout lado a lado com ícones -> Interação: Destaque visual claro para facilitar a distinção -> Justificativa: A comparação direta é a forma mais eficaz de ensinar as diferenças sutis entre os dois institutos (HTML/Tailwind). 3. Aquisição de Propriedade: Texto -> Objetivo: Explicar Processo -> Apresentação: Diagrama de fluxo visual (Título + Modo = Propriedade) -> Interação: Cada etapa é um botão que revela uma explicação contextual -> Justificativa: Visualiza a sequência lógica da aquisição, um conceito-chave que é mais bem compreendido visualmente do que textualmente (HTML/JS). 4. Modos de Aquisição: Texto -> Objetivo: Informar e Testar -> Apresentação: Divisão clara entre bens móveis e imóveis, seguida por um mini-quiz interativo -> Interação: Botões de múltipla escolha com feedback imediato -> Justificativa: Reforça o aprendizado através da aplicação prática do conhecimento em um cenário simulado (HTML/JS). -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }
        .active-nav {
            font-weight: 700;
            color: #1e3a8a; /* blue-800 */
        }
        .content-card {
            transition: all 0.3s ease;
            cursor: pointer;
        }
        .content-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
        }
        .flow-step {
            transition: background-color 0.3s ease;
        }
        .flow-step:hover {
            background-color: #dbeafe; /* blue-100 */
        }
        .flow-arrow {
            font-size: 2rem;
            color: #9ca3af; /* gray-400 */
        }
        .quiz-option {
            transition: all 0.2s ease-in-out;
        }
        .quiz-option:hover {
            transform: scale(1.05);
        }
        .correct-answer {
            background-color: #16a34a !important; /* green-600 */
            color: white;
            border-color: #16a34a !important;
        }
        .wrong-answer {
            background-color: #dc2626 !important; /* red-600 */
            color: white;
            border-color: #dc2626 !important;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <header class="bg-white/80 backdrop-blur-md shadow-sm sticky top-0 z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <h1 class="text-xl md:text-2xl font-bold text-blue-800">Direitos Reais</h1>
            <div class="hidden md:flex space-x-8 text-gray-600">
                <a href="#conceito" class="hover:text-blue-800 transition-colors">Conceito</a>
                <a href="#pilares" class="hover:text-blue-800 transition-colors">Pilares</a>
                <a href="#propriedade-posse" class="hover:text-blue-800 transition-colors">Propriedade x Posse</a>
                <a href="#aquisicao" class="hover:text-blue-800 transition-colors">Aquisição</a>
            </div>
        </nav>
    </header>

    <main class="container mx-auto px-6 py-12">

        <section id="conceito" class="text-center min-h-[60vh] flex flex-col justify-center">
            <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-4">O que são Direitos Reais?</h2>
            <p class="max-w-3xl mx-auto text-lg text-gray-600">
                Os direitos reais são o conjunto de normas que regulam a relação jurídica direta entre uma pessoa e uma coisa (um bem). Diferente dos direitos pessoais, que criam obrigações entre pessoas, os direitos reais conferem ao seu titular um poder imediato sobre o bem, que pode ser defendido contra todos. Este painel interativo explora os fundamentos desse ramo crucial do Direito Civil.
            </p>
        </section>

        <section id="pilares" class="py-16">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-900">Pilares Fundamentais</h2>
                <p class="text-md text-gray-600 mt-2">Os direitos reais possuem características essenciais que os definem. Clique em cada pilar para saber mais.</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="content-card bg-white p-6 rounded-lg shadow" data-target="absolutismo">
                    <h3 class="text-xl font-bold text-blue-800 mb-2">Absolutismo</h3>
                    <p class="text-gray-600">O direito é oponível contra todos (*erga omnes*).</p>
                </div>
                <div class="content-card bg-white p-6 rounded-lg shadow" data-target="sequela">
                    <h3 class="text-xl font-bold text-blue-800 mb-2">Sequela</h3>
                    <p class="text-gray-600">O direito "persegue" a coisa, onde quer que ela esteja.</p>
                </div>
                <div class="content-card bg-white p-6 rounded-lg shadow" data-target="adesao">
                    <h3 class="text-xl font-bold text-blue-800 mb-2">Adesão</h3>
                    <p class="text-gray-600">Existe uma ligação direta e imediata entre o titular e a coisa.</p>
                </div>
                <div class="content-card bg-white p-6 rounded-lg shadow" data-target="publicidade">
                    <h3 class="text-xl font-bold text-blue-800 mb-2">Publicidade</h3>
                    <p class="text-gray-600">A titularidade do direito é de conhecimento público (ex: registro).</p>
                </div>
                <div class="content-card bg-white p-6 rounded-lg shadow" data-target="taxatividade">
                    <h3 class="text-xl font-bold text-blue-800 mb-2">Taxatividade</h3>
                    <p class="text-gray-600">São direitos reais apenas aqueles previstos em lei.</p>
                </div>
            </div>

            <div id="pilares-content" class="mt-8 bg-blue-50 p-6 rounded-lg min-h-[100px] flex items-center justify-center transition-opacity duration-500 opacity-0">
                <p id="pilares-text" class="text-center text-blue-900">Selecione um pilar para ver a descrição detalhada.</p>
            </div>
        </section>

        <section id="propriedade-posse" class="py-16 bg-white rounded-lg shadow-inner">
             <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-900">Propriedade vs. Posse</h2>
                <p class="text-md text-gray-600 mt-2">Dois conceitos fundamentais, mas distintos. Entenda a diferença entre ter o direito e exercer o poder de fato sobre um bem.</p>
            </div>
            <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <div class="border border-gray-200 rounded-lg p-6 text-center">
                    <div class="text-5xl mb-4">⚖️</div>
                    <h3 class="text-2xl font-bold text-gray-800 mb-2">Propriedade</h3>
                    <p class="text-gray-600">É o **direito** mais amplo sobre a coisa, conferindo os poderes de usar, gozar, dispor e reaver. É uma relação jurídica formal, que exige um registro (para imóveis).</p>
                </div>
                <div class="border border-gray-200 rounded-lg p-6 text-center">
                    <div class="text-5xl mb-4">🤲</div>
                    <h3 class="text-2xl font-bold text-gray-800 mb-2">Posse</h3>
                    <p class="text-gray-600">É o **exercício de fato** de um dos poderes da propriedade. É uma situação fática protegida por lei, que pode ou não ser exercida pelo proprietário. A posse continuada pode levar à propriedade via usucapião.</p>
                </div>
            </div>
        </section>

        <section id="aquisicao" class="py-16">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-900">O Caminho da Propriedade</h2>
                <p class="text-md text-gray-600 mt-2">A aquisição de um imóvel no Brasil não ocorre com a simples assinatura de um contrato. É um processo de duas etapas. Clique nos passos para entender.</p>
            </div>

            <div class="flex flex-col md:flex-row items-center justify-center gap-4 md:gap-0 max-w-4xl mx-auto">
                <button class="flow-step w-full md:w-auto text-center border border-gray-300 rounded-lg p-6" data-content="titulo">
                    <h3 class="text-xl font-bold">1. Título</h3>
                    <p class="text-gray-600">O ato que fundamenta a transferência.</p>
                </button>
                <div class="flow-arrow mx-6">+</div>
                <button class="flow-step w-full md:w-auto text-center border border-gray-300 rounded-lg p-6" data-content="modo">
                    <h3 class="text-xl font-bold">2. Modo</h3>
                    <p class="text-gray-600">O ato que efetiva a transferência.</p>
                </button>
                <div class="flow-arrow mx-6">=</div>
                <div class="text-center bg-blue-800 text-white rounded-lg p-6 w-full md:w-auto">
                    <h3 class="text-xl font-bold">Propriedade</h3>
                    <p>O direito real pleno.</p>
                </div>
            </div>
             <div id="aquisicao-content" class="mt-8 text-center text-gray-700 max-w-3xl mx-auto min-h-[50px]">
                <p id="aquisicao-text">Clique em "Título" ou "Modo" para ver os detalhes.</p>
            </div>
            
            <div class="mt-16 pt-12 border-t">
                 <div class="text-center mb-12">
                    <h3 class="text-2xl font-bold text-gray-900">Modos de Aquisição: Móveis vs. Imóveis</h3>
                    <p class="text-md text-gray-600 mt-2">O "Modo" varia conforme a natureza do bem. Veja a diferença e teste seu conhecimento.</p>
                </div>
                <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                    <div class="bg-white p-6 rounded-lg shadow">
                         <h4 class="text-xl font-bold mb-3 text-center">🏢 Bens Imóveis</h4>
                         <p>O modo de aquisição é o <strong>REGISTRO</strong> do título (ex: escritura de compra e venda) no Cartório de Registro de Imóveis competente. Sem o registro, não há transferência de propriedade.</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow">
                         <h4 class="text-xl font-bold mb-3 text-center">🚗 Bens Móveis</h4>
                         <p>O modo de aquisição é a <strong>TRADIÇÃO</strong>, ou seja, a simples entrega da coisa do antigo dono para o novo. A transferência da propriedade se dá com a entrega do bem.</p>
                    </div>
                </div>

                <div id="quiz" class="mt-12 max-w-2xl mx-auto bg-white p-8 rounded-lg shadow-lg">
                    <p class="text-lg font-semibold text-center mb-4">Teste Rápido: Como Ana adquire a propriedade de um <strong class="text-blue-800">carro</strong> que comprou de Carlos?</p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center">
                        <button class="quiz-option border-2 border-blue-600 text-blue-700 font-semibold py-2 px-4 rounded-lg" data-answer="wrong">Registrando no Detran</button>
                        <button class="quiz-option border-2 border-blue-600 text-blue-700 font-semibold py-2 px-4 rounded-lg" data-answer="correct">Recebendo as chaves e o carro</button>
                    </div>
                    <p id="quiz-feedback" class="text-center mt-4 h-6"></p>
                </div>
            </div>
        </section>
    </main>
    
    <footer class="bg-gray-800 text-white text-center p-4 mt-12">
        <p>&copy; 2025 Direitos Reais Interativo. Conteúdo para fins educacionais.</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const pillarCards = document.querySelectorAll('.content-card');
            const pillarContent = document.getElementById('pilares-content');
            const pillarText = document.getElementById('pilares-text');
            let activePillar = null;

            const pillarData = {
                absolutismo: 'O titular do direito real pode defendê-lo contra qualquer pessoa que o ameace. É uma proteção universal, diferentemente dos direitos pessoais, que só podem ser exigidos da outra parte da obrigação.',
                sequela: 'Este princípio permite que o titular do direito real siga a coisa e a reivindique de quem quer que a detenha injustamente. A hipoteca, por exemplo, acompanha o imóvel mesmo que ele seja vendido a terceiros.',
                adesao: 'O direito real está intrinsecamente ligado à coisa. Não existe um direito de propriedade sem um objeto sobre o qual ele recaia. Esse poder é exercido sem intermediários.',
                publicidade: 'Para que os direitos reais (especialmente sobre imóveis) sejam oponíveis a todos, eles precisam ser públicos. O registro em cartório é o principal meio de dar essa publicidade, garantindo segurança jurídica.',
                taxatividade: 'Não se pode criar um direito real por vontade própria. Eles são listados de forma exaustiva pela lei (art. 1.225 do Código Civil), como a propriedade, a servidão, o usufruto, a hipoteca, entre outros.'
            };

            pillarCards.forEach(card => {
                card.addEventListener('click', () => {
                    const targetKey = card.dataset.target;
                    
                    if (activePillar === card) {
                        pillarContent.classList.add('opacity-0');
                        pillarText.textContent = 'Selecione um pilar para ver a descrição detalhada.';
                        activePillar.classList.remove('bg-blue-100');
                        activePillar = null;
                    } else {
                        if (activePillar) {
                            activePillar.classList.remove('bg-blue-100');
                        }
                        pillarText.textContent = pillarData[targetKey];
                        pillarContent.classList.remove('opacity-0');
                        card.classList.add('bg-blue-100');
                        activePillar = card;
                    }
                });
            });

            const flowSteps = document.querySelectorAll('.flow-step');
            const aquisicaoText = document.getElementById('aquisicao-text');
            let activeStep = null;

            const aquisicaoData = {
                titulo: '<strong>Título:</strong> É o fundamento jurídico que justifica a aquisição. Por si só, não transfere a propriedade. Exemplo: um contrato de compra e venda, uma escritura de doação ou um formal de partilha em um inventário.',
                modo: '<strong>Modo:</strong> É a ação concreta que, segundo a lei, efetiva a transferência da propriedade. Para bens imóveis, é o <strong>registro</strong> no cartório. Para bens móveis, é a <strong>tradição</strong> (entrega).'
            };

            flowSteps.forEach(step => {
                step.addEventListener('click', () => {
                    const contentKey = step.dataset.content;
                    aquisicaoText.innerHTML = aquisicaoData[contentKey];

                     if(activeStep) {
                        activeStep.classList.remove('bg-blue-200', 'text-blue-900');
                     }
                     step.classList.add('bg-blue-200', 'text-blue-900');
                     activeStep = step;
                });
            });
            
            const quizOptions = document.querySelectorAll('.quiz-option');
            const quizFeedback = document.getElementById('quiz-feedback');

            quizOptions.forEach(option => {
                option.addEventListener('click', (e) => {
                    quizOptions.forEach(btn => {
                        btn.disabled = true;
                        btn.classList.remove('correct-answer', 'wrong-answer');
                    });

                    const isCorrect = e.target.dataset.answer === 'correct';
                    if (isCorrect) {
                        e.target.classList.add('correct-answer');
                        quizFeedback.textContent = 'Correto! A propriedade de um carro (bem móvel) se transfere com a entrega (tradição).';
                        quizFeedback.style.color = '#16a34a';
                    } else {
                        e.target.classList.add('wrong-answer');
                        quizFeedback.textContent = 'Incorreto. O registro no Detran é um ato administrativo, mas a propriedade se transfere com a entrega.';
                         quizFeedback.style.color = '#dc2626';
                    }
                    setTimeout(() => {
                         quizOptions.forEach(btn => {
                            btn.disabled = false;
                            btn.classList.remove('correct-answer', 'wrong-answer');
                        });
                        quizFeedback.textContent = '';
                    }, 4000);
                });
            });

        });
    </script>
</body>
</html>
