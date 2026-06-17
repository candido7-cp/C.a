<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Power Store - Suplementos e Farmácia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Roboto:wght@400;700;900&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        gym: '#1a1a2e',
                        gymLight: '#16213e',
                        accent: '#e63946',
                    },
                    fontFamily: {
                        title: ['Bebas Neue', 'sans-serif'],
                        body: ['Roboto', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #0f0f1a;
            background-image: 
                radial-gradient(circle at 0% 0%, rgba(230, 57, 70, 0.05) 0%, transparent 50%),
                radial-gradient(circle at 100% 100%, rgba(0, 212, 255, 0.05) 0%, transparent 50%);
        }
        .product-card {
            transition: all 0.3s ease;
        }
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(230, 57, 70, 0.2);
        }
        .tab-active {
            border-bottom: 3px solid #e63946;
            color: #fff;
        }
    </style>
</head>
<body class="font-body text-gray-200 min-h-screen">

    <!-- CABEÇALHO -->
    <header class="bg-gym/90 backdrop-blur-md sticky top-0 z-50 border-b border-gray-800">
        <div class="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 bg-accent rounded-full flex items-center justify-center">
                    <span class="text-2xl font-title">P</span>
                </div>
                <h1 class="text-3xl font-title tracking-wider text-white">POWER <span class="text-accent">STORE</span></h1>
            </div>
            
            <!-- CARRINHO -->
            <button id="cartBtn" class="relative bg-gymLight hover:bg-accent transition-colors px-4 py-2 rounded-full flex items-center gap-2">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
                <span id="cartCount" class="absolute -top-2 -right-2 bg-white text-gym text-xs font-bold w-6 h-6 flex items-center justify-center rounded-full">0</span>
            </button>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-8">

        <!-- ABAS DE CATEGORIAS -->
        <div class="flex flex-wrap justify-center gap-4 mb-10 border-b border-gray-800">
            <button class="category-tab tab-active px-6 py-3 text-xl font-title tracking-wider text-gray-400 hover:text-white transition" data-category="landerlan">LANDERLAN</button>
            <button class="category-tab px-6 py-3 text-xl font-title tracking-wider text-gray-400 hover:text-white transition" data-category="neopharma">NEOPHARMA</button>
            <button class="category-tab px-6 py-3 text-xl font-title tracking-wider text-gray-400 hover:text-white transition" data-category="max">MAX</button>
        </div>

        <!-- ÁREA DOS PRODUTOS -->
        <div id="productsContainer" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
            <!-- Produtos carregados via JS -->
        </div>

    </main>

    <!-- MODAL BENEFÍCIOS -->
    <div id="benefitsModal" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-gymLight border border-gray-700 rounded-2xl max-w-md w-full p-6 relative">
            <button onclick="closeBenefits()" class="absolute top-4 right-4 text-gray-400 hover:text-white text-2xl">&times;</button>
            <h3 id="benefitTitle" class="text-2xl font-title text-accent mb-4"></h3>
            <p id="benefitText" class="text-gray-300 leading-relaxed mb-4"></p>
            <button onclick="closeBenefits()" class="w-full bg-accent hover:bg-red-700 text-white font-bold py-2 rounded-lg">Entendi</button>
        </div>
    </div>

    <!-- MODAL CARRINHO -->
    <div id="cartModal" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-gymLight border border-gray-700 rounded-2xl max-w-lg w-full p-6 relative max-h-[90vh] overflow-y-auto">
            <button onclick="closeCart()" class="absolute top-4 right-4 text-gray-400 hover:text-white text-2xl">&times;</button>
            <h2 class="text-3xl font-title text-white mb-6">SEU PEDIDO</h2>
            
            <div id="cartItems" class="space-y-3 mb-6">
                <p class="text-gray-500 text-center italic">Carrinho vazio...</p>
            </div>

            <div class="border-t border-gray-700 pt-4">
                <div class="flex justify-between text-xl font-bold mb-6">
                    <span>TOTAL:</span>
                    <span id="cartTotal" class="text-accent">R$ 0,00</span>
                </div>

                <button id="checkoutBtn" onclick="finalizeOrder()" class="w-full bg-accent hover:bg-red-700 text-white font-bold py-4 rounded-xl text-lg uppercase tracking-wider transition transform hover:scale-105">
                    FINALIZAR COMPRA
                </button>
            </div>
        </div>
    </div>

    <footer class="bg-gym mt-12 py-6 text-center text-gray-500 text-sm">
        <p>&copy; 2025 Power Store - Qualidade e Performance</p>
    </footer>

    <script>
        const phone = "5585920076331"; // NÚMERO DESTINO ATUALIZADO

        const products = {
            landerlan: [
                { name: "DURATESTON", price: 220.00, benefits: "Potente estimulador de testosterona, promove aumento de energia, libido e recuperação muscular." },
                { name: "ENANTATO", price: 220.00, benefits: "Excelente para ciclo de ganho de massa, retenção de nitrogênio e aumento da força física." },
                { name: "MASTERON", price: 220.00, benefits: "Perfeito para definição muscular, deixa o corpo mais seco e com aparência mais dura." },
                { name: "ENAN DE TREMBO", price: 220.00, benefits: "Alta potência, aumenta a vascularização, queima gordura e define músculos de forma expressiva." },
                { name: "DECA", price: 220.00, benefits: "Excelente para ganho de massa, recuperação de lesões e lubrificação das articulações." },
                { name: "HEMOGENIN", price: 170.00, benefits: "Aumenta a produção de glóbulos vermelhos, melhorando o transporte de oxigênio e resistência." },
                { name: "OXANDROLONA 0.5 MG", price: 260.00, benefits: "Ideal para definição e preservação de massa magra, pouca retenção líquida e ganho de qualidade." }
            ],
            neopharma: [
                { name: "DURATESTON", price: 180.00, benefits: "Aumenta a testosterona, massa muscular e disposição para os treinos." },
                { name: "DECA", price: 180.00, benefits: "Excelente para ganho de massa, recuperação de lesões e lubrificação das articulações." },
                { name: "ENANTATO", price: 180.00, benefits: "Ação prolongada, ótimo para ciclos de volume e força." },
                { name: "ENAN DE TREMBO", price: 180.00, benefits: "Queima gordura, aumenta a vascularização e definição muscular." },
                { name: "CIPIONATO", price: 180.00, benefits: "Similar ao enantato, ótimo para manutenção dos níveis hormonais e ganho de massa." },
                { name: "PROPIONATO", price: 180.00, benefits: "Ação rápida, ideal para quem quer resultados mais imediatos e menos retenção." },
                { name: "TREMBO ACETATO", price: 180.00, benefits: "Potente anabolizante, secagem rápida e aumento de dureza muscular." },
                { name: "MASTERON", price: 180.00, benefits: "Deixa a pele mais fina, músculos mais duros e ajuda na quebra de gordura." },
                { name: "STANOZOLOL", price: 180.00, benefits: "Famoso por secar o corpo, aumentar a vascularização e definir os músculos." },
                { name: "OXAN 10 MG", price: 170.00, benefits: "Preserva massa magra, ideal para cutting e definição." },
                { name: "OXAN 20 MG", price: 190.00, benefits: "Versão mais concentrada, maior poder anabólico para definição e qualidade." },
                { name: "DIANABOL", price: 170.00, benefits: "Um dos mais fortes para ganho de massa e força rápida." },
                { name: "HEMOGENIN", price: 170.00, benefits: "Melhora o transporte de oxigênio, aumentando resistência e performance." }
            ],
            max: [
                { name: "ENANTATO", price: 180.00, benefits: "Ganho de massa muscular consistente e aumento de força." },
                { name: "DURATESTON", price: 180.00, benefits: "Reposição hormonal, aumento de libido, energia e massa magra." },
                { name: "MASTERON", price: 180.00, benefits: "Definição, dureza muscular e baixa retenção líquida." },
                { name: "TREMBO", price: 180.00, benefits: "Anabolizante potente, secagem e aumento de performance." },
                { name: "STANOZOLOL CAPS", price: 180.00, benefits: "Praticidade e eficácia na secagem e definição muscular." },
                { name: "ENAN DE TREMBO", price: 180.00, benefits: "Ação prolongada, ótimo para ciclos de definição e volume." },
                { name: "DECA", price: 180.00, benefits: "Ganho de massa, recuperação e bem estar articular." },
                { name: "OXAN 10 MG", price: 170.00, benefits: "Qualidade muscular, definição e preservação da massa." },
                { name: "OXAN 20 MG", price: 190.00, benefits: "Maior dosagem para resultados mais expressivos na definição." },
                { name: "DIANABOL", price: 170.00, benefits: "Explosão de força e ganho de massa rápida." },
                { name: "STANOZOLOL", price: 180.00, benefits: "Vascularização, secura e definição máxima." },
                { name: "HEMOGENIN", price: 170.00, benefits: "Aumenta a produção de glóbulos vermelhos, melhorando o transporte de oxigênio." }
            ]
        };

        let cart = [];
        let currentCategory = 'landerlan';

        function renderProducts(category) {
            const container = document.getElementById('productsContainer');
            container.innerHTML = '';
            
            products[category].forEach(product => {
                const card = document.createElement('div');
                card.className = 'product-card bg-gym border border-gray-800 rounded-xl p-5 flex flex-col';
                card.innerHTML = `
                    <div class="flex-1">
                        <h3 class="text-xl font-title text-white mb-1">${product.name}</h3>
                        <p class="text-2xl font-bold text-accent mb-4">R$ ${product.price.toFixed(2).replace('.', ',')}</p>
                    </div>
                    <div class="flex gap-2">
                        <button onclick="openBenefits('${product.name}', '${product.benefits}')" class="flex-1 bg-gray-700 hover:bg-gray-600 text-white py-2 rounded-lg text-sm font-bold transition">
                            BENEFÍCIOS
                        </button>
                        <div class="flex bg-gray-700 rounded-lg overflow-hidden">
                            <button onclick="removeFromCart('${product.name}')" class="w-10 h-10 bg-gray-600 hover:bg-gray-500 text-white flex items-center justify-center text-xl font-bold">-</button>
                            <button onclick="addToCart('${product.name}', ${product.price})" class="w-10 h-10 bg-accent hover:bg-red-700 text-white flex items-center justify-center text-xl font-bold">+</button>
                        </div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function openBenefits(name, text) {
            document.getElementById('benefitTitle').innerText = name;
            document.getElementById('benefitText').innerText = text;
            document.getElementById('benefitsModal').classList.remove('hidden');
            document.getElementById('benefitsModal').classList.add('flex');
        }

        function closeBenefits() {
            document.getElementById('benefitsModal').classList.add('hidden');
            document.getElementById('benefitsModal').classList.remove('flex');
        }

        function addToCart(name, price) {
            const item = cart.find(i => i.name === name && i.category === currentCategory);
            if(item) {
                item.qty++;
            } else {
                cart.push({ name, price, qty: 1, category: currentCategory.toUpperCase() });
            }
            updateCartUI();
        }

        function removeFromCart(name) {
            const item = cart.find(i => i.name === name && i.category === currentCategory);
            if(item) {
                item.qty--;
                if(item.qty <= 0) {
                    cart = cart.filter(i => !(i.name === name && i.category === currentCategory));
                }
            }
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((sum, i) => sum + i.qty, 0);
            document.getElementById('cartCount').innerText = count;
            
            const container = document.getElementById('cartItems');
            const totalEl = document.getElementById('cartTotal');
            
            if(cart.length === 0) {
                container.innerHTML = '<p class="text-gray-500 text-center italic">Carrinho vazio...</p>';
                totalEl.innerText = 'R$ 0,00';
            } else {
                container.innerHTML = '';
                let total = 0;
                cart.forEach(item => {
                    total += item.price * item.qty;
                    const div = document.createElement('div');
                    div.className = 'bg-gym p-3 rounded-lg';
                    div.innerHTML = `
                        <p class="font-bold text-white mb-1">${item.name} <span class="text-accent text-sm">(${item.category})</span></p>
                        <div class="flex justify-between text-sm text-gray-400">
                            <span>Qtd: ${item.qty} | Unit: R$ ${item.price.toFixed(2).replace('.', ',')}</span>
                            <span class="text-accent font-bold">Subtotal: R$ ${(item.price * item.qty).toFixed(2).replace('.', ',')}</span>
                        </div>
                    `;
                    container.appendChild(div);
                });
                totalEl.innerText = `R$ ${total.toFixed(2).replace('.', ',')}`;
            }
        }

        function finalizeOrder() {
            if(cart.length === 0) {
                alert('Adicione produtos antes de finalizar!');
                return;
            }
            
            let totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            let totalValue = 0;
            let itemsText = '';
            
            cart.forEach(item => {
                const subt = item.price * item.qty;
                totalValue += subt;
                itemsText += `📌 ${item.qty}x ${item.name} (${item.category})\n   ➡ Unit: R$ ${item.price.toFixed(2).replace('.', ',')}\n   ➡ Subtotal: R$ ${subt.toFixed(2).replace('.', ',')}\n\n`;
            });
            
            const msg = `🛒 *PEDIDO REALIZADO COM SUCESSO!*\n\n` +
                        `${itemsText}` +
                        `📦 *Total de Itens: ${totalItems} unidades*\n` +
                        `💰 *Total Geral: R$ ${totalValue.toFixed(2).replace('.', ',')}*\n\n` +
                        `💳 *DADOS PARA PAGAMENTO VIA PIX*\n` +
                        `📱 Chave Pix: \`8596640269\`\n` +
                        `👤 Titular: Maria Edileuda Cândido Cosme\n\n` +
                        `✅ Após o pagamento, envie o comprovatante aqui!\nAgradecemos pela preferência! 💪`;
            
            const link = `https://wa.me/${phone}?text=${encodeURIComponent(msg)}`;
            window.open(link, '_blank');
        }

        // Controle das Abas
        document.querySelectorAll('.category-tab').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.category-tab').forEach(b => b.classList.remove('tab-active'));
                btn.classList.add('tab-active');
                currentCategory = btn.dataset.category;
                renderProducts(currentCategory);
            });
        });

        // Controle do Modal Carrinho
        document.getElementById('cartBtn').addEventListener('click', () => {
            document.getElementById('cartModal').classList.remove('hidden');
            document.getElementById('cartModal').classList.add('flex');
        });

        function closeCart() {
            document.getElementById('cartModal').classList.add('hidden');
            document.getElementById('cartModal').classList.remove('flex');
        }

        // Inicializar
        renderProducts(currentCategory);
    </script>
</body>
</html>
