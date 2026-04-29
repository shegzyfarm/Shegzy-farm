<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>Shegzy Farm and Enterprise | Premium Fresh Eggs</title>
   <script src="https://cdn.tailwindcss.com"></script>
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
   <style>
       @import url('https://fonts.googleapis.com/css2?family=Crimson+Pro:wght@400;700&family=Outfit:wght@300;400;600;800&display=swap');
       
       :root {
           --farm-green: #1a4332;
           --farm-accent: #2d6a4f;
           --farm-earth: #f4f1ea;
       }

       body {
           font-family: 'Outfit', sans-serif;
           background-color: var(--farm-earth);
           color: #1a1a1a;
           scroll-behavior: smooth;
       }

       .heading-font {
           font-family: 'Crimson Pro', serif;
       }

       .wood-pattern {
           background-image: url('https://www.transparenttextures.com/patterns/wood-pattern.png');
           background-color: #2d1b0d;
       }

       .hero-gradient {
           background: linear-gradient(rgba(26, 67, 50, 0.95), rgba(26, 67, 50, 0.8)),
                       url('https://images.unsplash.com/photo-1516734212186-a967f81ad0d7?auto=format&fit=crop&q=80&w=1200');
           background-size: cover;
           background-position: center;
       }

       .whatsapp-btn {
           background-color: #25D366;
           transition: all 0.3s ease;
       }

       .whatsapp-btn:hover {
           background-color: #128C7E;
           transform: translateY(-2px);
       }

       .product-card {
           border-bottom: 4px solid var(--farm-green);
       }

       .no-scrollbar::-webkit-scrollbar { display: none; }
       .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
   </style>
</head>
<body>

   <!-- Top Info Bar -->
   <div class="bg-[#1a4332] text-white py-2 px-4 text-xs md:text-sm font-semibold flex flex-wrap justify-center gap-4 text-center">
       <span><i class="fas fa-leaf mr-1"></i> FRESHNESS YOU CAN TRUST</span>
       <span class="hidden md:inline">|</span>
       <span><i class="fas fa-check-circle mr-1"></i> QUALITY YOU DESERVE</span>
   </div>

   <!-- Navigation -->
   <nav class="sticky top-0 z-50 bg-white shadow-md">
       <div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
           <div class="flex items-center space-x-3">
               <div class="w-12 h-12 flex items-center justify-center rounded-full bg-[#1a4332]">
                   <i class="fas fa-home text-white text-xl"></i>
               </div>
               <div>
                   <h1 class="text-xl md:text-2xl font-extrabold text-[#1a4332] leading-none">SHEGZY</h1>
                   <p class="text-[10px] uppercase tracking-[0.2em] font-bold text-gray-500">Farm and Enterprise</p>
               </div>
           </div>
           
           <div class="flex items-center space-x-4">
               <button onclick="toggleCart()" class="relative p-2 text-[#1a4332] flex items-center gap-2 font-bold">
                   <span class="hidden md:inline">Cart</span>
                   <i class="fas fa-shopping-basket text-2xl"></i>
                   <span id="cart-count" class="absolute -top-1 -right-1 bg-red-600 text-white text-[10px] w-5 h-5 rounded-full flex items-center justify-center font-bold">0</span>
               </button>
           </div>
       </div>
   </nav>

   <!-- Hero Section -->
   <header class="hero-gradient text-white py-20 px-4">
       <div class="max-w-7xl mx-auto text-center space-y-6">
           <h2 class="text-5xl md:text-7xl font-bold heading-font leading-tight">
               Premium Fresh <span class="text-yellow-400">Egg Prices</span>
           </h2>
           <p class="text-xl text-gray-200 max-w-3xl mx-auto italic">
               "Direct from our farm to your home. Fresh. Healthy. Trusted."
           </p>
           <div class="flex justify-center gap-4 flex-wrap pt-4">
               <a href="#products" class="bg-yellow-500 text-black px-8 py-3 rounded-full font-black hover:bg-yellow-400 transition">VIEW PRICE LIST</a>
               <a href="https://wa.me/2348105086923" class="bg-white text-black px-8 py-3 rounded-full font-black hover:bg-gray-100 transition"><i class="fab fa-whatsapp mr-2"></i>CONTACT US</a>
           </div>
       </div>
   </header>

   <!-- Products Section -->
   <section id="products" class="py-16 px-4">
       <div class="max-w-7xl mx-auto">
           <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="egg-grid">
               <!-- Products injected by JS -->
           </div>
       </div>
   </section>

   <!-- Contact & Order -->
   <section class="wood-pattern py-20 px-4 text-white rounded-t-[50px]">
       <div class="max-w-4xl mx-auto text-center space-y-10">
           <h2 class="text-4xl md:text-5xl font-bold heading-font">Ready to Order?</h2>
           <div class="grid md:grid-cols-2 gap-8">
               <div class="bg-white text-black p-8 rounded-[2rem] shadow-xl">
                   <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-2">Primary Contact</p>
                   <p class="text-3xl font-black mb-4">09026892141</p>
                   <a href="tel:09026892141" class="inline-block bg-[#1a4332] text-white px-6 py-2 rounded-full font-bold">Call Now</a>
               </div>
               <div class="bg-white text-black p-8 rounded-[2rem] shadow-xl border-4 border-[#25D366]">
                   <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-2">WhatsApp Orders</p>
                   <p class="text-3xl font-black mb-4">+2348105086923</p>
                   <a href="https://wa.me/2348105086923" class="inline-block bg-[#25D366] text-white px-6 py-2 rounded-full font-bold">Message Us</a>
               </div>
           </div>
       </div>
   </section>

   <!-- Cart Drawer -->
   <div id="cart-sidebar" class="fixed inset-y-0 right-0 w-full md:w-96 bg-white shadow-2xl z-[100] transform translate-x-full transition-transform duration-300 flex flex-col">
       <div class="p-6 flex items-center justify-between border-b">
           <h2 class="text-2xl font-bold heading-font text-[#1a4332]">Your Basket</h2>
           <button onclick="toggleCart()" class="text-gray-400 p-2"><i class="fas fa-times text-2xl"></i></button>
       </div>
       <div id="cart-items" class="flex-grow p-6 space-y-4 overflow-y-auto no-scrollbar"></div>
       <div class="p-6 border-t space-y-4 bg-gray-50">
           <div class="flex justify-between items-center text-xl font-black">
               <span>Subtotal</span>
               <span id="cart-total">₦0</span>
           </div>
           <button onclick="sendOrder()" class="w-full py-4 whatsapp-btn text-white rounded-2xl font-bold flex items-center justify-center gap-3 shadow-lg">
               <i class="fab fa-whatsapp text-xl"></i> ORDER VIA WHATSAPP
           </button>
       </div>
   </div>

   <footer class="bg-gray-100 py-10 px-4 text-center">
       <div class="max-w-7xl mx-auto space-y-4">
           <p class="font-bold text-[#1a4332]">SHEGZY FARM AND ENTERPRISE</p>
           <p class="text-sm text-gray-500 italic">"Why buy from retailers when you can buy FRESH from the source?"</p>
           <p class="text-[10px] text-gray-400 uppercase tracking-widest pt-4">© 2024 Shegzy Farm. All Rights Reserved.</p>
       </div>
   </footer>

   <script>
       const eggSizes = [
           { id: 1, name: "Peewee", price: 4500, weight: "Less than 42g", desc: "Very small eggs, perfect for light snacks.", badge: "Entry Price" },
           { id: 2, name: "Small", price: 4700, weight: "42 – 49 grams", desc: "Great nutritional value for pullet size.", badge: null },
           { id: 3, name: "Medium", price: 4900, weight: "49 – 56 grams", desc: "Standard household size for daily use.", badge: null },
           { id: 4, name: "Large", price: 5100, weight: "56 – 63 grams", desc: "The most common market size.", badge: "Bestseller" },
           { id: 5, name: "Extra Large (XL)", price: 5300, weight: "63 – 70 grams", desc: "Premium high-protein choice.", badge: "Premium" },
           { id: 6, name: "Jumbo", price: 5500, weight: "70g and above", desc: "Our biggest eggs for maximum volume.", badge: "Elite Value" }
       ];

       let cart = [];

       function renderGrid() {
           const grid = document.getElementById('egg-grid');
           grid.innerHTML = eggSizes.map(size => `
               <div class="bg-white rounded-[2rem] p-8 shadow-sm border border-gray-100 flex flex-col justify-between hover:shadow-md transition product-card">
                   <div>
                       <div class="flex justify-between items-start mb-4">
                           <div class="w-12 h-12 bg-green-50 rounded-2xl flex items-center justify-center text-2xl">🥚</div>
                           ${size.badge ? `<span class="bg-yellow-100 text-yellow-700 text-[10px] font-black px-3 py-1 rounded-full uppercase tracking-tighter">${size.badge}</span>` : ''}
                       </div>
                       <h3 class="text-2xl font-black text-[#1a4332] mb-1">${size.name}</h3>
                       <p class="text-green-600 font-bold text-xs mb-4 italic"><i class="fas fa-weight-hanging mr-1"></i> ${size.weight}</p>
                       <p class="text-gray-500 text-sm leading-relaxed mb-6">${size.desc}</p>
                   </div>
                   <div class="flex items-center justify-between border-t pt-6">
                       <div>
                           <p class="text-[10px] text-gray-400 font-bold uppercase">Per Crate</p>
                           <p class="text-2xl font-black text-gray-900">₦${size.price.toLocaleString()}</p>
                       </div>
                       <button onclick="addToCart(${size.id})" class="bg-[#1a4332] text-white w-14 h-14 rounded-2xl flex items-center justify-center hover:bg-yellow-500 transition shadow-lg">
                           <i class="fas fa-cart-plus text-xl"></i>
                       </button>
                   </div>
               </div>
           `).join('');
       }

       function toggleCart() {
           document.getElementById('cart-sidebar').classList.toggle('translate-x-full');
       }

       function addToCart(id) {
           const item = eggSizes.find(e => e.id === id);
           const exists = cart.find(c => c.id === id);
           if(exists) exists.qty++;
           else cart.push({...item, qty: 1});
           updateCart();
           if(cart.length === 1) toggleCart();
       }

       function changeQty(id, delta) {
           const item = cart.find(c => c.id === id);
           item.qty += delta;
           if(item.qty <= 0) cart = cart.filter(c => c.id !== id);
           updateCart();
       }

       function updateCart() {
           const container = document.getElementById('cart-items');
           const totalEl = document.getElementById('cart-total');
           const countEl = document.getElementById('cart-count');

           if(cart.length === 0) {
               container.innerHTML = `<div class="text-center py-20 text-gray-400">Basket is empty.</div>`;
           } else {
               container.innerHTML = cart.map(item => `
                   <div class="flex items-center justify-between bg-gray-50 p-4 rounded-2xl border">
                       <div class="flex-grow">
                           <p class="font-black text-[#1a4332] text-sm">${item.name}</p>
                           <p class="text-xs text-gray-400">₦${item.price.toLocaleString()}</p>
                       </div>
                       <div class="flex items-center space-x-3">
                           <button onclick="changeQty(${item.id}, -1)" class="w-8 h-8 rounded-lg bg-white shadow-sm flex items-center justify-center text-red-500 font-bold">-</button>
                           <span class="font-black text-sm">${item.qty}</span>
                           <button onclick="changeQty(${item.id}, 1)" class="w-8 h-8 rounded-lg bg-white shadow-sm flex items-center justify-center text-green-500 font-bold">+</button>
                       </div>
                   </div>
               `).join('');
           }

           const total = cart.reduce((s, i) => s + (i.price * i.qty), 0);
           totalEl.innerText = `₦${total.toLocaleString()}`;
           countEl.innerText = cart.reduce((s, i) => s + i.qty, 0);
       }

       function sendOrder() {
           if(cart.length === 0) return alert("Please select eggs first!");
           let msg = "*ORDER FOR SHEGZY FARM*%0a%0a";
           cart.forEach(i => msg += `🥚 *${i.name}* (${i.weight})%0a   Qty: ${i.qty} crates%0a   Price: ₦${(i.price * i.qty).toLocaleString()}%0a%0a`);
           const total = cart.reduce((s, i) => s + (i.price * i.qty), 0);
           msg += `*Total Order Value: ₦${total.toLocaleString()}*%0a%0aPlease confirm delivery details.`;
           window.open(`https://wa.me/2348105086923?text=${msg}`, '_blank');
       }

       window.onload = renderGrid;
   </script>
</body>
</html>
